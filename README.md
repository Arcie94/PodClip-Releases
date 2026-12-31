# PodclipX Studio — Official Releases

[![Bahasa Indonesia](https://img.shields.io/badge/Bahasa-Indonesia-DC2626?style=for-the-badge)](#bahasa-indonesia) [![English](https://img.shields.io/badge/Language-English-1f2937?style=for-the-badge)](#english) [![Tutorial Pasang BYOK](https://img.shields.io/badge/Tutorial-Pasang%20BYOK-f59e0b?style=for-the-badge)](#tutorial-pasang-byok-google-gemini-gratis)

**PodclipX Studio: caption, preview 9:16, dan timeline 5 track**

![PodclipX Studio Demo](podclipx-studio-demo-v050.gif)

[![Buy Me a Coffee](https://img.shields.io/badge/SUPPORT%20ME%20&%20DONATE-VIRALIN-f59e0b?style=for-the-badge)](https://viralin.cc/podclipx) [![Support on Ko-fi](https://img.shields.io/badge/SUPPORT%20ME%20&%20DONATE-KO--FI-ff5e5b?style=for-the-badge)](https://ko-fi.com/arcie94)

PodclipX Studio adalah aplikasi Windows gratis buatan satu video editor Indonesia. Dulu hasil klip sekali export selesai dan tidak bisa diubah lagi. Sekarang hasil AI-nya hidup: caption, motion, efek, dan potongan bisa diedit lagi kapan pun, bahkan setelah export.

## Download (Windows 10/11 64-bit)

[![Download PodclipX Studio](https://img.shields.io/badge/DOWNLOAD%20NOW-PodclipX%20Studio%20(2.03%20MB)-DC2626?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/Arcie94/PodClip-Releases/releases/latest)

Pengguna v0.4.x cukup klik Update di dalam aplikasi, unduhannya hanya ±12,8 MB.
- Semua rilis dan checksum SHA-256 ada di [halaman Releases](https://github.com/Arcie94/PodClip-Releases/releases).
- Dukung dari Indonesia lewat QRIS: [viralin.cc/podclipx](https://viralin.cc/podclipx)
- Dukung dari luar Indonesia lewat PayPal: [ko-fi.com/arcie94](https://ko-fi.com/arcie94)

Kalau aplikasinya benar-benar berguna, kasih **stars** di repo ini ya. Itu sangat membantu biar makin banyak yang nemu. 🙏

---

## Bahasa Indonesia

PodclipX Studio mengubah video panjang jadi klip vertikal 9:16 siap TikTok, Reels, dan Shorts, dan merapikan rekaman ngomong sendiri jadi video utuh bergaya editor profesional. AI memilih momen terbaiknya, lalu kamu yang memolesnya di timeline 5 track seperti editor sungguhan. Render berjalan lokal di PC kamu, jadi mau render seratus kali pun tidak ada token yang kebakar. AI hanya dipakai untuk memilih momen dan menulis caption, itu pun bisa memakai API key gratisan atau model lokal.

### Dua Mode Utama, Pilih Sesuai Videomu

- **AI Clipper**, untuk video panjang: podcast, interview, livestream, gaming. AI menganalisis transkrip, energi audio, dan heatmap YouTube untuk memilih Top 2/3/5/Auto klip terbaik lengkap dengan skor viralnya. Ada Viral Clips, Compile Mode, Auto-Highlight lokal tanpa API key, Captions-Only, Game Lock, dan framing split 2 pembicara.
- **Talking-Head Clean Cut**, untuk rekaman ngomong sendiri 1-10 menit. Jeda hening dan take gagal dibuang otomatis, ada auto punch-in zoom mengikuti wajah, opsi kartu 16:9, dan langsung terintegrasi motion graphics, B-Roll, SFX, dan music bed. Potongan yang mau dikembalikan tinggal Restore Take.

| Kebutuhanmu | Pilih mode |
| --- | --- |
| Punya video panjang, ingin AI mencarikan potongan viralnya | **AI Clipper** |
| Baru rekaman ngomong di depan kamera, ingin buang jeda/salah ucap + motion graphics | **Talking-Head** |

**Ganti mode AI Clipper ke Talking-Head dalam satu klik**

![Dua Mode](podclipx-dua-mode-focus.gif)

### AI Moment Focus, Arahkan AI atau Kunci Menitnya Sendiri

Kolom **AI moment focus** di panel kanan adalah cara mengarahkan AI memilih bagian video mana yang dipotong, bukan membiarkannya memilih umum dari seluruh video. Dua cara pakai:

- **Fokus topik (teks bebas)** — tulis misalnya `momen paling lucu`, `bahas strategi jualan`, atau `debat paling panas`. AI memprioritaskan klip yang membahas topik atau nuansa itu. Cocok saat kamu tahu topiknya, tapi tidak tahu di menit berapa. Cara ini memakai API key LLM aktif (Groq, Gemini, OpenAI, atau OpenRouter).
- **Fokus timestamp (potong presisi)** — tulis rentang waktunya, misalnya `06:59-07:10, 08:06-09:30` atau format jam `01:03:22 - 01:08:00, 00:36:50 - 00:38:46`. PodclipX melewati pencarian viral otomatis dan langsung memotong tepat di rentang itu, lengkap dengan auto-framing, subtitle karaoke, dan judul hook. Compile (Merge 1 Clip) OFF menghasilkan klip terpisah mengikuti urutan yang kamu tulis, tidak harus urut waktu. Compile ON menggabungkannya jadi satu klip kompilasi yang diurutkan kronologis otomatis.

Dibiarkan kosong, AI mencari momen paling viral secara umum seperti biasa. AI Moment Focus termasuk paket Studio Pro.

**AI Moment Focus: dua rentang timestamp dikunci jadi dua klip**

![AI Moment Focus](podclipx-ai-moment-focus.gif)

### Yang Baru di v0.5.0

- **Studio 3 kolom non-destruktif** — hasil klip tetap bisa diedit setelah export maupun saat dibuka lagi dari Library. Ubah subtitle, ganti motion, atur efek, lalu export ulang tanpa analisa ulang.

**AUTO-EXPORT** — jalur sat-set: nyalakan toggle-nya, tombol berubah jadi PROCESS CLIPS (AI), dan PodclipX menganalisis lalu langsung render tanpa berhenti di preview. Draft-nya tetap bisa dibuka dan diedit lagi setelahnya.

**AUTO-EXPORT: analisa dan render langsung, draft tetap bisa diedit**

![AUTO-EXPORT](podclipx-auto-export.gif)

- **Timeline NLE 5 track** — Captions, Motion, Video, Audio, SFX, bisa meluas jadi Motion 1–3 dan Audio 2. Keyframe ala After Effects dengan F9 Easy Ease, timecode presisi per frame, 10 tombol toolbar aktif.
- **Mode Talking-Head Clean Cut** — buat yang rekam ngomong sendiri: jeda hening dan take gagal dibuang otomatis, lengkap dengan auto punch-in zoom mengikuti wajah dan overlay B-Roll.
- **AI Clipper** — penerus Podcast Clipper: Viral Clips, Compile Mode, Auto-Highlight lokal tanpa LLM, Captions-Only, dan Game Lock.

**Game Lock** — layout khusus livestream dan gaming 16:9 jadi klip vertikal 9:16 tanpa memotong wajah streamer maupun aksi game. Kotak facecam merah mengunci kamera wajah di atas, kotak gameplay kuning memilih area fokus di bawah, preview 9:16 tampil real-time, dan subtitle karaoke duduk rapi di garis sambungannya. Motion Graphics otomatis dikunci di layout ini supaya tidak menutupi layar. Cocok untuk clipping livestream YouTube/Twitch dan konten reaction.

**Game Lock: facecam dan gameplay 16:9 dikunci jadi klip 9:16**

![Game Lock](podclipx-game-lock.gif)

- **66 template Visual Beat + 19 Style Packs** — galeri motion dengan live preview, generator motion AI tanpa GPU berat, dan Text Behind Subject.

**Galeri Templates 1-klik** — pilih satu Style Pack dan seluruh rasa visual klip berubah sekaligus: gaya caption, tema dan palet motion, preset VFX, transisi, sampai audio. Ada kategori, pencarian, favorit, tombol Undo Gaya Terakhir kalau kurang cocok, dan ekspor/impor resep gaya sebagai file JSON untuk dibagikan.

**Galeri Templates: ganti seluruh gaya visual dalam 1 klik**

![Galeri Templates](podclipx-templates.gif)

- **7 toggle VFX** — Zoom Punch, Camera Shake, Flash Hook, Film Grain, Vignette, Chromatic, Bloom.
- **Sounds drawer** — browse, preview, dan pasang SFX langsung di track-nya, dengan ducking musik otomatis saat pembicara bicara.
- **5-point quality check + Auto-Fix** — jeda, audio -14 LUFS, caption, visual, dan wajah dicek otomatis sebelum export.

**Gaya caption diganti live di draft**

![Caption style diganti live](podclipx-caption-edit.gif)

- **Export multi-format** — MP4 (NVENC/CPU), subtitle SRT, audio MP3 320 kbps, dan proyek multi-track untuk Adobe Premiere Pro serta DaVinci Resolve.

**Export NLE ke Premiere / Resolve / Final Cut** — bukan video jadi yang semua layernya sudah menyatu, tapi proyek multi-track mentah yang langsung bisa diedit lanjutan di software profesional, tanpa memotong ulang dari nol. AI PodclipX mengerjakan 80% kerja berat (transkrip, seleksi momen/Clean Cut, motion graphics, penempatan SFX & subtitle), lalu Export NLE menyerahkan 20% finishing kreatif ke timeline kamu dalam 1 klik:

- **Premiere XML** — V1 + A1/A2 potongan klip lengkap dengan marker judul & skor viral dan scale fill otomatis (sumber 16:9 langsung penuh di sequence 9:16), V2–V4+ overlay motion transparan ProRes 4444 ber-alpha & B-Roll, A3–A5+ SFX dan music bed sebagai WAV terpisah siap di-mix ulang.
- **FCPXML** — untuk DaVinci Resolve & Final Cut Pro, lengkap dengan connected lanes.
- **SRT per klip** — subtitle siap import ke track Captions.
- **Folder `motion_assets`** — semua aset yang dirujuk XML ikut terbawa, tidak ada Media Offline.

Karena video sumber tetap utuh non-destruktif, titik potong masih bisa di-trim/extend, motion dan B-Roll bisa digeser atau dihapus per track, dan color grading serta mixing audio lanjutan bebas dilakukan di Premiere / Resolve.

Catatan penyimpanan: file sumber hasil unduhan YouTube disimpan untuk 3 proyek terbaru agar kamu masih bisa edit ulang dan export lagi tanpa mengunduh ulang; sumber proyek yang lebih lama dibersihkan otomatis saat ada job baru selesai atau aplikasi dibuka ulang. Hasil render dan export di folder Output tidak ikut terhapus. Jadi lakukan Export NLE selagi proyekmu masih termasuk 3 terbaru.

**Export NLE: dari PodclipX langsung jadi timeline Premiere**

![Export NLE](podclipx-export-nle.gif)

<details>
<summary><b>Panduan import ke Premiere / Resolve / Final Cut</b></summary>

Setelah **Export → Export NLE (Premiere / DaVinci)**, buka folder Output proyekmu. Isinya: `<nama>_Premiere.xml` untuk Premiere Pro, `<nama>.fcpxml` untuk DaVinci Resolve & Final Cut Pro, `<nama>.srt` (gabungan) dan `#01 ... .srt` (per klip) untuk subtitle, serta folder `motion_assets` berisi overlay transparan, B-Roll, SFX, dan music bed. Jangan pindahkan atau hapus folder `motion_assets` dan file sumber sebelum selesai edit, supaya media tidak menjadi Media Offline.

**Adobe Premiere Pro**

1. Buat/buka Project, tekan `Ctrl + I`, pilih `<nama>_Premiere.xml`.
2. Klik dua kali Sequence yang masuk di panel Project. Timeline langsung terisi: V1 + A1/A2 video & audio utama (sudah cover-fill 9:16 + marker judul/skor), V2–V4+ motion transparan & B-Roll, A3–A5+ SFX dan music bed.
3. Subtitle: `Ctrl + I`, pilih `<nama>.srt`, seret ke track Captions mulai dari `00:00:00:00`.

**DaVinci Resolve**

1. Buka Project, masuk halaman Edit, pilih `File → Import → Timeline...` (`Ctrl + Shift + I`), pilih `<nama>.fcpxml`.
2. Di jendela Load XML biarkan default (centang Automatically import source clips into media pool), klik OK. Timeline multi-track terbentuk dengan framing penuh.
3. Subtitle: seret `<nama>.srt` ke Media Pool, lalu ke track Subtitle mulai dari awal timeline.

**Final Cut Pro (macOS)**

1. Pilih Library tujuan, `File → Import → XML...`, pilih `<nama>.fcpxml`. Kalau proyek dipindah dari Windows ke Mac, salin juga folder `motion_assets` dan video sumbernya, lalu `File → Relink Files → Original Media` bila diminta.
2. Klik dua kali Project di Event untuk membuka timeline-nya.
3. Subtitle: `File → Import → Captions...`, pilih `<nama>.srt`.

**Tips:** kalau muncul Media Offline karena folder proyek dipindah, pilih Locate / Relink dan arahkan ke folder proyek atau `motion_assets`. Premiere/Resolve akan menyambungkan sisa file lainnya otomatis.

</details>
- **Dwibahasa penuh** — Bahasa Indonesia dan English, bisa diganti kapan saja di Settings → Appearance → Language.

### Minimum Requirement

- Windows 10/11 64-bit + Edge WebView2 Runtime (dipasang otomatis oleh Online Installer bila belum ada)
- CPU x64 4-core (Core i5 / Ryzen 5 atau setara)
- RAM 8 GB minimum, 16 GB disarankan untuk video di atas 30 menit
- Opsional: GPU NVIDIA CUDA/NVENC VRAM ≥4 GB untuk transkripsi dan render jauh lebih cepat
- Penyimpanan bebas 3 GB (Lite CPU) / 5 GB (Full NVIDIA GPU)
- Internet untuk instalasi, unduh YouTube, verifikasi lisensi, dan koneksi API AI

### Cara Install & Menjalankan

1. Unduh dan jalankan Online Installer ±2 MB.
2. Installer mendeteksi GPU NVIDIA otomatis dan mengunduh paket yang cocok, terverifikasi SHA-256: Full (GPU+CPU) ±1,25 GB atau Lite (CPU saja) ±570 MB.
3. Jalankan dari shortcut Desktop atau Start Menu.
4. Saat pertama dibuka, Settings terbuka otomatis. Pilih Provider Preset gratis (Groq atau Google Gemini), tempel API key, klik Check Endpoint, lalu Save Changes. Atau pakai mode lokal tanpa API key.

Catatan SmartScreen: installer belum ditandatangani, jadi Windows mungkin menampilkan peringatan. Klik **More info → Run anyway**.

### Mendapatkan API Key Gratis (BYOK)

- **Groq** (cepat & gratis): https://console.groq.com/keys
- **Google Gemini** (gratis): https://aistudio.google.com/apikey
- OpenAI, OpenRouter, dan endpoint OpenAI-compatible lain (termasuk model lokal) juga didukung lewat dropdown Provider Preset.

### Tutorial Pasang BYOK (Google Gemini Gratis)

1. Buka https://aistudio.google.com/apikey dan login dengan akun Google biasa, tanpa kartu kredit.
2. Klik **Create API key**, lalu salin key yang muncul (diawali `AIza...`). Jangan bagikan key ini ke publik. PodclipX menyimpannya lokal di PC kamu dalam kondisi terenkripsi.
3. Buka PodclipX Studio. Pengguna baru: di layar onboarding pilih **Pakai Bantuan AI (Lebih Akurat) → Hubungkan AI Gratis**. Pengguna lama: klik **SETTINGS** di kanan atas.
4. Di **Provider Preset**, pilih **Google Gemini (Gratis · 2.5 Flash)**. Endpoint dan model terisi otomatis, tidak perlu diubah.
5. Tempel API key di kolom **API Key**, klik **Check Endpoint**, tunggu sampai berhasil, lalu klik **Save Changes**.

**Pasang API key Gemini gratis di Settings**

![Setting BYOK Google Gemini](podclipx-byok-gemini.gif)


Selesai. AI Clipper, AI Motion Storyboard Director, dan Buat Motion AI sekarang memakai kuota gratis Gemini milikmu sendiri.

Troubleshooting singkat:
- **Check Endpoint gagal / 401:** pastikan key tersalin utuh tanpa spasi di awal atau akhir.
- **Rate limit 429:** paket gratis Gemini ada batas request per menit dan per hari. Tunggu 1–2 menit, atau pakai alternatif **Groq (Gratis & Cepat · Llama 3.3 70B)** dari https://console.groq.com/keys.
- **Save Changes masih mati:** tekan **Check Endpoint** sampai sukses dulu.
- **Tanpa API key:** kosongkan kolomnya, PodclipX tetap jalan dengan mode Heuristic Lokal.

### Mode Free & Studio Pro (Donasi)

Mode Free bisa dipakai penuh untuk membuat klip. Studio Pro membuka fitur lanjutan lewat donasi sukarela satu kali:

- **Indonesia:** QRIS mulai Rp20.000 di [viralin.cc/podclipx](https://viralin.cc/podclipx)
- **Luar Indonesia:** Ko-fi mulai $3 di [ko-fi.com/arcie94](https://ko-fi.com/arcie94)

Supporter Key dikirim otomatis ke email kamu. Aktifkan di **Settings → Studio Pro License**, tempel key-nya, lalu klik **Activate**. Key berlaku permanen untuk 1 motherboard.

### Update Aplikasi

Klik banner Update di atas atau Settings → Cek Update. Update v0.5.0 untuk pengguna v0.4.x hanya ±12,8 MB, tanpa mengunduh ulang Whisper, FFmpeg, dan CUDA. Kalau unduhan YouTube kena HTTP 403, pakai Settings → Update yt-dlp.

### Dukungan & Laporan Bug

Ada bug atau saran? Buka Issue di repo ini, atau kabari saya di Threads [@teddyayomi](https://www.threads.com/@teddyayomi). Lisensi komponen pihak ketiga ada di `licenses\NOTICE.txt` folder instalasi.

---

## English

PodclipX Studio turns long videos into vertical 9:16 clips ready for TikTok, Reels, and Shorts, and tidies solo talking recordings into finished videos with a professional editor's touch. The AI picks the best moments, then you polish them on a 5-track timeline like a real editor. Rendering runs locally on your PC, so rendering a hundred times burns no tokens. The AI is only used to pick moments and write captions, and even that can run on a free API key or a local model.

### Two Main Modes, Pick by Your Video

- **AI Clipper**, for long videos: podcasts, interviews, livestreams, gaming. The AI analyzes the transcript, audio energy, and YouTube heatmap to pick the Top 2/3/5/Auto best clips, complete with viral scores. Includes Viral Clips, Compile Mode, local Auto-Highlight without an API key, Captions-Only, Game Lock, and split framing for 2 speakers.
- **Talking-Head Clean Cut**, for solo recordings of 1-10 minutes. Silence and failed takes are removed automatically, with face-tracking punch-in zoom, an optional 16:9 card, and motion graphics, B-Roll, SFX, and a music bed built right in. Any cut you want back is one Restore Take away.

| What you have | Pick this mode |
| --- | --- |
| A long video, and you want the AI to find its viral cuts | **AI Clipper** |
| A fresh talking-to-camera recording, and you want silence/mistakes gone plus motion graphics | **Talking-Head** |

**Switch from AI Clipper to Talking-Head in one click**

![Two Modes](podclipx-dua-mode-focus.gif)

### AI Moment Focus, Steer the AI or Lock the Minutes Yourself

The **AI moment focus** field in the right panel steers which part of the video the AI cuts, instead of letting it pick generally from the whole video. Two ways to use it:

- **Topic focus (free text)** — type something like `funniest moment`, `talks about sales strategy`, or `the heated debate`. The AI prioritizes clips covering that topic or mood. Best when you know the topic but not the minute. This mode uses an active LLM API key (Groq, Gemini, OpenAI, or OpenRouter).
- **Timestamp focus (precise cuts)** — type the time ranges, for example `06:59-07:10, 08:06-09:30` or the hour format `01:03:22 - 01:08:00, 00:36:50 - 00:38:46`. PodclipX skips the automatic viral search and cuts exactly at those ranges, with auto-framing, karaoke subtitles, and a hook title. Compile (Merge 1 Clip) OFF produces separate clips in the order you write, not necessarily chronological. Compile ON merges them into one compilation clip sorted chronologically automatically.

Left empty, the AI searches for the most viral moments generally, as usual. AI Moment Focus is part of Studio Pro.

**AI Moment Focus: two timestamp ranges locked into two clips**

![AI Moment Focus](podclipx-ai-moment-focus.gif)

### What's New in v0.5.0

- **Non-destructive 3-column Studio** — clips stay editable after export and when reopened from the Library. Change subtitles, swap motion, tune effects, re-export without re-analyzing.

**AUTO-EXPORT** — the fast lane: flip the toggle, the button becomes PROCESS CLIPS (AI), and PodclipX analyzes then renders straight away without stopping at preview. The draft stays editable afterwards.

**AUTO-EXPORT: analyze and render in one go, the draft stays editable**

![AUTO-EXPORT](podclipx-auto-export.gif)

- **5-track NLE timeline** — Captions, Motion, Video, Audio, SFX, expanding to Motion 1–3 and Audio 2. After Effects-style keyframes with F9 Easy Ease, frame-accurate timecode, 10 active toolbar tools.
- **Talking-Head Clean Cut mode** — for solo recordings: silence and failed takes are removed automatically, with face-tracking punch-in zoom and B-Roll overlays.
- **AI Clipper** — the successor to Podcast Clipper: Viral Clips, Compile Mode, local Auto-Highlight without an LLM, Captions-Only, and Game Lock.

**Game Lock** — a layout built for 16:9 livestreams and gaming, turned into vertical 9:16 clips without cutting off the streamer's face or the gameplay. The red facecam box locks the webcam on top, the yellow gameplay box picks the focus area below, the 9:16 preview updates in real time, and karaoke subtitles sit neatly on the seam. Motion Graphics locks itself off in this layout so it never covers the screen. Made for clipping YouTube/Twitch livestreams and reaction content.

**Game Lock: 16:9 facecam and gameplay locked into a 9:16 clip**

![Game Lock](podclipx-game-lock.gif)

- **66 Visual Beat templates + 19 Style Packs** — a motion gallery with live preview, an AI motion generator that needs no heavy GPU, and Text Behind Subject.

**1-click Templates gallery** — pick one Style Pack and the whole visual feel of the clip changes at once: caption style, motion theme and palette, VFX presets, transitions, even audio. Categories, search, favorites, an Undo Last Style button if it does not fit, and style recipe export/import as JSON to share.

**Templates gallery: change the whole visual style in one click**

![Templates gallery](podclipx-templates.gif)

- **7 VFX toggles** — Zoom Punch, Camera Shake, Flash Hook, Film Grain, Vignette, Chromatic, Bloom.
- **Sounds drawer** — browse, preview, and place SFX on their own track, with automatic music ducking while someone speaks.
- **5-point quality check + Auto-Fix** — pauses, -14 LUFS audio, captions, visuals, and face checked automatically before export.

**Caption style changed live in the draft**

![Caption style diganti live](podclipx-caption-edit.gif)

- **Multi-format export** — MP4 (NVENC/CPU), SRT subtitles, 320 kbps MP3 audio, and multi-track projects for Adobe Premiere Pro and DaVinci Resolve.

**NLE export to Premiere / Resolve / Final Cut** — not a finished video with every layer baked in, but a raw multi-track project you can keep editing in professional software, with no re-cutting from scratch. PodclipX AI does 80% of the heavy lifting (transcription, moment selection/Clean Cut, motion graphics, SFX & subtitle placement), then NLE export hands the final 20% of creative finishing to your timeline in one click:

- **Premiere XML** — V1 + A1/A2 clip cuts with title & viral-score markers and automatic scale fill (a 16:9 source fills a 9:16 sequence instantly), V2–V4+ transparent ProRes 4444 alpha motion overlays & B-Roll, A3–A5+ SFX and music bed as separate WAV files ready to re-mix.
- **FCPXML** — for DaVinci Resolve & Final Cut Pro, with connected lanes.
- **Per-clip SRT** — subtitles ready to import into a Captions track.
- **`motion_assets` folder** — every asset the XML references comes along, so nothing shows up as Media Offline.

Because the source video stays intact and non-destructive, cut points can still be trimmed/extended, motion and B-Roll can be moved or removed per track, and color grading and further audio mixing are free to do in Premiere / Resolve.

Storage note: downloaded YouTube source files are kept for the 3 most recent projects so you can re-edit and export again without re-downloading; older project sources are cleaned up automatically when a new job finishes or the app restarts. Rendered and exported files in the Output folder are never deleted. So run your NLE export while your project is still among the 3 most recent.

**NLE export: from PodclipX straight into a Premiere timeline**

![NLE export](podclipx-export-nle.gif)

<details>
<summary><b>Import guide for Premiere / Resolve / Final Cut</b></summary>

After **Export → Export NLE (Premiere / DaVinci)**, open your project's Output folder. Inside: `<name>_Premiere.xml` for Premiere Pro, `<name>.fcpxml` for DaVinci Resolve & Final Cut Pro, `<name>.srt` (combined) and `#01 ... .srt` (per clip) for subtitles, and a `motion_assets` folder with transparent overlays, B-Roll, SFX, and the music bed. Do not move or delete the `motion_assets` folder or the source file before you finish editing, so nothing turns into Media Offline.

**Adobe Premiere Pro**

1. Create/open a Project, press `Ctrl + I`, choose `<name>_Premiere.xml`.
2. Double-click the imported Sequence in the Project panel. The timeline comes filled: V1 + A1/A2 main video & audio (already cover-filled to 9:16 + title/score markers), V2–V4+ transparent motion & B-Roll, A3–A5+ SFX and music bed.
3. Subtitles: `Ctrl + I`, choose `<name>.srt`, drag it onto the Captions track starting at `00:00:00:00`.

**DaVinci Resolve**

1. Open a Project, go to the Edit page, choose `File → Import → Timeline...` (`Ctrl + Shift + I`), pick `<name>.fcpxml`.
2. In the Load XML dialog keep the defaults (Automatically import source clips into media pool checked) and click OK. The multi-track timeline is built with full framing.
3. Subtitles: drag `<name>.srt` into the Media Pool, then onto the Subtitle track from the start of the timeline.

**Final Cut Pro (macOS)**

1. Pick the target Library, `File → Import → XML...`, choose `<name>.fcpxml`. If the project moved from Windows to a Mac, copy the `motion_assets` folder and source video too, then use `File → Relink Files → Original Media` if asked.
2. Double-click the Project in the Event to open its timeline.
3. Subtitles: `File → Import → Captions...`, choose `<name>.srt`.

**Tip:** if Media Offline appears because the project folder moved, choose Locate / Relink and point it at the project folder or `motion_assets`. Premiere/Resolve will reconnect the remaining files automatically.

</details>
- **Fully bilingual** — English and Bahasa Indonesia, switchable anytime in Settings → Appearance → Language.

### Minimum Requirements

- Windows 10/11 64-bit + Edge WebView2 Runtime (installed automatically by the Online Installer if missing)
- x64 4-core CPU (Core i5 / Ryzen 5 or equivalent)
- 8 GB RAM minimum, 16 GB recommended for videos over 30 minutes
- Optional: NVIDIA CUDA/NVENC GPU with ≥4 GB VRAM for much faster transcription and rendering
- 3 GB free storage (Lite CPU) / 5 GB free (Full NVIDIA GPU)
- Internet for installation, YouTube downloads, license verification, and AI API connections

### How to Install & Run

1. Download and run the \~2 MB Online Installer.
2. It auto-detects an NVIDIA GPU and downloads the matching SHA-256-verified package: Full (GPU+CPU) \~1.25 GB or Lite (CPU only) \~570 MB.
3. Launch from the Desktop or Start Menu shortcut.
4. On first launch, Settings opens automatically. Pick a free Provider Preset (Groq or Google Gemini), paste your API key, click Check Endpoint, then Save Changes. Or use local mode with no API key.

SmartScreen note: the installer is unsigned, so Windows may warn you. Click **More info → Run anyway**.

### Free API Keys (BYOK)

- **Groq** (fast & free): https://console.groq.com/keys
- **Google Gemini** (free): https://aistudio.google.com/apikey
- OpenAI, OpenRouter, and other OpenAI-compatible endpoints (including local models) are supported via the Provider Preset dropdown.

### BYOK Tutorial (Free Google Gemini)

1. Open https://aistudio.google.com/apikey and sign in with a regular Google account, no credit card needed.
2. Click **Create API key** and copy the key (it starts with `AIza...`). Never share this key publicly. PodclipX stores it locally on your PC, encrypted.
3. Open PodclipX Studio. New users: on the onboarding screen pick **Use AI Assist (More Accurate) → Connect Free AI**. Existing users: click **SETTINGS** at the top right.
4. Under **Provider Preset**, choose **Google Gemini (Free · 2.5 Flash)**. The endpoint and model fill in automatically, nothing to change.
5. Paste the API key into the **API Key** field, click **Check Endpoint**, wait for success, then click **Save Changes**.

**Set up a free Gemini API key in Settings**

![Setting BYOK Google Gemini](podclipx-byok-gemini.gif)


Done. AI Clipper, the AI Motion Storyboard Director, and Generate AI Motion now run on your own free Gemini quota.

Quick troubleshooting:
- **Check Endpoint fails / 401:** make sure the key was copied whole, with no leading or trailing spaces.
- **Rate limit 429:** the free Gemini tier limits requests per minute and per day. Wait 1–2 minutes, or use the **Groq (Free & Fast · Llama 3.3 70B)** alternative from https://console.groq.com/keys.
- **Save Changes still disabled:** press **Check Endpoint** until it succeeds first.
- **No API key:** leave the field empty and PodclipX still runs in Local Heuristic mode.

### Free Mode & Studio Pro (Donation)

Free mode is fully usable for making clips. Studio Pro unlocks advanced features with a one-time voluntary donation:

- **Indonesia:** QRIS from Rp20,000 at [viralin.cc/podclipx](https://viralin.cc/podclipx)
- **Outside Indonesia:** Ko-fi from $3 at [ko-fi.com/arcie94](https://ko-fi.com/arcie94)

Your Supporter Key is emailed automatically. Activate it under **Settings → Studio Pro License**, paste the key, and click **Activate**. The key is permanent for 1 motherboard.

### App Updates

Click the Update banner at the top or Settings → Check Update. Updating from v0.4.x to v0.5.0 is only \~12.8 MB, with no re-download of Whisper, FFmpeg, or CUDA. If YouTube downloads hit HTTP 403, use Settings → Update yt-dlp.

### Support & Bug Reports

Found a bug or have a suggestion? Open an Issue in this repository, or reach me on Threads [@teddyayomi](https://www.threads.com/@teddyayomi). Third-party component licenses are in `licenses\NOTICE.txt` in the install folder.