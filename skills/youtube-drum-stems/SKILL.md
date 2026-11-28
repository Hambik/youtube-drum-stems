---
name: youtube-drum-stems
description: Separate a YouTube song or local audio into a selected instrument or vocal stem and a mix without it. Supports drums, bass, vocals, and experimental guitar or piano separation with local Demucs. Use for isolating or removing these sources and making practice or karaoke tracks.
---

# YouTube instrument and vocal stems

Given a YouTube video URL or local audio file and a chosen source, produce both:
- `<title> - <Source> Only.mp3`: the selected isolated source.
- `<title> - No <Source>.mp3`: all remaining sources combined.

Keep the established invocation name `$youtube-drum-stems` for compatibility. Drums remain the default when no source is specified. Default destination is the user's Downloads folder. Keep the original intact. These are AI estimates, not original studio multitracks.

## Choose the source and model

| User request | Demucs source | Model | Limitation |
| --- | --- | --- | --- |
| Drums, percussion | `drums` | `htdemucs` | May include other percussive sounds |
| Bass, bass guitar | `bass` | `htdemucs` | Groups bass instruments |
| Vocals, vocalist, singer, karaoke | `vocals` | `htdemucs` | Groups lead and backing vocals; cannot select one singer |
| Guitar, electric guitar, acoustic guitar | `guitar` | `htdemucs_6s` | Experimental; groups guitar parts and types |
| Piano | `piano` | `htdemucs_6s` | Experimental; substantial bleed/artifacts possible |
| Other accompaniment | `other` | `htdemucs` | Everything outside drums, bass, vocals; not an individual instrument |

For “solo guitar” or “electric solo guitar,” explain before processing that the available model isolates general guitar, not lead versus rhythm or electric versus acoustic. Proceed with a clearly labeled Guitar estimate when that is useful, but never promise or label it as a true Solo Guitar stem. If the user needs only a solo passage, ask for timestamps and crop the general guitar estimate to that passage; cropping does not separate overlapping guitars. If separation of overlapping guitar parts or individual singers is essential, explain that this workflow does not support it.

For multiple requested sources, use `htdemucs_6s` if guitar or piano is included; otherwise use `htdemucs`. Run a full separation once (omit `--two-stems`), preserving float WAV stems. For each requested source, encode its stem and the sum of all other stems to MP3. Mix at equal gain with normalization disabled, then apply a single gain reduction if needed to prevent clipping; do not independently normalize before summing. Do not sum lossy MP3 intermediates. If the user requests a combined group such as drums plus bass, sum those stems for the isolated group and all remaining stems for its complement.

## Tools and setup

Use yt-dlp for downloading, FFmpeg/ffprobe for decoding and validation, and Demucs 4 with `htdemucs` for separation. Process audio locally; no third-party audio upload is needed.

Inspect available executables and Python environments first. Reuse working installations. If dependencies are absent, install them in isolated environments rather than changing system packages. Follow execution permissions for network access and writes outside the workspace. Keep environments and model caches outside source repositories. Do not assume temporary environments from a previous chat still exist.

Use a recent yt-dlp with its default extras (`yt-dlp[default]`) and an available JavaScript runtime such as Deno. A Python version too old for current yt-dlp can silently receive an obsolete release; check the installed version. yt-dlp and Demucs may need separate Python environments.

A configuration verified on Apple Silicon macOS is Python 3.9 with:

```sh
/path/to/demucs-env/bin/python -m pip install 'demucs==4.0.1' 'numpy<2' 'torch==2.2.2' 'torchaudio==2.2.2'
```

Those Torch pins need a compatible Python (for example 3.9–3.11), not Python 3.14. Prefer a working compatible environment; when adapting dependencies to another platform, consult their primary documentation if necessary. FFmpeg must be on PATH. A separate modern Python can run current yt-dlp.

## Download

Create a unique job directory with `input` and `separated` subdirectories. Invoke commands with argument arrays or proper shell quoting; treat URLs and video titles as data. Do not interpolate a title into shell source.

Download only the linked video, not its playlist. Prefer the best available audio and preserve that downloaded audio as the separation input to avoid an extra lossy MP3 conversion. Example arguments to the installed yt-dlp:

```text
--no-playlist -f bestaudio --print after_move:filepath
-o <job>/input/%(title)s [%(id)s].%(ext)s
<youtube-url>
```

Use the actual returned path and retrieved title; do not guess a filename. A video ID in the intermediate filename prevents ambiguity. Do not use arbitrary converter websites. If an old downloader returns HTTP 403, update it in its isolated environment and retry once. If it still fails or requires unavailable access, report the concrete blocker and ask for a local audio file; do not repeatedly retry or extract browser cookies automatically.

## Separate once, retain both outputs (one source)

Run the compatible Demucs environment's Python with these arguments:

```text
-m demucs -n <model> --two-stems <source> --mp3 --mp3-bitrate 320
-d cpu -j 4 -o <job>/separated <input-audio-path>
```

Set `TORCH_HOME` to a writable, reusable model cache if needed. The first run downloads model weights. CPU processing with four workers was successful on Apple Silicon; reduce workers if memory is constrained. Keep the user informed during long runs.

`--two-stems <source>` produces BOTH `<source>.mp3` and `no_<source>.mp3` beneath `<job>/separated/<model>/<input-stem>/`. For example, bass produces `bass.mp3` and `no_bass.mp3`; guitar uses `htdemucs_6s` and produces `guitar.mp3` and `no_guitar.mp3`. Do not run separation twice or attempt a second cancellation pass. Use the summed remaining stems produced by Demucs for the complementary mix.

## Validate and deliver

Wait for successful process completion. Use ffprobe to verify both files contain audio and have nonzero size and a duration matching the input within approximately 0.2 seconds (MP3 padding can cause a small difference). Decode both with FFmpeg to a null output to catch corruption. Do not claim to have listened unless audio was actually reviewed.

Copy the two outputs to the destination with clear ` - No <Source>.mp3` and ` - <Source> Only.mp3` suffixes. Preserve Unicode titles while replacing path separators and control characters. Never overwrite existing files silently; use a numeric suffix or video ID on collision. Confirm both final paths exist.

Return clickable absolute-path links to both MP3s and state where they were saved. An inline audio player is optional. Mention separation artifacts briefly if relevant; do not describe AI-separated stems as original master recordings. Retain intermediate files until successful delivery, and clean up only task-owned intermediates if cleanup is needed.

## References

Model capabilities and upstream installation details: [Demucs documentation](https://github.com/facebookresearch/demucs). Downloader maintenance and runtime details: [yt-dlp documentation](https://github.com/yt-dlp/yt-dlp).
