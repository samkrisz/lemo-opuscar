# Laporan Analisis Repository `samkrisz/lemo-opuscar`

*Tanggal analisis: 20 Desember 2026 · Commit yang dianalisis: `439b98a` (cabang `main`)*

Laporan ini dibuat murni dari membaca isi repository. Selama analisis tidak ada kode yang diubah dan tidak ada yang diinstal. Kalau sebuah fitur tidak ditemukan di kode atau dokumentasi, laporan ini menyebutnya **tidak tersedia**.

---

## 0. Ringkasan inti (baca ini dulu)

1. **Ini bukan aplikasi "masukkan foto → keluar film".** Lemo-Opuscar adalah **perpustakaan gaya film untuk agen AI coding**. Agen yang dirancang untuknya adalah Claude Code, dengan effort `high`. Isinya ada tiga:
   - 99 *style prompt* (`styles/<slug>/STYLE.md`), masing-masing dengan film demo yang seluruhnya dibuat dengan kode;
   - tiga panduan kerja untuk agen (`AGENTS.md`, `DIRECTOR.md`, `TECHNIQUE.md`);
   - toolkit bersama di `core/` untuk render frame, suara (TTS), musik, efek suara, mixing, dan subtitle.
2. **Filmnya ditulis ulang oleh agen untuk setiap permintaan.** Tidak ada perintah tunggal yang langsung menghasilkan film. Agen menulis halaman web (canvas/WebGL/three.js) dengan fungsi `render(t)`. Halaman itu dirender frame demi frame oleh Chromium headless, lalu digabung dengan audio lewat ffmpeg.
3. **Tidak ada video generation dan tidak ada stock footage.** Gambar digambar dengan kode. Pengecualiannya tiga style bertanda ✦, yang memakai generator gambar milik pengguna (Codex CLI atau alat lain).
4. **Foto pribadi bisa dipakai sebagai "material milik pengguna"**, tetapi tidak ada konverter foto→film umum di `core/`. Cara foto dipakai sepenuhnya bergantung pada style yang dipilih (lihat §8).
5. **Repo `samkrisz/lemo-opuscar` saat ini identik dengan upstream** `lemomo-ai/lemo-opuscar`: HEAD keduanya sama, `439b98a`. Catatan penting: `setup.sh` dalam *skill mode* meng-clone **upstream** (`lemomo-ai`), bukan fork ini, kecuali variabel `LEMO_OPUSCAR_REPO` diatur.

---

## 1. Struktur direktori

Repo berisi ±3.950 file. Struktur tingkat atasnya:

```
lemo-opuscar/
├── AGENTS.md            ← titik masuk agen (CLAUDE.md hanya berisi "@AGENTS.md")
├── DIRECTOR.md          ← metode penyutradaraan: cerita, suara, ritme, kamera, cek, pengiriman
├── TECHNIQUE.md         ← metode teknis: render, suara, musik, mix
├── MY-STYLES.md         ← membuat/mengubah style milik sendiri (~/lemo-my-styles/)
├── MAINTAINING.md       ← khusus pemilik repo: menambah style, situs, rilis
├── README.md / README.zh-CN.md
├── LICENSE, LICENSES/, REUSE.toml   ← lisensi per file
├── package.json, package-lock.json  ← dependensi Node
├── requirements*.txt                ← dependensi Python per "tier"
├── .claude-plugin/marketplace.json  ← marketplace "lemolab"
├── plugin/
│   ├── .claude-plugin/plugin.json
│   └── skills/lemo-opuscar/
│       ├── SKILL.md                 ← definisi skill Claude Code
│       └── scripts/setup.sh         ← clone/update library, cek tool, instal paket
├── core/                ← toolkit bersama (jangan diedit untuk film pengguna)
│   ├── lib.js           ← random ber-seed, easing, interpolasi, noise
│   ├── render/          ← still.mjs, video.mjs, events.mjs, readcheck.mjs, serve.mjs, browser.mjs,
│   │                      slot.mjs, page.mjs, mux.sh, sheet.py, srt.py
│   ├── tts/             ← tts.py (Kokoro, offline), tts_zh.py (edge-tts, online), asr_check.py (Whisper)
│   ├── audio/           ← sampler.py (instrumen sampel), pluck.py (senar petik), sfx.py (foley prosedural)
│   ├── image/gen_image.py ← pembungkus Codex CLI untuk style ✦
│   ├── three/post.js    ← post-processing three.js (DOF, GTAO, bloom, grade)
│   ├── post/crt.js      ← pass CRT/VHS WebGL2
│   ├── fonts/           ← beberapa font OFL (subset)
│   └── assets/polyhaven/← model & tekstur CC0
├── styles/
│   ├── README.md        ← indeks 99 style (dihasilkan otomatis dari style.json)
│   ├── _template/       ← templat STYLE.md, DEMO.md, style.json
│   └── <slug>/          ← 99 folder style:
│       ├── style.json   ← metadata (nama EN/中文, kategori, judul demo, durasi, kegunaan, needs)
│       ├── STYLE.md     ← "style prompt": aturan tetap gaya (10–30 KB per file)
│       ├── DEMO.md      ← cara demo dibuat (cerita, shot, skor, catatan build)
│       ├── poster.jpg
│       └── demo/        ← kode sumber film demo (index.html, film.js, timeline.js, mix.py, build.sh, CREDITS, tools/…)
├── tools/               ← skrip maintainer + fetch.sh (unduh aset besar dari GitHub Releases)
├── styleboard/          ← generator situs galeri (GitHub Pages) & data katalog — khusus maintainer
├── docs/                ← gambar README/sosial
└── .github/workflows/pages.yml ← build situs galeri
```

Yang **tidak ada di git** (diunduh terpisah atau dibuat saat build):

- file `.mp4` film demo (ada di GitHub Releases);
- model TTS (`core/tts/*.onnx`, `*.bin`);
- HDRI;
- pustaka sampel instrumen;
- `node_modules/` dan `.venv/`;
- font milik demo (diunduh oleh `demo/tools/fonts.sh`).

Folder `films/` di-*ignore* git. Di folder itulah film pengguna dibuat (mode clone).

---

## 2. Seluruh 99 film styles

Ada 99 style dalam 15 kategori, dikelompokkan menurut *rupa gambarnya*. Data tabel di bawah diambil langsung dari `styles/*/style.json`. Dari 100 file `style.json`, satu adalah templat (`_template`) dan tidak dihitung.

Setiap style punya struktur dokumen yang sama. `STYLE.md` berisi 11 bagian bernomor tetap:

1. Essence, and what it is not
2. Materials & rendering
3. Colour logic
4. Type & subtitles
5. Motion quality
6. Camera grammar
7. Sound palette
8. Native moves
9. Pitfalls of the medium
10. Engine
11. Variation space

Beberapa style Edit & Documentary memberi nomor atau membagi bagiannya sedikit berbeda.

**Keterangan kolom Catatan:**

- **✦** = `"needs": ["image-generation"]`. Style ini tidak bisa dimulai tanpa generator gambar milik pengguna.
- **footage.py** = style punya alat pencarian dan unduhan material nyata: Internet Archive, Wikimedia Commons, NASA, dan URL langsung dengan pencatatan lisensi.
- **kontribusi** = style dari kontributor luar.

#### Instruments & Evidence · 仪器实证 (8)

| # | Style (EN · 中文) | Folder | Demo | Durasi | Cocok untuk | Catatan |
|---|---|---|---|---|---|---|
| 86 | Satellite Briefing · 卫星简报 | `satellite-briefing` | *The Map Still Says Sea* | 38 s | Climate; News explainers; Geography |  |
| 87 | Engineering Briefing Board · 工程简报板 | `briefing-board` | *The Ship Decides* | 40 s | Engineering; Option comparisons; Briefings |  |
| 88 | LiDAR Survey · 点云测绘 | `lidar-survey` | *The Fields Under the Forest* | 40 s | Heritage; Environment; Site surveys |  |
| 89 | Under the Microscope · 显微镜下 | `microscope` | *Measured Blue* | 40 s | Biomedicine; Materials science; Skincare science |  |
| 90 | Archive Light Table · 档案看片台 | `archive-lighttable` | *Two Seconds Short* | 40 s | Brand history; Archive stories; Museums |  |
| 91 | Security X-ray · 安检 X 光 | `security-xray` | *Night Shift at Lane 3* | 52 s | Airport and customs screening; Parcel and cargo inspection; Product internals |  |
| 92 | Radar Sweep Documentary · 雷达扫描纪录片 | `dark-documentary` | *Catching the Moon* | 52 s | History of science and engineering; Archaeology, sites and reconstructions; Astronomy, deep space and survey |  |
| 93 | Thermal Camera · 热成像 | `thermal-camera` | *A Building on a Winter Night* | 49 s | Building and energy inspection; Wildlife at night; Machines and electrics |  |

#### Graphic & Type · 平面排版 (8)

| # | Style (EN · 中文) | Folder | Demo | Durasi | Cocok untuk | Catatan |
|---|---|---|---|---|---|---|
| 36 | Swiss Motion Graphics · 瑞士动态排版 | `swiss-motion` | *Five Rules for a Poster* | 44 s | Brand identity; Events; Design education |  |
| 37 | 60s Spy Title Sequence · 60s 间谍片头 | `spy-titles` | *The Velvet Cipher* | 44 s | Title sequences; Event openers; Trailers |  |
| 38 | Art Deco · 装饰艺术 | `art-deco` | *Midnight at the Starlight Hotel* | 58 s | Luxury & hospitality; Galas; Invitations |  |
| 39 | Pictogram Motion · 象形运动图形 | `pictogram-motion` | *Left Behind* | 50 s | Public services and city stories; Brand and event identity films; Explainers told through signs and objects |  |
| 40 | Bauhaus Shapes · 包豪斯几何 | `bauhaus-shapes` | *COMPOUND* | 52 s | Finance and economics explainers; Mechanisms and principles; Titles and chapter cards |  |
| 41 | Scale Zoom Explainer · 扁平尺度漫游 | `flat-space-explainer` | *The Long Way Down* | 52 s | Science explainers; Scale and size; Classroom |  |
| 42 | Text Flash Cuts · 文字闪切 | `text-flash-cuts` | *Behind You* | 46 s | Suspense & drama trailers; Title sequences; Manifesto films | ✦ butuh generator gambar |
| 43 | Silhouette Rhythm · 剪影律动 | `silhouette-rhythm` | *Half a Beat* | 49 s | Music videos; Sports and team films; Nature and festival openers |  |

#### Film & Tape · 胶片录像 (5)

| # | Style (EN · 中文) | Folder | Demo | Durasi | Cocok untuk | Catatan |
|---|---|---|---|---|---|---|
| 62 | CRT ASCII Terminal · CRT 字符终端 | `ascii-crt` | *Tranquility.log* | 60 s | Developer tools; Sci-fi; Tech brands |  |
| 63 | 1920s Silent Film · 1920s 默片 | `silent-film` | *The Runaway Loaf* | 54 s | Comedy; Retro brands; Silent storytelling |  |
| 64 | Liminal Found Footage · 后室录像带 | `backrooms` | *Night Shift Orientation* | 60 s | Horror; Mystery & ARG; Game teasers |  |
| 65 | Scratch Film · 胶片直刻 | `scratch-film` | *The Night Climb* | 52 s | Things that happen in the dark; One mark to a whole system; Small adventures told in light and shadow |  |
| 66 | Double Exposure · 双重曝光 | `double-exposure` | *Mountains and Seas* | 50 s | Brand and city films; Documentary and series openings; Music video intros |  |

#### Line Diagrams · 线稿图解 (8)

| # | Style (EN · 中文) | Folder | Demo | Durasi | Cocok untuk | Catatan |
|---|---|---|---|---|---|---|
| 44 | Blueprint · 工程蓝图 | `blueprint` | *Patent Pending: The Cloud Catcher* | 47 s | Engineering; Hardware launches; Tech explainers |  |
| 45 | Isometric Infographic · 等距信息图 | `iso-infographic` | *From Bean to Cup* | 59 s | Process explainers; Supply chains; Annual reports |  |
| 46 | Exploded Teardown · 产品拆解 | `teardown` | *21 Keys, Opened* | 39 s | Hardware launches; Product pages; Spec explainers |  |
| 47 | Line-Art Cutaway · 线稿剖面图解 | `hardcore-info` | *Where Is Your Phone's Antenna?* | 52 s | Hardware explainers; Product engineering; Science education |  |
| 48 | Color-Coded Mechanism · 分色机械图解 | `precise-mechanism` | *Three Systems Keep the Time* | 52 s | How machines work; Product and engineering explainers; Science teaching |  |
| 49 | Instruction Manual Art · 说明书插画 | `instruction-manual` | *Step Ten* | 51 s | Assembly and set-up guides; Safety instructions; Product onboarding |  |
| 50 | Pen Plotter · 笔式绘图仪 | `pen-plotter` | *8848.86* | 50 s | Maps and terrain; Measurements and records; Generative and data drawings |  |
| 51 | Assembly-Line Diagram · 流水线图解 | `assembly-line-diagram` | *The Disassembly Line* | 55 s | How a process works; Biology and medicine; Supply chains and pipelines |  |

#### 3D & Miniature · 立体微缩 (8)

| # | Style (EN · 中文) | Folder | Demo | Durasi | Cocok untuk | Catatan |
|---|---|---|---|---|---|---|
| 78 | Brick Toy · 积木玩具 | `brick-toy` | *Rocket from Spare Parts* | 54 s | Toys & kids; Product builds; Space |  |
| 79 | Paper Pop-up Book · 纸片立体书 | `paper-popup` | *Pip's Paper Adventure* | 133 s | Children's books; Game trailers; Story films |  |
| 80 | Tilt-Shift Miniature · 移轴微缩 | `tilt-shift` | *Toy Town Rush Hour* | 38 s | City promos; Real estate; Transport |  |
| 81 | Low-poly Isometric Island · 低多边形等距 | `lowpoly-island` | *The Island That Grew* | 53 s | Game trailers; World building; Calm content |  |
| 82 | Glass Product Render · 玻璃质感产品 | `glass-product` | *Aura — Hear the Light* | 32 s | Product launches; Consumer tech; Beauty |  |
| 83 | Memphis Diorama · 孟菲斯微缩景观 | `memphis-diorama` | *Four Seasons in Pomelo Town* | 45 s | Web heroes; Ambient loops; Seasons | kontribusi EianLu |
| 84 | Isometric People Scene · 等距小人场景 | `isometric-picture-book` | *Seventy-Two Seats* | 60 s | Everyday rules; Queues; Comparisons |  |
| 85 | Crayon World 3D · 蜡笔立体世界 | `crayon-world` | *The Butterfly* | 64 s | Short stories; Tributes; Journeys | kontribusi 2nd1st |

#### Edit & Documentary · 剪辑纪实 (8)

| # | Style (EN · 中文) | Folder | Demo | Durasi | Cocok untuk | Catatan |
|---|---|---|---|---|---|---|
| 01 | Caption News · 字幕新闻 | `caption-news` | *The Bee Ledger* | 60 s | Social news; Report explainers; Data shorts | footage.py |
| 02 | 1920s Newsreel · 1920s 新闻影片 | `newsreel` | *Knock-Knee Alert* | 55 s | History stories; Fads & eras; Anniversaries | footage.py |
| 03 | Live Countdown Split-screen · 实时倒计时分屏 | `countdown` | *Counting Itself Down* | 60 s | Launches; Countdowns; Live events | footage.py |
| 04 | City Symphony · 城市交响曲 | `city-symphony` | *One Day in New York* | 52 s | City films; Music montages; Openers | footage.py |
| 05 | Visual Investigation · 视觉调查 | `visual-investigation` | *The Hindenburg: Four Minutes, 32 Seconds* | 60 s | Reconstructions; Fact-checks; Incident reports | footage.py |
| 06 | Constructivist Montage · 构成主义蒙太奇 | `kino-montage` | *410 Days* | 60 s | Industry histories; Milestones; Collective effort | footage.py |
| 07 | Sports Telestrator · 体育战术板 | `telestrator` | *Freeze Frame* | 54 s | Sports analysis; Match recaps; Coaching | footage.py |
| 08 | Broadcast News Package · 电视新闻包装 | `news-package` | *The Week in AI* | 54 s | News round-ups; Bulletins; Market updates | footage.py |

#### Cartoons · 卡通动画 (6)

| # | Style (EN · 中文) | Folder | Demo | Durasi | Cocok untuk | Catatan |
|---|---|---|---|---|---|---|
| 52 | 1930s Rubber Hose Cartoon · 1930s 橡皮管卡通 | `rubber-hose` | *Coffee Cup Chase* | 50 s | Food & drink; Retro ads; Kids |  |
| 53 | 80s Cel Anime · 80 年代赛璐璐动画 | `cel-anime-80s` | *City Lights, 1987* | 59 s | Music videos; Game trailers; Nostalgia |  |
| 54 | Sci-Fi Sitcom Toon · 科幻情景喜剧卡通 | `scifi-toon` | *Coffee Run* | 58 s | Comedy; Tech brands; Social shorts |  |
| 55 | Mid-century Cartoon · 50s 扁平卡通 | `midcentury-toon` | *Meet Pip* | 40 s | Set-up guides; Help centres; How-to |  |
| 56 | Comic History Cartoon · 搞笑历史卡通 | `comic-history` | *One Piece of Paper* | 51 s | Territorial changes in history; Light explainers on geopolitics; Market share and turf-war stories | ✦ butuh generator gambar |
| 57 | Manga Panels · 黑白漫画分格 | `manga-panels` | *KOMA ONE: Thirty Frames a Second* | 48 s | Music videos; Product launches; Anime openings | ✦ butuh generator gambar |

#### Sketch & Board · 速写板书 (7)

| # | Style (EN · 中文) | Folder | Demo | Durasi | Cocok untuk | Catatan |
|---|---|---|---|---|---|---|
| 14 | One-line Drawing · 一笔画 | `one-line` | *The Line That Never Lifted* | 48 s | Brand stories; Life milestones; Minimal ads |  |
| 15 | Whiteboard Explainer · 白板讲解 | `whiteboard` | *Einstein in Your Pocket* | 111 s | Explainers; Online courses; Science |  |
| 16 | Chalkboard · 黑板粉笔 | `chalkboard` | *The Story of Chinese Characters* | 49 s | Word origins; Myth-busting; Lessons |  |
| 17 | Sketchnote · 视觉笔记 | `sketchnote` | *How Bees Make Honey* | 51 s | Lecture notes; Science explainers; One-page summaries |  |
| 18 | Stick-figure Explainer · 火柴人讲解 | `stick-explainer` | *Six Hands Away* | 52 s | Science explainers; Networks & social ideas; Data comparisons |  |
| 19 | Tablet Sketch Explainer · 平板速写讲解 | `ipad-sketch` | *From Cherry to Cup* | 51 s | Food & drink explainers; Craft and how-to; Lifestyle science |  |
| 20 | Marker on Paper · 马克笔白纸速写 | `marker-paper` | *How Far Can You See?* | 52 s | Worked problems; Science explainers; Lessons |  |

#### Light & Lines · 发光线条 (5)

| # | Style (EN · 中文) | Folder | Demo | Durasi | Cocok untuk | Catatan |
|---|---|---|---|---|---|---|
| 73 | Circuit Board · 电路板 | `circuit-board` | *Seven Milliseconds* | 60 s | Energy; Supply chains; Devices |  |
| 74 | Firefly Pointillism · 萤火光点 | `firefly-pointillism` | *Shine Back* | 51 s | Picture-book stories; Many becoming one; Night and nature lyric |  |
| 75 | Flow-field Wind Lines · 流场风线 | `flow-field` | *Typhoon Yagi over Qiongzhou* | 52 s | Storms, monsoons and other weather; Ocean currents and river floods; Any flow measured against a threshold |  |
| 76 | Oscilloscope Math · 示波器数学 | `oscilloscope-math` | *The Gibbs Phenomenon* | 51 s | Maths and physics lessons; Signals and electronics; Science explainers |  |
| 77 | Neon Tubes · 霓虹灯管 | `neon-tubes` | *Midnight Snack* | 48 s | Shop openings and mascot stories; Nightlife and city-pop music videos; City and festival night idents |  |

#### Painting & Illustration · 绘画插画 (5)

| # | Style (EN · 中文) | Folder | Demo | Durasi | Cocok untuk | Catatan |
|---|---|---|---|---|---|---|
| 09 | Crayon Picture Book · 蜡笔儿童绘本 | `crayon-book` | *The Moon Can't Sleep* | 52 s | Picture books; Bedtime stories; Kids' learning |  |
| 10 | Watercolor Brush · 水彩笔刷 | `watercolor` | *Follow the Rain* | 114 s | Nature documentary; Travel; Science explainers |  |
| 11 | Impasto Oil Painting · 油画厚涂 | `impasto` | *The Colour of Rain* | 40 s | Music videos; Art & culture; Emotional ads |  |
| 12 | Urban Sketch · Pen & Wash · 钢笔淡彩 | `urban-sketch` | *Where the Wind Went* | 33 s | City & travel; Architecture; Lifestyle brands |  |
| 13 | Colored-Pencil Science Illustration · 彩铅科普插画 | `colored-pencil` | *The Other Half* | 51 s | Natural-science cutaways; Picture-book explainers; Hidden structures and processes |  |

#### Screens & Interfaces · 屏幕界面 (6)

| # | Style (EN · 中文) | Folder | Demo | Durasi | Cocok untuk | Catatan |
|---|---|---|---|---|---|---|
| 67 | Dark Tech Keynote · 暗色科技发布 | `dark-keynote` | *Room to Think* | 42 s | Product launches; SaaS; Keynotes |  |
| 68 | Mascot Screencast · 像素小人录屏 | `living-screencast` | *Clawd Moves In* | 59 s | Product tutorials; Feature launches; Onboarding |  |
| 69 | Sci-fi Hologram HUD · 科幻全息界面 | `hologram-hud` | *Volt · Spec Scan* | 39 s | Spec walkthroughs; Launch videos; Trade shows |  |
| 70 | Tabletop App Flythrough · 桌面卡片穿梭 | `desktop-flythrough` | *Before the Ding* | 60 s | App explainers; Workflows; Products |  |
| 71 | Spreadsheet Film · 表格动画 | `spreadsheet` | *The Hidden Column* | 52 s | Data literacy; Finance & costs; Analytics explainers |  |
| 72 | 1-bit Dither · 1-bit 点阵 | `one-bit-dither` | *The Moon's Fax* | 50 s | History told through a chain of media; Printing, scanning and signals; Night scenes and space |  |

#### Data & Maps · 数据地图 (6)

| # | Style (EN · 中文) | Folder | Demo | Durasi | Cocok untuk | Catatan |
|---|---|---|---|---|---|---|
| 94 | Data Storytelling · 数据叙事 | `dataviz` | *A Hundred Summers* | 50 s | Data journalism; Reports; Climate & science |  |
| 95 | Projection-Mapped Model · 白模投影 | `white-model` | *How a Flattened City Grew Back* | 40 s | Urban planning; Exhibitions; City data |  |
| 96 | Data Physicalization · 数据实物化 | `data-physical` | *Two Spirals* | 39 s | Annual reports; Investor decks; Energy data |  |
| 97 | Transit Map · 地铁线路图 | `transit-map` | *6 Kilometres* | 47 s | Transport; Growth over time; Networks |  |
| 98 | 3D Map Explainer · 立体地图解说 | `map-explainer` | *Strait of Hormuz* | 52 s | News and geopolitics; Energy, trade and shipping; Rivers, borders and terrain |  |
| 99 | Blob Simulation · 小人模拟实验 | `pip-simulation` | *Is Faster Better?* | 52 s | Evolution and natural selection; Game theory and agent-based models; Epidemics, queues and markets |  |

#### Print & Printmaking · 印刷版画 (8)

| # | Style (EN · 中文) | Folder | Demo | Durasi | Cocok untuk | Catatan |
|---|---|---|---|---|---|---|
| 28 | Risograph Print · 孔版印刷 | `risograph` | *Sunday Ride* | 40 s | Indie brands; Zines; Lifestyle |  |
| 29 | Halftone Dossier · 网点档案 | `halftone-dossier` | *Case File: Chubby* | 30 s | Humour; Pet content; Social shorts |  |
| 30 | Woodcut Print · 木刻版画 | `woodcut` | *The Bell Founder* | 58 s | Folk tales; Craft brands; Book trailers |  |
| 31 | Copperplate Engraving · 铜版画 | `engraving` | *The Honeybee, Plate VII* | 40 s | Museum labels; Science explainers; Brand heritage |  |
| 32 | Silkscreen Travel Poster · 丝印旅行海报 | `silkscreen-poster` | *The Long Way Home* | 50 s | Destination guides; Tourism; Event posters |  |
| 33 | Scratchboard Long Take · 刮版画长镜头 | `printed-long-take` | *Thirty-Three Cranes* | 60 s | Journeys; Wildlife; Landscapes |  |
| 34 | Pop Art · 波普艺术 | `pop-art` | *The Same Banana* | 52 s | Everyday-object explainers; Brand and product posters; Small data stories |  |
| 35 | Vintage Engraving Collage · 复古版画拼贴 | `vintage-collage` | *The Inverted Jenny* | 52 s | The history of an object; Magazine-style explainers on ideas and society; Archive and collecting stories |  |

#### Games · 电子游戏 (4)

| # | Style (EN · 中文) | Folder | Demo | Durasi | Cocok untuk | Catatan |
|---|---|---|---|---|---|---|
| 58 | 16-bit Pixel RPG · 16-bit 像素 RPG | `pixel-rpg` | *The Last Save Point* | 54 s | Game trailers; Recaps; Nostalgia |  |
| 59 | 2.5D Pixel Art · 2.5D 像素 | `hd-2d` | *The Lampbearer* | 76 s | Game trailers; Fantasy; Story films |  |
| 60 | Microgame Frenzy · 微游戏快闪 | `microgame` | *Five-Second Astronaut* | 60 s | Game trailers; Onboarding; Social shorts |  |
| 61 | Rhythm Game Show · 节奏综艺 | `game-show` | *Rhythm of AI, 1997 → 2026* | 149 s | Tech timelines; Year in review; Variety shows |  |

#### Traditional Crafts · 传统工艺 (7)

| # | Style (EN · 中文) | Folder | Demo | Durasi | Cocok untuk | Catatan |
|---|---|---|---|---|---|---|
| 21 | Chinese Ink Wash · 中国水墨 | `ink-wash` | *The Swordsman and the River* | 48 s | Wuxia; Cultural brands; Poetry |  |
| 22 | Shadow Puppetry · 皮影戏 | `shadow-puppet` | *Hou Yi Shoots the Suns* | 54 s | Myths & folklore; Heritage; Festivals |  |
| 23 | Ukiyo-e · 浮世绘 | `ukiyoe` | *Toward the Mountain* | 44 s | Travel; Japanese culture; Poetry |  |
| 24 | Red Paper-cut · 红色窗花剪纸 | `papercut-red` | *Nian Comes to Town* | 49 s | Lunar New Year; Festive greetings; Folk tales |  |
| 25 | Paper-cut Lightbox · 纸雕灯影 | `paper-lantern` | *The Last Night Train* | 51 s | Journeys and travel; Farewells and anniversaries; Places and their stories |  |
| 26 | Stained Glass · 彩色玻璃窗 | `stained-glass` | *The Dragon of the East Window* | 56 s | Legends; Heritage; Holiday stories |  |
| 27 | Gilded Illumination · 金箔彩绘 | `gilded-illumination` | *Borrowed Light* | 47 s | Fables and picture-book stories; Holiday and festival shorts; Brand and origin stories |  |


**Ringkasan angka:**

| Hal | Jumlah |
|---|---|
| Style | 99, dalam 15 kategori |
| Style ✦ | 3: Text Flash Cuts, Comic History Cartoon, Manga Panels |
| Style dengan `footage.py` | 8, semuanya kategori Edit & Documentary |
| Style kontribusi luar | 2: Memphis Diorama (EianLu), Crayon World 3D (2nd1st) |
| Durasi demo | 30–149 detik, mayoritas 40–60 detik |

**Beberapa style butuh paket tambahan** di luar tier standar. Contohnya:

- Engineering Briefing Board: `onnxruntime` + model matting BiRefNet ±970 MB;
- Constructivist Montage: segmentasi orang `u2net_human_seg` via onnxruntime;
- LiDAR Survey dan Under the Microscope: pembaca data khusus.

`TECHNIQUE.md §1` menetapkan aturannya: paket seperti ini diinstal agen ke venv atau `node_modules` **di folder proyek**, bukan ke `.venv` library.

---

## 3. Sistem prompt

### 3.1 Hierarki dokumen yang dibaca agen

```
SKILL.md (plugin)  ──►  AGENTS.md  ──►  DIRECTOR.md  (cara menyutradarai)
                                   ├──►  TECHNIQUE.md (cara membangun)
                                   ├──►  core/README.md (perintah & flag)
                                   ├──►  styles/<slug>/STYLE.md (aturan tetap gaya)
                                   └──►  MY-STYLES.md (jika membuat/ubah style sendiri)
```

**`SKILL.md`** memicu skill. Pemicunya permintaan seperti video, film, short, promo, explainer, atau animasi dalam suatu style. Skill ini menjalankan `setup.sh`, memulai instalasi paket inti di latar belakang, lalu menyerahkan kendali ke `AGENTS.md`.

**`AGENTS.md`** mengatur alur percakapan:

- Bahasa: kalau skill dimulai tanpa pesan, pertanyaan pertama selalu soal bahasa.
- Pilihan jalur: film dengan style library, ubah style, style dari halaman kosong, atau style milik sendiri.
- Mencari style dari nama EN/中文/folder.
- Satu putaran pertanyaan *brief*.
- Alur kerja enam langkah.

**Prinsip kunci dari sistem prompt** (dikutip dari dokumen):

- **`STYLE.md` itu tetap; cerita bebas.** Rupa, warna, tipografi, gerak, tata kamera, palet suara, *native moves*, dan jebakan wajib dipatuhi. Cerita, struktur, karakter, dan shot berasal dari topik pengguna.
- **Treatment dulu, demo belakangan.** Agen menulis `TREATMENT.md` berisi tiga kandidat struktur sebelum membuka `DEMO.md` atau kode demo. Demo hanya dipakai untuk mempelajari teknik, tidak boleh disalin ceritanya. Pengecualian: style Edit & Documentary boleh memakai alat material (`footage.py`) lebih dulu.
- **Satu kali bertanya.** Setelah brief dijawab, celah lain diisi default yang masuk akal, tanpa pertanyaan lanjutan.
- **Film pengguna tanpa kredit atau watermark LemoLab.**

### 3.2 Isi `DIRECTOR.md`

| Bagian | Isi |
|---|---|
| §1 | Brief. Default: 30–60 s, 1920×1080, 24 fps, −14 LUFS, subtitle dibakar ke gambar + `.srt`. Juga mengatur material milik pengguna. |
| §2 | Benchmark: karya acuan, apa yang dipelajari dan apa yang tidak diambil. |
| §3–4 | Struktur cerita dan isi `TREATMENT.md`: logline, shot list, beat sheet, cue map, tabel desain suara, desain subtitle. |
| §5 | Pembuktian rupa: model sheet / style frame dari kode asli, plus storyboard opsional. |
| §6–9 | Suara, ritme (grid musik dulu, aturan waktu baca), kamera (minimal 4 gerakan), akting/rig. |
| §10–11 | Kesalahan umum, *self-check*, daftar file yang dikirim. |
| §12–13 | Garis merah hak cipta, aturan peta. |

### 3.3 Isi `STYLE.md` (contoh: `impasto`)

Fail ini berisi aturan visual dan suara yang berlaku untuk **setiap** film dalam gaya itu. Isinya **tidak** memuat cerita, durasi, atau end card; semua itu ada di `DEMO.md`. Bagian *Native moves* juga memberi contoh "*Fits content like:* …" untuk membantu memilih momen puncak.

---

## 4. Sistem animasi (bagaimana gambar dibuat)

### 4.1 Pipeline (dari `TECHNIQUE.md`)

```
timeline (satu sumber kebenaran)
   ├─► gambar:   halaman web dengan render(t) ──► Chrome headless, per frame ──► video.mp4
   ├─► suara:    TTS per baris ──► cek speech-to-text ──► timing kata
   ├─► musik:    skor dari timeline yang sama (sampel + sintesis) ──► stem
   ├─► efek:     foley prosedural pada waktu event
   └─► subtitle: .srt + caption yang dibakar
mix (duck, kompres, seimbang) ──► mux ffmpeg, loudnorm dua-pass −14 LUFS ──► film.mp4
```

### 4.2 Kontrak halaman

Setiap film adalah folder berisi `index.html` yang mengekspos variabel global berikut.

| Global | Wajib | Fungsi |
|---|---|---|
| `window.render(t)` | ya | Menggambar frame pada detik `t`, **deterministik**. Tidak ada `Date.now()`, tidak ada `Math.random()` tanpa seed, tidak ada state yang dibawa dari frame sebelumnya. |
| `window.READY` | ya | `true` setelah font dan gambar selesai dimuat. Tool menunggu sampai 180 s. |
| `window.DUR` | untuk video/events/readcheck | Durasi film. |
| `window.EV` | opsional | Event suara/cue untuk mixer. |
| `window.TEXTS(t)` | untuk readcheck | Semua teks yang terlihat beserta kotaknya, untuk cek waktu baca. |

### 4.3 Teknologi gambar

- **Canvas 2D** untuk kebanyakan style 2D.
- **three.js r170** untuk 3D, dengan `core/three/post.js` untuk depth of field, GTAO, bloom, dan supersampling 2×.
- **WebGL2** untuk *post-pass*: CRT, kerusakan film, redraw tinta.
- **Helper `core/lib.js`:**
  - random ber-seed: `mulberry`, `hash`, `vnoise`;
  - easing: `ss`, `eio`, `eo`, `ei`, `back`, `spring`;
  - interpolasi: `lerp`, `seg`, `monotone`/`track`, `env`.
- **Animasi "on twos"** (12 fps per langkah) untuk tampilan stop-motion, pixel, atau cel. Kamera dan cahaya tetap halus di setiap frame.
- **Rig karakter 2.5D** dibuat dengan kode (§10 TECHNIQUE).

### 4.4 Render dan audio

- **`core/render/serve.mjs`** adalah server statis lokal di 127.0.0.1. Folder film di-*mount* di `/@film/`.
- **`video.mjs`** membuka 1–6 worker. Setiap worker punya browser sendiri dan mengambil screenshot JPEG yang dialirkan ke ffmpeg. Segmen-segmennya lalu digabung tanpa *re-encode*.
- **`still.mjs`, `readcheck.mjs`, `events.mjs`, `sheet.py`, `srt.py`** dipakai untuk review, cek waktu baca, ekspor event, contact sheet, dan subtitle.
- **Audio:**
  - `sampler.py`: instrumen sampel dari VSCO 2 CE, VCSL, FreePats, Karoryfer, Salamander;
  - `pluck.py`: model Karplus–Strong untuk senar petik;
  - `sfx.py`: foley prosedural;
  - `mux.sh`: loudnorm dua-pass −14 LUFS, true peak ≤ −1 dBTP, opsi grain.
- **Suara narasi:**
  - Kokoro (offline, bahasa Inggris; ada suara Mandarin tetapi terdengar datar);
  - edge-tts (online, suara neural Microsoft);
  - `asr_check.py` dengan faster-whisper untuk memverifikasi setiap baris.

**Bahasa Indonesia tidak didukung secara resmi.** Yang ada di kode:

- **`tts_zh.py` mungkin bisa membaca bahasa Indonesia.** Docstring-nya menyebut edge-tts "*reads other languages too*", dan nama `voice` diteruskan apa adanya, jadi suara edge-tts `id-ID-…` secara teknis bisa dipakai. Ini belum diuji.
- **`asr_check.py` harus dijalankan dengan `--lang id`.** Dalam mode `auto` (default), teks Latin non-CJK dianggap `en`, sehingga Whisper memakai model khusus bahasa Inggris `base.en` dan pengecekan narasi Indonesia akan gagal. Kalau `--lang id` diberikan eksplisit, kodenya memakai model multibahasa `small`, meneruskan `language='id'` ke Whisper, dan membandingkan kata per kata. *(Koreksi: versi awal laporan ini menyebut pengecekan ini kemungkinan gagal.)* Angka mungkin tetap bermasalah, karena normalisasi angkanya berbahasa Inggris; field `asr` per baris bisa dipakai untuk menimpa teks yang diharapkan. Semua ini belum diuji.

---

## 5. Dokumentasi penggunaan

| Dokumen | Untuk siapa | Isi |
|---|---|---|
| `README.md` / `README.zh-CN.md` | pengguna | Cara kerja, instalasi skill/clone, update/uninstall, prasyarat, daftar style, lisensi |
| `AGENTS.md` | agen | Alur kerja utama |
| `DIRECTOR.md` | agen | Metode penyutradaraan |
| `TECHNIQUE.md` | agen/pengembang | Pipeline teknis, tier instalasi |
| `core/README.md` | agen/pengembang | Referensi semua perintah, flag, variabel lingkungan, exit code |
| `MY-STYLES.md` | agen | Alur lima langkah membuat style sendiri (`~/lemo-my-styles/`) |
| `MAINTAINING.md` | pemilik repo | Menambah style, situs, rilis |
| `styles/README.md` | agen/pengguna | Indeks style (EN, 中文, folder, nama lama) |
| `styles/<slug>/DEMO.md` | agen | Cara demo dibuat. Dibaca **setelah** treatment. |
| Galeri | pengguna | https://lemomo-ai.github.io/lemo-opuscar/ — film demo, still, dan STYLE.md setiap style |

---

## 6. Dependensi dan kebutuhan runtime

### 6.1 Tool sistem (diinstal sendiri oleh pengguna, bukan oleh agen)

| Tool | Versi minimal | Keterangan |
|---|---|---|
| Node.js | 20+ | `package.json` → `engines.node >=20` |
| ffmpeg | **7+** | ffmpeg 6.x salah membaca panjang audio lewat `loudnorm`, sehingga `mux.sh` menolak file. Ubuntu 24.04 membawa 6.1, jadi harus pakai *static build*. |
| Python | 3.11+ (atau `uv`) | `kokoro-onnx` (tier voice) butuh 3.11–3.13 |
| git | — | Untuk clone/sparse checkout |
| GPU | disarankan | Untuk style 3D/shader. Di VM cloud tanpa GPU: `LEMO_ANGLE=swiftshader` (render software, lambat). |

### 6.2 Paket, diinstal bertingkat oleh `setup.sh deps`

| Tier | Perintah | Isi | Ukuran |
|---|---|---|---|
| core | `sh plugin/skills/lemo-opuscar/scripts/setup.sh deps` | npm: `playwright-core ^1.63`, `three ^0.170`; Chromium headless-shell; `.venv` Python: numpy, scipy, soundfile, soxr, pillow, fonttools | ±350 MB |
| voice | `… deps voice` | kokoro-onnx, edge-tts, faster-whisper, `av<19`, plus model Kokoro | ±0,55 GB + model Whisper (±145 MB EN / ±480 MB ZH) |
| music | `… deps music` | numba (untuk `pluck.py`) | ±140 MB |
| instrumen | `sh tools/fetch.sh instruments <lib>` | freepats / karoryfer / salamander / vcsl / vsco2ce / all | 70–400 MB per pustaka |
| HDRI | `sh tools/fetch.sh hdri` | HDRI untuk 3D | 12 MB |
| dev | `requirements-dev.txt` | librosa (khusus maintainer) | — |

### 6.3 Layanan eksternal opsional

- **edge-tts** butuh koneksi internet (Microsoft).
- **Codex CLI** yang sudah login, hanya untuk style ✦. Prompt dan gambar referensi dikirim ke layanan itu.
- **Unduhan** berasal dari npm, PyPI, GitHub Releases, Hugging Face (`HF_ENDPOINT` untuk mirror), dan sumber material per style (Wikimedia Commons, Internet Archive, NASA, dan lain-lain).

### 6.4 Status lingkungan cloud sesi ini (hanya dicek, tidak ada yang diinstal)

| Kebutuhan | Kondisi | Status |
|---|---|---|
| Node | v22.23.5 | ✓ |
| ffmpeg | 6.1.1 | ✗ terlalu lama, perlu ffmpeg 7+ |
| Python | 3.13.18 | ✓ |
| uv | tersedia | ✓ |
| Codex CLI | tidak ada | style ✦ tidak bisa dipakai |
| `node_modules`, `.venv`, model, sampel | belum ada | — |
| Jaringan | dibatasi daftar host | npm, PyPI, GitHub, `*.googleapis.com` diizinkan; Wikimedia/Internet Archive/edge-tts kemungkinan **tidak**, perlu dicek saat dipakai |

---

## 7. Cara menjalankan sistem

### 7.1 Dua mode pemakaian

**A. Mode skill (disarankan README).**

```sh
claude plugin marketplace add lemomo-ai/lemo-opuscar
claude plugin install lemo-opuscar@lemolab
```

Setelah itu skill bisa dipakai dari folder mana pun. Library di-clone (sparse, tanpa source demo) ke `~/lemo-opuscar`, dan proyek film dibuat di folder tempat pengguna memulai. Source demo diambil per style dengan `setup.sh demo <slug>`.

Untuk fork ini, marketplace-nya juga bisa diarahkan ke `samkrisz/lemo-opuscar`. Namun `setup.sh` tetap meng-clone dari `REPO=${LEMO_OPUSCAR_REPO:-https://github.com/lemomo-ai/lemo-opuscar.git}`.

**B. Mode clone.** Repo ini sudah di-clone di sesi ini.

```sh
cd lemo-opuscar
claude
```

Film dibuat di `films/<nama>/`. `setup.sh` mendeteksi clone yang sedang dipakai dan memakainya apa adanya.

### 7.2 Tahapan dari awal sampai output

| # | Tahap | Siapa | Apa yang terjadi | Hasil |
|---|---|---|---|---|
| 1 | Prasyarat | pengguna | Instal Node 20+, ffmpeg 7+, Python 3.11+/uv (dan Codex CLI jika memakai style ✦) | — |
| 2 | Instal skill / clone | pengguna | Perintah §7.1 | Library tersedia |
| 3 | Minta film | pengguna | Satu kalimat, misalnya: *"Buat film 45 detik bergaya Watercolor Brush tentang kebun kopi keluarga saya, narator perempuan hangat, pakai foto-foto saya di ./foto."* Bisa juga `/lemo-opuscar:lemo-opuscar` tanpa teks (agen lalu bertanya bahasa dan jalur). | — |
| 4 | Cek mesin | agen | `setup.sh` (melaporkan tool yang hilang), `setup.sh deps` di latar belakang; untuk ✦: `gen_image.py --check` | Daftar kekurangan |
| 5 | Brief (satu kali tanya) | agen ↔ pengguna | Fakta yang tidak bisa diputuskan agen, **material milik pengguna (suara, musik, foto, logo, font, data)**, bahasa, mau storyboard atau tidak, tool yang kurang | Ringkasan brief |
| 6 | Treatment | agen | `TREATMENT.md`: tiga struktur, logline, benchmark, shot list, beat sheet, cue map, tabel suara, desain subtitle | `TREATMENT.md` |
| 7 | Look | agen | Style frame / model sheet dengan kode asli, dicek terhadap `STYLE.md` | Still JPEG |
| 8 | Storyboard (opsional) | agen → pengguna | 6–9 shot dalam satu lembar; **berhenti menunggu persetujuan** | `sheet.jpg` |
| 9 | Produksi | agen | Suara (TTS → `asr_check`) → skor → animasi (`index.html` + `render(t)`) → mix (`mix.py`) → render (`video.mjs`) → `mux.sh` | `out/video.mp4`, `mix.wav` |
| 10 | Self-check | agen | Contact sheet, strip 0,2 s, `readcheck`, loudness, `blackdetect`, Whisper ulang, bandingkan dengan demo (minimal 4 dari 6 aspek harus berbeda), cek tidak ada tanda LemoLab | Satu putaran perbaikan |
| 11 | Pengiriman | agen | Isi folder proyek: `<nama>.mp4`, `poster.jpg`, `.srt` / `subtitles_<lang>.srt`, `TREATMENT.md`, `CREDITS`, source + `build.sh` | Film jadi |

**Perkiraan dari README:** satu film memakan 30–60 menit kerja agen dan token yang cukup banyak. Output default 1920×1080, 24 fps. Ukuran lain bisa lewat `--size`, misalnya 1080x1920 untuk vertikal.

### 7.3 Perintah inti (dijalankan dari root library)

```sh
node core/render/still.mjs films/<nama> 1.5 12 --range 0:50:2     # still untuk review
node core/render/events.mjs films/<nama>                          # ekspor DUR + EV
node core/render/readcheck.mjs films/<nama>                       # cek waktu baca teks
node core/render/video.mjs films/<nama> --fps 24 --workers 3 --out films/<nama>/out/video.mp4
.venv/bin/python core/tts/tts.py lines.json out/                  # TTS (Kokoro)
.venv/bin/python core/tts/asr_check.py lines.json out/ --lang en  # verifikasi suara
sh core/render/mux.sh video.mp4 mix.wav film.mp4 24 2             # mux + master −14 LUFS
```

Setiap demo juga punya `demo/build.sh` untuk membangunnya ulang. Contoh `impasto`:

1. ambil font;
2. ekspor timeline;
3. `score.py`;
4. `mix.py`;
5. `video.mjs`;
6. `mux.sh`.

Membangun ulang demo butuh semua tier yang dipakai demo itu, ditambah unduhan sampel.

---

## 8. Menggunakan foto pribadi sebagai sumber film

### 8.1 Yang benar-benar didukung secara umum

- **Brief menanyakan material pengguna.** `AGENTS.md` (Workflow 1) dan `DIRECTOR.md §1` menyuruh agen bertanya apakah pengguna punya "*a voice recording…, music, photos, logos, fonts…*". Material pengguna **didahulukan** daripada sumber online.
- **Hak pakai.** `DIRECTOR.md §12`: logo, foto, atau footage dari pengguna dipakai **jika pengguna menyatakan punya hak**. Kalau tidak, agen menggambar pengganti fiktif.
- **Kredit.** `TECHNIQUE.md §11`: material milik pengguna boleh dipakai apa adanya dan dicatat di `CREDITS` sesuai keinginan pengguna.
- **Cara menyerahkan foto:** taruh file di folder yang bisa dibaca agen, lalu sebutkan di permintaan atau saat brief. Tidak ada format folder atau perintah khusus yang ditentukan.

### 8.2 Yang tidak tersedia

- **Tidak ada alat umum di `core/`** yang mengubah foto menjadi film atau gaya lukisan. `core/` hanya berisi render, audio, TTS, mux, dan pembungkus generator gambar.
- **Style lukisan/ilustrasi tidak punya jalur input foto yang didokumentasikan.** Contohnya Impasto, Watercolor, Crayon, dan sebagian besar Cartoon. `impasto/STYLE.md` bahkan menegaskan gaya ini "*not a 'painterly' photo filter*". Di style seperti ini, subjek digambar ulang dengan kode. Foto pribadi tidak otomatis "dilukis".
- **Tidak ada fitur wajah/identitas** (face swap, avatar dari foto, dan sejenisnya).

### 8.3 Style yang secara eksplisit memakai foto

Ini sesuai teks `STYLE.md` dan kode demo.

| Style | Bagaimana foto dipakai | Kode/alat yang ada |
|---|---|---|
| **Double Exposure** | Foto lanskap/kota mengisi siluet hewan; `STYLE.md` menyebut "*the user's own, or CC0 / public-domain*" | `demo/fetch_assets.py` (mengubah ukuran dengan Pillow) |
| **Broadcast News Package** | "*The user's own images — photos, b-roll stills, their logo and colours… Use these first.*" | `footage.py` |
| **Caption News, 1920s Newsreel, Live Countdown, City Symphony, Visual Investigation, Sports Telestrator** | Footage, foto, dan dokumen nyata sebagai dasar gambar. Agen diminta **bertanya dulu** apakah pengguna punya material sendiri. | `footage.py` (pencarian/unduhan dengan pencatatan lisensi) |
| **Constructivist Montage** | Orang dipotong dari foto lalu disusun dalam komposisi poster | Segmentasi `u2net_human_seg` via onnxruntime (paket tambahan) |
| **Engineering Briefing Board** | Foto potongan benda nyata ditempel di papan tulis; "*For the user's own product, site or people, ask for their photos.*" | Matting BiRefNet (±970 MB) atau `prep_object.py --poly/--mask` |
| **Archive Light Table** | Foto diberi kedalaman: peta kedekatan dan lapisan potongan dengan parallax | `demo/tools/prep.py` |
| **1920s Silent Film** | "*Redrawn footage*": frame video/gambar nyata diubah menjadi gambar tinta periode 1920-an ("*a company's archive; a family film*") | `demo/engine/redraw.js` (WebGL2: XDoG edge + posterisasi + hatching) |
| **Woodcut Print** | "*Filter a sculpt or a frame*… *a portrait of a real person drawn from a photo*" | `demo/engine/filter.js` → `woodcutFilter(img)` menghasilkan goresan pisau yang bisa dianimasikan "diukir" |
| **1-bit Dither** | Foto atau cetakan dirender sebagai error diffusion (Atkinson) atau halftone | `atkinson()`, `halftoneMat()` di kit demo |
| **Manga Panels ✦** (juga ✦ lainnya) | "*a product photo becomes the ink reference for the prop*"; gambar dibuat generator | `core/image/gen_image.py --ref <gambar>` (Codex CLI). Gambar referensi dikirim ke layanan Codex. |

Catatan untuk tabel di atas:

- `redraw.js`, `filter.js`, dan alat sejenis adalah **kode demo**, bukan tool `core/`. Agen boleh menyalinnya ke folder proyek untuk dipakai, sesuai aturan "*copy what you need into the film's project folder*".
- Style seperti Satellite Briefing, Under the Microscope, dan LiDAR Survey memakai citra ilmiah dan georeferensi yang spesifik, bukan foto pribadi biasa.
- Vintage Engraving Collage menyebut *public-domain prints*. Pemakaian foto pribadi **tidak disebut eksplisit** di sana.

### 8.4 Langkah praktis memakai foto pribadi

1. **Pilih style yang memang memakai foto.** Lihat tabel §8.3, misalnya Double Exposure, Silent Film (redraw), Woodcut (filter potret), atau Broadcast News Package. Untuk style lukisan, foto paling jauh hanya menjadi rujukan isi; tidak ada konversi.
2. **Siapkan foto** di satu folder, misalnya `./foto/`, dengan resolusi tinggi. Contoh batas dari Caption News: foto tidak diperbesar melebihi 1:1 dari sumber. Pastikan Anda punya haknya.
3. **Sebutkan di permintaan.** Contoh: *"Buat film 40 detik bergaya Double Exposure tentang perjalanan keluarga saya, pakai foto di ./foto/ (milik saya sendiri)."*
4. **Agen menanyakan rincian sekali saja.** Misalnya foto mana untuk adegan mana, bahasa, dan narator.
5. **Paket tambahan.** Jika style butuh pemotongan otomatis (BiRefNet/u2net), agen menginstalnya ke folder proyek. Unduhan model bisa ratusan MB. Alternatifnya, pemotongan manual dengan poligon atau mask.
6. **Kredit.** `CREDITS` akan mencatat foto sebagai milik Anda.
7. **Privasi.** Untuk style ✦, foto yang dipakai sebagai `--ref` dikirim ke layanan generator gambar (Codex). Style non-✦ memproses foto secara lokal di browser headless.

---

## 9. Hal penting lainnya

- **Lisensi:**
  - kode: MIT;
  - dokumen (`STYLE.md`, panduan): **CC BY-NC 4.0**, non-komersial kecuali punya lisensi komersial;
  - film demo: CC BY 4.0;
  - **film yang Anda buat sepenuhnya milik Anda**, termasuk untuk penggunaan komersial dan tanpa kewajiban kredit;
  - enam narasi demo dikecualikan dan tidak boleh dipakai ulang.
- **Model yang disarankan README:** Claude Fable, Opus, atau Sonnet, dengan effort `high`. Model lain mungkin tidak mereproduksi style dengan baik.
- **Aturan peta (`DIRECTOR.md §13`)** berlaku untuk setiap frame yang menampilkan peta.
- **Jangan menulis ke `styles/` atau `core/`** untuk film pengguna. Semua pekerjaan dilakukan di folder proyek.
- **Batasan di lingkungan cloud ini** untuk mencoba produksi sungguhan:
  - ffmpeg perlu versi 7+;
  - tidak ada GPU, jadi style WebGL/3D perlu `LEMO_ANGLE=swiftshader` (lambat);
  - jaringan dibatasi, sehingga edge-tts, Wikimedia, dan Internet Archive mungkin diblokir;
  - Codex CLI tidak ada.
