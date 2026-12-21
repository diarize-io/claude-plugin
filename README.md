# Diarize for Claude

Transcribe your own audio and video recordings with speaker labels: interviews, meetings, podcasts and lectures. Ask Claude who said what and get exact quotes with timestamps. Public video links from YouTube, X, Instagram and TikTok work too.

## Install

In Claude Code:

```
/plugin marketplace add diarize-io/claude-plugin
/plugin install diarize@diarize
```

The first time Claude uses Diarize, a browser opens on diarize.io. Sign in or create an account, then approve access. New accounts get 180 free minutes, up to 60 a day. No credit card is needed.

## What it can do

- Transcribe a public video link with speaker labels.
- Transcribe a local audio or video file (up to 5 GiB and 3 hours) through a private upload link.
- Read finished transcripts, check progress and show remaining minutes.
- Give a link to buy more minutes. The plugin never charges you itself.

The plugin connects to the Diarize MCP server at `https://diarize.io/mcp`. Read more at https://diarize.io/docs/mcp.

## Data it sends

The plugin runs no code on your machine. Claude sends Diarize only what a tool needs: the video links you ask it to transcribe, job IDs, and, through the private upload link, the files you choose to upload. Transcripts are kept in your Diarize account. The privacy policy at https://diarize.io/privacy says how Diarize handles your data.

To disconnect, open https://diarize.io/connect/chatgpt and remove the connection. Your account and transcripts stay.
