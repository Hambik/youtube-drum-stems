# YouTube Stem Splitter — a Codex skill

Give Codex a YouTube song link or local audio file and choose **drums, bass, vocals, other, guitar, or piano**. It produces two MP3s: the selected source on its own, and the song without that source. Files default to Downloads.

This is a reusable skill for Codex, not a hosted audio-processing website. Separation runs on your computer using Demucs. The original skill name, `youtube-drum-stems`, is retained for compatibility.

## Install in Codex

Ask Codex:

> Install the skill from https://github.com/Hambik/youtube-drum-stems, path skills/youtube-drum-stems.

Or download this repository and copy the `skills/youtube-drum-stems` folder into `~/.codex/skills/`. If it does not appear immediately, start a new Codex chat or restart the app.

## Use

- “Use $youtube-drum-stems with [YouTube URL].” — defaults to drums.
- “Use $youtube-drum-stems to isolate bass from [YouTube URL].”
- “Make vocals-only and karaoke versions of [YouTube URL].”
- “Isolate the guitar from this MP3 and make a version without guitar.”

The skill guides Codex through checking or installing yt-dlp, FFmpeg, and Demucs in isolated environments. Initial setup downloads dependencies and model weights. Network and filesystem approvals may be needed. Processing speed depends on your hardware.

## What it can separate

| Source | Model | Notes |
| --- | --- | --- |
| Drums | htdemucs | Isolated drums and a drumless mix |
| Bass | htdemucs | Groups bass instruments |
| Vocals | htdemucs | Lead and backing vocals together |
| Other | htdemucs / htdemucs_6s | Residual accompaniment; includes guitar/piano only in four-stem mode |
| Guitar | htdemucs_6s | Experimental; acoustic/electric and lead/rhythm are grouped |
| Piano | htdemucs_6s | Experimental; artifacts and leakage can be significant |

**Solo electric guitar is not a separate supported source.** General guitar separation can help, and a solo passage can be cropped by timestamp, but overlapping rhythm guitar may remain. Likewise, vocals does not isolate one singer from other singers. All outputs are AI estimates and may contain bleed.

## Combinations and all stems

- “Keep only vocals, bass, and drums from [YouTube URL].”
- “Remove guitar and piano from [YouTube URL].”
- “Export all six stems from [YouTube URL].”

Demucs has fixed categories: `htdemucs` produces drums, bass, other, vocals; `htdemucs_6s` adds guitar and piano. The meaning of **other** depends on the selected model. The skill does not discover arbitrary instruments.

“Chords” is not a source category. The skill asks which categories you want removed or kept; even a vocals+bass+drums mix contains pitched musical content.

## Validation and dependencies

Drum separation was run successfully on full songs on Apple Silicon macOS. Guitar separation was also smoke-tested on a five-second excerpt: both MP3s decoded successfully and matched the source duration. The expanded source selection follows Demucs's supported model/source interface; guitar and piano quality has not been listening-tested for this package. This repository includes skill instructions only, not model weights or audio files.

- [Demucs](https://github.com/facebookresearch/demucs)
- [yt-dlp](https://github.com/yt-dlp/yt-dlp)
- [FFmpeg](https://ffmpeg.org/)

The skill is MIT-licensed. Third-party tools, model weights, and any audio retain their own terms and rights.
