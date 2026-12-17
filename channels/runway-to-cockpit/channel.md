# Runway To Cockpit

- Channel: Runway To Cockpit, @runwaytocockpit, `UCqA3vIAcB_DJ7IHuboSL1sw` (uploads to any other channel are refused).
  Instagram @runwaytocockpit. Contact runwaytocockpit@gmail.com.
- Niche: visual DGCA ground school for student pilots in India, Air Regulations first (48 lessons in
  `series/air-regulations/plan.yaml`). EASA / UK CAA get one line where they differ.
- Who watches: Indian CPL/ATPL students preparing for DGCA papers; they want to pass, fast, and remember the traps.
- Length: lessons 5 to 7 min (v3); Shorts 25 to 40 s, 2 a week cut from the lesson.
- Upload: one lesson a week, Saturday 10:15 AM IST (`rtc-production-team`). `config/channel.yaml` and the
  README still say daily; the weekly v3 rhythm is the current one.
- Published so far: `state/published.json` (AR-001 `em42mOXLCJU`, its Short `7cnEc7GSShs`).
- Similar channels: Capt. CoalField, Aeroclass, PilotSphere, Pilot Wings Academy, Aviation Mentor; global:
  Mentour Pilot, Pilot Institute, Captain Joe, Animagraffs (list kept in `rtc-growth-scout`).
- What works: a question or striking visual in the first 5 s, stories over syllabus lists, exam traps,
  the picture changing every 3 to 5 s, a comment prompt viewers can answer in a few words.

## How the yt- skills plug into the weekly build

The production team stays in charge (`rtc-production-team`, engine v3 artifact, Studio artifact). The yt- skills
add checks and extra options at its steps; they never replace the engine's renders.

| Step in `rtc-production-team` | yt- skill | How |
|---|---|---|
| 1 Growth Scout brief | `/yt-ideas`, `/yt-title` | outliers from the scout's niche list; 10 titles checked, top 3 to the brief. Title ends `\| DGCA Air Regulations Ep N`. |
| 3 Writer-Director | `/yt-hook`, `/yt-script` | 3 cold opens to pick from; `/yt-script` drafts narration only, the YAML (`ops/V3_GUIDE.md`) is still written by the Producer. Reads `retention-notes.md` first. |
| 5 Human-feel review | `/yt-human` | run `humanizer.py clean` + `score` on all narration and on-screen text before the stills review. |
| 5 Thumbnail | `/yt-thumb` | the engine's Thumb composition stays the main one; `thumbs.py frames` on the render gives 2 extra variants for Test & compare. |
| 5 Short | `/yt-shorts` | the engine's `--short` makes Short 1; `shorts.py` cuts Short 2 from the lesson .mp4 + .srt. |
| 6 Delivery | `/yt-seo` | `seocheck.py description out/.../description.txt --length <mm:ss>` and `tags` before the upload sheet. |
| 7 Improve | `/yt-retention`, `/yt-stats` | retention drops go to `retention-notes.md` and one line to `ops/IMPROVEMENTS.md`. |
| after upload | `/yt-reply` | draft replies, pin a quiz question; post only on his yes. |

## Running the checks for this channel
- Titles: `YT_ACRONYMS="ICAO,DGCA,IATA,EASA,ECAC,FAA,ANC,ATC,CPL,ATPL,CAA,VFR,IFR,AIP,CTA,VMC,IMC,RVR,MDA,BVA,CAR,EUROCONTROL" python3 .claude/skills/yt-title/titlecheck.py check titles.txt`.
  The ` | DGCA Air Regulations Ep N` ending always runs past the ~60 characters a phone shows: that is fine
  as long as the first ~55 characters carry the topic and the hook (test, 17 Dec 2026).
- Description: put the main search phrase word for word in the first 150 characters (Ep 4 said "air law
  convention" and "Montreal 1999", so "air law conventions" and "Montreal Convention" were missed). Chapters are
  added by `engine/build.py`, so check `out/<series>/<code>/description.txt`, not the YAML.
- Humanizer: clean only removes double spaces left by `[[pause]]` markers here; use `score`, and never paste
  `clean` output back over the YAML.

## Hard rules (from the production team)
- Facts only from `rtc-research-desk` fact sheets with primary sources; "as of <month year>" on changing law
  (BVA 2024; Bharatiya Vayuyan Niyam 2026 from 1 Jan 2027).
- Original visuals only (VT-RTC livery, no real airline logos, maps without borders); our own words.
- Never upload or post; deliver files to Ibrahim.
