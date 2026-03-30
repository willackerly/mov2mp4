# mov2mp4

A fast CLI tool to convert `.mov` video files to universally compatible `.mp4`. Generates multiple variants optimized for different use cases, with smart codec detection and automatic suffix management.

## Install

```bash
# Copy the script somewhere in your PATH
cp mov2mp4 /usr/local/bin/
chmod +x /usr/local/bin/mov2mp4

# Optional: install the man page
cp man/mov2mp4.1 /usr/local/share/man/man1/
```

Requires `ffmpeg`, `ffprobe`, and `bc`.

```bash
# macOS
brew install ffmpeg

# Ubuntu/Debian
sudo apt install ffmpeg bc
```

## Usage

```
mov2mp4                            Batch convert all .mov in current directory
mov2mp4 /path/to/videos            Batch convert .mov in a directory
mov2mp4 -p video.mov               Generate a 6-second preview
mov2mp4 -a video.mov               Generate all 4 variants
mov2mp4 -s 75m video.mp4           Encode to ~75MB target size
mov2mp4 -s 75m -o out.mp4 in.mp4   Target size with custom output
```

## Variants

| Suffix | What | When |
|--------|------|------|
| `-orig` | Container swap (remux). Near-instant, lossless. | Source is h264/hevc + aac (remuxable) |
| `-large` | Full-res transcode to 8-bit h264 + aac (CRF 18) | Source isn't already universally compatible |
| `-mobile` | 720p, 8-bit h264 + aac (CRF 23) | Always |
| `-preview` | 6s clip (first/mid/last 2s), 480p, 12fps, no audio | With `-p` or `-a` |

## Target size mode

Uses 2-pass encoding to hit an exact file size. Calculates the optimal bitrate from duration and target size — no guesswork.

```
$ mov2mp4 -s 75m video.mp4
Source: video.mp4
  Resolution: 720x1280 (yuv420p10le)
  Duration:   330.1s
  Target:     75.0M
  Video bitrate: 1758k (2-pass)
  Pass 1/2...
  Pass 2/2...
  Done! Result: 74.6M / 75.0M target (99.4%)
```

## Suffix stripping

Output filenames automatically strip existing variant suffixes to avoid names like `video-orig-mobile.mp4`:

```
video-orig.mp4    + -s 75m  -> video-75m.mp4
clip-orig-75m.mp4 + -p      -> clip-preview.mp4
```

## Why 8-bit?

iPhone HEVC recordings are often 10-bit. Naive transcoding to h264 preserves the 10-bit depth, producing H.264 High 10 profile. Most Android hardware decoders only support 8-bit H.264, causing playback failures in apps like Signal. This tool forces `yuv420p` (8-bit) on all transcodes for universal compatibility.

## License

MIT
