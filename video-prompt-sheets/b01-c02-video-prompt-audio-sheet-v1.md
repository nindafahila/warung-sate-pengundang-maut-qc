# B01 — C02 PAK DARMA MENUNGGU
## Video Prompt + Audio Sheet v1

**Klip:** B01-C02 — Pak Darma Menunggu
**Durasi:** 10 detik (0–10 dtk), 3 beat
**Starting image per beat (LOCK):**
- B01 (0–3 dtk): `b01-c02-final-cinematic-image-v1-3.jpg` (Medium Wide Shot, Pak Darma di belakang panggangan kiri depan, kipas di tangan kanan, meja tengah, kasir kanan, jalan kampung tampak)
- B02 (3–7 dtk): `b01-c02-b02-final-cinematic-image-v1-1.jpg` (Medium Close-Up wajah Pak Darma, bagian atas panggangan terlihat di bawah frame, background warung gelap blur)
- B03 (7–10 dtk): `b01-c02-b03-final-cinematic-image-v1-2.jpg` (Over-the-Shoulder, bahu/kepala Pak Darma foreground kiri, jalan kampung kosong background)
**Acuan LOCK:** B01 Scene Design Sheet C02 v1.1 · A&M C02 v1 · Final Cinematic Image C02 v1-3 / B02 v1-1 / B03 v1-2
**Karakter:** Pak Darma (kepala bola putih polos, kemeja krem lusuh, celemek cokelat, sarung gelap). **Kipas bambu tetap di tangan kanannya selama seluruh klip — tidak dilepas, tidak hilang, tidak berpindah tangan.**
**Dialog:** Pak Darma, satu kalimat utuh yang terbagi dua beat — "Sudah hampir tengah malam..." (B02, ~4,0 dtk) dan "...tapi satu orang pun belum datang." (B03, ~8,0–9,5 dtk). TTS dibuat terpisah (voice Pak Darma: rendah, lelah, alami) dan dipasang saat assembly. **Video AI bisu.**
**Pelajaran C01 yang diterapkan di sheet ini (wajib dibaca sebelum render):**
1. **Generator TIDAK bisa mengendalikan magnitudo zoom/push-in secara presisi (terbukti C01-B02: prompt "~10%" menghasilkan ~2× di v1 dan ~50% di v2).** Karena itu, untuk B02 (push-in ~8% per A&M) dan B03 (pan pendek), sheet ini memakai **jalur deterministik sebagai rencana UTAMA (bukan fallback): generate dengan kamera STATIS, lalu tambahkan gerakan kamera di editor (ffmpeg) dengan angka yang persis.** Efek akhirnya sama dengan A&M (push-in pelan / pan pelan), tetapi magnitudonya terkendali penuh. Jangan mengandalkan generator untuk besaran gerakan kamera.
2. **Starting image per beat = Final Cinematic Image beat itu sendiri (BUKAN frame terakhir beat sebelumnya).** Berbeda dengan C01 (satu framing berlanjut), C02 adalah pergantian shot (Medium Wide → Medium Close-Up → Over-the-Shoulder). Cut antar-beat adalah pergantian shot standar, jadi kontinuitas dijaga lewat keadaan karakter (posisi kepala, kipas di tangan kanan, ekspresi) yang cocok di kedua sisi cut, bukan lewat framing yang identik.
3. **Asap + bara:** asap tipis hanya dari panggangan; bara berdenyut redup dan TIDAK membesar jadi nyala api (pelajaran C01 final v1: panel belakang panggangan sempat membesar jadi bidang oranye — sudah diperbaiki dengan koreksi lokal deterministik di C01 v2; jangan ulangi di C02). Bila bara membesar saat generasi, perbaiki dengan koreksi lokal deterministik (maskedmerge frame awal), bukan dengan regenerate berulang.
4. **Audio bawaan generator selalu dibuang** (C01: B01 mean −43,1 dB, B02 mean −31,3 dB walau prompt minta silent). Semua audio (dialog TTS, SFX, musik) dipasang saat assembly.
**Rencana generasi:** 3 generasi video terpisah (satu per beat), masing-masing sesuai durasi beat, 16:9, SILENT (tanpa audio — semua audio dipasang saat editing). **Semua beat digenerate dengan kamera STATIS** (gerakan kamera ditambahkan di editor — lihat per beat). Urutan render: kirim sheet ini untuk review ChatGPT → render B01 → QC B01 frame demi frame → render B02 (statis) → QC B02 → tambah push-in editor → QC ulang → render B03 (statis) → QC B03 → tambah pan editor → QC ulang → gabungkan audio (dialog TTS + SFX + musik) → QC final C02. Baru lanjut C03 setelah C02 lolos QC visual + audio (jangan lanjut hanya karena semua video berhasil dihasilkan).
**Aturan keras:** satu gerakan kamera per beat (di editor, bukan di generasi); jangan ubah komposisi, identitas, properti, atau blocking yang sudah LOCK; jangan tambahkan karakter, kendaraan, lampu baru, atau efek supernatural; jangan crossfade — semua transisi hard cut di editing. Pak Darma tetap berdiri di belakang panggangan selama seluruh klip — tidak berjalan, tidak berpindah tempat. Jalan kampung tetap kosong — tidak ada kendaraan, lampu terang, pelanggan, atau karakter baru.

---

## C02-B01 — PAK DARMA MENGIPASI ARANG (0–3 detik)

**Starting image:** `b01-c02-final-cinematic-image-v1-3.jpg`
**Kamera:** STATIS — tidak ada gerakan kamera sama sekali selama 3 detik. Posisi awal = posisi akhir. (Tidak ada gerakan kamera di beat ini, baik di generasi maupun di editor.)
**Komposisi (LOCK):** Medium Wide Shot, sudut sedikit diagonal dari depan warung. Pak Darma di kiri depan, tepat di belakang panggangan (panggangan menjadi foreground). Meja makan di tengah background, meja kasir jauh di kanan, jalan kampung tampak melalui bagian depan warung. Tubuh Pak Darma tidak menutupi seluruh panggangan.

### Video prompt (image-to-video, bahasa Inggris)

> Animate this exact starting image into a 3-second silent 16:9 cinematic 3D animation.
>
> CAMERA LOCK: The camera is completely static for the entire clip. Keep the exact same camera position, framing, perspective, and composition from the first frame to the last frame. No pan, no tilt, no zoom, no push-in, no tracking, no shake, and no drift.
>
> CHARACTER MOTION — Pak Darma (round white featureless head, worn cream shirt, brown apron, dark sarong, standing behind the charcoal grill in the left foreground):
> • His right hand holds the round flat bamboo fan and moves it slowly side to side in ONE slow fanning swing, fanning the charcoal embers. The fanning is slow, tired, and unhurried — not fast, not energetic.
> • His left hand stays close to the grill without touching the embers.
> • His feet stay planted. He does not walk, step, or change position. His body stays behind the grill the whole time.
> • His head stays bowed down, eyes looking at the embers. He does not look at the road yet.
>
> ENVIRONMENTAL MOTION:
> • Thin smoke rises continuously and slowly from the charcoal grill, gently curving as it rises.
> • The dim orange embers glow slightly brighter because of the fanning, then settle back to a dim pulse. Do not create flames or increase the fire. The wooden back panel behind the grill stays dark brown and must NOT glow orange.
> • Moonlight and all other lighting remain steady.
>
> Everything else remains completely still and unchanged: the warung structure, roof, empty signboard, closed door, tables, benches, cashier table, dirt road, and background trees.
>
> No other people, customers, silhouettes, animals, vehicles, additional buildings, new lights, new objects, or supernatural effects.
>
> Preserve the original composition and the exact placement of all existing objects. The fan must stay in his right hand in every frame.
>
> Silent video. No generated audio, dialogue, narration, text, subtitles, logos, or watermarks.

### Gerakan per detik (acuan A&M v1)

| Waktu | Gerakan |
|---|---|
| 0,0–1,0 dtk | Pak Darma mulai mengipasi arang: kipas bambu di tangan kanan bergerak pelan menyamping (satu ayunan lambat, kiri–kanan). Tangan kiri tetap dekat panggangan tanpa menyentuh bara. Kedua kaki tetap berpijak, tidak melangkah. Mata mengarah ke bawah, ke bara. |
| 1,0–2,0 dtk | Ayunan kipas berlanjut dengan kecepatan yang sama. Bara arang menyala lebih terang karena kipasan; asap tipis naik dari panggangan. |
| 2,0–3,0 dtk | Satu gerakan kipasan selesai. Kipas berhenti sebentar di posisi turun. Bara berderak kecil. Kepala tetap menunduk ke bara. |

**Transisi:** hard cut pada 3,0 dtk ke B02 (pergantian shot ke Medium Close-Up; kepala Pak Darma masih menunduk di kedua sisi cut).
**Output B01:** video 3 detik, 1248×704, 24fps, video-only (audio bawaan generator dibuang).

---

## C02-B02 — WAJAH LELAH PAK DARMA (3–7 detik)

**Starting image:** `b01-c02-b02-final-cinematic-image-v1-1.jpg`
**Kamera:** STATIS saat generasi. Push-in ditambahkan di EDITOR (lihat di bawah) — JANGAN minta push-in ke generator (pelajaran C01: generator tidak bisa mengendalikan magnitudo zoom).
**Komposisi (LOCK):** Medium Close-Up wajah Pak Darma. Bagian atas panggangan masih terlihat di bawah frame. Background warung gelap dan sedikit blur. Bentuk kepala dan sistem wajah tidak berubah (mata titik hitam + mulut sederhana, tanpa alis/hidung/bulu mata).

### Video prompt (image-to-video, bahasa Inggris) — GENERASI STATIS

> Animate this exact starting image into a 4-second silent 16:9 cinematic 3D animation.
>
> CAMERA LOCK: The camera is completely static for the entire clip. Keep the exact same camera position, framing, perspective, and composition from the first frame to the last frame. No pan, no tilt, no zoom, no push-in, no tracking, no shake, and no drift. (The slow push-in for this beat will be added in the editor, not by the generator.)
>
> CHARACTER MOTION — Pak Darma (round white featureless head, worn cream shirt, brown apron, in Medium Close-Up, top of the grill visible at the bottom of the frame):
> • 0,0–1,0 dtk (3,0–4,0 dtk klip): his head stays bowed down toward the embers. His right hand lowers the bamboo fan slightly after one last fanning motion. The fan stays in his right hand.
> • 1,0–2,0 dtk (4,0–5,0 dtk klip): his head slowly lifts up toward the empty village road. His gaze shifts from the embers to the road. His shoulders stay lowered (tired). No other body movement.
> • 2,0–4,0 dtk (5,0–7,0 dtk klip): his head stays lifted, eyes fixed on the road. No further body movement. His expression is weary, disappointed, trying to stay patient — not angry, not crying.
>
> ENVIRONMENTAL MOTION:
> • Thin smoke rises slowly from the grill at the bottom of the frame.
> • The dim orange embers pulse extremely subtly. Do not create flames. The wooden back panel stays dark and must NOT glow orange.
> • The background warung stays dark and slightly blurred. Lighting remains steady.
>
> No other people, customers, silhouettes, animals, vehicles, additional buildings, new lights, new objects, or supernatural effects.
>
> Preserve the original composition and the exact placement of all existing objects. The fan must stay in his right hand in every frame.
>
> Silent video. No generated audio, dialogue, narration, text, subtitles, logos, or watermarks.

### Push-in editor (deterministik, setelah generasi statis lolos QC)

- **Resep ffmpeg (sama seperti C01-B02 yang terbukti):** `zoompan=z='1+0.08*on/95':d=1:x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':s=1248x704:fps=24` (96 frame 24fps, on=0..95, z=1,00→1,08, crop terpusat).
- **Magnitudo:** 100% → 108% selama 4 detik, interpolasi linear, kecepatan konstan sangat pelan. Anchor terpusat (wajah Pak Darma di tengah frame; tidak ada bulan di frame close-up ini, jadi anchor tengah aman).
- **Verifikasi:** ukur lebar fitur wajah/panggangan frame awal vs akhir (harus mengapit target 1,08×); pastikan framing akhir tetap Medium Close-Up (wajah tidak terpotong, panggangan tetap terlihat di bawah frame); pastikan tidak ada pan/tilt/drift.
- **Bila push-in editor menimbulkan masalah** (misalnya wajah terpotong), kurangi magnitudo akhir sedikit (mis. 106%) atau geser anchor — jangan regenerate video dengan meminta push-in ke generator.

### Gerakan per detik (acuan A&M v1)

| Waktu | Gerakan |
|---|---|
| 3,0–4,0 dtk | Push-in editor mulai (dari 100%). Kipas bambu turun sedikit setelah satu gerakan kipasan terakhir (tangan kanan turun pelan, kipas tetap di tangan). Kepala masih menunduk ke arah bara. |
| 4,0–5,0 dtk | Kepala Pak Darma perlahan terangkat ke arah jalan kosong. Tatapan beralih dari bara ke jalan kampung. Dialog mulai: "Sudah hampir tengah malam..." — nada rendah, lelah, alami, bukan marah. |
| 5,0–7,0 dtk | Push-in berlanjut (ke 108%). Kepala tetap terangkat, mata mengarah ke jalan. Dialog selesai diucapkan. Bahu tetap turun (lelah), tidak ada gerakan tubuh lain. |

**Transisi:** hard cut pada 7,0 dtk ke B03 (pergantian shot ke Over-the-Shoulder; kepala Pak Darma sudah terangkat menatap jalan di kedua sisi cut).
**Output B02:** video statis 4 detik → tambah push-in editor → video final 4 detik, 1248×704, 24fps, video-only.

---

## C02-B03 — JALAN MASIH KOSONG (7–10 detik)

**Starting image:** `b01-c02-b03-final-cinematic-image-v1-2.jpg`
**Kamera:** STATIS saat generasi. Pan ditambahkan di EDITOR (lihat di bawah) — JANGAN minta pan ke generator (alasan sama seperti push-in B02: generator tidak bisa mengendalikan besaran gerakan kamera secara presisi).
**Komposisi (LOCK):** Over-the-Shoulder Shot dari belakang/samping Pak Darma. Bahu dan sebagian kepala Pak Darma terlihat di foreground kiri. Jalan kampung kosong memenuhi background. Tidak ada manusia atau kendaraan.

### Video prompt (image-to-video, bahasa Inggris) — GENERASI STATIS

> Animate this exact starting image into a 3-second silent 16:9 cinematic 3D animation.
>
> CAMERA LOCK: The camera is completely static for the entire clip. Keep the exact same camera position, framing, perspective, and composition from the first frame to the last frame. No pan, no tilt, no zoom, no push-in, no tracking, no shake, and no drift. (The slow pan for this beat will be added in the editor, not by the generator.)
>
> CHARACTER MOTION — Pak Darma (seen from behind/side, his shoulder and part of his head in the left foreground, looking at the empty village road):
> • He does NOT walk. His body stays facing the grill. ONLY his head and gaze are directed at the road (his torso and shoulders do not turn).
> • His head stays turned toward the road for the entire beat. No additional body movement.
> • His expression (visible in profile) is disappointed; hope is fading. Not excessive despair.
>
> ENVIRONMENTAL MOTION:
> • Thin smoke rises slowly from the grill (visible at the lower left, behind his shoulder).
> • The dim orange embers pulse extremely subtly. Do not create flames. The wooden back panel stays dark and must NOT glow orange.
> • The empty village road stays completely empty — no people, no vehicles, no lights.
> • Moonlight and all other lighting remain steady.
>
> No other people, customers, silhouettes, animals, vehicles, additional buildings, new lights, new objects, or supernatural effects.
>
> Preserve the original composition and the exact placement of all existing objects. The fan stays in his right hand (low, at his side) in every frame where it is visible.
>
> Silent video. No generated audio, dialogue, narration, text, subtitles, logos, or watermarks.

### Pan editor (deterministik, setelah generasi statis lolos QC)

- **Arah:** pan ke KANAN (mengikuti arah tatapan Pak Darma menuju jalan di kanan frame).
- **Resep ffmpeg:** crop jendela 1180×704 yang bergeser dari x=0 ke x=68 selama 3 detik (72 frame), lalu scale kembali ke 1248×704. Filter: `crop=1180:704:x='68*n/71':y=0,scale=1248:704:flags=lanczos,setsar=1` (n=0..71, pergeseran linear, kecepatan konstan sangat pelan).
- **Magnitudo:** pergeseran total ~68px (~5,5% lebar frame) — pan PENDEK sesuai A&M. Kehilangan resolusi minimal (1180→1248 = upscale ~1,06×).
- **Verifikasi:** pastikan framing awal = framing akhir kecuali pergeseran ke kanan (jalan lebih terlihat di kanan, bahu Pak Darma sedikit lebih ke kiri); pastikan tidak ada tilt, zoom, atau lompatan; pastikan jalan tetap kosong dan tidak ada objek baru yang masuk dari tepi kanan.
- **Bila pan editor menimbulkan masalah** (misalnya objek penting terpotong di tepi), kurangi pergeseran total (mis. 48px) — jangan regenerate video dengan meminta pan ke generator.

### Gerakan per detik (acuan A&M v1)

| Waktu | Gerakan |
|---|---|
| 7,0–8,0 dtk | Pan editor mulai. Pak Darma TIDAK berjalan; tubuh tetap menghadap panggangan. HANYA kepala dan pandangan yang mengarah ke jalan (torso dan bahu tidak ikut berputar). |
| 8,0–9,0 dtk | Pan berlanjut. Dialog: "...tapi satu orang pun belum datang." — jeda kecil sebelum bagian akhir kalimat. Kepala tetap menghadap jalan. |
| 9,0–10,0 dtk | Pan selesai di posisi akhir. Pak Darma tetap memandangi jalan yang kosong. Tidak ada gerakan tubuh tambahan. |

**Transisi:** hard cut pada 10,0 dtk ke C03 (C03 membuka dengan Bu Rini menghampiri Pak Darma).
**Output B03:** video statis 3 detik → tambah pan editor → video final 3 detik, 1248×704, 24fps, video-only.

---

## AUDIO SHEET — C02 (dipasang saat editing, BUKAN di klip AI)

**Prinsip:** klip AI bisu; VO/SFX/musik dipasang saat assembly. Audio Bahasa Indonesia + SFX + musik (aturan proyek 11 Des 07:37 WIB). Melanjutkan atmosfer C01 (jangkrik + angin + bara + ambient minor) agar B01 terasa satu kesatuan — jangan ganti bed audio antar-klip.

### Dialog / TTS (Pak Darma — voice rendah, lelah, alami, bukan marah)

| Waktu | Dialog | Catatan |
|---|---|---|
| ~4,0 dtk (B02) | "Sudah hampir tengah malam..." | Nada rendah, lelah, alami. Masuk saat kepala Pak Darma terangkat ke jalan (4,0–5,0 dtk). Satu kalimat dengan B03 — beri jeda natural di akhir (tanda "..."). |
| ~8,0–9,5 dtk (B03) | "...tapi satu orang pun belum datang." | Lanjutan kalimat yang sama. Jeda kecil sebelum "belum datang" (catatan QC ChatGPT di A&M: jangan dipaksakan bertempo cepat hanya agar selesai sebelum 9,5 dtk; beri jeda kecil, tapi selesaikan sebelum cut di 10,0 dtk). Nada tetap lelah dan natural. |

- **TTS dibuat terpisah per bagian** (dua klip TTS: satu untuk B02, satu untuk B03), voice Pak Darma (avocado_v2:vg_id_m44, Bahasa Indonesia). Ditempatkan di timeline assembly pada waktu di atas; verifikasi kata-per-kata + volume per detik sebelum mux (aturan audio dub proyek).
- **Video AI bisu** — dialog TIDAK ada di klip AI; mulut Pak Darma adalah garis sederhana (tidak ada lip-sync). Dialog adalah VO yang dipasang saat assembly.

### SFX (sinkron dengan gambar)

| Waktu | SFX |
|---|---|
| 0,0–3,0 dtk (B01) | Kipas bambu menggesek udara di tiap ayunan (sinkron dengan gerakan kipas 0,0–3,0 dtk); bara arang berderak halus; angin malam + jangkrik sebagai bed (lanjutan C01). |
| 3,0–4,0 dtk (B02 awal) | Satu gerakan kipasan terakhir (kipas turun pelan); bara kecil; angin; jangkrik berlanjut. |
| 4,0–7,0 dtk (B02) | Bara kecil; angin; suara malam tetap terdengar di belakang dialog (jangan menutupi dialog). |
| 7,0–10,0 dtk (B03) | Angin malam sedikit lebih terdengar; jangkrik; bara panggangan. Musik ambient tetap lembut. |
| Sepanjang klip | Jangkrik + angin malam sebagai bed (sama seperti C01, agar kontinuitas B01 terjaga). |

### Musik

- Ambient minor sangat tipis (drone akor A minor rendah, sama seperti C01), masuk sejak 0,0 dtk.
- Tetap tipis sepanjang klip; volume TIDAK naik.
- Jangan memakai musik horor mengejutkan (tanpa sting, tanpa jump-scare).

### Mixing (assembly)

- Target loudness: −14 LUFS (standar proyek).
- Batas true peak maksimum: −1 dBTP. **Pelajaran C01:** karena encoding AAC menambah ~0,16–0,22 dB overshoot, targetkan true peak −1,3 dBTP di WAV sebelum mux agar hasil akhir AAC tetap di bawah −1 dBTP.
- Dialog TTS harus jelas di atas bed (jangkrik + angin + bara di bawah dialog, bukan di atasnya).
- Verifikasi kata-per-kata dialog TTS + volume per detik sebelum mux.

---

## QC CHECKLIST — VIDEO RENDER C02 (cek pada video aktual, bukan gambar diam)

### B01 (0–3 dtk, statis, mengipasi)
- [ ] Kamera benar-benar statis — tidak ada drift, zoom, atau goyangan (bandingkan frame 0,0 dtk vs 3,0 dtk).
- [ ] Kipas bergerak pelan menyamping (satu ayunan lambat) di tangan KANAN Pak Darma — kipas tidak berpindah tangan, tidak hilang, tidak jadi dua.
- [ ] Tangan kiri tetap dekat panggangan tanpa menyentuh bara; kaki tidak melangkah; tubuh tetap di belakang panggangan.
- [ ] Kepala tetap menunduk ke bara (tidak menoleh ke jalan dulu).
- [ ] Bara menyala sedikit lebih terang karena kipasan, lalu kembali berdenyut redup — TIDAK membesar jadi api; panel belakang panggangan tetap gelap (tidak oranye).
- [ ] Asap tipis naik terus-menerus dari panggangan dan melengkung tipis.
- [ ] Tidak ada karakter, kendaraan, lampu baru, atau objek baru yang muncul.
- [ ] Framing identik dengan Final Cinematic Image B01 (Medium Wide Shot diagonal, panggangan kiri depan, meja tengah, kasir kanan, jalan tampak).
- [ ] Stabilitas properti: bentuk atap, papan nama kosong, pintu tertutup, meja, bangku, dan panggangan tidak berubah bentuk selama video berjalan.
- [ ] Asap berasal dari panggangan yang benar — bukan dari atap, tanah, atau lokasi lain.
- [ ] Kestabilan cahaya: bulan tetap stabil; cahaya bara tidak menghasilkan flicker kasar pada seluruh bangunan.

### B02 (3–7 dtk, statis → push-in editor 100%→108%)
- [ ] Generasi statis: kamera benar-benar statis (bandingkan frame awal vs akhir SEBELUM push-in editor).
- [ ] Kepala Pak Darma terangkat perlahan ke arah jalan pada 4,0–5,0 dtk (tidak mendadak, tidak terlalu cepat).
- [ ] Kipas turun sedikit setelah satu gerakan kipasan terakhir (3,0–4,0 dtk) — kipas tetap di tangan kanan, tidak hilang.
- [ ] Bahu tetap turun (lelah); tidak ada gerakan tubuh lain (tidak melangkah, tidak berputar).
- [ ] Push-in editor: halus, konstan, ~8% total (ukur lebar fitur wajah/panggangan awal vs akhir — harus mengapit target 1,08×); tanpa pan, tilt, atau lompatan.
- [ ] Framing akhir tetap Medium Close-Up (wajah tidak terpotong, panggangan tetap terlihat di bawah frame).
- [ ] Bara berdenyut redup; panel belakang panggangan tetap gelap; asap tipis naik dari panggangan di bawah frame.
- [ ] Tidak ada karakter, kendaraan, lampu baru, atau objek baru yang muncul.
- [ ] Cut 3,0 dtk dari B01 mulus sebagai pergantian shot: keadaan karakter cocok (kepala menunduk + kipas di tangan kanan di kedua sisi cut).

### B03 (7–10 dtk, statis → pan editor ke kanan ~68px)
- [ ] Generasi statis: kamera benar-benar statis (bandingkan frame awal vs akhir SEBELUM pan editor).
- [ ] Pak Darma TIDAK berjalan; tubuh tetap menghadap panggangan; HANYA kepala/pandangan ke jalan (torso dan bahu tidak ikut berputar).
- [ ] Pan editor: halus, konstan, ke kanan, ~68px total (~5,5% lebar frame); tanpa tilt, zoom, atau lompatan.
- [ ] Framing akhir: jalan lebih terlihat di kanan, bahu Pak Darma sedikit lebih ke kiri; tidak ada objek penting yang terpotong di tepi.
- [ ] Jalan tetap kosong — tidak ada manusia, kendaraan, atau lampu baru yang masuk frame.
- [ ] Bara berdenyut redup; panel belakang panggangan tetap gelap; asap tipis naik.
- [ ] Tidak ada karakter, kendaraan, lampu baru, atau objek baru yang muncul.
- [ ] Cut 7,0 dtk dari B02 mulus sebagai pergantian shot: keadaan karakter cocok (kepala sudah terangkat menatap jalan di kedua sisi cut).

### Umum
- [ ] 16:9, durasi per beat benar (B01 3 dtk, B02 4 dtk, B03 3 dtk), silent (audio bawaan generator dibuang bila ada).
- [ ] Tidak ada teks, subtitle, logo, atau watermark di video.
- [ ] Tidak ada efek supernatural (tanpa cahaya aneh, tanpa bayangan makhluk).
- [ ] Kipas bambu tetap di tangan kanan Pak Darma di SEMUA beat dan SEMUA frame.
- [ ] Jalan kampung tetap kosong di seluruh klip.

**Bila salah satu cek gagal:** jangan lanjut ke C03 — perbaiki prompt/generasi C02 dulu (aturan ChatGPT: jangan membuat banyak prompt sekaligus tanpa menguji hasil pertama; kegagalan gerakan atau konsistensi di satu beat harus diperbaiki sebelum pola kesalahan itu terbawa ke beat berikutnya). Pertahankan standar C01: gerakan tidak berlebihan, kamera sesuai A&M, suara atmosfer tidak monoton, dan QC per beat sebelum lanjut.
