# Rencana Implementasi: Film Sinematik dari Foto Pribadi dengan Lemo-Opuscar

*20 Desember 2026 · berdasarkan commit `439b98a` · lanjutan dari `LAPORAN-ANALISIS.md`*

Rencana ini disusun hanya dari isi repository. Setiap klaim merujuk ke file sumbernya. Bagian yang merupakan **kesimpulan saya**, bukan pernyataan repo, ditandai *(turunan)*. Selama penyusunan rencana ini tidak ada kode yang diubah, tidak ada yang diinstal, dan tidak ada produksi yang dijalankan.

---

## 0. Ringkasan keputusan

| Pertanyaan | Jawaban singkat |
|---|---|
| Apakah repo bisa mengubah foto menjadi karakter yang bergerak seperti video? | **Tidak.** Tidak ada video generation, face-swap, atau animasi wajah dari foto (`TECHNIQUE.md`: "*no video generation, no stock footage*"). Foto tetap gambar diam. Gerakan datang dari kamera, parallax 2.5D, efek "diukir"/"digambar ulang", potongan (cut-out), dan montase. |
| Style terbaik untuk foto pribadi sebagai tokoh utama | **Woodcut Print** (potret dari foto diubah menjadi ukiran kayu) dan **Archive Light Table** (foto asli diberi kedalaman di bawah loupe). Keduanya mempertahankan wajah asli karena memakai foto Anda sendiri. |
| Kalau ingin tokoh yang "berakting" (banyak pose dan ekspresi) | Hanya style ✦ (**Manga Panels**, **Text Flash Cuts**) lewat generator gambar dengan foto sebagai referensi. Kemiripan wajah **tidak dijamin**, dan memakai foto orang sebagai `--ref` tidak didokumentasikan secara eksplisit. |
| Apakah Codex CLI wajib? | **Tidak**, kecuali untuk tiga style ✦. Untuk style ✦ pun ada alternatif: alat gambar lain atau gambar buatan sendiri. |
| Apakah perlu API key? | Repo sendiri **tidak membutuhkan API key apa pun**. Codex butuh login akun. edge-tts online tanpa key. |
| Rekomendasi percobaan pertama | **Woodcut Print**, 30–45 detik, 5–7 foto, dengan *gate* uji style frame pada foto Anda sebelum produksi penuh. Cadangan: **Archive Light Table**. |

---

## 1. Style yang paling cocok untuk film dari foto pribadi

Saya menilai ke-99 style berdasarkan tiga hal: apakah `STYLE.md`-nya mengizinkan atau menyebut foto, apakah ada kode yang memproses foto, dan apakah orang boleh menjadi tokoh utama.

### 1.1 Kelompok A: foto Anda sendiri tampil di layar (wajah asli)

| Style | Dasar di repo | Peran foto Anda |
|---|---|---|
| **Woodcut Print** (`woodcut`) | STYLE.md §8: "*Filter a sculpt or a frame… Fits content like: a portrait of a real person drawn from a photo*". Kode: `demo/engine/filter.js` → `woodcutFilter(img, …)` ("*Image / video frame → woodcut*"), dengan *reveal* per goresan sehingga gambar tampak diukir. Tanpa paket tambahan. | Potret Anda diubah menjadi pelat ukiran kayu. Struktur "*Wordless-novel sequencing… a life in seven plates*" cocok untuk tokoh utama. |
| **Archive Light Table** (`archive-lighttable`) | STYLE.md: "*a photograph opens into depth*", "*cut-out layers for upright subjects*", "*For brand history, ask the user for their scans*". Variation space: "*a single photograph explored in three dives (the place, the people, the date on the back)*". Kode: `demo/tools/prep.py` (masker, lapisan potongan, pengisian latar). Tanpa paket tambahan. | Foto asli **tidak diubah gayanya**. Foto ditaruh sebagai objek arsip; loupe masuk, foto mendapat kedalaman, lalu diberi anotasi tanggal dan tempat. |
| **1920s Silent Film** (`silent-film`) | STYLE.md §8: "*Redrawn footage. Real video pushed through the ink pass becomes a period drawing. Fits content like: … a family film*". Kode: `demo/engine/redraw.js` (WebGL2). | Foto/video Anda digambar ulang menjadi tinta 1920-an. **Tetapi** tokoh yang bergerak di demo adalah rig kode (`figure.js`, `heads.js`), bukan foto, jadi foto paling cocok sebagai sisipan atau kenangan. |
| **1920s Newsreel** (`newsreel`) | STYLE.md: "*Ask the user first whether they have their own material: film or video, photographs…*", "*stills always get a move with a purpose*". Alat: `footage.py`. | Foto Anda diberi gerak kamera dalam format newsreel lama, dengan band jazz 1920-an. Nadanya jenaka dan bergaya penyiar. |

### 1.2 Kelompok B: karakter digambar ulang dari foto oleh generator gambar (✦)

| Style | Dasar di repo | Catatan |
|---|---|---|
| **Manga Panels** (`manga-panels`) | Alur: dua referensi (karakter + properti) → setiap gambar berikutnya memakai `--ref` → 12–16 gambar untuk film 45 detik. "*Materials first… character designs… product photos*". | Karakter berakting dalam panel manga hitam-putih. Kesesuaian wajah bergantung pada model gambar. |
| **Text Flash Cuts** (`text-flash-cuts`) | Satu *model sheet* per karakter → semua gambar berikutnya `--ref` ke sheet itu. Kepala dirig: "*Measure the neck pivot and head polygon on the image you rig*". | Gaya anime TV awal 2000-an, kartu teks kilat. Kesesuaian wajah sama dengan Manga Panels. |

Penting untuk kedua style ini: `gen_image.py` menerima gambar apa pun sebagai `--ref` dan menyebut kegunaannya "*a character or product sheet the new drawing must match*". Dokumentasi **tidak menyebut secara eksplisit** pemakaian foto wajah orang sungguhan sebagai referensi karakter. Secara teknis bisa dicoba; hasilnya tidak dijamin.

### 1.3 Kelompok C: foto dipakai, tetapi bukan untuk orang sebagai tokoh utama

| Style | Alasan |
|---|---|
| **Double Exposure** | §1 Essence: "*The subject is a clean, recognisable animal profile*". Foto Anda (tempat/lanskap) hanya menjadi **isi** siluet hewan. Cocok kalau tokohnya adalah *tempat* dalam hidup Anda. |
| **Constructivist Montage** | §1: "*a single face is never the protagonist*". Fokusnya kolektif. |
| **Engineering Briefing Board** | Foto orang boleh ("*ask for their photos*"), tetapi bentuknya briefing teknik di papan tulis, bukan film tokoh. |
| **Caption News, Broadcast News Package, Live Countdown, Visual Investigation, Sports Telestrator, City Symphony** | Memakai foto Anda lebih dulu, tetapi format berita/dokumenter, bukan cerita tokoh. |
| **1-bit Dither** | Foto hanya muncul sebagai cetakan/fax di dunia 3D. |

### 1.4 Tidak cocok

| Style | Alasan |
|---|---|
| **Comic History Cartoon** | "*never a real person*", "*real people's likenesses*" ada di daftar larangan. |
| **Vintage Engraving Collage** | "*only public domain and CC0 prints*". Tidak jelas apakah foto pribadi diizinkan; jangan diasumsikan. |
| **Semua style lukisan, kartun, game, dan 3D** (Impasto, Watercolor, Cel Anime, Pixel RPG, Brick Toy, dll.) | Tidak ada jalur input foto. Karakter digambar dengan kode (rig 2.5D/3D) dan tidak akan mirip Anda. Impasto bahkan menegaskan "*not a 'painterly' photo filter*". |

*Opsi lanjutan (turunan):* `MY-STYLES.md` memungkinkan membuat style sendiri dari halaman kosong dengan "technique base" yang dipilih. Misalnya Double Exposure dengan siluet manusia. Namun mengganti "animal profile" berarti mengubah §1 Essence, yang menurut `MY-STYLES.md` termasuk "**Can't change**" untuk versi turunan, sehingga harus menjadi style baru. Ini proses tersendiri (sekitar 10 pertanyaan, style frame, demo 15–30 detik) dan tidak disarankan untuk percobaan pertama.

---

## 2. Perbedaan kemampuan dan konsistensi wajah/karakter

| Aspek | Woodcut Print | Archive Light Table | Silent Film (Redraw) | Newsreel | Manga Panels / Text Flash Cuts ✦ |
|---|---|---|---|---|---|
| Sumber wajah | Foto Anda → filter ukiran | Foto Anda apa adanya | Foto Anda → tinta + arsir | Foto Anda apa adanya (grade periode) | Gambar baru buatan generator, foto sebagai referensi |
| Kemiripan dengan wajah asli | Tinggi untuk struktur dan pencahayaan foto; detail halus menjadi garis ukiran *(turunan: lebar potongan mengikuti luminans, arah mengikuti bentuk)* | **Tertinggi** (piksel asli) | Tinggi untuk struktur; ditinta ulang | Tertinggi | **Tidak dijamin**; tergantung model gambar Codex/alat lain |
| Konsistensi antar shot | Otomatis: setiap pelat berasal dari foto asli | Otomatis | Otomatis untuk foto; tokoh rig **tidak** mirip Anda | Otomatis | Lewat aturan: sheet referensi + `--ref` setiap gambar + fitur yang diulang di setiap prompt + pemeriksaan manual. Tidak ada teknologi penguncian wajah. |
| Gerak "tokoh" | Tidak ada gerak tubuh. Gerak = pengukiran, kamera pada pelat, transisi cetak kertas ("brayer → baren → peel") | Tidak ada gerak tubuh. Gerak = push loupe, parallax 2.5D dari lapisan potongan; "*a subject layer may drift*" | Foto diam; tokoh yang bergerak adalah rig kode | Gerak kamera pada still | **Ada akting**: pose dan ekspresi berbeda per gambar; panel, *impact frame*, kepala yang dirig (Text Flash Cuts) |
| Ekspresi/emosi | Dari foto yang tersedia | Dari foto yang tersedia | Dari foto yang tersedia | Dari foto yang tersedia | Bisa diminta per gambar |
| Lip-sync | Tidak | Tidak | Tidak | Tidak | Tidak didokumentasikan untuk gambar generator *(lip-sync di repo hanya untuk karakter kode: `scifi-toon`, `cel-anime-80s`)* |
| Kerja per foto | Atur `rect`, level `black/white/gamma`, kerapatan `sp` | Masker dan lapisan potongan per foto (lihat `prep.py`); "*keep 2.5D moves small enough that the fill is barely seen*" | Crop dan parameter Redraw | Crop, gerak | Prompt, pemeriksaan, keying hijau (`#00FF00`) |
| Risiko utama | Hasil bergantung pada pencahayaan dan kontras foto. *(Koreksi: filter **sudah** diuji pada foto potret CC0 nyata, `styles/woodcut/demo/stills/frame_filter.jpg`; wajah tetap dikenali pada foto berkontras tinggi berlatar gelap. Foto yang datar atau gelap belum teruji.)* | Foto bergrup memecah lapisan ("*Shear in the photograph space*") | Close-up rig terlihat seperti manekin (STYLE.md §6) | Nada jenaka mungkin tidak "sinematik" | Kemiripan, kebijakan penyedia gambar, foto dikirim ke layanan luar |

---

## 3. Tools dan dependensi yang dibutuhkan

### 3.1 Gambar (semua style)

| Komponen | Sumber | Catatan |
|---|---|---|
| Node.js 20+ | sistem (pengguna) | `package.json` |
| `playwright-core` ^1.63 + Chromium headless-shell | `setup.sh deps` | Perender frame |
| `three` ^0.170 | `setup.sh deps` | Hanya untuk style 3D (tidak dipakai Woodcut/Archive) |
| WebGL2 + GPU | perangkat keras | Woodcut (`print.js`), Archive (`index.html`: "*WebGL2 picture*"), Silent Film (`redraw.js`) semuanya WebGL2. Di VM cloud: `LEMO_ANGLE=swiftshader` (render software, lambat). |
| Font OFL | unduh dari Google Fonts (`github.com/google/fonts`) | Woodcut memakai IM Fell English. Font CJK/lainnya di-subset. |

### 3.2 Generator gambar dan video

| Komponen | Kapan dibutuhkan | Catatan |
|---|---|---|
| Generator gambar (Codex CLI via `core/image/gen_image.py`, atau alat lain) | **Hanya** style ✦ | Repo tidak punya model gambar sendiri |
| Generator video | **Tidak ada dan tidak dibutuhkan** | Video dihasilkan dari render frame + ffmpeg |
| ffmpeg **7+** | Selalu | `mux.sh`; ffmpeg 6.x ditolak (`TECHNIQUE.md §1`) |

### 3.3 Audio

| Komponen | Tier | Ukuran | Kegunaan |
|---|---|---|---|
| numpy, scipy, soundfile, soxr, pillow, fonttools | core | ±350 MB (core total) | Mix, sfx, subtitle, contact sheet |
| kokoro-onnx + model | voice | ±0,55 GB | TTS offline (bahasa Inggris) |
| edge-tts | voice | — | TTS online (Microsoft). Docstring: "*reads other languages too*". Belum diuji untuk bahasa Indonesia. |
| faster-whisper (+ `av<19`) + model Whisper | voice | +145 MB (EN) / ±480 MB (`small`, multibahasa) | Verifikasi suara (`asr_check.py --lang id`) dan timing kata |
| numba | music | ±140 MB | Hanya jika memakai `pluck.py` (senar petik) |
| Pustaka sampel instrumen | diunduh otomatis oleh `sampler.py` | 70–400 MB per pustaka | Woodcut: senar rendah, perkusi kayu/kulit, timpani (STYLE.md §7). Archive menyebut `salamander`, `vsco2ce`, … |

### 3.4 Pemrosesan foto (opsional, per style)

| Komponen | Style asal | Ukuran | Status |
|---|---|---|---|
| Pillow, numpy, scipy (sudah di core) | Archive `prep.py`, Double Exposure | — | Cukup untuk Woodcut dan Archive |
| onnxruntime + BiRefNet (matting) | Engineering Briefing Board | ±970 MB | Hanya jika ingin pemotongan subjek otomatis. Alternatif: `--poly`/`--mask` manual. Diinstal ke venv proyek, bukan `.venv` library. |
| onnxruntime + u2net_human_seg | Constructivist Montage | — | Segmentasi orang |

*Turunan:* Archive Light Table tidak mencantumkan model matting. Lapisan potongannya dibuat oleh `prep.py` untuk foto-foto demonya. Untuk foto Anda, agen harus membuat masker dengan cara sendiri, misalnya memakai teknik matting dari style lain yang disalin ke folder proyek.

### 3.5 Agen

- Claude Code dengan effort **high** (README); model Fable, Opus, atau Sonnet.
- Plugin `lemo-opuscar@lemolab`, atau clone repo ini.

---

## 4. Apakah Codex CLI wajib?

**Tidak wajib** untuk 96 dari 99 style, termasuk semua kandidat Kelompok A.

Untuk tiga style ✦, `core/README.md` ("Image generation") menyebut tiga kemungkinan:

1. **Codex CLI** yang sudah login (`codex login`) ke akun yang bisa membuat gambar. Ini satu-satunya generator yang terintegrasi lewat skrip (`gen_image.py --check`, `--ref`, `--edit`).
2. **Alat gambar lain** (API atau aplikasi gambar): "*the style's STYLE.md gives the prompts, sizes and file names; the user makes the images there and saves them under those names*". Ini proses manual; tidak ada integrasi API lain di kode.
3. **Gambar buatan sendiri**, yang dikreditkan kepada Anda.

Tanpa satu pun dari ketiganya, film style ✦ tidak bisa dimulai. Agen dilarang menggambar karakter pengganti dengan kode.

---

## 5. API key, biaya, dan batasan teknis

### 5.1 API key

| Layanan | Butuh key? | Sumber |
|---|---|---|
| Repo/toolkit | **Tidak** | — |
| Codex CLI | Login akun (`codex login`), bukan key yang diatur repo | `gen_image.py` |
| edge-tts | Tidak, tetapi butuh internet. "*Check Microsoft's terms yourself before using the voices commercially*" | `tts_zh.py` |
| Kokoro, Whisper | Tidak (lokal); model diunduh dari Hugging Face | `TECHNIQUE.md` |
| Sumber footage (Commons, Archive, NASA) | Tidak | `footage.py` |

### 5.2 Biaya

**Repo tidak mencantumkan harga apa pun.** Komponen biaya yang disebut repo:

- **Pemakaian agen.** "*A film takes an agent about 30–60 minutes and a fair amount of tokens*" (README). Durasi di atas 2–3 menit "*multiplies time and token cost*" (`DIRECTOR.md §1`).
- **Akun Codex** (hanya style ✦). Kegagalan karena kredit habis akan ditampilkan sebagai "*no credits, no access*". Harga dan kuota harus dicek di penyedia.
- **Microsoft edge-tts.** Layanan online; syarat komersial dicek sendiri.
- **Disk dan bandwidth** *(turunan dari angka di §3)*: ±1,2 GB untuk core + voice + Whisper `small`, ditambah 0,1–1 GB sampel instrumen. Pembongkaran pustaka sampel butuh sekitar 2× ukurannya.

### 5.3 Batasan teknis

1. **Foto tidak bergerak sendiri.** Tidak ada animasi wajah, lip-sync dari foto, atau video generation.
2. **Resolusi.** Output default 1920×1080 @24 fps. Area cetak Woodcut 1848×912 (`DEMO.md`). Caption News menetapkan "*photos ≤ 1:1 of their source*". Filter Woodcut menganalisis foto pada resolusi `rect ÷ res` (default `res` 3, jadi 640×360 untuk satu layar penuh) dan memotongnya *cover-fit* ke 16:9 (`engine/filter.js`). *Turunan:* foto ≥1280 px di sisi panjang sudah cukup untuk filter; foto lebih besar hanya berguna untuk crop atau close-up. *(Koreksi: versi awal menyebut ±1850 px.)*
3. **ffmpeg 7+ wajib.** Ubuntu 24.04 (dan sesi cloud ini: 6.1.1) terlalu lama.
4. **GPU.** Ketiga kandidat utama memakai WebGL2. Tanpa GPU: `LEMO_ANGLE=swiftshader` (lambat). Repo dikembangkan di macOS Apple silicon; "*Linux should work*".
5. **Bahasa Indonesia** (belum diuji, lihat `LAPORAN-ANALISIS.md §4.4`):
   - TTS Indonesia hanya mungkin lewat edge-tts (online);
   - `asr_check.py` harus diberi `--lang id`;
   - rekaman suara sendiri didukung penuh ("*Use it as it is; transcribe it with faster-whisper for word timings*").
6. **Jalur library < 160 byte** untuk Kokoro (espeak-ng).
7. **Hak dan privasi.**
   - Foto orang dipakai jika Anda menyatakan punya hak (`DIRECTOR.md §12`).
   - Untuk style ✦, foto yang menjadi referensi dikirim ke layanan generator.
   - Style non-✦ memproses foto secara lokal.
8. **Lingkungan cloud sesi ini** (hasil cek sebelumnya):
   - ffmpeg 6.1.1;
   - tanpa GPU;
   - jaringan terbatas: npm, PyPI, GitHub, `*.googleapis.com` diizinkan; huggingface.co dan layanan Microsoft TTS kemungkinan perlu diizinkan;
   - tanpa Codex CLI.

   **Disarankan produksi pertama di komputer Anda sendiri.**

---

## 6. Workflow: dari foto sampai film final

Workflow mengikuti `AGENTS.md` (Workflow 1–6) dan `DIRECTOR.md`, dikonkretkan untuk Woodcut Print. Mode clone: folder proyek `films/<nama>/`.

| # | Tahap | Pelaku | Masukan | Perintah/aksi (dari repo) | Keluaran | Gate |
|---|---|---|---|---|---|---|
| 0 | Siapkan mesin | Anda | — | Instal Node 20+, ffmpeg 7+, Python 3.11–3.13 / uv | — | `setup.sh` tidak melaporkan "missing" |
| 1 | Instal paket | agen | — | `sh plugin/skills/lemo-opuscar/scripts/setup.sh` lalu `… deps` (latar belakang); `… deps voice` jika ada narasi | `node_modules/`, `.venv/` | `packages: core ✓` |
| 2 | Unggah foto | Anda | 5–7 foto + catatan per foto | Taruh di satu folder, misalnya `films/<nama>/photos/`. Tidak ada format atau perintah khusus. | Folder foto | Anda menyatakan punya hak |
| 3 | Permintaan | Anda | Satu kalimat | Contoh: *"Buat film 40 detik bergaya Woodcut Print tentang perjalanan hidup saya, tokoh utamanya saya sendiri dari foto di films/<nama>/photos/. Bahasa Indonesia. Saya ingin storyboard dulu."* | — | — |
| 4 | Brief (satu kali tanya) | agen ↔ Anda | Fakta, material, bahasa, storyboard, kekurangan mesin | `AGENTS.md` Workflow 1 | Ringkasan brief | Tidak ada pertanyaan lanjutan |
| 5 | Treatment | agen | Brief + `STYLE.md` | `TREATMENT.md`: 3 struktur, logline, benchmark, shot list, beat sheet, cue map, tabel suara, desain subtitle. Demo dibaca **sesudahnya**. | `TREATMENT.md` | — |
| 6 | **Uji rupa pada foto Anda** | agen | 1–2 foto | Salin folder engine woodcut (`styles/woodcut/demo/engine/`: `index.js`, `filter.js`, `hatch.js`, `knife.js`, `print.js`) ke folder proyek; `woodcutFilter(img, {rect, sp, black, white, gamma, reveal})`; `node core/render/still.mjs films/<nama> <t…>` | 2–3 style frame JPEG | **Go/no-go:** wajah masih dikenali? Jika tidak, ganti ke Archive Light Table. |
| 7 | Storyboard (disarankan untuk percobaan pertama) | agen → Anda | — | 6–9 shot, `core/render/sheet.py` | `sheet.jpg` | **Berhenti menunggu persetujuan Anda** |
| 8 | Suara | agen / Anda | Naskah atau rekaman Anda | Rekaman sendiri → transkripsi faster-whisper; **atau** `tts_zh.py lines.json out/ --voice <suara id-ID>` (belum diuji) → `asr_check.py lines.json out/ --lang id` | `<id>.wav`, `words.json` | Semua baris lolos atau didengar manual |
| 9 | Skor musik | agen | Cue map | `sampler.py` (`--need mix.py` untuk mengunduh pustaka lebih dulu), sintesis numpy | stem | `cuecheck`: sinkron ±0 ms |
| 10 | Animasi | agen | Foto + treatment | `index.html` dengan `render(t)`, `DUR`, `READY`, `EV`, `TEXTS`; transisi kertas; kamera | halaman film | `still.mjs --range`, `readcheck.mjs` |
| 11 | Mix + render | agen | — | `events.mjs` → `video.mjs --fps 24 --workers 3` → `mix.py` → `mux.sh … 24 <grain>` | `<nama>.mp4` | −14 LUFS, tidak ada frame hitam |
| 12 | Self-check | agen | — | Contact sheet, strip 0,2 s, `ebur128`, `blackdetect`, Whisper ulang, bandingkan dengan demo (≥ 4/6 berbeda) | Satu putaran perbaikan | — |
| 13 | Serah terima | agen → Anda | — | — | `<nama>.mp4`, `poster.jpg`, `subtitles_id.srt`, `TREATMENT.md`, `CREDITS`, source + `build.sh` | — |

---

## 7. Style terbaik untuk percobaan produksi pertama

### Pilihan: Woodcut Print

1. **Paling dekat dengan tujuan Anda.** `STYLE.md`-nya sendiri menyebut "*a portrait of a real person drawn from a photo*", dan struktur "*a life in seven plates*" menjadikan Anda tokoh di setiap pelat.
2. **Wajah konsisten secara alami.** Setiap pelat berasal dari foto Anda sendiri; tidak ada generator yang bisa "mengubah wajah".
3. **Ketergantungan paling sedikit.** Tanpa Codex, tanpa model matting, tanpa paket tambahan ("*imports only `/core/lib.js`*"). Pemrosesan foto lokal.
4. **Terlihat sinematik.** Pengukiran *live*, transisi cetak kertas, palet suara (senar rendah, perkusi kayu, timpani, keheningan sebagai alat), dan caption letterpress yang tidak menutupi gambar.
5. **Risikonya bisa diuji murah.** `woodcutFilter` sudah teruji pada satu foto potret CC0 (`stills/frame_filter.jpg`), tetapi belum pada foto Anda, jadi tahap 6 (style frame pada 1–2 foto) menjadi gate sebelum token dan waktu terpakai untuk produksi penuh.

**Spesifikasi uji yang disarankan** *(turunan)*:

- 30–45 detik, 5–7 foto, satu tokoh (Anda);
- tanpa narasi atau dengan narasi pendek;
- subtitle bahasa Indonesia;
- storyboard **ya**.

Tanpa narasi, risiko TTS dan ASR bahasa Indonesia hilang sepenuhnya. Tahap suara bisa ditambahkan pada percobaan kedua.

### Cadangan: Archive Light Table

Pilih ini jika uji Woodcut membuat wajah kurang dikenali, atau Anda ingin foto tampil apa adanya. Kekurangannya:

- perlu masker per foto untuk efek kedalaman;
- style ini "menyatakan fakta", jadi butuh `FACTS.md`: tanggal dan tempat setiap foto dari Anda.

### Untuk tahap berikutnya: Manga Panels ✦

Pilih ini jika Anda menginginkan tokoh yang berakting. Syaratnya Codex CLI atau alat gambar lain, kesiapan menerima kemiripan yang tidak dijamin, dan kesediaan mengirim foto ke layanan generator.

---

## 8. Daftar persiapan sebelum produksi

### A. Materi (dari Anda)

- [ ] **5–7 foto** dengan Anda sebagai subjek. Variasikan jarak (close-up wajah, setengah badan, seluruh badan dengan latar) dan momen (urutan waktu cocok untuk "a life in plates").
- [ ] **Kualitas foto** *(turunan)*: sisi panjang minimal ±1280 px (lihat §5.3 butir 2); wajah terang dengan kontras jelas, karena filter memakai luminans; hindari foto sangat gelap atau buram.
- [ ] **Hak dan izin.** Foto milik Anda; izin dari orang lain yang tampak di foto.
- [ ] **Catatan per foto**: tahun, tempat, peristiwa singkat (untuk cerita dan caption).
- [ ] **Keputusan suara**: tanpa narasi (disarankan untuk uji pertama), rekaman suara Anda sendiri (WAV), atau TTS edge-tts bahasa Indonesia (eksperimen, online).
- [ ] **Musik**: skor orisinal dari agen (default), atau musik Anda sendiri beserta haknya.
- [ ] **Bahasa subtitle**: Indonesia (satu bahasa: baris tunggal, `DIRECTOR.md §1`).
- [ ] **Durasi dan rasio**: 30–45 detik, 1920×1080 (atau vertikal `--size 1080x1920`).

### B. Mesin (lokal disarankan)

- [ ] Node.js 20+
- [ ] ffmpeg **7+** (Linux: *static build*; Ubuntu 24.04 bawaan 6.1 terlalu lama)
- [ ] Python 3.11–3.13, atau `uv`
- [ ] git
- [ ] GPU dengan WebGL2 (Mac Apple silicon sudah teruji oleh pembuat repo)
- [ ] Ruang disk kosong ±3 GB *(turunan dari §3 + ruang pembongkaran)*
- [ ] Koneksi ke npm, PyPI, GitHub Releases, Hugging Face (dan Microsoft jika memakai edge-tts)
- [ ] Claude Code dengan `/effort high`
- [ ] Clone repo (`films/` sudah di-*ignore* git) atau instal plugin

### C. Jika ingin tetap di cloud (sesi ini)

- [ ] ffmpeg 7+ harus dipasang (host *static build* tidak ada di daftar jaringan yang diizinkan)
- [ ] Render dengan `LEMO_ANGLE=swiftshader` (lambat)
- [ ] Izinkan host tambahan seperlunya (huggingface.co; layanan TTS Microsoft)
- [ ] Hasil harus di-commit/di-push sebelum sesi berakhir. Akses push ke fork ini saat ini **belum ada**.

### D. Keputusan yang perlu Anda ambil

1. Lokal atau cloud?
2. Woodcut Print sebagai uji pertama: setuju?
3. Dengan atau tanpa narasi pada uji pertama?
4. Topik dan judul kerja film.

---

*Sumber utama:*

- `AGENTS.md`, `DIRECTOR.md`, `TECHNIQUE.md`, `core/README.md`, `MY-STYLES.md`
- `core/image/gen_image.py`, `core/tts/tts_zh.py`, `core/tts/asr_check.py`
- `styles/{woodcut,archive-lighttable,silent-film,newsreel,manga-panels,text-flash-cuts,comic-history,double-exposure,kino-montage,briefing-board,vintage-collage,impasto}/STYLE.md` beserta `DEMO.md`/kode demo terkait
