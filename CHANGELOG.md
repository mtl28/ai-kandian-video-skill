# Changelog

## 2026-12-06
- Narration: treat the briefing as the fact source and write speech. 科普 follows the news item in place. Meta cues such as 「科普一下」 and 「顺便把几个难词讲清楚」 are banned in the VO and the SRT
- Framing: retire the dark-tech workstation (bezel, desk, screen-in-screen). Composite stills and B-roll with contain on a plain dark 9:16 canvas so titles, terminals, and diagrams stay intact
- Footage: briefing images stay the primary stills; add related real video (yt-dlp, Wikimedia Commons). Document blank headless pages, Commons transcode 404s (use `upload.wikimedia.org`), real local capture when a clip is unavailable, and off-topic trim QA
- Voice: a request for 云溪 or 云希 means edge-tts `zh-CN-YunxiNeural`. Default rate stays ffmpeg atempo 1.18×
- Aspect: YouTube Shorts, and any request that does not ask for landscape, is 1080×1920 only. 16:9 is a separate explicit ask
- Add a pre-delivery QA checklist (no meta cues, no workstation chrome, no cropped text, no off-topic trim, force_style unchanged)

## 2026-11-23
- Updated SKILL.md to explicitly require extracting embedded images from uploaded briefing (.docx) and fetching real external visuals via search tools
- Strengthened materials section: Priority 1 = briefing images, Priority 2 = external real materials

## 2026-11-21
- Initial skill creation from full iterative production session of 20261121 AI看点 video
- Captured dark-tech style lock, real-material rules, subtitle standards, precise second-level transition adjustment workflow
