# YouTube Chapter Clipper — Claude, Muse AI, ChatGPT, Gemini & Antigravity

Turn a YouTube video into meaningful chapter clips — for study and reference: download the video + subtitles/transcript, build a **semantic chapter map** with AI (2–5 minute segments with title, summary, and keywords), cut frame-accurate clips, translate subtitles in batches (English → Indonesian), produce bilingual SRT files, burn subtitles, and write summaries ready to post.

**Version:** v1 (5 December 2026). **Language:** Indonesian.

## How it works (6 stages)

1. **Environment check** — yt-dlp, FFmpeg + libass, faster-whisper. Fail with a fix, never fail mid-way.
2. **Download + subtitles/transcript** — yt-dlp, max 1080p mp4; English VTT subtitles (manual first, auto-subs as backup); faster-whisper transcript when a video has no subtitles. Files are named by video ID, never by title.
3. **Semantic chapter analysis** — AI reads the full transcript and finds natural topic shifts: chapters of 2–5 minutes, each with a title (10–20 words), time range, 1–2 sentence summary, and 3–5 keywords. Never cut mechanically by time.
4. **Pick chapters** — you choose which chapters (multi-select) and which options: bilingual subtitles, burned subtitles, summary.
5. **Process per chapter** — frame-accurate cut (`ffmpeg -c copy`), extract + shift subtitle timestamps, batch translation (20 lines per call, 95% fewer API calls), bilingual SRT merge, burn subtitles (via a temp-dir trick for paths with spaces), multi-platform summary.
6. **Output** — `./youtube-clips/<timestamp>/<ChapterTitle>/` with the raw clip, the hardsubbed clip, the bilingual SRT, and the summary.

## Key techniques

- Semantic chapters before any scene-by-scene breakdown (the map first, then the details).
- Batch translation: 20 lines per call (sweet spot 20–25; above 30 quality drops).
- Bilingual SRT: original on top, translation below.
- Temp-dir trick for burning subtitles (the FFmpeg `subtitles` filter cannot parse paths with spaces).
- File naming by video ID + sanitization (strip `/ \ : * ? " < > |`, spaces → underscores, max 100 chars).

## Copyright & fair use

Downloads are **for personal study and reference only**: analyze the patterns, learn the techniques, translate subtitles to learn. **Do not re-upload other people's videos, and do not use their clips in your own videos** without permission. Respect copyright and YouTube's Terms of Service.

## Credits

Adapted from **Youtube-clipper-skill** by **op7418** (https://github.com/op7418/Youtube-clipper-skill), MIT license. The knowledge was adapted and rewritten — the original Python scripts were not copied. If you redistribute this skill, keep the credit to op7418 and the link to the original repo (MIT license).

## More skills from Oyen

- **Stickman World Unstoppable Shorts — Claude, Muse AI, ChatGPT & Gemini** (free) — vertical 9:16 animated shorts with cute 3D stickman characters, a stylized 3D cartoon world, and professional camera moves. https://github.com/shadowxrimuru/Melek-ilmu-stickman-shorts-claude
- **Oyen Stick Figure Shorts — Claude, Muse AI, ChatGPT & Gemini** (free) — vertical 9:16 stick-figure Shorts: a thin-line blue figure under a full moon, a minimalist house, and big bilingual text (Indonesian + English). https://github.com/shadowxrimuru/Oyen-stick-figure-shorts-Claude-Muse-ai-cgpt-Gemini-
- **Stickman World Unstoppable Shorts — Claude, Muse AI, ChatGPT & Gemini** ($2) — the complete skill on Agensi.io. https://www.agensi.io/skills/stickman-world-unstoppable-shorts
- **Oyen Stick Figure Shorts — Claude, Muse AI, ChatGPT & Gemini** ($2) — the complete skill on Agensi.io. https://www.agensi.io/skills/oyen-stick-figure-shorts-claude-muse-ai-chatgpt-gemini
- **Animated Short Film Studio — Claude, Muse AI, ChatGPT, Gemini & Antigravity** (free) — make a vertical 9:16 animated short film from a raw idea to a finished MP4: character sheets, story bible, keyframes, shot plans, Indonesian TTS narration, ffmpeg assembly. https://github.com/shadowxrimuru/Animated-short-film-studio-Claude-Muse-ai-ChatGPT-Gemini-Antigravity
- **YouTube Chapter Clipper — Claude, Muse AI, ChatGPT, Gemini & Antigravity** (free) — turn a YouTube video into meaningful chapter clips: semantic chapter map, frame-accurate cuts, batch English → Indonesian subtitles, bilingual SRT, burned subtitles. https://github.com/shadowxrimuru/YouTube-chapter-clipper-Claude-Muse-ai-ChatGPT-Gemini-Antigravity
- **Animated Short Film Studio — Claude, Muse AI, ChatGPT, Gemini & Antigravity** ($6) — the complete skill on Agensi.io, with the technical notes (CATATAN-TEKNIS.md) not in the free version. https://www.agensi.io/skills/animated-short-film-studio-claude-muse-ai-chatgpt-gemini
- **YouTube Chapter Clipper — Claude, Muse AI, ChatGPT, Gemini & Antigravity** ($6) — the complete skill on Agensi.io, with the technical notes (CATATAN-TEKNIS.md) not in the free version. https://www.agensi.io/skills/youtube-chapter-clipper-claude-muse-ai-chatgpt-gemini
