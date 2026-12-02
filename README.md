# HayleAI Video Transcripts MCP

Give your AI assistant tools to turn Instagram Reels, TikToks, Facebook Reels, YouTube videos, podcasts and audio files into text, and to score the hooks of short videos.

Runs on Apify, on a dedicated GPU (Whisper large-v3-turbo). You pay per result and failed items are free.

| Tool (Apify Actor) | What it does | Price |
|---|---|---|
| [`hayleai/instagram-reels-transcript`](https://apify.com/hayleai/instagram-reels-transcript) | Reel or profile to transcript, hook, SRT/VTT, optional AI hook analysis and profile strategy report | $0.005 per reel |
| [`hayleai/tiktok-transcript`](https://apify.com/hayleai/tiktok-transcript) | TikTok video or profile to transcript, hook, subtitles, optional AI analysis | $0.005 per video |
| [`hayleai/facebook-reels-transcript`](https://apify.com/hayleai/facebook-reels-transcript) | Facebook reel or page to transcript, hook, subtitles, optional AI analysis | $0.005 per reel |
| [`hayleai/fast-whisper-transcriber`](https://apify.com/hayleai/fast-whisper-transcriber) | YouTube, podcast, audio or video file to text with timestamps | $0.003 per minute |

## Setup

Add this to your MCP client (Claude Desktop, Cursor, VS Code, and others) and sign in with your Apify account when asked:

```json
{
  "mcpServers": {
    "hayleai-transcripts": {
      "url": "https://mcp.apify.com/?tools=hayleai/instagram-reels-transcript,hayleai/tiktok-transcript,hayleai/facebook-reels-transcript,hayleai/fast-whisper-transcriber"
    }
  }
}
```

Then ask in plain English, for example: "Transcribe these 5 reels and tell me which hook is strongest."

## Tips for agents

- Set `outputMode` to `summary` so results stay small (no word-by-word timing, transcripts capped at 1,500 characters).
- Set a maximum cost per run in the run options so a looping agent can never overspend.
- Every run also saves a readable `DIGEST` (best hooks first) in the key-value store.
- For competitor monitoring, set `newReelsOnly` (or `newVideosOnly` for TikTok) with a `watchlistName` and run on a schedule. Only new posts are processed and charged.

## Links

- Apify profile: https://apify.com/hayleai
- License: MIT
