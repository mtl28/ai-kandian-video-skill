---
name: ai-kandian-video
description: "Generate daily Douyin/TikTok and YouTube Shorts AI news-and-popular-science videos from AI briefings. Use when creating or editing AI看点 videos, Douyin科普 videos, YouTube Shorts (9:16), or dark-tech style short videos with Mandarin voiceover. Always extract images from the uploaded briefing and fetch related real visuals and video. Frame on a plain dark 9:16 canvas (no workstation bezel)."
type: workflow
lifecycle: active
---

# AI看点视频制作 — Daily Douyin / YouTube Shorts AI Popular-Science Videos

Create professional yet engaging 9:16 vertical videos from daily AI briefings (Douyin and YouTube Shorts). One plain dark canvas for the whole video, real materials only, 科普 woven into the news, precise subtitle alignment.

## Core Rules (Must Follow)

| Rule | Requirement |
|------|-------------|
| Style lock | One plain dark 9:16 canvas for the whole video (flat black or near-black). Composite stills and B-roll directly on that canvas with contain. The workstation frame is retired: no monitor bezel, desk, or screen-in-screen |
| No fakes | No AI-generated fake UIs, fake numbers, or digital humans. Use real webpages, real screenshots, real video, real backend numbers, real past covers |
| Pacing | No one-sentence-per-page. No random style jumps. One keyword highlight max per sentence. Length follows the narration; keep a needed explanation even when the cut runs long |
| Narration | Do not merely read the briefing. Explain a term in the sentences that follow its news item. Never announce the explanation |
| Subtitles | Bottom placement, FontSize=11, ~15 chars/line wrap, BorderStyle=4, MarginV=40, side margins 40. Replace punctuation with spaces |
| Voice | Standard Mandarin (prefer Orion male). When the user asks for 云溪 or 云希, use edge-tts `zh-CN-YunxiNeural` (云希; people often write 云溪). Match the user's reference timbre when one is provided. End with "谢谢观看" |
| Framing | Default 9:16, 1080×1920, for Douyin, YouTube Shorts, and any request that does not ask for landscape. Do not also export 16:9. Contain-fit the picture so titles and terminals stay whole; leave subtitle margins at the force_style values |
| Materials | **Must** use images from the uploaded briefing as the primary stills, plus related real external video and stills. Contain-fit so paper titles, terminal text, and diagrams stay fully readable |

## Production Workflow

1. **Parse briefing & extract embedded images**
   - User uploads daily AI briefing (usually .docx).
   - Extract all text topics (usually 5).
   - **Extract all embedded images** from the docx (use python-docx or unzip + extract media/).
   - Map extracted images to corresponding topics.
   - Write one continuous Mandarin narration that covers every topic. The briefing is the fact source; the script is speech, not a readout.
   - Where a term needs 科普, put the definition in the following sentences of that same item, in the same register as the news. Do not insert a cue. Banned in both the voiceover and the SRT: 「科普一下」, 「顺便把几个难词讲清楚」, 「下面解释一下」, 「先把概念讲清楚」, and any line whose job is to announce that an explanation is starting.
   - Shape: greeting, then 「今天N条资讯。」 (N = this briefing's topic count), then 第一条 and the news, then the explanation with no hinge, then the next items. Close with one synthesis sentence, 「以上就是今天的 AI 看点。」, and 「谢谢观看」.
   - Write for the ear. Spell dates and magnitudes in Chinese when that is how they should be spoken (二零二七年, 二百五十六, 二的一百二十八次方) so the TTS engine is not left to guess at digits.
   - Style example below, from one corrected narration. It shows how the explanation attaches. Use the current briefing's date and topics.

     今天是十二月六日，欢迎来到 AI 看点。今天五条资讯。

     第一条，OpenAI 与 Anthropic 联合声明：……系统迁移提前到二零二七年上半年。

     上网、支付、登录大量依赖公钥密码。椭圆曲线很常用，其中一条叫 P-256，可理解为用大约二百五十六位参数搭起来的曲线。

2. **Generate voiceover**
   - Use Orion male when the user does not name a voice, or the closest match to a reference clip they provide.
   - When the user asks for 云溪, use Microsoft edge-tts `zh-CN-YunxiNeural` (the voice named 云希). Another news male, including Yunyang, does not satisfy that request.
   - Generate with character-level or sentence-boundary timestamps for the SRT.
   - Speed: ffmpeg atempo 1.18×. Change the rate only when the user asks. Prefer adjusting visuals over speech.

3. **Build subtitle (SRT)**
   - Force wrap at ~15 characters.
   - Replace all Chinese/English punctuation with spaces.
   - Bottom alignment, FontSize=11, MarginV=40, MarginL/R=40, BorderStyle=4, white text with dark box.
   - Align precisely to voice timestamps.
   - The no-meta-cue rule applies to the SRT. Replacing punctuation with spaces happens after the wording is fixed.

4. **Source real visuals (briefing stills + related video)**
   - **Priority 1**: Images extracted from the uploaded briefing. They are the primary stills for each topic.
   - **Priority 2**: Related real video and stills for that same topic. Practical sources are YouTube explainers via yt-dlp, Wikimedia Commons, paper pages, and official posts. Search with `web_search` / `search_images` when a URL is not already known. Past briefings have needed things like a Terence Tao blog, Lean proof screenshots, Anthropic charts, Frostbite CPU diagrams, Quaise drilling rigs, or data-center photos — fetch what this briefing is about.
   - Download authentic screenshots, photos, and clips only. Never invent fake interfaces or numbers.
   - Sourcing pitfalls (also `references/notes.md`):
     - Official pages often save blank under a headless or JS-limited browser. Skip the blank capture. Use the briefing still and a related real clip.
     - Wikimedia Commons transcode CDNs often 404. Download the original file from `upload.wikimedia.org`, not the transcoded derivative.
     - When the needed clip cannot be downloaded, a real local capture of the actual action is acceptable (record the real command or the real screen). A drawn or generated UI is not a substitute.
   - Trim every clip to the span whose pictures match the sentence it covers. An explainer's opening is often a different topic. A transformer video's word-sense / mole intro does not belong under a KV-cache line; the matching span of that same video was a later Query/Key diagram.
   - Stills: subtle Ken Burns with ffmpeg zoompan, on the plain canvas. Do not place the image inside a monitor.
   - generate_video I2V is optional, and only to add slight motion to a real still. Never use it to invent UI, text, or numbers.

5. **Assemble visual base**
   - Plain dark 1080×1920 canvas for the whole video. No workstation background.
   - Contain every still and every clip: scale it down until it fits inside 1080×1920, then pad the rest (letterbox or pillarbox) with the same flat dark color. Do not cover-crop. A title, a terminal row, or a diagram label that is cut off is a failed frame — one OpenSSH demo title was cropped down to "urve key demo".
   - Filter: `scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:(ow-iw)/2:(oh-ih)/2:color=black`
   - Intercut the related real-video inserts at topic changes, after the trim check above.
   - Use crossfade transitions (0.3s).
   - Default pacing: hold each topic long enough to match narration. Adjust individual transition points only when the user specifies exact seconds (e.g., "delay 16s transition by 1.5s", "advance 35s by 2s").

6. **Mux final video**
   - Overlay SRT with the force_style parameters below.
   - Match audio duration (use -shortest).
   - Output 1080×1920, 25 fps, H.264 CRF 18, AAC 192k.
   - This is the only file unless the user explicitly asked for landscape.

7. **Iterate on timing only**
   - When the user says "X秒的画面切换延后/提前 N 秒", modify only that transition point via freeze-frame insert or trim+concat. Do not change other transitions or speech unless explicitly requested.
   - Prefer extending freeze at the exact frame over global setpts slowdown.

Run the QA checklist before delivery.

## QA checklist

Check the cut, the narration, and the SRT:

- [ ] No meta 科普 cues in the VO or the SRT (no 「科普一下」, 「顺便把几个难词讲清楚」, or a similar announcement). The explanation follows the news item.
- [ ] No workstation chrome: no monitor bezel, desk, or screen-in-screen.
- [ ] No cropped titles, terminal output, or diagrams. Stills and B-roll are contain-fit on the plain dark canvas, and on-screen text is complete.
- [ ] No off-topic trim. Each B-roll span shows what that sentence is about, not an explainer's unrelated intro.
- [ ] Subtitles still use the force_style below: FontSize=11, BorderStyle=4, MarginV=40, MarginL/R=40, punctuation replaced by spaces, ~15-character wrap.

## Key Technical Defaults

- Resolution: 1080×1920, 25 fps, H.264 CRF 18, AAC 192k. One file at this aspect unless the user asked for landscape
- Canvas: flat dark, contain-fit (`force_original_aspect_ratio=decrease` + pad). Not a workstation composite
- Voice: Orion (male) when unspecified. 云溪 / 云希 → edge-tts `zh-CN-YunxiNeural`. Rate: ffmpeg atempo 1.18×
- Subtitle style: `FontName=Noto Sans CJK SC,FontSize=11,PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,BackColour=&H80000000,BorderStyle=4,Outline=1,Shadow=0,MarginL=40,MarginR=40,MarginV=40,Alignment=2,Bold=1`
- Transitions: xfade fade 0.3s
- Stills: briefing image + subtle Ken Burns (ffmpeg zoompan). Motion inserts: related real video, trimmed to the matching segment
- Image extraction: from the uploaded .docx media folder or python-docx

## Common Adjustment Patterns

| User Request | Action |
|--------------|--------|
| "语速快了/慢了" | Prefer adjusting visual hold times; change atempo only if the user insists on speech. Until then the rate stays 1.18× |
| "第N秒画面切换延后/提前 M 秒" | Freeze or trim only at that timestamp; keep all other cuts identical |
| "字幕太大/位置不对" | Adjust FontSize / MarginV only. Keep BorderStyle=4 and the punctuation-to-space rule |
| "标点换成空格" | sed replace punctuation in SRT before mux |
| "用真实素材插播" | Briefing images first, then related real video and stills. Contain on the plain canvas. Re-check trims so the clip matches the sentence |
| "云溪" / "云希" | edge-tts `zh-CN-YunxiNeural`, atempo 1.18× unless they also change the rate |
| "YouTube Shorts", or no aspect named | 1080×1920 only. Do not also produce a 16:9 version. "YouTube" without an explicit landscape ask is this row |
| "横屏" / "16:9" / landscape | 1920×1080, contain-fit (bars) so titles stay whole. Cover-crop only if they ask for a full-bleed frame |

## Output Naming

`YYYYMMDD_AI看点_描述.mp4` (e.g. `20261121_AI看点_本周结尾版.mp4`)

Deliver the 9:16 mp4. Produce a 16:9 version only when the user explicitly asks for landscape.
