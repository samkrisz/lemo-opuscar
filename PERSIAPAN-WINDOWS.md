# Persiapan Produksi Lokal di Windows: Woodcut Print dengan Foto Pribadi

*20 Desember 2026 · repo `samkrisz/lemo-opuscar` (commit dasar `439b98a`) · lanjutan dari `RENCANA-IMPLEMENTASI.md`*

Panduan ini bertahap. **Setiap tahap punya indikator lulus.** Jangan lanjut ke tahap berikutnya sebelum tahap sebelumnya lulus. Produksi penuh baru dimulai setelah **Tahap 6 (gerbang keputusan)** dinyatakan lulus.

**Asal informasi:**

- Bagian bertanda 📘 berasal dari repo; file sumbernya disebut.
- Bagian bertanda ⚠️ adalah pengetahuan umum Windows di luar repo. Cek ulang di situs resminya.
- Semua perintah **belum diuji di Windows**. Satu-satunya yang sudah diuji, di Linux tanpa GPU, adalah logika pengecekan WebGL2 di Tahap 4.5.

**Aturan yang dipegang:** tidak ada perubahan kode sumber. Semua uji memakai alat dan mode uji yang sudah ada di repo, dan semua hasil uji ditulis ke `films/` (di-*ignore* git, jadi foto Anda tidak ikut ter-push).

---

## Bagian A. Daftar dependensi

### A.1 Harus diinstal manual oleh Anda

📘 `TECHNIQUE.md §1`: "*System tools, which the user installs*"; `SKILL.md`: "*don't install system software yourself*".

| # | Software | Versi | Kenapa | Kapan dibutuhkan |
|---|---|---|---|---|
| 1 | **Git for Windows** (termasuk **Git Bash**, `curl`, `tar`) | terbaru | 📘 "*On Windows, Git Bash (part of Git for Windows) works: run the same `sh` commands there*" (`TECHNIQUE.md §1`). Semua skrip repo adalah `sh`. | Sejak awal |
| 2 | **Node.js** | **20+** (LTS) | 📘 `package.json` → `engines.node >=20` | Sejak awal |
| 3 | **Python** | **3.11–3.13** (disarankan 3.12) | 📘 `setup.sh` mencari 3.11+; `kokoro-onnx` (tier voice) butuh < 3.14 | Tahap 3 (venv core) |
| 4 | **FFmpeg + FFprobe** | **7+** | 📘 "*6.x under-reports audio length through loudnorm, and mux.sh then rejects the file*". `video.mjs` memakai `libx264`; `mux.sh` memakai `aac`, `loudnorm`, `alimiter`, `ebur128`, `noise`, dan `ffprobe` | Tahap 4 (uji encode) |
| 5 | **Driver GPU** terbaru (NVIDIA/AMD/Intel) | — | 📘 "*3D and shader-heavy styles want a GPU*"; Woodcut memakai WebGL2 (`engine/print.js`) | Tahap 4 |
| 6 | *(opsional)* **uv** | terbaru | 📘 `setup.sh` memakainya jika ada (bisa mengambil Python sendiri) | Alternatif untuk Python |

**Tidak dibutuhkan** untuk Woodcut Print: Codex CLI dan generator gambar (Woodcut bukan style ✦), API key apa pun, generator video.

### A.2 Diinstal otomatis oleh skrip repo (Anda cukup menjalankan perintahnya)

| Komponen | Perintah | Ukuran 📘 | Untuk Woodcut |
|---|---|---|---|
| `playwright-core` ^1.63, `three` ^0.170 (npm) | `setup.sh deps` | ±350 MB (seluruh tier core) | **Wajib** |
| Chromium headless-shell (perender) | `setup.sh deps` (via `playwright-core/cli.js install chromium-headless-shell`) | termasuk di atas | **Wajib** |
| `.venv` Python core: numpy, scipy, soundfile, soxr, pillow, fonttools | `setup.sh deps` | termasuk di atas | **Wajib** (mix, contact sheet, subtitle) |
| Font IM Fell English (OFL), 3 file `.ttf` | `sh styles/woodcut/demo/tools/fonts.sh` (dari `raw.githubusercontent.com/google/fonts`, commit terkunci) ke `styles/woodcut/demo/fonts/`. File `.ttf` di sana di-*ignore* git, jadi tidak mengubah file yang dilacak | ±0,6 MB | **Wajib**, juga untuk semua mode uji: 📘 `main.js` baris 4 menunggu `document.fonts.load` sebelum `?test=` dijalankan |
| Tier voice: kokoro-onnx, edge-tts, faster-whisper + model Kokoro | `setup.sh deps voice` | ±0,55 GB + Whisper (±480 MB untuk model `small`, multibahasa) | Hanya jika ada narasi |
| Tier music: numba | `setup.sh deps music` | ±140 MB | Hanya jika skor memakai `pluck.py` |
| Pustaka sampel instrumen | diunduh otomatis oleh `core/audio/sampler.py` saat skor dirender | 70–400 MB per pustaka | Saat produksi (skor) |

### A.3 Akses jaringan yang dibutuhkan

GitHub dan `raw.githubusercontent.com`, `registry.npmjs.org`, server unduhan browser Playwright ⚠️, PyPI. Untuk tahap produksi nanti juga GitHub Releases (sampel, model Kokoro) dan `huggingface.co` (model Whisper; 📘 `HF_ENDPOINT` untuk mirror).

### A.4 Ruang disk

⚠️ *Turunan:*

- untuk tahap uji (sampai Tahap 6): ±0,5 GB;
- untuk produksi dengan narasi dan musik: ±2–3 GB.

---

## Bagian B. Aturan penting di Windows

1. **Jalankan semua perintah di Git Bash**, bukan PowerShell atau CMD.
   - 📘 `setup.sh` membuat *shim* `.venv/bin/python` (skrip `sh` yang memaksa UTF-8) yang dipanggil oleh semua tool.
   - Shim itu hanya berjalan di Git Bash.
2. **Taruh repo di jalur pendek tanpa spasi**, misalnya `C:\lemo\lemo-opuscar`.
   - 📘 Kokoro (TTS) butuh jalur library < 160 byte.
   - 📘 `SKILL.md`: hindari `#` dan `?` di jalur.
3. **Nama file foto** hanya boleh huruf kecil, angka, dan tanda hubung, misalnya `foto1.jpg`.
4. **Format foto: JPG atau PNG.** ⚠️ Chromium tidak membaca HEIC (format default iPhone), jadi konversi dulu ke JPG.
5. **Jangan jalankan dua `setup.sh deps` bersamaan.** 📘 Ada kunci `.lemo-deps.lock`, jadi yang kedua akan menunggu.

---

## Bagian C. Tahapan

### Tahap 1. Instal software manual

⚠️ Cara instal di bawah memakai `winget` (Windows 10/11). Unduhan manual dari situs resminya juga boleh. Jalankan di **PowerShell sebagai pengguna biasa**:

```powershell
winget install --id Git.Git -e
winget install --id OpenJS.NodeJS.LTS -e
winget install --id Python.Python.3.12 -e
winget install --id Gyan.FFmpeg -e
```

⚠️ Catatan:

- ID paket `winget` bisa berubah; cari dengan `winget search <nama>`.
- **Versi FFmpeg dari winget harus dicek** (Tahap 1, indikator 1.4). Jika di bawah 7, unduh *release build* 7.x dari situs resmi FFmpeg (bagian Windows builds) dan tambahkan folder `bin`-nya ke `PATH`.
- Setelah Python terinstal, matikan *App execution aliases* untuk `python.exe` dan `python3.exe`. Lokasinya di **Settings → Apps → Advanced app settings → App execution aliases**. Kalau tidak dimatikan, Windows bisa membuka Microsoft Store, bukan Python.
- Tutup lalu buka lagi Git Bash setelah instalasi, supaya `PATH` diperbarui.

**Indikator lulus.** Buka **Git Bash**, jalankan satu per satu:

| # | Perintah | Lulus jika |
|---|---|---|
| 1.1 | `git --version` | Menampilkan versi |
| 1.2 | `node -v` | `v20.x` atau lebih tinggi |
| 1.3 | `python --version` (atau `py -3.12 --version`) | `Python 3.11.x`–`3.13.x` |
| 1.4 | `ffmpeg -version \| head -1` | `ffmpeg version 7.` atau lebih tinggi |
| 1.5 | `ffprobe -version \| head -1` | Menampilkan versi yang sama |
| 1.6 | `curl --version \| head -1` dan `tar --version \| head -1` | Keduanya menampilkan versi (bawaan Git Bash) |

### Tahap 2. Ambil repo

Jalankan di **Git Bash**:

```bash
mkdir -p /c/lemo && cd /c/lemo
```

```bash
git clone https://github.com/samkrisz/lemo-opuscar.git
```

```bash
cd /c/lemo/lemo-opuscar && git log -1 --oneline
```

Opsional, untuk ikut mengambil dokumen analisis (laporan, rencana, panduan ini):

```bash
git fetch origin claude/laporan-analisis && git checkout claude/laporan-analisis
```

**Indikator lulus:**

- 2.1: `git log` menampilkan `439b98a`, atau commit yang lebih baru di `main`, atau `a7b6e07`/lebih baru jika memakai branch laporan.
- 2.2: File `AGENTS.md` dan folder `core/render/` ada.

### Tahap 3. Cek sistem dan instal paket inti

Dari folder repo, di **Git Bash**:

```bash
sh plugin/skills/lemo-opuscar/scripts/setup.sh
```

**Indikator 3.1:** tidak ada baris `! missing:`; baris terakhir `LIB=/c/lemo/lemo-opuscar`. Baris `! packages not installed yet` masih wajar di tahap ini.

Jika muncul `! missing: …`, kembali ke Tahap 1 untuk tool yang disebut.

```bash
sh plugin/skills/lemo-opuscar/scripts/setup.sh deps
```

Prosesnya beberapa menit; ±350 MB diunduh.

**Indikator 3.2:** tidak ada baris `✗`, dan di bagian akhir muncul:

```
packages: core ✓ · voice ✗ · music ✗  (when a film needs them: sh setup.sh deps voice music)
LIB=/c/lemo/lemo-opuscar
```

`voice ✗` dan `music ✗` **wajar**; keduanya belum dibutuhkan untuk uji.

### Tahap 4. Pemeriksaan komponen

Semua perintah dijalankan dari folder repo di Git Bash. Hasil uji ditulis ke `films/_cek/`.

```bash
mkdir -p films/_cek
```

#### 4.1 Node.js dan paket npm

```bash
node -e 'const v = p => JSON.parse(require("fs").readFileSync("node_modules/" + p + "/package.json")).version; console.log(process.version, v("playwright-core"), v("three"))'
```

**Lulus:** tiga angka versi tercetak: Node ≥ 20, `1.63` atau lebih, dan `0.170.x`.

#### 4.2 Python (venv library)

```bash
.venv/bin/python -c 'import sys, numpy, scipy, soundfile, soxr, PIL; print(sys.version.split()[0], "core OK")'
```

**Lulus:** `3.1x.y core OK`.

**Jika gagal:**

- `No such file` → jalankan ulang `setup.sh deps`; 📘 `win_shim` membuat `.venv/bin/python`.
- `ModuleNotFoundError` → jalankan ulang `setup.sh deps`.

#### 4.3 FFmpeg: codec dan filter yang dipakai repo

```bash
ffmpeg -hide_banner -encoders | awk '{print $2}' | grep -xE 'libx264|aac' | sort | tr '\n' ' '; echo; ffmpeg -hide_banner -filters | awk '{print $2}' | grep -xE 'loudnorm|alimiter|ebur128|noise|setparams|apad|aresample|volume' | sort | tr '\n' ' '; echo
```

**Lulus:** tepat dua baris:

```
aac libx264
alimiter apad aresample ebur128 loudnorm noise setparams volume
```

*(Koreksi: versi awal panduan ini memakai `grep -w … | wc -l` dengan target 8. Cara itu salah, karena kata seperti `noise` dan `volume` juga muncul di deskripsi filter lain; hasilnya 19, bukan 8. Perintah di atas mencocokkan **nama** encoder dan filter saja, dan sudah diuji.)*

**Jika gagal:** build FFmpeg Anda tidak lengkap. Pakai build "full"/"essentials" yang menyertakan `libx264`.

#### 4.4 Chromium headless bisa dijalankan

```bash
node --input-type=module -e '
import { chromium } from "playwright-core";
import { EXE, ARGS } from "./core/render/browser.mjs";
const b = await chromium.launch({ executablePath: EXE, args: ARGS });
console.log("Chromium OK", b.version()); await b.close();'
```

**Lulus:** `Chromium OK <versi>`.

**Jika gagal** dengan "*Executable doesn't exist*", jalankan:

```bash
node node_modules/playwright-core/cli.js install chromium-headless-shell
```

Jangan pakai `npx playwright install` (📘 `page.mjs`: itu memasang browser versi lain).

#### 4.5 WebGL2 dan GPU

Logika perintah ini sudah diuji di Linux.

```bash
node --input-type=module -e '
import { chromium } from "playwright-core";
import { EXE, ARGS } from "./core/render/browser.mjs";
const b = await chromium.launch({ executablePath: EXE, args: ARGS });
const p = await b.newPage();
const r = await p.evaluate(() => { const c = document.createElement("canvas"); const g = c.getContext("webgl2");
  if (!g) return { webgl2: false };
  const e = g.getExtension("WEBGL_debug_renderer_info");
  return { webgl2: true, renderer: e ? g.getParameter(e.UNMASKED_RENDERER_WEBGL) : g.getParameter(g.RENDERER), maxTexture: g.getParameter(g.MAX_TEXTURE_SIZE) }; });
console.log(JSON.stringify(r)); await b.close();'
```

**Lulus:**

- `"webgl2":true`;
- `renderer` menyebut GPU Anda, misalnya `ANGLE (NVIDIA …, Direct3D11 …)` atau `ANGLE (Intel(R) … Direct3D11 …)`;
- `maxTexture` ≥ 8192.

**Lulus bersyarat:** `renderer` berisi `SwiftShader`, `llvmpipe`, `software`, atau `Microsoft Basic Render Driver`. Artinya render jalan di CPU: 📘 hasilnya benar tetapi lambat (`browser.mjs` akan mencetak `[note] WebGL runs on software rendering`). Untuk uji 1 foto ini masih bisa diterima. Untuk produksi, perbaiki dulu:

1. perbarui driver GPU;
2. ⚠️ pada laptop dengan dua GPU, atur *Windows Settings → System → Display → Graphics* agar `chrome-headless-shell.exe` memakai GPU performa tinggi;
3. ⚠️ coba `LEMO_ANGLE=d3d11` di depan perintah render. 📘 `LEMO_ANGLE` meneruskan nilainya ke flag `--use-angle` Chromium; nilai `d3d11` adalah opsi Chromium, tidak tercantum di dokumentasi repo.

**Gagal:** `"webgl2":false`. Woodcut tidak bisa dirender. Coba `LEMO_ANGLE=swiftshader` (📘 render software) untuk memastikan masalahnya di GPU atau driver.

#### 4.6 Uji ujung-ke-ujung engine Woodcut (tanpa foto)

Mode uji bawaan demo `?test=spark` 📘 (`styles/woodcut/DEMO.md`, *Minimal example*) memakai pencetak WebGL2 yang sama dengan film. Hasilnya bisa dibandingkan dengan gambar referensi di repo.

```bash
node core/render/still.mjs styles/woodcut/demo 1.3 --q test=spark --out films/_cek --prefix spark_
```

**Lulus:**

- exit tanpa error;
- file `films/_cek/spark_1.3.jpg` ada;
- isinya **mirip** dengan `styles/woodcut/demo/stills/engine_example.jpg`: cetakan hitam bertekstur, bintang empat sudut oranye-terakota dengan goresan ukiran di tengah, sinar krem yang diukir di sekelilingnya, dan satu goresan krem melengkung di kanan bawah.

**Prasyarat: font demo.** 📘 `main.js` memuat font IM Fell English (`document.fonts.load`) **sebelum** mode `?test=` mana pun dijalankan, dan font tidak disimpan di git. Tanpa font, perintah di atas berhenti dengan `[page] font file missing: …IMFellEnglish.ttf (404)` dan `[pageerror] A network error occurred.`, tanpa menulis gambar. Jalankan dulu sekali:

```bash
sh styles/woodcut/demo/tools/fonts.sh
```

Skrip resmi repo ini (langkah pertama `build.sh`) mengunduh 3 file `.ttf` ke `styles/woodcut/demo/fonts/`. 📘 `.gitignore` mengabaikan `styles/*/demo/fonts/**/*.ttf`, jadi `git status --short` tetap kosong.

Selalu sertakan `--out`. Tanpa itu, 📘 `still.mjs` menulis ke `styles/woodcut/demo/stills/`, dan kita tidak boleh menulis ke `styles/`.

#### 4.7 Uji encode video FFmpeg (tanpa audio)

```bash
node core/render/video.mjs styles/woodcut/demo --q test=spark --fps 24 --workers 1 --out films/_cek/spark.mp4
```

```bash
ffprobe -v error -select_streams v:0 -count_frames -show_entries stream=codec_name,width,height,nb_read_frames -of csv=p=0 films/_cek/spark.mp4
```

**Lulus:**

- `video.mjs` keluar tanpa error;
- `ffprobe` mencetak `h264,1920,1080,24`: 1 detik × 24 fps, karena mode uji menetapkan `DUR = 1`.

**Tahap 4 lulus jika 4.1–4.7 semua lulus.** 4.5 boleh lulus bersyarat.

### Tahap 5. Uji dengan satu foto

Uji ini memakai mode bawaan demo `?test=filter&img=…` 📘 (`styles/woodcut/demo/test.js`). Mode ini menjalankan `woodcutFilter()` pada foto, lalu mencetaknya dengan pencetak WebGL2. Contoh hasil resmi pada foto CC0 ada di `styles/woodcut/demo/stills/frame_filter.jpg`.

Yang perlu diketahui dari kode (📘 `engine/filter.js`, `test.js`):

- Foto di-*cover-fit* ke 1920×1080, jadi **bagian tengah 16:9 yang dipakai**. Foto potret (tegak) akan terpotong atas-bawahnya.
- Filter membaca luminans pada resolusi 1/3 (640×360): **terang = potongan lebar**, dan arah goresan mengikuti bentuk.
- Animasi ukiran berjalan dari `t = 0` sampai `t = 1`: bagian terang diukir lebih dulu.
- Parameter yang bisa diubah lewat URL:

| Parameter | Arti | Default |
|---|---|---|
| `sp` | Jarak goresan (kecil = lebih rapat, lebih detail) | `6` |
| `bk` | Titik hitam | `0.06` |
| `wt` | Titik putih | `0.8` |
| `gm` | Gamma | `1.1` |
| `mode` | `print` (cetakan di kertas) atau `block` (balok kayu) | `print` |

#### 5.1 Siapkan foto

Kriteria foto *(turunan dari cara kerja filter dan contoh resmi)*:

- satu orang (Anda), wajah jelas, lebih baik setengah badan atau close-up;
- lanskap 16:9, atau foto dengan wajah di tengah;
- pencahayaan dari samping dengan kontras jelas; latar gelap atau polos paling baik (seperti contoh resmi);
- JPG atau PNG. Resolusinya cukup selama bagian 16:9 yang terpakai berukuran minimal ±640×360 px, karena 📘 `filter.js` (baris 24–25) membaca foto dalam kisi 640×360. Sebagai contoh, foto WhatsApp 945×1051 sudah cukup. File HEIC harus diubah ke JPG dulu.

```bash
mkdir -p films/uji-foto/out
```

Salin foto Anda ke `films/uji-foto/foto1.jpg`. 📘 `films/` di-*ignore* git, jadi foto tidak akan ikut ter-commit atau ter-push.

**Indikator 5.1:** `ls -la films/uji-foto/foto1.jpg` menampilkan file, dan `git status --short` **tidak** menampilkan `films/`.

#### 5.2 Render tiga titik waktu dengan parameter default

```bash
node core/render/still.mjs styles/woodcut/demo 0.4 0.7 1.0 --q 'test=filter&img=../../../films/uji-foto/foto1.jpg' --out films/uji-foto/out --prefix default_
```

Jalur `img` ditulis **relatif** (`../../../films/…`) terhadap halaman demo `/styles/woodcut/demo/`. Dengan begitu Git Bash tidak mengubah jalur yang diawali `/` menjadi `C:/Program Files/Git/…`.

**Lulus:**

- 3 file: `default_0.4.jpg`, `default_0.7.jpg`, `default_1.0.jpg`;
- tidak ada error dan tidak ada pesan `optional file missing: …foto1.jpg`. Jika jalur atau nama foto salah, gambar gagal dimuat dan tool berhenti dengan error; periksa nama file dan formatnya (JPG/PNG);
- di `default_1.0.jpg` foto Anda tampil sebagai ukiran kayu penuh;
- di `0.4` dan `0.7` ukiran tampak setengah jadi, bagian terang dulu.

#### 5.3 Variasi parameter (4 varian)

```bash
for v in "sp=5" "sp=7" "sp=6&bk=0.12&wt=0.75" "sp=6&gm=0.9"; do
  n=$(echo "$v" | tr '=&.' '__-')
  node core/render/still.mjs styles/woodcut/demo 1.0 --q "test=filter&img=../../../films/uji-foto/foto1.jpg&$v" --out films/uji-foto/out --prefix "v_${n}_"
done
```

```bash
node core/render/still.mjs styles/woodcut/demo 1.0 --q 'test=filter&img=../../../films/uji-foto/foto1.jpg&mode=block' --out films/uji-foto/out --prefix block_
```

**Lulus:** 4 file baru `v_*_1.0.jpg` dan 1 file `block_1.0.jpg`.

#### 5.4 Lembar perbandingan

📘 `core/render/sheet.py`:

```bash
.venv/bin/python core/render/sheet.py films/uji-foto/out/lembar-uji.jpg films/uji-foto/out/default_*.jpg films/uji-foto/out/v_*.jpg films/uji-foto/out/block_1.0.jpg --cols 3 --w 640
```

**Lulus:** `films/uji-foto/out/lembar-uji.jpg` berisi 9 gambar dalam 3 kolom.

#### 5.5 Klip ukiran 1 detik (opsional)

```bash
node core/render/video.mjs styles/woodcut/demo --q 'test=filter&img=../../../films/uji-foto/foto1.jpg' --fps 24 --workers 1 --out films/uji-foto/out/ukir.mp4
```

**Lulus:** `ukir.mp4` berdurasi 1 detik dan menampilkan wajah Anda "diukir" dari gelap ke penuh. Di film sungguhan, kecepatan ukir bisa diatur lebih lambat.

#### 5.6 Catat hasil

Isi tabel ini, lalu kirimkan ke saya bersama `lembar-uji.jpg` jika Anda mau saya menilainya:

| Pertanyaan | Jawaban |
|---|---|
| Waktu render per still (kira-kira) | |
| Renderer dari 4.5 | |
| Varian terbaik | |
| Wajah masih dikenali orang lain? (ya / ragu / tidak) | |
| Bagian yang hilang/rusak (mata, rambut, latar) | |

### Tahap 6. Gerbang keputusan (sebelum produksi)

| Kondisi | Keputusan |
|---|---|
| Tahap 1–4 lulus **dan** di Tahap 5 wajah dikenali pada setidaknya satu varian | ✅ **Siap ke produksi.** Langkah berikutnya: brief → `TREATMENT.md` → style frame → storyboard (📘 `AGENTS.md` Workflow). Tier voice/music dipasang hanya jika film membutuhkannya. |
| Lulus teknis, tetapi wajah tidak dikenali di semua varian | Coba foto lain (kontras lebih kuat, wajah lebih besar). Jika tetap gagal, ganti ke **Archive Light Table**, yang menampilkan foto asli (`RENCANA-IMPLEMENTASI.md §7`). |
| 4.5 hanya lulus bersyarat (render software) | Uji foto tetap sah. Perbaiki GPU sebelum produksi penuh (render 45 detik × 24 fps = 1.080 frame). |
| 4.3 atau 4.7 gagal | Perbaiki FFmpeg. Tanpa itu tidak ada film yang bisa dihasilkan. |

**Produksi penuh tidak dijalankan sebelum baris pertama tabel ini terpenuhi.**

---

## Bagian D. Yang belum perlu (ditunda sampai produksi)

| Item | Perintah | Pemicu |
|---|---|---|
| Narasi (TTS atau verifikasi rekaman Anda) | `setup.sh deps voice` | Treatment memutuskan ada narasi |
| Cek suara bahasa Indonesia | `asr_check.py … --lang id` | Ada narasi bahasa Indonesia (belum teruji) |
| Senar petik | `setup.sh deps music` | Skor memakai `pluck.py` |
| Sampel instrumen | otomatis oleh `sampler.py`, atau `sampler.py --need mix.py` di awal `build.sh` | Skor dirender |
| Font film | Font untuk film Anda sendiri disalin atau diunduh ke `fonts/` di folder proyek film. (Font demo di `styles/woodcut/demo/fonts/` hanya untuk menjalankan demo dan mode ujinya, lihat 4.6.) | Caption dan judul film |
| Model matting | — | Tidak dibutuhkan Woodcut |
