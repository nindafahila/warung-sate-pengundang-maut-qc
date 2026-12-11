# B01 — C01 ESTABLISHING WARUNG SEPI
## Video Prompt + Audio Sheet v1.1

**Klip:** B01-C01 — Establishing Warung Sepi
**Durasi:** 8 detik (0–8 dtk), 2 beat
**Starting image (LOCK):** `b01-c01-final-cinematic-image-v1-3.jpg` (Extreme Wide Shot warung, papan nama kosong, panggangan bara redup + asap tipis kiri depan, dua meja + bangku di tengah, meja kasir di kanan, pintu kayu tertutup, jalan tanah kosong, pohon kiri, bulan purnama, malam biru + cahaya bara oranye)
**Acuan LOCK:** B01 Scene Design Sheet C01 v1.1 · A&M C01 v1.1 · Final Cinematic Image C01 v1.3
**Karakter:** TIDAK ADA karakter di klip ini — tanpa dialog, tanpa TTS, tanpa gerakan tubuh.
**Revisi v1.1 (dari review ChatGPT 11 Des ~15:28 WIB, verdict REVISE sebelum render):**
1. B01 — frasa "pixel-identical" yang kontradiktif diganti dengan rumusan camera lock (posisi kamera, framing, perspektif, dan semua objek statis terkunci; hanya elemen lingkungan yang disebutkan yang boleh bergerak).
2. B02 — istilah kamera diperjelas: SATU optical zoom-in kontinu yang sangat pelan (~10%), BUKAN dolly push-in fisik (menghindari konflik istilah push-in vs zoom vs larangan tracking).
3. Kontinuitas cut 4,0 dtk — strategi utama: frame TERAKHIR video B01 dipakai sebagai starting image B02 (bukan v1.3), karena asap/bara/daun sudah bergerak selama B01 dan kembali ke v1.3 akan membuat gerakan meloncat di cut. Fallback bila generator tidak mendukung: pakai v1.3 dan QC cut 4,0 dtk dengan saksama.
4. Audio sheet — typo diperbaiki ("audio bawaan generator dibuang bila ada") + batas true peak maksimum −1 dBTP ditambahkan di samping target −14 LUFS; bara yang lebih jelas di B02 diatur lewat level SFX saat editing, bukan lewat prompt video.
5. QC render — tiga cek tambahan: stabilitas properti, asal asap hanya dari panggangan, kestabilan cahaya (bulan stabil, tanpa flicker kasar bara pada bangunan).
**Rencana generasi:** 2 generasi video terpisah (satu per beat), masing-masing 4 detik, 16:9, SILENT (tanpa audio — semua audio dipasang saat editing). Urutan render: revisi sheet → render B01 → QC B01 frame demi frame → ambil frame terakhir B01 sebagai starting image B02 → render B02 → QC zoom, framing akhir, dan cut 4,0 dtk → gabungkan audio → QC final C01. Baru lanjut C02 setelah C01 lolos QC visual (jangan lanjut hanya karena kedua video berhasil dihasilkan).
**Aturan keras:** satu gerakan kamera per beat; jangan ubah komposisi, identitas, properti, atau blocking yang sudah LOCK; jangan tambahkan karakter, kendaraan, lampu baru, atau efek supernatural; jangan crossfade — semua transisi hard cut di editing.

---

## C01-B01 — STATIC ESTABLISHING (0–4 detik)

**Starting image:** `b01-c01-final-cinematic-image-v1-3.jpg`
**Kamera:** STATIS — tidak ada gerakan kamera sama sekali selama 4 detik. Posisi awal = posisi akhir.
**Komposisi (LOCK):** Extreme Wide Shot. Warung di tengah frame, panggangan menyala redup di kiri depan, meja dan bangku di tengah, meja kasir di kanan, jalan kampung memenuhi foreground, papan nama kosong di depan bangunan. Tidak ada manusia di frame. Horizon sedikit di atas garis tengah frame.

### Video prompt (image-to-video, bahasa Inggris)

> Animate this exact starting image into a 4-second silent 16:9 cinematic 3D animation.
>
> CAMERA LOCK: The camera is completely static for the entire clip. Keep the exact same camera position, framing, perspective, and composition from the first frame to the last frame. No pan, no tilt, no zoom, no push-in, no tracking, no shake, and no drift.
>
> ENVIRONMENTAL MOTION ONLY:
> • Thin smoke rises continuously and slowly from the existing charcoal grill in the left foreground, gently curving as it rises.
> • The existing dim orange embers pulse extremely subtly. Do not create flames or increase the fire.
> • Only the existing tree leaves on the left side sway gently in the wind.
> • Moonlight and all other lighting remain steady.
>
> Everything else remains completely still and unchanged: the warung structure, roof, empty signboard, closed door, tables, benches, cashier table, dirt road, and background trees.
>
> No people, customers, silhouettes, animals, vehicles, additional buildings, new lights, new objects, or supernatural effects.
>
> Preserve the original composition and the exact placement of all existing objects. The only visible changes should be the slow smoke, the subtle ember pulse, and the gentle leaf movement.
>
> Silent video. No generated audio, dialogue, narration, text, subtitles, logos, or watermarks.

### Gerakan per detik (acuan A&M v1.1)

| Waktu | Gerakan |
|---|---|
| 0,0–1,0 dtk | Frame diam. Asap tipis mulai terlihat naik dari panggangan. |
| 1,0–2,0 dtk | Asap naik perlahan dan melengkung tipis ke arah angin. Bara arang berdenyut redup (nyala naik-turun sangat halus). |
| 2,0–3,0 dtk | Daun pohon di kiri frame bergoyang pelan tertiup angin. Cahaya bulan dan bara tetap seperti gambar terkunci. |
| 3,0–4,0 dtk | Semua gerakan lingkungan berlanjut dengan kecepatan yang sama. Tidak ada perubahan komposisi. |

**Transisi:** hard cut pada 4,0 dtk ke B02.
**Output B01:** video 4 detik + frame terakhir diekstrak sebagai starting image B02 (`b01-c01-b02-starting-frame-from-b01-last.jpg`).

---

## C01-B02 — SLOW OPTICAL ZOOM-IN (4–8 detik)

**Starting image:** frame TERAKHIR video B01 (`b01-c01-b02-starting-frame-from-b01-last.jpg`) — strategi utama. Fallback bila generator tidak mendukung: `b01-c01-final-cinematic-image-v1-3.jpg`, dan QC cut 4,0 dtk dengan saksama (asap/bara/daun tidak boleh meloncat kembali ke keadaan awal).
**Kamera:** SATU optical zoom-in kontinu yang sangat pelan — magnifikasi bertambah kira-kira 10% dari frame pertama ke frame terakhir selama 4 detik. Posisi kamera TIDAK berubah. Tanpa pan, tilt, tracking, shake, atau gerakan mendadak. (Catatan QC: 10% adalah target dari A&M — jangan menganggapnya ukuran yang bisa diukur persis dari video; cukup pastikan zoom terasa pelan dan konstan.)
**Komposisi (LOCK):** Wide Shot. Panggangan di foreground kiri, jalan kampung kosong di background, warung terlihat sebagian di sisi kanan frame. Asap panggangan naik perlahan. Tidak ada manusia di jalan.

### Video prompt (image-to-video, bahasa Inggris)

> Animate this exact starting image into a 4-second silent 16:9 cinematic 3D animation.
>
> CAMERA MOVEMENT: Perform ONE continuous, very slow optical zoom-in only. Increase magnification by approximately 10% from the first frame to the last frame. Do not change the camera position. No pan, no tilt, no tracking, no shake, and no sudden movement.
>
> The zoom must be smooth and constant from the first frame to the last frame. Gradually make the existing grill and the empty village road slightly more prominent, without changing their identity, shape, or position in the scene.
>
> ENVIRONMENTAL MOTION:
> • Thin smoke continues rising slowly from the existing charcoal grill and gently curves with the breeze.
> • Existing dim orange embers pulse subtly without becoming flames.
> • The village road remains completely empty.
> • All lighting remains stable.
>
> Preserve the exact identity, shape, and placement of the existing warung, roof, empty signboard, closed door, tables, benches, and cashier table.
>
> No people, customers, silhouettes, animals, vehicles, additional buildings, new lights, new objects, or supernatural effects.
>
> The final framing should be slightly tighter than the starting image: the grill is more prominent, but the warung remains clearly visible in an Extreme Wide Shot moving toward a Wide Shot.
>
> Silent video. No generated audio, dialogue, narration, text, subtitles, logos, or watermarks.

### Gerakan per detik (acuan A&M v1.1)

| Waktu | Gerakan |
|---|---|
| 4,0–5,0 dtk | Zoom-in mulai. Asap naik perlahan dari panggangan. Bara oranye berderak. |
| 5,0–6,0 dtk | Zoom-in berlanjut. Asap menipis dan melengkung. Jalan kampung tetap kosong. |
| 6,0–7,0 dtk | Zoom-in berlanjut. Bara berdenyut. Tidak ada objek baru yang masuk frame. |
| 7,0–8,0 dtk | Zoom-in selesai di posisi akhir. Asap masih naik. Jalan tetap kosong — tidak ada pelanggan yang tiba-tiba muncul. |

**Transisi:** hard cut pada 8,0 dtk ke C02 (C02 membuka dengan Pak Darma di panggangan).

---

## AUDIO SHEET — C01 (dipasang saat editing, BUKAN di klip AI)

**Dialog / TTS:** TIDAK ADA — klip ini tanpa dialog dan tanpa karakter.
**Prinsip:** klip AI bisu; VO/SFX/musik dipasang saat assembly. Audio Bahasa Indonesia + SFX + musik (aturan proyek 11 Des 07:37 WIB).

### SFX (sinkron dengan gambar)

| Waktu | SFX |
|---|---|
| 0,0 dtk | Jangkrik malam masuk pelan. |
| 0,0–8,0 dtk | Angin pelan melewati pepohonan, berlanjut sepanjang klip. |
| ~1,5 dtk | Bara arang berbunyi kecil (derak halus). |
| ~2,5 dtk | Derit kayu warung sangat halus. |
| ~3,5 dtk | Bara arang berbunyi kecil (derak halus). |
| 4,0–8,0 dtk | Bara arang berderak lebih jelas — diatur lewat LEVEL SFX saat editing (bukan lewat prompt video); angin malam + jangkrik berlanjut. |

### Musik

- Ambient minor sangat tipis, nada rendah panjang, masuk sejak 0,0 dtk.
- Tetap tipis sepanjang klip; volume TIDAK naik di B02.
- Jangan memakai musik horor mengejutkan (tanpa sting, tanpa jump-scare).

### Mixing (assembly)

- Target loudness: −14 LUFS (standar proyek).
- Batas true peak maksimum: −1 dBTP (mencegah clipping saat seluruh SFX dan musik digabungkan).
- SFX di bawah musik ambient; jangkrik + angin sebagai bed paling pelan.
- Verifikasi kata-per-kata tidak berlaku (tanpa dialog); verifikasi volume per detik sebelum mux.

---

## QC CHECKLIST — VIDEO RENDER C01 (cek pada video aktual, bukan gambar diam)

### B01 (0–4 dtk, statis)
- [ ] Kamera benar-benar statis — tidak ada drift, zoom, atau goyangan (bandingkan frame 0,0 dtk vs 4,0 dtk).
- [ ] Asap naik terus-menerus dari panggangan dan melengkung tipis (tidak hilang mendadak, tidak membeku).
- [ ] Bara berdenyut redup dengan halus (tidak berkedip kasar, tidak membesar jadi api).
- [ ] Daun pohon kiri bergoyang pelan (tidak diam total, tidak bergerak kasar).
- [ ] Tidak ada karakter, kendaraan, lampu baru, atau objek baru yang muncul.
- [ ] Framing identik dengan v1.3 (warung tengah, panggangan kiri depan, kasir kanan, jalan kosong).
- [ ] Stabilitas properti: bentuk atap, papan nama kosong, pintu tertutup, meja, bangku, dan panggangan tidak berubah bentuk selama video berjalan.
- [ ] Asap berasal dari panggangan yang benar — bukan dari atap, tanah, atau lokasi lain.
- [ ] Kestabilan cahaya: bulan tetap stabil; cahaya bara tidak menghasilkan flicker kasar pada seluruh bangunan.

### B02 (4–8 dtk, zoom-in)
- [ ] Zoom-in halus, konstan, sekitar 10% total — tanpa pan, tilt, tracking, atau lompatan.
- [ ] Cut 4,0 dtk dari B01 mulus: asap/bara/daun TIDAK meloncat kembali ke keadaan awal (bila memakai frame terakhir B01 sebagai starting image, gerakan berlanjut; bila fallback v1.3, periksa cut dengan saksama).
- [ ] Asap + bara berlanjut; jalan tetap kosong; tidak ada pelanggan yang tiba-tiba muncul.
- [ ] Framing akhir mendekati Wide Shot panel B02 (panggangan lebih besar di foreground kiri, jalan tetap terbaca).
- [ ] Tidak ada objek baru yang masuk frame; tidak ada flicker.
- [ ] Stabilitas properti: bentuk atap, papan nama kosong, pintu tertutup, meja, bangku, dan panggangan tidak berubah bentuk selama zoom berjalan.
- [ ] Asap berasal dari panggangan yang benar — bukan dari atap, tanah, atau lokasi lain.
- [ ] Kestabilan cahaya: bulan tetap stabil; cahaya bara tidak menghasilkan flicker kasar pada seluruh bangunan.

### Umum
- [ ] 16:9, 4 detik per beat, silent (audio bawaan generator dibuang bila ada).
- [ ] Tidak ada teks, subtitle, logo, atau watermark di video.
- [ ] Tidak ada efek supernatural (tanpa cahaya aneh, tanpa bayangan makhluk).

**Bila salah satu cek gagal:** jangan lanjut ke C02 — perbaiki prompt/generasi C01 dulu (aturan ChatGPT: jangan membuat 15 prompt sekaligus tanpa menguji hasil pertama; kegagalan gerakan atau konsistensi di satu beat harus diperbaiki sebelum pola kesalahan itu terbawa ke beat berikutnya).
