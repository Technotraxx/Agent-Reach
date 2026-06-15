# Video & podcasts

Subtitles and transcription for YouTube, Bilibili, and Xiaoyuzhou Podcast.

## YouTube (yt-dlp)

### Get video metadata

```bash
yt-dlp --dump-json "URL"
```

### Download subtitles

```bash
# Download subtitles (without downloading the video)
yt-dlp --write-sub --write-auto-sub --sub-lang "zh-Hans,zh,en" --skip-download -o "/tmp/%(id)s" "URL"

# Then read the .vtt file
cat /tmp/VIDEO_ID.*.vtt
```

### Get comments

```bash
# Extract comments (best-effort, completeness not guaranteed)
yt-dlp --write-comments --skip-download --write-info-json \
  --extractor-args "youtube:max_comments=20" \
  -o "/tmp/%(id)s" "URL"
# Comments are in the comments field of the .info.json
```

### Search videos

```bash
yt-dlp --dump-json "ytsearch5:query"
```

> **Subtitle note**: manually uploaded subtitles extract reliably; auto-generated subtitles may have duplication between lines and need post-processing.
> **Comment note**: `--write-comments` is based on web scraping (not the YouTube Data API), so some comments may be lost.

### Fallback when there are no subtitles: Whisper audio transcription

```bash
# Fallback when a video has no subtitles: download the audio and transcribe with Whisper (a free Groq key is enough)
agent-reach transcribe "https://www.youtube.com/watch?v=VIDEO_ID"
agent-reach transcribe ./local_audio.mp3 -o /tmp/transcript.txt
```

> You need to configure a key first: `agent-reach configure groq-key gsk_xxx` (free, console.groq.com)
> or `agent-reach configure openai-key sk-xxx`. Default auto mode: if groq fails it automatically falls back to openai.

## Bilibili (bili-cli as primary, OpenCLI for subtitles)

> ⚠️ **Do not use yt-dlp to read Bilibili**: Bilibili's anti-bot controls now fully block yt-dlp with 412 (tested with the latest version, and direct connection / proxy / with Cookie all fail). yt-dlp is for YouTube only.

### Video detail/search/trending/ranking (bili-cli, read-only, no login needed)

```bash
# Video detail (title/uploader/duration/playback & engagement data/subtitle availability)
bili video BVxxx

# Search videos
bili search "query" --type video -n 5

# Trending videos / ranking list
bili hot -n 10
bili rank -n 10

# Download audio and split into ASR-ready WAV (pair with agent-reach transcribe when there are no subtitles)
bili audio BVxxx
```

### Subtitles (OpenCLI, requires desktop Chrome)

```bash
# Subtitles line by line with timestamps
opencli bilibili subtitle BVxxx

# OpenCLI can also search / read video metadata (fallback)
opencli bilibili search "query" -f yaml
opencli bilibili video BVxxx -f yaml
```

### Zero-config fallback: direct search API call

```bash
UA="Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36"
curl -s -c /tmp/bili_ck.txt -o /dev/null -A "$UA" "https://www.bilibili.com/"
curl -s -b /tmp/bili_ck.txt -A "$UA" -e "https://www.bilibili.com/" \
  "https://api.bilibili.com/x/web-interface/search/all/v2?keyword=QUERY&page=1"
```

> **Install bili-cli**: `pipx install bilibili-cli` (upstream is discontinued as of 2026-03 but tested healthy; no login needed for read-only use, and `bili login` via QR-code login unlocks personal features like activity feed/favorites).

## Xiaoyuzhou Podcast

### Transcribe a single episode (optional --polish to enhance punctuation)

```bash
# Outputs a Markdown file to /tmp/. --polish has Llama 3.3 70B add Chinese punctuation + sensible paragraphing to the transcript
~/.agent-reach/tools/xiaoyuzhou/transcribe.sh --polish "https://www.xiaoyuzhoufm.com/episode/EPISODE_ID"
```

> The transcription prompt already instructs Whisper to output Chinese punctuation; if the punctuation is still not ideal, add `--polish` to use the free Llama 3.3 70B on Groq to add punctuation + sensible paragraphing (a 9-minute podcast takes roughly ~7 seconds longer). Each transcription adds one extra LLM call, so use as needed.

### Prerequisites

1. **ffmpeg**: `brew install ffmpeg`
2. **Groq API Key** (free): https://console.groq.com/keys
3. **Configure key**: `agent-reach configure groq-key YOUR_KEY`
4. **First run**: `agent-reach install --env=auto` to install the tools

### Check status

```bash
agent-reach doctor
```

> The output Markdown file is saved to `/tmp/` by default.

## Selection guide

| Use case | Recommended tool |
|-----|---------|
| YouTube subtitles | yt-dlp |
| Bilibili video detail/search | bili-cli |
| Bilibili subtitles | opencli bilibili subtitle |
| Podcast transcription | Xiaoyuzhou transcribe.sh |
| Audio/video without subtitles | agent-reach transcribe (for Bilibili audio, run `bili audio` first) |
