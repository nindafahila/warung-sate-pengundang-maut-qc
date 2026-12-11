# B01 — C04 Action & Movement Sheet v1.1 — SUPPLEMENT
## Pengukuran Frame & Resep Kamera Editor (standar C03)

**Status dokumen ini:** SUPPLEMENT kuantifikasi — BUKAN revisi. Action & Movement Sheet C04 v1.1 (teks + visual) sudah **LOCK oleh ChatGPT 11 Des ~14:17–14:18 WIB** dan TIDAK diubah. Supplement ini hanya menambahkan angka yang belum ada di v1.1: rentang frame eksak (24fps), kecepatan/jarak jalan Ki, resep ffmpeg gerakan kamera editor, dan QC checklist — semuanya diukur dari file FCI yang tercantum. Supplement ini TIDAK mengubah blocking, desain karakter, posisi properti, geografi warung, timing, atau komposisi apa pun dari v1.1 LOCK. **Bila ada angka di sini yang bertentangan dengan v1.1, maka v1.1 yang menang dan supplement ini yang harus dikoreksi.**

**Klip:** B01-C04 — Orang Misterius Datang
**Durasi:** 10 detik (0–10 dtk), 240 frame, 24fps
**Panel:** 3 (C04-B01, C04-B02, C04-B03)
**Acuan:** B01 Scene Design Sheet C04 v1.2 (LOCK) + A&M C04 v1.1 (LOCK)
**Dialog:** TIDAK ADA dialog di klip ini.
**Output video generator:** 1248×704, 24fps (semua resep di bawah memakai ukuran ini).

---

## 1. Peta frame (24fps, total 240 frame)

| Beat | Waktu | Frame | Shot | Kamera |
|---|---|---|---|---|
| B01 — Sosok di Kejauhan | 0,00–3,00 dtk | 0–72 | Wide Shot | STATIS |
| B02 — Ki Sasmita Mendekat | 3,00–7,00 dtk | 72–168 | Medium Long Shot | SLOW TRACKING BACKWARD (editor) |
| B03 — Tatapan Pertama | 7,00–10,00 dtk | 168–240 | Medium Shot (Two/Three-Shot) | SLOW PUSH-IN sangat ringan (editor) |

**Hard cut:** frame 72 (3,0 dtk) B01→B02; frame 168 (7,0 dtk) B02→B03. Tanpa crossfade/dissolve.

---

## 2. Spesifikasi jalan Ki Sasmita (terukur dari FCI)

Ki berjalan TERUS-MENERUS dari jalan ke depan panggangan — tanpa teleportasi. Jarak ke panggangan mengecil monoton: ~25–30 m (awal B01) → ~6 m (awal B02) → ~2,5 m (akhir B02) → ~1,2–1,5 m ≈ 2 langkah (B03, berhenti).

| Beat | Fase gerak | Langkah | Kecepatan | Jarak tempuh |
|---|---|---|---|---|
| B01 (0–3 dtk) | 0,00–1,00 muncul dari gelap jalan (frame 0–24); 1,00–3,00 mulai berjalan pelan (frame 24–72) | ~3 langkah pelan | ~0,6 m/dtk | ~1,2 m |
| B02 (3–7 dtk) | 3,00–7,00 berjalan terus mendekat lewat sisi depan yang terbuka (frame 72–168) | ~6 langkah pelan | ~0,9 m/dtk | ~3,5 m |
| B03 (7–10 dtk) | 7,00–10,00 BERHENTI, berdiri diam menatap Pak Darma (frame 168–240) | 0 langkah | 0 | 0 |

**Kadensi langkah:** ~1,5 langkah/dtk; kedua kaki menapak bergantian; tanpa melayang/meluncur. Tangan Ki selalu rileks di sisi tubuh; tidak ada gestur mengancam.

**Pengukuran FCI (bukti angka):**
- FCI B01 (`b01-c04-b01-final-cinematic-image-v1-1.jpg`, 2096×1184): Ki tampak belakang, bola putih polos tanpa wajah terlihat dari belakang, kemeja + celana hitam, satu kaki terangkat mid-stride. Tinggi figur ≈ 158 px / 1184 ≈ **13,3% tinggi frame** (puncak bola y≈632, kaki y≈790, pusat-x ≈ 850/2096 ≈ 40,5%). Sosok kecil di kejauhan — sesuai Wide Shot.
- FCI B02 (`b01-c04-b02-final-cinematic-image-v1-2.jpg`, 2096×1184): Ki menghadap kamera/warung, bola x 1111–1208, puncak bola y≈512, kaki y≈1079 → tinggi ≈ 567 px / 1184 ≈ **47,9% tinggi frame**. Kaki x 1080–1229, menapak di tanah. Pak Darma kiri (puncak bola y≈458 → headroom 38,7%), Bu Rini kanan-tengah memegang satu buku di kedua tangan.
- FCI B03 (`b01-c04-b03-final-cinematic-image-v1-2.jpg`, 1778×1000): Ki berdiri ~2 langkah dari Pak Darma; puncak bola Ki y=411 (headroom 41,1%), puncak bola Pak Darma y=201 (headroom **20,1%**); Bu Rini kanan agak ke belakang (bola x 1200–1444, y 450–735) memegang satu buku **TERBUKA** di kedua tangan (sesuai Scene Design C04-B03).

---

## 3. Resep gerakan kamera editor (generasi STATIS, gerakan di editor)

Prinsip C01–C03 yang dipertahankan: semua beat digenerate statis; gerakan kamera ditambahkan deterministik di editor ffmpeg. Jangan minta generator melakukan zoom/pan/tracking.

### B01 — STATIS (0–3 dtk, 72 frame)

Tidak ada resep. Tidak ada handheld, pan, tilt, atau zoom. Kamera terkunci penuh.

### B02 — SLOW TRACKING BACKWARD (3–7 dtk, 96 frame)

Tracking backward = kamera mundur perlahan selagi Ki berjalan maju, sehingga jarak Ki ke kamera tetap terjaga. Setara deterministik di editor: **zoom-OUT perlahan** (framing melebar sementara ukuran Ki relatif tetap). Tanpa pan, tanpa tilt — sesuai v1.1 LOCK ("Tidak ada pan, tilt, atau push-in tambahan").

```
zoompan=z='1.04-0.04*on/95':d=1:x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':s=1248x704:fps=24
```

- Mulai 104% → berakhir 100% selama 96 frame (4 detik). Pelebaran total 4% — sangat pelan.
- Cek margin: pada 104%, crop memotong 2% per sisi (≈25 px lebar, ≈14 px tinggi pada 1248×704). Puncak bola Pak Darma di 38,7% tinggi frame — headroom aman. Kipas di tengah frame — aman. Ki tetap di area aman.
- Panah kamera di visual sheet v1.1 mengarah ke kanan (arah mundur kamera); panah kaki Ki mengarah ke KIRI ("KE PANGGANGAN") — keduanya sudah diverifikasi crop-zoom (bukti: `b01-c04-b02-feet-arrow-zoom.png`).

### B03 — SLOW PUSH-IN sangat ringan (7–10 dtk, 72 frame)

Push-in 100% → **103%** selama 72 frame (3 detik), dengan **BOTTOM ANCHOR** — bukan centered.

```
zoompan=z='1+0.03*on/71':d=1:x='iw/2-(iw/zoom/2)':y='ih-ih/zoom':s=1248x704:fps=24
```

- **Alasan bottom anchor (pelajaran C03-B03):** busur kipas di FCI B03 hanya ≈30 px tingginya di tepi bawah frame (rim anyaman puncak y≈970, dasar y=1000, x≈100–280 pada 1778×1000 → ≈21 px pada video 704 px). Push-in centered 103% akan memotong ≈10 px dari bawah dan menghilangkan separuh kipas; 105% centered hampir menghilangkan seluruhnya. Dengan `y='ih-ih/zoom'`, tepi bawah dipertahankan sehingga kipas tetap utuh terlihat.
- Cek margin atas: crop atas pada 103% = 3% ≈ 21 px pada 704 px. Headroom Pak Darma 20,1% → tersisa ≈17,1%. Kepala Ki (41,1%) aman. Buku Bu Rini (kanan, tengah frame) aman; crop horizontal 1,5% per sisi ≈ 19 px — Bu Rini jauh di dalam frame.
- **JANGAN** memakai push-in centered; **JANGAN** melebihi 103%.

---

## 4. Kontinuitas antar hard cut (anchor terukur)

- **Cut B01→B02 (frame 72 / 3,0 dtk):** Ki mid-stride di jalan (kecil, ~15% tinggi frame) → Ki di ~6 m dari panggangan (48% tinggi frame), berjalan ke kiri layar menuju panggangan. Pak Darma di belakang panggangan, kipas tangan kanan rendah. Bu Rini di kanan, satu buku di kedua tangan. Tanpa perpindahan posisi saat cut.
- **Cut B02→B03 (frame 168 / 7,0 dtk):** Ki ~2,5 m dari panggangan sedang berjalan → Ki BERHENTI ~2 langkah dari Pak Darma. Pak Darma berhenti mengipasi (kipas tetap di tangan kanan, di sisi tubuh). Bu Rini kanan agak ke belakang, satu buku (terbuka di B03). Tanpa perubahan lokasi saat cut.
- **Jarak Ki ke panggangan monoton mengecil** di semua beat — tidak ada lompatan jarak antar beat.

---

## 5. Audio / SFX (tanpa dialog)

- Ambience C01–C03 berlanjut tanpa restart/fade-in ulang. Target bed ≈ −31 sampai −32 dB mean (100 ms pertama), sama seperti C03.
- B01: angin malam + langkah kaki pelan Ki (~3 langkah, halus). Musik ambient nada rendah sedikit lebih tegang.
- B02: langkah kaki semakin jelas (~6 langkah) + gesekan kain sangat halus + bara panggangan. Musik rendah meningkat sedikit.
- B03: langkah kaki BERHENTI; bara arang berderak; angin malam terdengar sesaat. **Musik berhenti pada nada rendah yang tertahan, BUKAN sting keras.**
- Tanpa dialog. Tanpa SFX kipas di B03 (kipasan berhenti).

---

## 6. Restrictions global (dari v1.1 LOCK, dinyatakan ulang)

- Tepat SATU Ki Sasmita, SATU Pak Darma, SATU Bu Rini, SATU kipas bambu bulat datar (tangan kanan Pak Darma), SATU panggangan kotak kayu, SATU buku utang.
- Dilarang: Penunggu, bayangan Penunggu, mata merah, efek supernatural, api terbuka, percikan, bara beterbangan.
- Dilarang: Ki menembus meja/bangku; Ki menyentuh panggangan/bara; Bu Rini mendekat ke Ki; Pak Darma meninggalkan panggangan; kipas berpindah tangan.
- Wajah: mata titik hitam + mulut sederhana saja — tanpa alis, hidung, bulu mata. Ki: kemeja hitam kerah biasa + celana hitam, tanpa kerudung/jubah, kepala bola putih polos tanpa rambut. Bu Rini: blus hijau tua, rok panjang, rambut hitam sanggul.
- Dilarang: teks, subtitle, watermark, anotasi pada gambar/video final.
- Bara redup, asap tipis. Meja, bangku, kasir, laci uang, dinding, papan nama, pintu tetap diam.

---

## 7. QC checklist (17 item, adaptasi checklist C03)

1. B01: Ki sosok kecil di kejauhan (≈11–15% tinggi frame), muncul dari gelap jalan, berjalan pelan; tidak ada karakter lain di jalan.
2. B01: kamera STATIS penuh (bulan/atap tidak bergeser antar frame).
3. B01: warung background kanan, panggangan bara redup (tanpa lidah api), kabut/asap tipis.
4. B02: Ki berjalan TERUS ke kiri menuju panggangan, tidak menembus meja/bangku, tangan rileks di sisi tubuh.
5. B02: tracking backward halus kecepatan konstan (zoom-out 104%→100%), tanpa pan/tilt/push-in; ukuran Ki relatif tetap.
6. B02: Pak Darma di belakang panggangan, kipas tangan kanan rendah; Bu Rini kanan, satu buku kedua tangan.
7. B02: Pak Darma + Bu Rini mengarah ke Ki; mulut keduanya DIAM (tanpa dialog).
8. B03: Ki BERHENTI ~2 langkah dari Pak Darma, tangan rileks di sisi tubuh, tidak menyentuh panggangan.
9. B03: Pak Darma berhenti mengipasi; kipas tetap di tangan kanan dan TERLIHAT UTUH di frame akhir push-in.
10. B03: push-in sangat ringan 100%→103% bottom anchor; kepala Ki + Pak Darma utuh; buku Bu Rini tetap terlihat.
11. B03: Bu Rini kanan agak ke belakang, satu buku (terbuka), tidak mendekat ke Ki.
12. Wajah ketiga karakter: mata titik + mulut sederhana, tanpa alis/hidung/bulu mata; Ki tanpa rambut/kerudung/jubah.
13. Tepat satu kipas, satu panggangan, satu buku; tanpa kipas/panggangan/buku kedua; tanpa mesin kasir elektronik.
14. Tanpa Penunggu, bayangan, mata merah, efek supernatural di beat mana pun.
15. Hard cut 3,0 dan 7,0 bersih (tanpa crossfade/frame hitam); jarak Ki ke panggangan kontinu antar cut (tanpa teleportasi).
16. Audio: ambience berlanjut tanpa restart; langkah kaki pelan dan teratur; musik berhenti nada rendah tertahan di B03, bukan sting.
17. Framing B03: Medium Shot (pinggang ke atas) sesuai Scene Design — **CATATAN: FCI B03 v1-2 saat ini masih lutut ke atas (Medium Long Shot), belum LOCK; sebelum render B03, framing FCI harus diperketat atau video prompt harus mengompensasi. Keputusan ada di parent/ChatGPT.**

---

## 8. Sumber pengukuran

- `b01-c04-b01-final-cinematic-image-v1-1.jpg` (2096×1184)
- `b01-c04-b02-final-cinematic-image-v1-2.jpg` (2096×1184)
- `b01-c04-b03-final-cinematic-image-v1-2.jpg` (1778×1000)
- Visual sheet v1.1: `b01-c04-action-movement-sheet-v1-1.jpg` (2688×1154) — panah B02 diverifikasi crop-zoom (`b01-c04-b02-feet-arrow-zoom.png`: panah kaki jelas mengarah KIRI, label "KE PANGGANGAN").
- Metode ukur: deteksi piksel (bola putih: terang + saturasi rendah; kipas: hangat R−B>40; kaki: gelap) + verifikasi visual crop-zoom 3x.

## 9. Catatan untuk tahap FCI / Video Prompt (bukan bagian A&M, diungkap agar tidak luput)

1. **FCI B02 — api panggangan terbuka:** panggangan kiri bawah FCI B02 menampilkan lidah api oranye besar (piksel api R>180: x 50–492, y 800–1042, ~12.949 px), bukan bara redup. Ini melanggar restriction "tanpa api terbuka" — perlu koreksi lokal / regenerasi FCI sebelum render B02, atau pengungkapan + keputusan ChatGPT di tahap FCI QC.
2. **FCI B02 — buku Bu Rini spiral:** buku yang dipegang Bu Rini adalah notepad spiral (jilid spiral terlihat di tepi atas, crop-zoom `/tmp/b02-rini-book-zoom.jpg`), bukan buku utang hardcover tertutup seperti di C03. Perlu keputusan: diterima sebagai buku utang, atau dikoreksi ke hardcover cokelat.
3. **FCI B03 — framing masih Medium Long Shot:** batas bawah masih lutut (bukan pinggang ke atas). Sudah tercatat di memori sebagai satu-satunya alasan FCI B03 v1.1 belum LOCK. Push-in 103% di atas TIDAK memperbaiki framing ini — framing harus diperketat di FCI / video prompt.
4. **FCI B03 — ukuran file 1778×1000** (bukan 1920×1080 seperti B01/B02). Rasio tetap 16:9; tidak berpengaruh pada resep persentase di atas.
5. **Tidak ada still aksi terpisah** (`b01-c04-b0*-still-v1.jpg`): visual sheet v1.1 dibangun dari panel komposit Scene Design C04 v1.2 yang LOCK, bukan dari still aksi — berbeda dengan C03 yang membangun 3 still dulu. FCI per beat sudah ada sebagai starting image; still terpisah akan menduplikasi FCI, jadi tidak dibuat.
