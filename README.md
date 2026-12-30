# PodclipX Studio — Official Releases

[Bahasa Indonesia](#bahasa-indonesia) · [English](#english)

![PodclipX Studio Demo](podclipx-studio-demo.gif)


[![Buy Me a Coffee](https://img.shields.io/badge/SUPPORT%20ME%20&%20DONATE-VIRALIN-f59e0b?style=for-the-badge)](https://viralin.cc/podclipx) [![Support on Ko-fi](https://img.shields.io/badge/SUPPORT%20ME%20&%20DONATE-KO--FI-ff5e5b?style=for-the-badge)](https://ko-fi.com/arcie94)

> Alat kecil buatan kaum yang sat set, untuk peruntungan lebih baik.
> Suka dengan proyek ini? Anda dapat mendukung pengembangan aplikasi ini melalui [Viralin | Podclip](https://viralin.cc/podclipx).

## Download (Windows 10/11 64-bit)

[Download PodclipX Studio Online Installer (v0.4.3 — 2 MB)](https://github.com/Arcie94/PodClip-Releases/releases/download/v0.4.3/PodclipX_Studio_v0.4.3_Online_Setup.exe)

- All releases & SHA-256 checksums: **[Releases Page](https://github.com/Arcie94/PodClip-Releases/releases)**
- Support PodclipX & Supporter Key (QRIS, Indonesia): **[viralin.cc/podclipx](https://viralin.cc/podclipx)**
- Support from outside Indonesia (PayPal): **[ko-fi.com/arcie94](https://ko-fi.com/arcie94)**

---

## Bahasa Indonesia

Aplikasi desktop pemotong video pendek berbasis AI untuk Windows 10/11 (64-bit). Ubah podcast dan video YouTube panjang menjadi klip vertikal 9:16 siap unggah lengkap dengan subtitle karaoke, judul hook, dan auto-framing dinamis.

### Minimum Requirement
- **OS:** Windows 10 / 11 (64-bit) + Microsoft Edge WebView2 Runtime *(otomatis diunduh dan dipasang oleh Online Installer jika belum ada)*
- **CPU:** x64 4-core (Intel Core i5 / AMD Ryzen 5 atau setara)
- **RAM:** Minimum 8 GB *(disarankan 16 GB untuk video >30 menit)*
- **GPU:** Opsional, NVIDIA CUDA/NVENC (VRAM >= 4 GB, driver terbaru) untuk transkripsi dan render jauh lebih cepat; tanpa GPU NVIDIA otomatis memakai mode CPU
- **Storage:** Minimum **3 GB** kosong (Lite CPU) / **5 GB** kosong (Full NVIDIA GPU)
- **Internet:** Diperlukan untuk instalasi, unduh YouTube, verifikasi lisensi, dan koneksi API AI (Groq / Gemini / OpenAI / OpenRouter)

### Cara Install & Menjalankan
1. Unduh dan jalankan PodclipX_Studio (~2 MB).
2. Installer otomatis mendeteksi GPU NVIDIA di PC Anda dan mengunduh paket yang sesuai (terverifikasi SHA-256):
   - **Full (NVIDIA GPU + CPU):** ~1,25 GB download (~2,0 GB disk)
   - **Lite (CPU Only):** ~570 MB download (~780 MB disk)
3. Buka **PodclipX Studio** dari shortcut Desktop atau Start Menu.
4. Saat pertama kali dibuka, jendela **SETTINGS** muncul otomatis. Pilih **Provider Preset** gratis (**Groq** atau **Google Gemini**), tempel API key Anda, klik **Check Endpoint**, lalu klik **Save Changes**.

> **Windows SmartScreen (Pertama Kali Buka):**
> Jika Windows menampilkan layar *"Windows protected your PC"* (karena installer belum memakai sertifikat Code Signing komersial), klik **More info**, lalu klik **Run anyway**.

> **Troubleshooting Windows 11 (*"Windows cannot access the specified device, path or file"*):**
> 1. Unduh installer versi terbaru (`v0.4.3`) langsung lewat browser ke folder `Downloads` di drive `C:\` (hindari download manager pihak ketiga atau drive eksternal/sekunder yang mengunci file).
> 2. Klik kanan file `.exe` → **Properties** → tab **General** bagian bawah → centang **Unblock** → klik **Apply** → **OK**, lalu jalankan ulang.
> 3. Jika masih terblokir, buka **Windows Security → Virus & threat protection → Protection history** (atau menu *Quarantine* di antivirus pihak ketiga) → pilih **Allow / Restore** untuk installer PodclipX.
> 4. Keutuhan file resmi selalu dapat diverifikasi menggunakan berkas `SHA256-CHECKSUMS.txt` di halaman Releases.

### Mendapatkan API Key Gratis (BYOK)
- **Groq** *(cepat & gratis)*: https://console.groq.com/keys
- **Google Gemini** *(gratis)*: https://aistudio.google.com/apikey
- **OpenAI / OpenRouter** juga didukung melalui dropdown **Provider Preset**.

### Mode Free & Supporter Key (Donasi QRIS)
- **Mode Free:** Render dasar 1 klip dan fitur **Creator Attribution (`YouTube Source Badge`)**.
- **Buka Semua Fitur (Supporter Key):** Berdonasi sukarela mulai **Rp 20.000** melalui QRIS Midtrans di **[viralin.cc/podclipx](https://viralin.cc/podclipx)** (sekali bayar, aktif permanen, terkunci pada **1 motherboard**).
- Tempel Supporter Key yang muncul di layar pada menu **SETTINGS -> Lisensi** di PodclipX Studio.

### Update Aplikasi & YouTube Downloader
- **Update Aplikasi 1-Klik:** Pengguna versi sebelumnya cukup klik tombol **Update** pada banner atas (atau **SETTINGS -> Cek Update**) untuk pembaruan delta ringan (~4,77 MB) tanpa mengunduh ulang model Whisper / FFmpeg / CUDA.
- **Update YouTube Downloader:** Jika suatu saat unduh YouTube terkena `HTTP 403`, buka **SETTINGS** lalu klik **Update yt-dlp**.

### Catatan Hardware & Hasil Render
- **PC dengan GPU NVIDIA:** otomatis memakai akselerasi CUDA (Whisper) + NVENC (Render).
- **PC / Laptop tanpa GPU NVIDIA (Intel/AMD):** otomatis beralih ke mode CPU (`x264` + Whisper `-ng`).
- Semua klip tersimpan di folder `.\Output\` (bisa diubah lewat tombol **UBAH**) dan **tidak akan dihapus** saat aplikasi di-uninstall.

### Fitur Utama
- Deteksi GPU NVIDIA otomatis (**Full CUDA + NVENC** vs **Lite CPU Only**)
- Dynamic per-scene framing (`AUTO AI`, `FACE TRACK`, `SPLIT 9:16`, `BLUR FILL`)
- Ekspor multiklip (`Top 2`, `Top 3`, `Top 5`, `Auto`), Mode Kompilasi, Teaser Hook 5 detik, dan Fokus Timestamp AI
- Subtitle karaoke (ASS), 5 preset Hook Title Banner, Ghost Watermark kustom, Caption Editor, Batch Apply, dan Translate 8 bahasa
- Update aplikasi 1-klik terverifikasi SHA-256

### Dukungan & Laporan Bug
- Jika menemukan bug atau kendala teknis, buka **Issue** di repositori ini.
- Lihat file `licenses\NOTICE.txt` di folder instalasi untuk lisensi komponen pihak ketiga.

---

## English

AI-powered short-form video clipper for Windows 10/11 (64-bit). Turn long podcasts and YouTube videos into ready-to-post 9:16 vertical clips with karaoke subtitles, viral hook titles, and dynamic auto-framing.

### Minimum Requirements
- **OS:** Windows 10 / 11 (64-bit) + Microsoft Edge WebView2 Runtime *(automatically downloaded and installed by the Online Installer if missing)*
- **CPU:** x64 4-core (Intel Core i5 / AMD Ryzen 5 or equivalent)
- **RAM:** Minimum 8 GB *(16 GB recommended for videos >30 minutes)*
- **GPU:** Optional, NVIDIA CUDA/NVENC (>= 4 GB VRAM, latest driver) for much faster transcription and rendering; falls back automatically to CPU mode without an NVIDIA GPU
- **Storage:** Minimum **3 GB** free (Lite CPU) / **5 GB** free (Full NVIDIA GPU)
- **Internet:** Required for installation, YouTube downloads, license verification, and AI API connection (Groq / Gemini / OpenAI / OpenRouter)

### How to Install & Run
1. Download and run PodclipX_Studio(~2 MB).
2. The installer automatically detects whether your PC has an NVIDIA GPU and downloads the matching package (SHA-256 verified):
   - **Full (NVIDIA GPU + CPU):** ~1.25 GB download (~2.0 GB disk)
   - **Lite (CPU Only):** ~570 MB download (~780 MB disk)
3. Launch **PodclipX Studio** from the Desktop or Start Menu shortcut.
4. On first launch, the **SETTINGS** window opens automatically. Choose a free **Provider Preset** (**Groq** or **Google Gemini**), paste your API key, click **Check Endpoint**, then click **Save Changes**.

> **Windows SmartScreen (First Launch):**
> If Windows shows *"Windows protected your PC"* (expected for unsigned builds), click **More info**, then click **Run anyway**.

> **Windows 11 Troubleshooting (*"Windows cannot access the specified device, path or file"*):**
> 1. Download the latest installer (`v0.4.3`) directly via your browser to `Downloads` on drive `C:\` (avoid third-party download managers or secondary/external drives that may lock the file).
> 2. Right-click the `.exe` → **Properties** → under the **General** tab check **Unblock** → click **Apply** → **OK**, then run again.
> 3. If still blocked, open **Windows Security → Virus & threat protection → Protection history** (or your antivirus Quarantine) and select **Allow / Restore** for the PodclipX installer.
> 4. You can always verify official installer integrity against `SHA256-CHECKSUMS.txt` on the Releases page.

### Free API Keys (BYOK)
- **Groq** *(fast & free)*: https://console.groq.com/keys
- **Google Gemini** *(free)*: https://aistudio.google.com/apikey
- **OpenAI / OpenRouter** are also supported via the **Provider Preset** dropdown.

### Free Mode & Supporter Key (QRIS Donation)
- **Free Mode:** Basic 1-clip render and **Creator Attribution (`YouTube Source Badge`)**.
- **Unlock All Features (Supporter Key):** Make a one-time voluntary donation starting from **Rp 20.000** via Midtrans QRIS at **[viralin.cc/podclipx](https://viralin.cc/podclipx)** (permanent unlock, hardware-bound to **1 motherboard**).
- Paste the issued Supporter Key in **SETTINGS -> Lisensi** inside PodclipX Studio.

### App Updates & YouTube Downloader
- **1-Click App Update:** Existing users can click **Update** on the top banner (or **SETTINGS -> Cek Update**) for a lightweight delta update (~4.77 MB) without re-downloading Whisper / FFmpeg / CUDA runtimes.
- **Updating YouTube Downloader:** If a YouTube download fails with `HTTP 403`, open **SETTINGS** and click **Update yt-dlp**.

### Hardware & Rendered Output
- **PCs with an NVIDIA GPU:** automatically uses CUDA (Whisper) + NVENC (Rendering).
- **PCs / Laptops without an NVIDIA GPU (Intel/AMD):** automatically switches to CPU mode (`x264` + Whisper `-ng`).
- All clips are saved in `.\Output\` (changeable via the **UBAH** button) and are **preserved** when uninstalling.

### Key Features
- Automatic NVIDIA GPU detection (**Full CUDA + NVENC** vs **Lite CPU Only**)
- Dynamic per-scene framing (`AUTO AI`, `FACE TRACK`, `SPLIT 9:16`, `BLUR FILL`)
- Multi-clip export (`Top 2`, `Top 3`, `Top 5`, `Auto`), Compilation Mode, 5s Teaser Hook, and AI Timestamp Focus
- Karaoke subtitles (ASS), 5 Hook Title Banner presets, custom Ghost Watermark, Caption Editor, Batch Apply, and 8-language subtitle translation
- SHA-256 verified 1-click delta updates

### Support & Bug Reports
- Found a bug or have feedback? Please open an **Issue** in this repository.
- See `licenses\NOTICE.txt` in the installation folder for third-party software notices.
