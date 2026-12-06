# ai-kandian-video-skill

Skill for a daily AI看点 short: Mandarin narration from an AI briefing, briefing stills plus related real video, and precise timing controls.

Defaults a later run should not miss:

- **9:16 only** (1080×1920, 25 fps, H.264 CRF 18, AAC 192k) for Douyin and for YouTube Shorts. A 16:9 file is produced only when the user asks for landscape.
- **Plain dark canvas**, contain-fit (letterbox or pillarbox). No workstation, monitor bezel, desk, or screen-in-screen — that frame cropped titles and terminal text.
- **Narration** explains a hard term in the sentences after the news item. It does not announce 「科普一下」 or 「顺便把几个难词讲清楚」.
- **云溪** (the spelling people use) is edge-tts `zh-CN-YunxiNeural` (云希), atempo **1.18×**.
- **Subtitles** keep the existing force_style; punctuation in the SRT is replaced by spaces. The video ends with 「谢谢观看」.

Workflow, the QA checklist, and sourcing pitfalls: `SKILL.md` and `references/notes.md`.
