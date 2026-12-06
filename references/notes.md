# Production notes for AI看点 shorts

The workflow, encode, subtitle force_style, and QA checklist live in `SKILL.md`. This page is the failure list from a YouTube Shorts remake of a daily briefing. The topics change every day; these traps do not.

## Narration

The briefing is the fact source. The voiceover is not a readout of it.

Open with the date, the show, and 「今天N条资讯。」, then 第一条 and the news. If a term needs 科普, the next sentences define it. In the corrected cut, a cryptography item ended on the migration date, and the next sentence started 公钥密码 and P-256 with no hinge between them. There is no 「科普一下」, no 「顺便把几个难词讲清楚」, and no other line that announces an explanation, in the VO or in the SRT.

Write dates and magnitudes the way they should be spoken.

## Frame

A dark-tech workstation — monitor bezel, desk, content played inside a screen — cropped the picture. An on-screen demo title lost its left edge and read as "urve key demo". Terminal rows and diagram labels failed the same way.

Composite the still or the clip itself onto a plain dark 1080×1920 canvas with contain (scale to fit, then letterbox or pillarbox). The pad is flat and dark. The whole title, the whole terminal, and the whole diagram stay in frame.

## Footage

Briefing images are the primary stills. Related real video supplies the motion.

- A headless browser often saves a blank official page because the page never finishes JavaScript. Use the briefing still and a related clip. Do not ship the blank page.
- Wikimedia Commons transcode CDN URLs often 404. Download the original from `upload.wikimedia.org`.
- When no usable clip can be downloaded, record the real action locally (the actual command, the actual screen). A generated picture of that screen is not a capture.
- Watch the trim against the sentence. One cut laid a transformer explainer's opening — a word-sense gag about a mole — under a KV-cache line. The usable part of that same video was a later Query/Key diagram.

YouTube explainers come down with yt-dlp. Stills move with a light Ken Burns (ffmpeg zoompan) on the plain canvas, not inside a bezel.

## Voice and aspect

A note that says 云溪 means edge-tts `zh-CN-YunxiNeural` (云希). It does not mean "whichever news male is installed." Default rate is ffmpeg atempo 1.18×.

YouTube Shorts uses the same 9:16 master as Douyin. Render a 16:9 file only when the user asks for landscape.

## QA

Before delivery: no meta 科普 cue in the VO or SRT; no workstation chrome; no cropped title, terminal, or diagram; no off-topic trim; subtitles still on the `SKILL.md` force_style, with punctuation replaced by spaces.
