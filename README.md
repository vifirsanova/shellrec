# ShellRec

Minimal screen recorder for Arch Linux with X11 and Wayland support. Uses FFmpeg (X11) or wf-recorder (Wayland) with optimized presets.

- Recording starts immediately after setup
- Stop with **Ctrl+C** — file is saved and (optionally) compressed automatically
- Original file is always kept

## Features
- Auto-detects X11/Wayland
- Audio: microphone (default) or system audio (`-audio system`)
- 5 FFmpeg presets: web, compressed, nvidia, universal, lossless
- Post-recording compression: off / light / medium / strong
- Custom name for compressed file
- Keystroke display (screenkey)
- Record fullscreen, window, or selected area
- Auto-dependency setup on first run

## What's new in v2.3
- `-audio system` — capture system audio (what the computer plays: music, video, games)
- `-audio mic` — microphone (default behavior, same as before)
- `-audio <device>` — any PulseAudio/PipeWire source by name
- Auto-detects monitor source via `pactl` on X11 and Wayland

## What was new in v2.2
- `-compress LEVEL` — compress the recording automatically after Ctrl+C
- `-compressed-out NAME` — custom filename for the compressed file
- Default compressed name: `<original>_compressed.<ext>`
- Original recording is never deleted

## Installation

```bash
git clone https://github.com/vifirsanova/shellrec.git
cd shellrec
chmod +x shellrec
sudo cp shellrec /usr/local/bin/
```

On first launch, ShellRec will check and install missing dependencies:
```bash
shellrec
```

## Usage

### Basic Recording
```bash
# Fullscreen recording (auto-detects X11/Wayland)
shellrec

# Show keystrokes
shellrec -key

# Select area with mouse
shellrec -area

# Record active window (X11 only)
shellrec -window
```

### FFmpeg Presets
```bash
shellrec -set web          # Web/YouTube optimized (libx264, balanced)
shellrec -set compressed   # Fast encoding for sharing
shellrec -set nvidia       # NVidia hardware encoding (h264_nvenc)
shellrec -set uni          # Universal compatibility
shellrec -set lossless     # Maximum quality (large files)
```

### Audio Source

By default, ShellRec records the microphone (`default` PulseAudio source). To capture **system audio** (what the computer plays), use `-audio system`:

```bash
# Record screen + system audio (music, video, gameplay)
shellrec -audio system -compress medium -out gameplay

# Microphone (explicit)
shellrec -audio mic -out voiceover

# Specific device by name (from `pactl list short sources`)
shellrec -audio alsa_output.pci-0000_00_1b.0.analog-stereo.monitor -out specific
```

On X11 and Wayland, `-audio system` resolves to the first `.monitor` source found via `pactl`. This works with both PulseAudio and PipeWire.

To list available sources:
```bash
pactl list short sources
```

Look for entries ending in `.monitor` — those are the system audio outputs.

**Note:** microphone + system audio simultaneously is not supported yet (planned for a future release).

### Post-Recording Compression
Stop recording with **Ctrl+C** — compression runs automatically after the file is saved.

```bash
# Light compression (CRF 20, audio 128k)
shellrec -compress light

# Medium compression (CRF 23, audio 96k) — recommended for sharing
shellrec -compress medium

# Strong compression (CRF 28, audio 64k, downscale to 720p if ≥1080p)
shellrec -compress strong -out demo

# Custom name for compressed file
shellrec -compress medium -out demo -compressed-out demo_small

# Combine with presets
shellrec -set compressed -compress strong
```

Default compressed filename: `<original>_compressed.<ext>`
Custom: `-compressed-out NAME` → `<NAME>.<ext>` in the same output directory.

The original file is always kept.

| Level | CRF | Audio | Downscale |
|-------|-----|-------|-----------|
| off | — | — | — |
| light | 20 | 128k | no |
| medium | 23 | 96k | no |
| strong | 28 | 64k | to 720p if ≥1080p |

### Complete Example: Record with System Audio + Compress

```bash
# Record fullscreen with system audio, then compress to medium
shellrec -audio system -set web -compress medium -out gameplay

# ... record for a while ...

# Press Ctrl+C
# -> ~/Videos/shellrec/gameplay.mp4            (original)
# -> ~/Videos/shellrec/gameplay_compressed.mp4 (compressed)
```

With a custom compressed name:

```bash
shellrec -audio system -compress medium -out gameplay -compressed-out gameplay_web
# -> ~/Videos/shellrec/gameplay.mp4
# -> ~/Videos/shellrec/gameplay_web.mp4
```

### All Options
```
-set PRESET             Preset: web, compressed, nvidia, uni, lossless
                        Default: web
-key                    Show keystrokes (screenkey)
                        Default: off
-out NAME               Output filename (without extension)
                        Default: YYYYMMDD_HHMMSS_recording
-res WxH                Resolution (1920x1080, 1280x720)
-fps N                  Frames per second (default: 30)
-area                   Select area with mouse
-window                 Record active window (X11 only)
-fullscreen             Record entire screen (default)
-dir PATH               Output directory
-audio SRC              Audio source: mic (default), system, or device name
                        system = capture what the computer plays
-compress LEVEL         Compression: off, light, medium, strong (default: off)
-compressed-out NAME    Custom name for compressed file (without extension)
                        Default: <original>_compressed
-deps                   Check/install dependencies
-h, --help              Show help
-v, --version           Show version
```

### Preset Details
- **web** - libx264, fast preset, CRF 28 (YouTube/streaming)
- **compressed** - libx264, ultrafast, CRF 32 (quick sharing)
- **nvidia** - h264_nvenc, p4 preset (hardware encoding)
- **uni** - libx264, medium, CRF 23 (universal compatibility)
- **lossless** - libx264, veryslow, CRF 0 (editing/archival)

## Display Server Support

### X11
- Full support via FFmpeg x11grab
- Audio via PulseAudio (`-audio system` for monitor source)
- Window selection (xdotool)
- Area selection (slop)

### Wayland
- Basic support via wf-recorder
- Audio via wf-recorder (`--audio=<monitor>` for system sound)
- Area selection (slurp)
- Window selection not supported

## Testing
```bash
# Quick 5-second test with system audio + compression
shellrec -audio system -set compressed -fps 10 -compress medium -out test &
sleep 5
kill %1
```

## Technical Details

### Backends
- **X11**: FFmpeg with `x11grab` for capture and `pulse` for audio
- **Wayland**: wf-recorder for capture and audio

Example FFmpeg command for 'web' preset:
```bash
ffmpeg -f x11grab -video_size 1920x1080 -framerate 30 \
       -i :0.0 -f pulse -i default \
       -c:v libx264 -preset fast -crf 28 \
       -c:a aac -movflags +faststart output.mp4
```

Example with system audio (X11):
```bash
ffmpeg -f x11grab -video_size 1920x1080 -framerate 30 \
       -i :0.0 \
       -f pulse -i alsa_output.pci-0000_00_1b.0.analog-stereo.monitor \
       -c:v libx264 -preset fast -crf 28 \
       -c:a aac -movflags +faststart output.mp4
```

Example compression command (medium level):
```bash
ffmpeg -i input.mp4 \
       -c:v libx264 -crf 23 -preset medium \
       -c:a aac -b:a 96k \
       -movflags +faststart output_compressed.mp4
```

### Dependencies
Automatically installed on first run:

#### X11:
- ffmpeg (core backend)
- slop (area selection)
- xdotool (window capture)
- screenkey (keystroke display)

#### Wayland:
- wf-recorder (core backend)
- slurp (area selection)
- screenkey (keystroke display)

## Important Notes

### Limitations
- Command-line only
- Primarily tested on Arch Linux
- Recording starts immediately after setup
- Stop recording with **Ctrl+C** (this is the only stop key by design)
- Wayland: no window selection
- `-window` option only works in X11
- `-audio system` captures only system audio; microphone + system simultaneously is not supported yet
- If no `.monitor` source exists (e.g., no audio output device active), `-audio system` falls back to `default` with a warning
- Compression runs in `cleanup()` after Ctrl+C — for long recordings, post-processing may take a while
- Original file is kept; delete manually if not needed
- `-compress` is ignored if the recording failed (<10KB)
- `-compressed-out` is ignored if `-compress off` (warning printed)
- Custom compressed name uses the same extension as the original recording
- If compressed file with the same name exists, it will be overwritten
- `-set uni` preset might have issues in some configurations

### File Locations
- Default: `~/Videos/shellrec/`
- Format: `YYYYMMDD_HHMMSS_recording.mp4` (format varies by preset)
- Compressed: `<original>_compressed.<ext>` or `<NAME>.<ext>` if `-compressed-out` used

## Troubleshooting

### Screen Recording Permission
```bash
xhost +local:
```

### NVidia Encoding Issues
```bash
sudo pacman -S nvidia nvidia-utils
nvidia-smi
```

### FFmpeg Problems
```bash
ffmpeg -version
ffmpeg -f x11grab -video_size 1920x1080 -framerate 30 -i :0.0 -t 5 test.mp4
```

### No Audio Recording

```bash
# Check PulseAudio/PipeWire sources
pactl list short sources

# X11: verify monitor source exists
pactl list short sources | grep monitor

# X11: test system audio capture manually (5 sec)
ffmpeg -f pulse -i alsa_output.pci-0000_00_1b.0.analog-stereo.monitor -t 5 test_audio.wav

# Wayland
wf-recorder --audio=alsa_output.pci-0000_00_1b.0.analog-stereo.monitor
```

If no `.monitor` source is listed, ensure the audio output device is active (play something) and PulseAudio/PipeWire is running.

### Compression Fails
Check the log:
```bash
cat /tmp/shellrec.log
```
The original recording is always preserved if compression fails.

### Window Recording Issues (X11)
```bash
xdotool getactivewindow
```

### Universal Preset Issues
```bash
shellrec -set web
shellrec -set compressed
```

### View Logs
```bash
cat /tmp/shellrec.log
```

## Feedback
Created by [@vifirsanova](https://github.com/vifirsanova) (missvector)

Issues and feedback welcome on GitHub.

**Version:** 2.3 (X11 + Wayland + post-recording compression + system audio)
