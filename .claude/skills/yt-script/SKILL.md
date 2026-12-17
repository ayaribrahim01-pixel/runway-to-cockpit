---
name: yt-script
description: >-
  Writes a whole YouTube video script in the user's own voice: the opening,
  the promise, the sections with timestamps, and the payoff. Reads the
  user's retention notes first, so it never repeats a spot where viewers
  left. Use for "write my next video", "script for a video about...",
  "turn this idea into a video". It never uploads anything.
---

# Write the script

> **Which channel (read first).** Ibrahim runs several channels; work on one per chat and never mix them.
> Pick it from `channels/README.md` in the runway-to-cockpit repo (Runway To Cockpit is the default there).
> Every `<channel>/` path below means that channel's folder, e.g. `channels/runway-to-cockpit/`.
> No Chrome connector in this session? Use the fallbacks in `channels/README.md` (vidIQ, the repo's
> analytics) instead of stopping.

1. **Your setup.** Read `<channel>/voice.md` and
   `<channel>/channel.md`. If either is missing, make it now:
   - `voice.md`: ask for two or three of the user's own scripts or video
     transcripts, fill in `voice-template.md` (in this folder) from them,
     show it, and save it.
   - `channel.md`: fill in `channel-template.md` with the user (niche, who
     watches, how long the videos run, upload days) and save it.
2. **Retention notes.** Read `<channel>/retention-notes.md` if it
   exists (`/yt-retention` writes it). Every note is a place viewers left
   before. Don't repeat any of them in this script, and say which ones you
   avoided.
3. **Opening.** Get three openings from `/yt-hook` and let the user pick.
4. **Script.** The opening, then what the video will give them, then the
   sections in order, each with a timestamp estimate (about 150 spoken
   words a minute), then the payoff, then one ask. Plain spoken words in the
   user's voice. Mark B-roll and on-screen text in [brackets].
5. **Clean it** with `/yt-human`, then save it as `script.md` and offer
   `/yt-title`, `/yt-thumb` and `/yt-seo` for the same video.

Never make up numbers, results or stories. Leave `[your number]` where the
user has to fill something in.
