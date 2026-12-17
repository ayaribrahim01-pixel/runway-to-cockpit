---
name: yt-stats
description: >-
  A weekly report from YouTube Studio through Chrome: views, watch time,
  how often people click the thumbnail, subscribers, the best and worst
  video, and what to repeat. Use for "how is my channel doing", "weekly
  YouTube report", "my YouTube stats".
---

# This week on your channel

> **Which channel (read first).** Ibrahim runs several channels; work on one per chat and never mix them.
> Pick it from `channels/README.md` in the runway-to-cockpit repo (Runway To Cockpit is the default there).
> Every `<channel>/` path below means that channel's folder, e.g. `channels/runway-to-cockpit/`.
> No Chrome connector in this session? Use the fallbacks in `channels/README.md` (vidIQ, the repo's
> analytics) instead of stopping.

With Chrome connected (Customize, then Connectors, then Chrome) and the
user signed in, only read:

1. **studio.youtube.com**, **Analytics**, last 7 days: views, watch time
   (hours), subscribers gained, and on the **Content** tab the impressions
   click-through rate and average view duration. The same for the 7 days
   before, to compare.
2. **Per video**, for videos posted in the last four weeks: views, average
   percentage viewed, click-through rate.
3. **Write the report** in `<channel>/stats/<date>.md`:
   - the five numbers and how they moved from last week;
   - the best video and the worst, and the one clear difference between
     them (topic, title, thumbnail, length, opening);
   - **repeat:** one thing; **stop:** one thing;
   - if a video lost viewers early, suggest `/yt-retention` on it.

Only report numbers read from Studio. If one isn't there, say so.
