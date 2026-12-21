# Diarize for Claude

Transcribe your own audio and video recordings with speaker labels: interviews, meetings, podcasts and lectures. Ask Claude who said what and get exact quotes with timestamps. Supported public media links work too.

Diarize does not join calls or record anyone. It transcribes recordings you already have and does not notify the people in them, so get their consent before you record or upload.

## Install

In Claude Code:

```
/plugin marketplace add diarize-io/claude-plugin
/plugin install diarize@diarize
```

The first time Claude uses Diarize, a browser opens on diarize.io. Sign in or create an account, then approve access. New accounts get 180 free minutes, up to 60 a day. No credit card is needed.

## What it can do

- Transcribe a local audio or video file (up to 5 GiB and 3 hours) through a private upload link.
- Transcribe a supported public media link with speaker labels.
- Read finished transcripts, check progress and show remaining minutes.
- Give a link to buy more minutes. The plugin never charges you itself.

The plugin connects to the Diarize MCP server at `https://diarize.io/mcp`. Read more at https://diarize.io/docs/mcp.

## Data it sends

The plugin runs nothing that the server sends. To upload a file from a shell, Claude runs the upload command written in this plugin, for a file you name. Claude sends Diarize only what a tool needs: the files you choose to upload through the private upload link, the media links you ask it to transcribe, and job IDs. Transcripts are kept in your Diarize account. The privacy policy at https://diarize.io/privacy says how Diarize handles your data.

To disconnect, open https://diarize.io/connect/chatgpt and remove the connection. Your account and transcripts stay.
