---
name: "YouTube Chapter Clipper — Claude, Muse AI, ChatGPT, Gemini & Antigravity"
description: "Potong video YouTube jadi klip chapter bermakna untuk studi dan referensi pribadi: unduh video + subtitle/transkrip, analisis chapter SEMANTIK via router gratis (peta segmen 2–5 menit + judul + ringkasan + kata kunci), potong frame-accurate, terjemah subtitle batch Inggris → Indonesia, SRT bilingual, bakar subtitle, dan ringkasan siap posting. Download hanya untuk studi/referensi pribadi — JANGAN re-upload atau pakai cuplikan di video sendiri."
---

# YouTube Chapter Clipper — Claude, Muse AI, ChatGPT, Gemini & Antigravity

Skill memotong video YouTube jadi klip-klip chapter bermakna, untuk **studi dan
referensi pribadi** (bedah video kreator lain, belajar pola, terjemah subtitle
referensi). Bukan untuk mengambil konten orang: hasil unduhan dipakai untuk
dipelajari polanya, **JANGAN di-re-upload dan JANGAN dipakai cuplikannya di
video sendiri** (lihat §7).

Versi: **v1** (5 Des 2026).

Diadaptasi dari `op7418/Youtube-clipper-skill` (lisensi MIT, penulis asli
op7418, https://github.com/op7418/Youtube-clipper-skill) — diambil ilmunya,
ditulis ulang untuk kebutuhan pengguna: bahasa Indonesia, router gratis (bukan API
berbayar), faster-whisper untuk transkrip, ringkasan untuk IG/FB/TikTok.
Skrip Python asli TIDAK disalin; perintah di skill ini memakai alat yang
sudah ada di komputer ini.

## 1. Identitas & format

- **Nama:** YouTube Chapter Clipper — Claude, Muse AI, ChatGPT, Gemini & Antigravity. **Versi:** v1 (5 Des 2026).
- **Masukan:** satu URL video YouTube (publik; video privat/berumur kadang
  butuh cookies — lihat §8).
- **Keluaran:** klip per chapter (2–5 menit) + SRT bilingual (Inggris →
  Indonesia) + versi hardsub + ringkasan bahasa Indonesia.
- **Alat yang sudah ada di komputer ini:** yt-dlp (venv
  `~/workspace/venvs/ytdlp`), FFmpeg + ffprobe, `~/workspace/helpers/transcribe.py`
  (faster-whisper) untuk transkrip bila video tanpa subtitle.
- **Bahasa kerja:** Indonesia. Subtitle asli (biasanya Inggris) selalu
  dipertahankan berdampingan dengan terjemahan — jangan buang yang asli.

## 2. Alur 6 tahap

### Tahap 1 — Cek lingkungan (wajib lolos dulu)

Sebelum kerja berat, cek dan laporkan hasilnya:

- `yt-dlp --version` (venv `~/workspace/venvs/ytdlp`).
- FFmpeg + dukungan libass: `ffmpeg -filters 2>&1 | grep subtitles`
  (kalau kosong = TIDAK bisa bakar subtitle; beri perintah install,
  jangan lanjut).
- `~/workspace/helpers/transcribe.py` siap (untuk video tanpa subtitle).
- Gagal di satu cek → beri perintah install/perbaikan yang jelas, JANGAN
  lanjut ke tahap berikutnya. Pesan error harus menyebut solusinya, bukan
  sekadar "FFmpeg gagal".

### Tahap 2 — Download video + subtitle/transkrip

- Format yt-dlp: `bestvideo[height<=1080][ext=mp4]+bestaudio[ext=m4a]/best[height<=1080][ext=mp4]/best`
  — maks 1080p, utamakan mp4.
- Subtitle: Inggris VTT; subtitle buatan manusia dulu, auto-sub YouTube
  sebagai cadangan (`writesubtitles` + `writeautomaticsub`).
- **Bila video tanpa subtitle:** transkrip dulu dengan faster-whisper
  (`transcribe.py`) → jadikan SRT Inggris sebagai pengganti subtitle.
- **Nama file = video ID saja** (`<id>.mp4`, `<id>.en.vtt`) — BUKAN judul.
  Judul YouTube bisa berisi `'`, `:`, `：` dan karakter aneh lain yang
  merusak path.
- Tampilkan ke pengguna: judul, durasi, ukuran file, path download.

### Tahap 3 — Analisis chapter SEMANTIK (inti skill ini)

Ini langkah yang membedakan skill ini dari potong biasa — dan langkah peta
yang selama ini hilang di alur bedah video pengguna (langsung adegan per adegan
tanpa peta segmen).

- AI (router gratis, maks 1–2 panggilan) membaca **SELURUH** transkrip/
  subtitle, lalu menemukan titik pergantian topik yang alami.
- Hasil: chapter bergranularitas **2–5 menit**, masing-masing berisi:
  **judul** (10–20 kata), **rentang waktu** (MM:SS / HH:MM:SS),
  **ringkasan inti** (1–2 kalimat, 50–100 kata), **3–5 kata kunci**.
- Prinsip chapter: cakupan penuh tanpa celah, tiap chapter satu topik yang
  utuh, potong di titik pergantian tema — **jangan potong mekanis per waktu**
  (bukan [0:00–5:00], [5:00–10:00]).
- Tampilkan daftar chapter bernomor ke pengguna + konfirmasi "semua konten
  tercakup, tanpa celah". Chapter ini adalah PETA — bedah adegan per adegan
  (aturan BEDAH VIDEO) dilakukan sesudahnya, per segmen.

### Tahap 4 — Pilih chapter (pengguna yang memilih)

- Pengguna memilih chapter (boleh multi) + opsi: buat subtitle bilingual?
  bakar subtitle ke video (hardsub)? buat ringkasan?
- Baru setelah itu proses berat dijalankan. Jangan proses semua chapter
  tanpa dipilih — hemat waktu dan kuota.

### Tahap 5 — Proses per chapter (6 langkah)

Tampilkan progres per langkah (nomor langkah + persen + jumlah).

1. **Potong video:** `ffmpeg -ss <mulai> -i input.mp4 -t <durasi> -c copy
   output.mp4` — `-ss` sebelum `-i` (seek cepat + akurat), tanpa re-encode
   sehingga cepat dan kualitas utuh. Catatan: `-c copy` memotong di
   keyframe terdekat; untuk potongan yang harus tepat di frame tertentu,
   re-encode. Output `<Judul>_clip.mp4`.
2. **Ekstrak subtitle segmen:** saring subtitle yang masuk rentang waktu,
   **geser timestamp** (kurangi waktu mulai klip, mulai dari 00:00:00,
   clamp ke 0), konversi VTT → SRT (aturan lengkap di CATATAN-TEKNIS.md).
   Output `<Judul>_original.srt`.
3. **Terjemah subtitle:** **batch 20 baris per panggilan** router gratis
   (Inggris → Indonesia) — hemat 95% panggilan (video 30 menit ≈ 600
   subtitle → 600 panggilan jadi 30). Sweet spot 20–25 baris; di atas 30
   kualitas turun. Jaga istilah teknis tetap akurat, gaya lisan (cocok
   untuk video pendek), singkat dan mengalir. Retry maks 3x bila gagal.
   Output `<Judul>_translated.srt`.
4. **Gabung bilingual:** satu file SRT, tiap cue 2 baris — bahasa asli di
   atas, terjemahan di bawah. Output `<Judul>_bilingual.srt`.
5. **Bakar subtitle:** filter FFmpeg `subtitles=...:force_style='FontSize=24,MarginV=30'`
   (untuk 1080p; putih + outline hitam), audio di-copy. **Wajib pakai
   trik direktori sementara** (CATATAN-TEKNIS.md §4): filter `subtitles`
   tidak bisa mem-parse path ber-spasi. Output
   `<Judul>_with_subtitles.mp4`.
6. **Ringkasan:** dari judul + ringkasan + kata kunci chapter, ikut template
   §6 — versi IG, FB, dan TikTok, bahasa Indonesia, plus kutipan emas dan
   alasan rekomendasi. Output `<Judul>_summary.md`.

### Tahap 6 — Output

- Struktur: `./youtube-clips/<timestamp>/<JudulChapter>/` berisi
  `clip.mp4`, `with_subtitles.mp4`, `bilingual.srt`, `summary.md`.
- Tampilkan path + daftar file + ukuran + perintah preview; tanya apakah
  pengguna mau lanjut ke chapter lain (kembali ke Tahap 4) atau selesai.
- Output di direktori kerja saat ini, bukan `~/Videos/`.

## 3. Teknik kunci (jangan dilanggar)

- **Chapter dari semantik, bukan dari jam.** Selalu baca transkrip penuh
  dulu; chapter mengikuti pergantian topik. Potong mekanis per waktu
  adalah kesalahan — hasilnya chapter yang memotong topik di tengah.
- **Terjemah batch 20 baris.** Satu panggilan = 20 baris subtitle,
  kembalikan sebagai daftar berurutan yang sama. Jangan terjemah satu per
  satu (boros kuota router gratis).
- **SRT bilingual = asli di atas, terjemahan di bawah.** Jangan dibalik,
  jangan digabung jadi satu baris.
- **VTT → SRT yang benar:** buang header `WEBVTT`, blok `STYLE`/`NOTE`,
  info posisi (`align:`, `position:`, `line:`, `size:`), tag pembicara
  `<v Nama>`; pemisah milidetik `.` → `,` hanya di dalam timestamp;
  timestamp wajib `HH:MM:SS,mmm`; nomor urut dari 1; UTF-8 tanpa BOM.
- **Geser timestamp saat memotong:** subtitle klip = subtitle asli dikurangi
  waktu mulai klip, clamp ke 0. Subtitle yang seluruhnya di luar rentang →
  buang; yang melintasi batas → start jadi 0 / end jadi durasi klip.
- **Cek libass di awal.** Jangan gagal di tengah jalan karena dependency.
- **Tampilkan progres.** Tiap langkah: nomor langkah + persen + jumlah
  (mis. `3/6 terjemah subtitle... 50% (26/52)`).

## 4. Penamaan file

- Unduhan: `<video-id>.mp4`, `<video-id>.en.vtt` (ID YouTube hanya berisi
  huruf/angka/`-`/`_`, dijamin aman dan unik).
- Judul chapter sebagai nama file harus disanitasi: buang
  `/ \ : * ? " < > |`, spasi → underscore, panjang maks 100 karakter.
- Folder output: `./youtube-clips/<timestamp>/<JudulChapter>/` (timestamp
  format `YYYYMMDD_HHMMSS`).

## 5. Template ringkasan (bahasa Indonesia)

Setiap ringkasan chapter berisi:

- **Judul chapter** + rentang waktu.
- **Pandangan inti** — 1–2 kalimat: apa ide terpenting chapter ini.
- **Kutipan emas** — 1–2 kutipan paling tajam dari subtitle (asli +
  terjemahan).
- **Kenapa layak dipelajari** — 1–2 kalimat: apa yang bisa diambil untuk
  video edukasi (pola, teknik, sudut pandang).
- **Kata kunci** — 3–5 kata dari Tahap 3.
- **Versi per platform** (bila diminta): IG (singkat, hook di kalimat
  pertama), FB (sedikit lebih panjang), TikTok (sangat singkat, satu ide).

## 6. Hak cipta & penggunaan wajar — WAJIB

- Download video orang lain **hanya untuk studi/referensi pribadi**:
  dibedah polanya (bedah video), dipelajari tekniknya, diterjemah
  subtitlenya untuk belajar.
- **JANGAN re-upload video orang lain** ke akun mana pun.
- **JANGAN pakai cuplikan video orang lain di video sendiri** tanpa izin.
- Hormati hak cipta dan ToS YouTube. yt-dlp kadang diblokir atau butuh
  cookies untuk video privat/berumur; download bisa lambat (solusi:
  proxy, rate-limit) — jangan memaksa dengan cara yang melanggar ToS.
- Bila pengguna meminta memakai cuplikan orang lain di videonya, ingatkan
  aturan ini dulu.

## 7. Asal-usul & kredit

Skill ini diadaptasi dari **Youtube-clipper-skill** oleh **op7418**
(https://github.com/op7418/Youtube-clipper-skill), lisensi **MIT**.
Yang diambil: alur 6 tahap, analisis chapter semantik, terjemah batch 20
baris, format SRT bilingual, trik direktori sementara, penamaan file
pakai video ID, cek libass di awal, template ringkasan.

Yang diubah untuk kebutuhan pengguna: bahasa Indonesia (bukan Mandarin/Inggris);
terjemah Inggris → Indonesia via **router gratis** (bukan API berbayar);
transkrip video tanpa subtitle memakai **faster-whisper** (sudah ada di
komputer ini); ringkasan untuk **IG/FB/TikTok** (bukan Xiaohongshu/
Douyin/WeChat); skrip Python asli **tidak disalin** — perintah di skill
ini memakai alat yang sudah ada di komputer ini. Bila skill ini dibagikan ulang, kredit
op7418 + tautan repo asli harus tetap dicantumkan (lisensi MIT).

## 8. Batasan jujur

- **Kualitas chapter tergantung kualitas subtitle.** Subtitle otomatis
  yang berisik → chapter ikut berisik. Chapter AI hanya membaca teks —
  tidak memverifikasi isi visual.
- **Butuh subtitle atau transkrip.** Video tanpa subtitle harus
  ditranskrip dulu (faster-whisper); transkrip otomatis bisa salah dengar
  istilah/nama.
- **Repo asli tidak aktif dikembangkan** (2 commit, terakhir Jan 2026).
  Pola dan tekniknya tetap berlaku, tapi perintah yt-dlp/FFmpeg perlu
  diverifikasi berkala karena kedua tool itu terus berubah.
- **Untuk studi, bukan produksi massal.** Skill ini memotong dan
  menerjemah referensi — bukan alat untuk membuat video dari konten
  orang lain.
- **Kuota router gratis terbatas.** Terjemah batch menghemat panggilan,
  tapi video panjang tetap butuh banyak panggilan; bila router 429,
  berhenti dan lanjutkan nanti, jangan memaksa.

## 9. More skills from Oyen

- **Stickman World Unstoppable Shorts — Claude, Muse AI, ChatGPT & Gemini** (free) — vertical 9:16 animated shorts with cute 3D stickman characters, a stylized 3D cartoon world, and professional camera moves. https://github.com/shadowxrimuru/Melek-ilmu-stickman-shorts-claude
- **Oyen Stick Figure Shorts — Claude, Muse AI, ChatGPT & Gemini** (free) — vertical 9:16 stick-figure Shorts: a thin-line blue figure under a full moon, a minimalist house, and big bilingual text (Indonesian + English). https://github.com/shadowxrimuru/Oyen-stick-figure-shorts-Claude-Muse-ai-cgpt-Gemini-
- **Stickman World Unstoppable Shorts — Claude, Muse AI, ChatGPT & Gemini** ($2) — the complete skill on Agensi.io. https://www.agensi.io/skills/stickman-world-unstoppable-shorts
- **Oyen Stick Figure Shorts — Claude, Muse AI, ChatGPT & Gemini** ($2) — the complete skill on Agensi.io. https://www.agensi.io/skills/oyen-stick-figure-shorts-claude-muse-ai-chatgpt-gemini
- **Animated Short Film Studio — Claude, Muse AI, ChatGPT, Gemini & Antigravity** (free) — make a vertical 9:16 animated short film from a raw idea to a finished MP4: character sheets, story bible, keyframes, shot plans, Indonesian TTS narration, ffmpeg assembly. https://github.com/shadowxrimuru/Animated-short-film-studio-Claude-Muse-ai-ChatGPT-Gemini-Antigravity
- **YouTube Chapter Clipper — Claude, Muse AI, ChatGPT, Gemini & Antigravity** (free) — turn a YouTube video into meaningful chapter clips: semantic chapter map, frame-accurate cuts, batch English → Indonesian subtitles, bilingual SRT, burned subtitles. https://github.com/shadowxrimuru/YouTube-chapter-clipper-Claude-Muse-ai-ChatGPT-Gemini-Antigravity
