# Video Production Skill

## Tool Selection

| Tool | Purpose | Input | Output |
|------|---------|-------|--------|
| Remotion | Programmatic video from React | React components | MP4/WebM |
| FFmpeg | Processing, encoding, compositing | Video/audio files | Any format |
| Manim | Math/educational animations | Python scripts | MP4/GIF |
| Whisper | Speech-to-text transcription | Audio/video | SRT/VTT/JSON |
| sharp/canvas | Thumbnail generation | Images + text | PNG/JPG |

## Remotion Workflow

```
1. npx create-video@latest  (scaffold project)
2. Design compositions as React components
3. Use useCurrentFrame() and useVideoConfig() for timing
4. interpolate() for easing values across frame ranges
5. <Sequence from={30} durationInFrames={60}> for scene sequencing
6. npx remotion render src/index.ts MyComp out.mp4
```

Key concepts:
- Everything is a React component rendered per-frame at 30fps
- `interpolate(frame, [0, 30], [0, 1])` maps frame ranges to values
- `<AbsoluteFill>` for full-screen layering
- `spring({ frame, fps: 30, config: { damping: 10 } })` for natural motion
- Use `staticFile("asset.png")` for bundled assets
- Render with `--concurrency=4` to parallelize (adjust to CPU cores)

## FFmpeg Essentials

**Concatenate clips:**
```bash
# Create filelist.txt with: file 'clip1.mp4'\nfile 'clip2.mp4'
ffmpeg -f concat -safe 0 -i filelist.txt -c copy output.mp4
```

**Add audio to video:**
```bash
ffmpeg -i video.mp4 -i audio.mp3 -c:v copy -c:a aac -shortest output.mp4
```

**Burn subtitles:**
```bash
ffmpeg -i input.mp4 -vf "subtitles=subs.srt:force_style='FontSize=24'" output.mp4
```

**Encode for web (good quality, small size):**
```bash
ffmpeg -i input.mp4 -c:v libx264 -crf 23 -preset medium -c:a aac -b:a 128k output.mp4
```

**Extract key frame for thumbnail:**
```bash
ffmpeg -i input.mp4 -ss 00:00:05 -frames:v 1 thumbnail.png
```

CRF guide: 18 = visually lossless, 23 = good default, 28 = smaller but noticeable quality loss.

## Video Structure

| Segment | Time | Purpose |
|---------|------|---------|
| Hook | 0-3s | Grab attention. Show the result or ask a provocative question. |
| Context | 3-10s | Why this matters. Set up the problem. |
| Content | 10s-end | Deliver value. Break into clear segments. |
| CTA | Last 5-10s | What to do next. Subscribe, link, next video. |

Retention tips:
- Change the visual every 3-5 seconds (cut, zoom, graphic, text overlay)
- Front-load value. Don't tease, deliver.
- Use pattern interrupts (unexpected visual, sound effect, change of pace)

## Subtitle Generation

```bash
# Transcribe with Whisper
whisper input.mp4 --model medium --output_format srt --language en

# SRT format:
# 1
# 00:00:01,000 --> 00:00:03,500
# This is a subtitle line.
```

Style subtitles: max 2 lines, max 42 chars per line, 1-7 seconds per subtitle.

## Platform Output Settings

| Platform | Resolution | Aspect | Max Length | Format |
|----------|-----------|--------|------------|--------|
| YouTube | 1920x1080 | 16:9 | 12hrs | MP4 H.264 |
| YouTube Shorts | 1080x1920 | 9:16 | 60s | MP4 H.264 |
| Twitter/X | 1920x1080 | 16:9 | 2m20s | MP4 H.264 |
| Instagram Reels | 1080x1920 | 9:16 | 90s | MP4 H.264 |
| TikTok | 1080x1920 | 9:16 | 10min | MP4 H.264 |
