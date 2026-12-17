# Channels: where the yt- skills get their context

The twelve `yt-*` skills (in `.claude/skills/`) work for any of Ibrahim's channels. They read three files from
the channel's folder here instead of `~/.claude/youtube/` (that folder vanishes with every cloud session):

| File | What it holds | Written by |
|---|---|---|
| `channel.md` | niche, audience, cadence, rules, where the files and accounts are | by hand |
| `voice.md` | how the channel talks | by hand, `/yt-script` the first time |
| `retention-notes.md` | where viewers left past videos, and the fix | `/yt-retention` |

**One channel per chat.** Never mix characters, voices, files or accounts between channels
(rule 1 of `video-series-studio`). In this repo the default is Runway To Cockpit.

| Channel | Folder | YouTube | vidIQ | Made with |
|---|---|---|---|---|
| Runway To Cockpit | `runway-to-cockpit/` | @runwaytocockpit `UCqA3vIAcB_DJ7IHuboSL1sw` | **not connected** | `rtc-production-team` (engine v3 artifact) |
| Hazel's Little World | `hazels-little-world/` | @flybywire9253 `UCo4sfZnjQGCE1rAenUUtx4Q` | connected (YouTube + Instagram) | `video-series-studio` |
| Why We Live Like This | `why-we-live-like-this/` | not found yet | not connected | `video-series-studio` |

For retention notes from the shell: `YT_CHANNEL_DIR=channels/runway-to-cockpit python3 .claude/skills/yt-retention/retention.py note ...`

## Without Chrome (cloud sessions)

`/yt-retention`, `/yt-reply`, `/yt-stats`, `/yt-plan` and `/yt-ideas` are written for the Claude in Chrome
connector, which cloud sessions don't have. Don't stop; use what the channel has:

| Skill | Hazel's Little World (vidIQ) | Runway To Cockpit |
|---|---|---|
| `/yt-retention` | vidIQ retention analysis (`vidiq-retention-analysis` skill), then `retention.py note` | run it in the desktop app with Chrome, or connect the channel to vidIQ |
| `/yt-stats` | `vidiq_channel_analytics`, `vidiq_channel_performance_trends` | `state/analytics/latest.json` once `analytics.yml` has YouTube secrets; else desktop app |
| `/yt-reply` | `vidiq_video_comments`, draft replies; post only on his yes | desktop app with Chrome |
| `/yt-ideas` | `vidiq_outliers`, `vidiq_keyword_research` | `rtc-growth-scout` (web search) feeds the same `outliers.py` |
| `/yt-plan` | `vidiq_channel_analytics` for viewer hours | fixed: Saturday 10:15 AM IST, see `runway-to-cockpit/channel.md` |

Only numbers read from a real source. If a source isn't there, say so.

## Rules for every channel

- Nothing is uploaded, posted or replied to without Ibrahim's clear yes.
- No en or em dashes in anything published. Run `/yt-human` on every script, description, title and reply.
- Paid AI (Kling, vidIQ, ElevenLabs) together stays near 4,000 rupees a month; say the cost first.
