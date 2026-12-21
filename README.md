# PodclipX Studio — Official Releases

[🇮🇩 Bahasa Indonesia](#-bahasa-indonesia) · [🇬🇧 English](#-english)

![PodclipX Studio Dashboard](screenshot-studio.png)

## Download (Windows 10/11 64-bit)
👉 **[Download PodclipX Studio Online Installer (v0.1.0 Beta — 2 MB)](https://github.com/Arcie94/PodClip-Releases/releases/latest/download/PodclipX_Studio_v0.1.0_Online_Setup.exe)**

All releases & SHA-256 checksums: **[Releases Page](https://github.com/Arcie94/PodClip-Releases/releases)**

---

## 🇮🇩 Bahasa Indonesia

AI-powered short-form video clipper untuk Windows 10/11 (64-bit). Ubah podcast & video YouTube panjang menjadi klip vertikal 9:16 siap posting dengan subtitle karaoke, judul hook viral, dan auto-framing dinamis.

### Minimum Requirement
- **OS:** Windows 10 / 11 (64-bit) + Microsoft Edge WebView2 Runtime *(otomatis diunduh & dipasang oleh Online Installer jika belum ada)*
- **CPU:** x64 4-core (Intel Core i5 / AMD Ryzen 5 atau setara)
- **RAM:** Minimum 8 GB *(disarankan 16 GB untuk video >30 menit)*
- **GPU:** Opsional — NVIDIA CUDA/NVENC (VRAM ≥ 4 GB, driver terbaru) untuk transkripsi & render jauh lebih cepat; tanpa GPU NVIDIA otomatis memakai mode CPU
- **Storage:** Minimum **3 GB** kosong (Lite CPU) / **5 GB** kosong (Full NVIDIA GPU)
- **Internet:** Diperlukan untuk instalasi, unduh YouTube & koneksi API AI (Groq / Gemini / OpenAI / OpenRouter)

### Cara Install & Menjalankan
1. Download dan jalankan **`PodclipX_Studio_v0.1.0_Online_Setup.exe`** (~2 MB).
2. Installer otomatis mendeteksi GPU NVIDIA di PC Anda dan mengunduh paket yang sesuai (terverifikasi SHA-256):
   - **Full (NVIDIA GPU + CPU):** ~1.22 GB download (~2.0 GB disk)
   - **Lite (CPU Only):** ~570 MB download (~780 MB disk)
3. Buka **PodclipX Studio** dari shortcut Desktop / Start Menu.
4. Saat pertama kali dibuka, jendela **SETTINGS** akan muncul otomatis. Pilih **Provider Preset** gratis (**Groq** atau **Google Gemini**), tempel API key Anda, klik **Check Endpoint**, lalu klik **Save Changes**.

> **Windows SmartScreen (Pertama Kali Buka):**
> Jika Windows menampilkan layar biru *"Windows protected your PC"* (wajar karena versi beta belum memakai sertifikat Code Signing berbayar), klik **More info** lalu klik **Run anyway**.

### Mendapatkan API Key Gratis (BYOK)
- **Groq** *(cepat & gratis)*: https://console.groq.com/keys
- **Google Gemini** *(gratis)*: https://aistudio.google.com/apikey
- **OpenAI / OpenRouter** juga didukung melalui dropdown **Provider Preset**.

### Catatan Hardware
- **PC dengan GPU NVIDIA:** otomatis memakai akselerasi CUDA (Whisper) + NVENC (Render).
- **PC / Laptop tanpa GPU NVIDIA (Intel/AMD):** otomatis beralih ke mode CPU (`x264` + Whisper `-ng`).

### Hasil Render
- Semua klip video otomatis tersimpan di folder `.\Output\` di dalam folder instalasi.
- Folder tujuan bisa diubah lewat tombol **UBAH** pada panel kanan Studio.
- Folder `Output\` **tidak akan dihapus** saat aplikasi di-uninstall.

### Update YouTube Downloader
- Jika suatu saat download YouTube terkena `HTTP 403`, buka **SETTINGS** lalu klik **Update yt-dlp**.

### Fitur Utama
- Deteksi GPU NVIDIA otomatis (**Full CUDA + NVENC** vs **Lite CPU Only**)
- Dynamic per-scene framing (`AUTO AI`, `FACE TRACK`, `SPLIT 9:16`, `BLUR FILL`)
- Subtitle karaoke (ASS) + 5 preset hook title viral (`Classic Red Pro` default)
- Preset API AI gratis (**Groq**, **Google Gemini**, **OpenAI**, **OpenRouter**)

### Dukungan / Bug Report
- Jika menemukan bug atau kendala, silakan buka **Issue** di repositori ini.
- Lihat file `licenses\NOTICE.txt` di folder instalasi untuk lisensi komponen pihak ketiga.

---

## 🇬🇧 English

AI-powered short-form video clipper for Windows 10/11 (64-bit). Turn long podcasts & YouTube videos into ready-to-post 9:16 vertical clips with karaoke subtitles, viral hook titles, and dynamic auto-framing.

### Minimum Requirements
- **OS:** Windows 10 / 11 (64-bit) + Microsoft Edge WebView2 Runtime *(automatically downloaded & installed by the Online Installer if missing)*
- **CPU:** x64 4-core (Intel Core i5 / AMD Ryzen 5 or equivalent)
- **RAM:** Minimum 8 GB *(16 GB recommended for videos >30 minutes)*
- **GPU:** Optional — NVIDIA CUDA/NVENC (≥ 4 GB VRAM, latest driver) for much faster transcription & rendering; falls back automatically to CPU mode without an NVIDIA GPU
- **Storage:** Minimum **3 GB** free (Lite CPU) / **5 GB** free (Full NVIDIA GPU)
- **Internet:** Required for installation, YouTube downloads & AI API connection (Groq / Gemini / OpenAI / OpenRouter)

### How to Install & Run
1. Download and run **`PodclipX_Studio_v0.1.0_Online_Setup.exe`** (~2 MB).
2. The installer automatically detects whether your PC has an NVIDIA GPU and downloads the matching package (SHA-256 verified):
   - **Full (NVIDIA GPU + CPU):** ~1.22 GB download (~2.0 GB disk)
   - **Lite (CPU Only):** ~570 MB download (~780 MB disk)
3. Launch **PodclipX Studio** from the Desktop or Start Menu shortcut.
4. On first launch, the **SETTINGS** window opens automatically. Choose a free **Provider Preset** (**Groq** or **Google Gemini**), paste your API key, click **Check Endpoint**, then click **Save Changes**.

> **Windows SmartScreen (First Launch):**
> If Windows shows *"Windows protected your PC"* (expected for unsigned free beta builds), click **More info** → **Run anyway**.

### Free API Keys (BYOK)
- **Groq** *(fast & free)*: https://console.groq.com/keys
- **Google Gemini** *(free)*: https://aistudio.google.com/apikey
- **OpenAI / OpenRouter** are also supported via the **Provider Preset** dropdown.

### Hardware Notes
- **PCs with an NVIDIA GPU:** automatically uses CUDA (Whisper) + NVENC (Rendering).
- **PCs / Laptops without an NVIDIA GPU (Intel/AMD):** automatically switches to CPU mode (`x264` + Whisper `-ng`).

### Rendered Output
- All generated clips are saved automatically in `.\Output\` inside the installation folder.
- You can change the output directory via the **UBAH** button in the right panel.
- Your `Output\` folder is **preserved** when uninstalling.

### Updating YouTube Downloader
- If a YouTube download fails with `HTTP 403`, open **SETTINGS** and click **Update yt-dlp**.

### Key Features
- Automatic NVIDIA GPU detection (**Full CUDA + NVENC** vs **Lite CPU Only**)
- Dynamic per-scene framing (`AUTO AI`, `FACE TRACK`, `SPLIT 9:16`, `BLUR FILL`)
- Karaoke subtitles (ASS) + 5 viral hook title presets (`Classic Red Pro` default)
- Free BYOK AI presets (**Groq**, **Google Gemini**, **OpenAI**, **OpenRouter**)

### Support / Bug Reports
- Found a bug or have feedback? Please open an **Issue** in this repository.
- See `licenses\NOTICE.txt` in the installation folder for third-party software notices.

![PodclipX Studio Dashboard](screenshot-studio.png)
