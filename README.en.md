# FFmpeg DeckLink `wait_for_ntp`: start captures on many hosts on the same frame

[한국어](README.md) | **English**

This repository is [FFmpeg](https://github.com/FFmpeg/FFmpeg) (base commit `705286a8a7`,
N-126481) with two new DeckLink input options:

- `-wait_for_ntp "HH:MM:SS.xx"`
- `-wait_for_ntp_timeout <sec>`

The whole change is one commit on the branch
[`decklink-wait-for-ntp`](../../tree/decklink-wait-for-ntp), which `master` also points to.
For FFmpeg itself, see the
[upstream README](https://github.com/FFmpeg/FFmpeg/blob/master/README.md).

---

## 1. Purpose

When DeckLink SDI inputs are recorded at the same time by several ffmpeg processes on several
hosts, **every recording should start on the same input frame** (frame-accurate start).

- Multi-camera material can be edited without re-syncing the sources.
- Recording each channel in its own process still gives the same first frame.

## 2. Cause: why stock ffmpeg cannot do this

**Even when the processes are launched at the same moment, the first recorded frame differs by
several frames.**

- Opening the DeckLink device and starting its streams takes 0.3–1 s. The time varies by host,
  by card and by run.
- The launch command itself reaches each host tens of milliseconds apart.

**The existing options do not solve it:**

| existing option | limitation |
|---|---|
| `wait_for_tc` | Starts as soon as any timecode arrives; you cannot say *when* to start. The pts of the dropped frames also remain, so the output does not start at 0. |
| `timestamp_align` | Aligns to a period (for example, the whole second), not to an absolute time. It decides on the callback time, so the callback latency, which differs per host and jitters by several ms, becomes the error. |

## 3. Changes

### New options

```
-wait_for_ntp "<time>"        [YYYY-MM-DD ]HH:MM:SS[.frac][Z]   local time, or UTC with Z
-wait_for_ntp_timeout <sec>   default 5, counted from opening the input
```

### Behaviour

1. **Wait.** After the input is opened, **video and audio are both** dropped until the system
   clock (NTP/PTP disciplined) reaches the target time.
2. **Start.** Capture starts with the frame **nearest** to the target. That frame is pts 0 for
   both video and audio.
3. **Frame time.** The decision does not use the callback time. It uses the time the frame
   actually arrived at the card:
   ```
   frame time = system time now − (card hardware clock now − frame hardware timestamp)
   ```
   This keeps driver and scheduler callback latency out of the decision.
4. **Edge cases:**

| situation | result |
|---|---|
| target already passed | warning, capture starts with the first frame |
| timeout expires before the target | warning, capture starts at the timeout |
| time of day only, more than 12 h in the past | treated as tomorrow (midnight wrap) |
| no input signal on the first frame | warning, capture starts anyway |
| invalid time string, or combined with `timestamp_align` | error |

### Files changed

| file | change |
|---|---|
| `libavdevice/decklink_dec.cpp` | time parsing (`av_parse_time`), frame time estimate, start decision `ntp_gate()`, logging. The gate runs in `VideoInputFrameArrived()` **before** `frameCount++` and the pts computation. |
| `libavdevice/decklink_dec_c.c` | option registration |
| `libavdevice/decklink_common.h`, `decklink_common_c.h` | state fields and option fields |
| `doc/indevs.texi` | option documentation |

The change adds 137 lines. Without the options, ffmpeg behaves exactly like upstream.

## 4. Results

### Usage

Pass **the same time string** to every process on every host, usually 1–2 s after launch:

```bash
ffmpeg -f decklink -format_code Hi59 -channels 8 -timecode_format rp188any \
  -wait_for_ntp "10:00:00.00" -wait_for_ntp_timeout 5 \
  -i "DeckLink Duo (1)" -c:v mpeg2video ... out.mxf
```

### Log

```
wait_for_ntp: waiting 1.976 s for 2026-11-29 09:59:58.024000
wait_for_ntp: capture start target 2026-11-29 10:00:00.000000, first frame 2026-11-29 10:00:00.004213
  (+4.213 ms, callback latency 8.301 ms), dropped 52 frame(s), timecode 10:00:00:00
```

To check that all hosts started on the same frame, compare `first frame` and `timecode` in
each host's log.

### Verification status

- [x] Builds (DeckLink SDK 12.4, gcc 15).
- [x] Option registration; time parsing (normal, already passed, beyond timeout, invalid);
  mutual exclusion with `timestamp_align`.
- [x] Verified with real DeckLink inputs in a production multi-channel recording server:
  - **Sync:** channels started with the same target time begin on the same frame.
  - **No colour bars:** the colour-bar frames the card emits before it locks to the signal
    (0.3–1 s) are dropped during the wait, so recordings start on live picture.

## 5. Prerequisites and limitations

1. **Genlock.** All SDI sources must share one reference, so a frame reaches every card at the
   same instant.
2. **Clock sync.** Any clock error between hosts becomes decision error.
   - Internet NTP can be off by several ms.
   - chrony against a LAN NTP server gives under 1 ms; PTP (`ptp4l` + `phc2sys`) gives µs.
3. **Frame-boundary ambiguity.** If the target lands about half a frame from a frame instant,
   hosts can pick neighbouring frames.
   - The probability is about `2 × clock_error / frame_period`, for example about 6 % at 1 ms
     error for 59.94i.
   - Mixed card models or driver versions can shift the hardware timestamp reference.
4. **Timezone.** All hosts need the same timezone, or every host must use the `Z` (UTC) form.
5. **No clock steps.** A clock step while waiting moves the start. Keep the clock in slew-only
   mode while recording.
6. **Slow stop while waiting.** `q` or SIGTERM sent during the wait takes effect only after
   capture starts, at most the timeout later. This comes from upstream's blocking packet queue.
7. **Probe for the option.** A stock ffmpeg fails with `Option not found`. Scripts should check
   `ffmpeg -h demuxer=decklink` first.

## 6. Build

```bash
git clone git@github.com:sendust/ffmpeg_ntp_sync.git
cd ffmpeg_ntp_sync
./configure --enable-gpl --enable-nonfree --enable-decklink \
  --extra-cflags=-I<DeckLink SDK>/Linux/include --extra-cxxflags=-I<DeckLink SDK>/Linux/include \
  [other --enable-lib* options you need]
make -j$(nproc) ffmpeg ffprobe
./ffmpeg -hide_banner -h demuxer=decklink | grep wait_for_ntp
```

- `--enable-decklink` requires `--enable-nonfree`, so the resulting binary is **not
  redistributable**.
- To follow upstream FFmpeg:
  ```bash
  git remote add upstream https://github.com/FFmpeg/FFmpeg.git
  git fetch upstream && git rebase upstream/master
  ```

## License

Same as FFmpeg (LGPL/GPL). See `LICENSE.md`.
