# Proof videos

A proof video demonstrates a real user-facing change or bug reproduction in a real running browser. Every proof video carries human-paced cursor movement, click rings, spoken narration, and synchronized captions. Never deliver a silent screen capture or a raw debugging trace as a proof video.

## Scope and recording rules

- **Prove one clear claim per video.** Name the acceptance criterion or bug before recording. Perform fixture setup off camera before capture starts so the video opens directly on the flow being proved.
- **Record at 1280x720 (16:9)** in an isolated browser context (for example Playwright `recordVideo`) against a per-PR preview deployment first, or a clean local build when no preview exists.
- **Keep raw artifacts out of Git.** Save raw captures, audio stems, manifests, and final MP4s outside the working copy.
- **Keep screenshots alongside every video.** Screenshots remain required evidence even when video recording runs, and act as the fallback if a host environment cannot capture video.

## Human-paced browser interaction

Instant robotic clicks hide what happened on screen. Use real browser pointer and keyboard events with deliberate motion:

- **Smooth scrolling:** Scroll each target smoothly to vertical center (including nested scroll containers) and wait for layout geometry to settle before moving the pointer.
- **Visible cursor glide:** Glide a non-interactive pointer overlay (`pointer-events: none`) with eased speed (~450 ms), hover ~200 ms before clicking, and pause briefly after the click.
- **Click rings:** Draw an expanding, fading ring under the pointer on every real click (for example expanding from 8 px to 38 px radius over 0.5 s).
- **Natural typing:** Type at human speed (~70 ms per character) using real keyboard events, never instant DOM value assignments.
- **Hold fast transitions when needed:** When a replayed or local response finishes instantaneously, hold loading states briefly so the viewer can see the real transition.
- **Wait for real readiness:** Never replace readiness assertions with blind `sleep` calls. Keep assertions inside each recorded step so a failing assertion aborts recording instead of producing false proof.

## Narration and synchronized captions

- **Write one short narration line per step** describing what changes on screen or what the step verifies. Keep captions concise and disclose fixture data when relevant.
- **Synthesize speech before capture** using a consistent cloud TTS voice, normalize audio loudness to `-16 LUFS` so narration sits cleanly above silence, and cache generated clips by text + voice hash to avoid redundant synthesis.
- **Synchronize to real step timestamps.** Record the capture clock origin (using a brief startup frame marker trimmed out via `ffmpeg` if the recorder does not expose a first-frame timestamp). Hold each step for at least its measured audio line duration plus 300 ms, or until the UI action completes, and place narration and subtitles at the actual measured step timestamps.
- **Embed subtitles cleanly.** Mux an MP4 subtitle track (`mov_text`) into the final `.mp4` and write a companion `.srt` file beside it for players that do not render embedded tracks.

## Clean presentation framing

When wrapping a capture in a presentation frame (for example an app window placed over a clean dark backdrop):

- **Never draw overlays on top of the app UI** except the pointer, click ring, and captions. Place scene chips, off-camera notes, and outcome badges (`Signed in`, `Refused`) on the backdrop strip outside the window so viewers never mistake an annotation for part of the product.
- **Keep the camera static.** No zooming, panning, or dramatic cuts into the page. Keep the window framed consistently throughout.
- **Use hard cuts inside a scene** and a short slide (~0.75 s) only between distinct scenarios.
- **Deliver one continuous video** for a multi-step flow rather than forcing reviewers to click through six disconnected clips.

## Final verification before sharing

1. Run `ffprobe` on the final MP4 and confirm it contains all three streams: `video`, `audio`, and `subtitle`:

```sh
ffprobe -v error -show_entries stream=codec_type -of csv=p=0 final.mp4
```

2. Keep file size under 50 MiB (re-encode at a lower bitrate or WebM if larger, and rerun the stream check).
3. Watch the rendered video with sound and captions enabled from start to finish. Confirm the first and last lines are intact, audio does not clip or overlap, cursor clicks land on their targets, and every narrated step matches what appears on screen.
