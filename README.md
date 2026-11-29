# FFmpeg DeckLink `wait_for_ntp` — 여러 호스트의 캡처를 같은 프레임에서 시작하기

**한국어** | [English](README.en.md)

이 저장소는 [FFmpeg](https://github.com/FFmpeg/FFmpeg)(기준 커밋 `705286a8a7`, N-126481)에 DeckLink 입력 옵션 두 개를 추가한 것입니다.

- `-wait_for_ntp "HH:MM:SS.xx"`
- `-wait_for_ntp_timeout <초>`

변경 내용은 브랜치 [`decklink-wait-for-ntp`](../../tree/decklink-wait-for-ntp)에 커밋 하나로 들어 있고, `master`도 같은 커밋을 가리킵니다. FFmpeg 자체에 대한 설명은 [원본 README](https://github.com/FFmpeg/FFmpeg/blob/master/README.md)를 보세요.

---

## 1. 목적

여러 대의 호스트에서 여러 개의 ffmpeg로 DeckLink SDI 입력을 동시에 녹화할 때, **모든 녹화가 같은 입력 프레임에서 시작**되게 하는 것입니다(frame accurate start).

- 멀티카메라 녹화를 편집할 때 소스끼리 싱크를 따로 맞출 필요가 없어집니다.
- 채널마다 별도 프로세스로 녹화해도 시작 프레임이 같습니다.

## 2. 원인 — 기존 ffmpeg로는 시작 프레임이 맞지 않는 이유

**프로세스를 같은 순간에 실행해도 녹화 시작 프레임은 수 프레임씩 어긋납니다.**

- DeckLink 장치를 열고 스트림을 시작하는 데 0.3~1초가 걸리고, 그 시간이 호스트·카드·실행할 때마다 다릅니다.
- 프로세스 실행 명령 자체도 호스트마다 수십 ms씩 늦게 도착합니다.

**기존 옵션으로는 해결되지 않습니다.**

| 기존 옵션 | 한계 |
|---|---|
| `wait_for_tc` | 어떤 timecode든 들어오기만 하면 시작합니다. "언제" 시작할지 지정할 수 없습니다. 게다가 버린 프레임의 pts가 남아 0에서 시작하지 않습니다. |
| `timestamp_align` | 주기(예: 정각 1초)에 맞출 수는 있지만 절대 시각을 지정할 수 없습니다. 판정에 콜백이 호출된 시각을 그대로 쓰기 때문에 호스트마다 다른 콜백 지연(수 ms, 들쭉날쭉함)이 그대로 오차가 됩니다. |

## 3. 수정 내용

### 추가한 옵션
```
-wait_for_ntp "<시각>"        [YYYY-MM-DD ]HH:MM:SS[.소수][Z]   로컬 시각 (끝에 Z를 붙이면 UTC)
-wait_for_ntp_timeout <초>    기본 5초. 입력을 연 시점부터 계산
```

### 동작
1. **대기:** 입력을 연 뒤, 시스템 시계(NTP/PTP로 동기된 시계)가 지정 시각에 이를 때까지 **video와 audio를 함께** 버립니다.
2. **시작:** 지정 시각에 **가장 가까운 프레임**부터 캡처합니다. 이 프레임이 video와 audio 모두 pts 0입니다.
3. **프레임 시각 계산:** 콜백이 호출된 시각을 쓰지 않고, 그 프레임이 카드에 실제로 들어온 시각을 역산합니다.
   ```
   프레임 시각 = 현재 시스템 시각 − (카드 하드웨어 클럭 현재값 − 프레임의 하드웨어 타임스탬프)
   ```
   그래서 드라이버·스케줄러 때문에 생기는 콜백 지연이 판정에 들어가지 않습니다.
4. **예외 처리:**

| 상황 | 동작 |
|---|---|
| 지정 시각이 이미 지남 | 경고 후 첫 프레임부터 바로 캡처 |
| 지정 시각보다 timeout이 먼저 옴 | 경고 후 timeout 시점에 캡처 시작 |
| 시각만 지정했는데 12시간 넘게 지난 시각 | 다음 날 시각으로 해석 (자정 넘김) |
| 시작 프레임에 아직 신호가 없음 | 경고 후 그대로 캡처 시작 |
| 시각 형식 오류, `timestamp_align`과 함께 사용 | 오류로 종료 |

### 변경한 파일
| 파일 | 내용 |
|---|---|
| `libavdevice/decklink_dec.cpp` | 시각 파싱(`av_parse_time`), 프레임 시각 계산, 시작 판정 `ntp_gate()`, 로그. 판정은 `VideoInputFrameArrived()`에서 `frameCount++`와 pts 계산 **앞**에서 합니다. |
| `libavdevice/decklink_dec_c.c` | 옵션 등록 |
| `libavdevice/decklink_common.h`, `decklink_common_c.h` | 상태 변수와 옵션 필드 |
| `doc/indevs.texi` | 옵션 문서 |

전체 변경은 +137줄이고, 기존 동작은 바뀌지 않습니다. 옵션을 주지 않으면 원본과 똑같이 동작합니다.

## 4. 결과

### 사용 예
모든 호스트와 모든 프로세스에 **같은 시각 문자열**을 넘깁니다. 보통 실행 시점보다 1~2초 뒤로 잡습니다.
```bash
ffmpeg -f decklink -format_code Hi59 -channels 8 -timecode_format rp188any \
  -wait_for_ntp "10:00:00.00" -wait_for_ntp_timeout 5 \
  -i "DeckLink Duo (1)" -c:v mpeg2video ... out.mxf
```

### 로그
```
wait_for_ntp: waiting 1.976 s for 2026-11-29 09:59:58.024000
wait_for_ntp: capture start target 2026-11-29 10:00:00.000000, first frame 2026-11-29 10:00:00.004213
  (+4.213 ms, callback latency 8.301 ms), dropped 52 frame(s), timecode 10:00:00:00
```
각 호스트 로그의 `first frame` 시각과 `timecode`를 비교하면 같은 프레임에서 시작했는지 확인할 수 있습니다.

### 검증 현황
- [x] 빌드 (DeckLink SDK 12.4, gcc 15)
- [x] 옵션 등록, 시각 파싱(정상 / 이미 지남 / timeout 초과 / 형식 오류), `timestamp_align`과의 상호배타 검사
- [x] 실제 DeckLink 입력, 실제 녹화 시스템(멀티채널 녹화 서버)에서 확인
  - **동기화:** 여러 채널을 같은 지정 시각으로 시작하면 같은 프레임에서 녹화가 시작됨
  - **컬러바 없음:** 신호 lock(0.3~1초) 전에 카드가 내보내는 컬러바 프레임이 대기 중에 버려져, 녹화가 실제 화면부터 시작됨

## 5. 전제 조건과 한계

1. **genlock:** 모든 SDI 소스가 같은 레퍼런스에 맞춰져 있어야 프레임이 모든 카드에 같은 순간에 들어옵니다.
2. **시계 동기:** 호스트 간 시계 오차가 그대로 판정 오차가 됩니다.
   - 인터넷 NTP를 쓰면 수 ms까지 어긋날 수 있습니다.
   - LAN NTP 서버에 chrony로 붙이면 1 ms 이하, PTP(`ptp4l` + `phc2sys`)를 쓰면 µs 단위입니다.
3. **경계 문제:** 지정 시각이 두 프레임 사이의 정확히 중간쯤에 걸리면, 시계 오차만큼의 확률로 1프레임 어긋날 수 있습니다.
   - 확률은 대략 `2 × 시계오차 / 프레임간격`입니다. 59.94i에서 오차가 1 ms면 약 6%입니다.
   - 카드 모델이나 드라이버 버전이 섞여 있어도 하드웨어 타임스탬프 기준이 달라질 수 있습니다.
4. **시각대:** 모든 호스트의 timezone이 같아야 합니다. 아니면 `Z`(UTC) 형식을 쓰세요.
5. **시계 step 금지:** 녹화 중에 시계가 한 번에 건너뛰면(step) 시작 시점이 밀립니다. 시계는 slew 방식으로만 맞추게 하세요.
6. **대기 중 정지가 늦음:** 대기 중에는 `q`나 SIGTERM이 캡처가 시작된 뒤에야 처리됩니다. 지연은 최대 timeout입니다(원본 ffmpeg의 블로킹 큐 동작).
7. **옵션 확인:** 원본 ffmpeg는 이 옵션을 모르기 때문에 `Option not found`로 실패합니다. 스크립트에서는 `ffmpeg -h demuxer=decklink` 출력에 옵션이 있는지 먼저 확인하세요.

## 6. 빌드

```bash
git clone git@github.com:sendust/ffmpeg_ntp_sync.git
cd ffmpeg_ntp_sync
./configure --enable-gpl --enable-nonfree --enable-decklink \
  --extra-cflags=-I<DeckLink SDK>/Linux/include --extra-cxxflags=-I<DeckLink SDK>/Linux/include \
  [기타 필요한 --enable-lib* 옵션]
make -j$(nproc) ffmpeg ffprobe
./ffmpeg -hide_banner -h demuxer=decklink | grep wait_for_ntp
```

- `--enable-decklink`에는 `--enable-nonfree`가 필요하므로, 만들어진 바이너리는 **재배포할 수 없습니다.**
- 공식 FFmpeg 최신 코드로 따라가려면:
  ```bash
  git remote add upstream https://github.com/FFmpeg/FFmpeg.git
  git fetch upstream && git rebase upstream/master
  ```

## 라이선스

FFmpeg 라이선스(LGPL/GPL)를 그대로 따릅니다. 자세한 내용은 `LICENSE.md`를 보세요.
