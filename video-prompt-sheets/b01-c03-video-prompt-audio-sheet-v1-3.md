# B01 — C03 BU RINI DAN BUKU UTANG
## Video Prompt + Audio Sheet v1.3

**Klip:** B01-C03 — Bu Rini dan Buku Utang
**Durasi:** 10 detik (0–10 dtk), 3 beat, pembagian 2+4+4
**Starting image per beat (LOCK — Final Cinematic Images v2, LOCK 3/3):**
- B01 (0–2 dtk): `b01-c03-b01-final-cinematic-image-v2.jpg` (Medium Wide Shot, Bu Rini dekat kasir kanan masih bersiap berjalan menuju panggangan, Pak Darma kiri di belakang panggangan kepala menunduk ke bara, kipas bulat rendah di tangan kanan, satu buku tertutup cokelat dipegang Bu Rini kedua tangan, satu panggangan kotak kayu kiri depan)
- B02 (2–6 dtk): `b01-c03-b02-final-cinematic-image-v2-1.jpg` (Medium Two-Shot, Pak Darma kiri + Bu Rini kanan sudah berhenti di sisi kanan panggangan, buku DATAR di level perut kedua tangan, kepala Pak Darma menunduk ke panggangan, kipas rendah di tangan kanan, panggangan kiri bawah, kasir kanan latar)
- B03 (6–10 dtk): `b01-c03-b03-final-cinematic-image-v2.jpg` (Medium Close-Up Pak Darma, kepala sudah menoleh ~8–10° ke Bu Rini, bahu masih datar, Bu Rini foreground kanan sedikit blur tetap memegang satu buku cokelat sedikit terangkat, kipas di sisi bawah sebagian terpotong tepi frame, panggangan sebagian terlihat kiri bawah)
**Acuan LOCK:** B01 Scene Design Sheet C03 v1 (2+4+4) · A&M C03 v1.1 · Final Cinematic Images C03 v2 (B01 v2 + B02 v2.1 + B03 v2, LOCK 3/3, 11 Des ~19:14 WIB)
**Karakter:** Pak Darma (kepala bola putih polos, kemeja krem lusuh, celemek cokelat, sarung gelap; kipas bambu bulat datar tetap di tangan kanannya) dan Bu Rini (blus hijau tua, rok panjang, rambut hitam sanggul; memegang SATU buku utang tertutup cokelat).
**Dialog:** dua kalimat, satu per pembicara, tempo ~130 wpm (jangan dipercepat — pembagian 2+4+4 dipilih supaya dialog muat pada tempo natural lelah):
- Bu Rini (B02): "Mas, uang belanja? Utang kita jatuh tempo." — 7 kata, 3,23 dtk bicara, **2,55–5,78 dtk**, tahan reaksi 5,78–6,00 dtk.
- Pak Darma (B03): "Aku sudah mencoba, Rin. Warung tetap sepi." — 7 kata (bukan 8 seperti tertulis di A&M v1.1 — lihat Koreksi hitungan di bawah), 3,69 dtk jendela bicara, **6,20–9,89 dtk**, tahan akhir 9,89–10,00 dtk, hard cut 10,00 dtk. Jangan memotong jeda alami antara "Rin." dan "Warung".
- TTS dibuat terpisah per pembicara (Bu Rini: voice avocado_v2:vg_id_f32; Pak Darma: voice avocado_v2:vg_id_m44 — lihat Audio Sheet) dan dipasang saat assembly. **Video AI bisu.**
**Status:** v1.3 — revisi per QC ChatGPT atas v1.2 (REVISE MINOR, 11 Des ~19:31 WIB), 1/1 tambahan tersisa diterapkan; MENUNGGU pemeriksaan akhir ChatGPT atas bagian yang berubah saja sebelum render. Jangan render sebelum sheet ini PASS.
**Koreksi hitungan (bukan perubahan LOCK):** kalimat Pak Darma "Aku sudah mencoba, Rin. Warung tetap sepi." berisi **7 kata** (Aku / sudah / mencoba, / Rin. / Warung / tetap / sepi.), bukan 8 kata seperti tertulis di A&M v1.1. Teks dialog dan jendela timing (6,20–9,89 dtk = 3,69 dtk) TIDAK berubah — keduanya LOCK. Konsekuensinya: pada tempo 130 wpm, 7 kata membutuhkan ~3,23 dtk, sehingga ada kelonggaran ~0,46 dtk di dalam jendela 3,69 dtk. **Jangan mempercepat TTS untuk mengisi jendela** — biarkan jeda alami setelah "Rin." menyerap kelonggaran, atau biarkan kalimat selesai sedikit sebelum 9,89 dtk dan tahan ekspresi sampai hard cut. Mulut bergerak lembut selama jendela dialog (sinkron tingkat jendela, bukan fonem — generator tidak bisa mengikuti audio TTS karena video digenerate tanpa audio); untuk Pak Darma, mulut bergerak dalam tiga fase: bergerak saat mengucapkan "Aku sudah mencoba, Rin.", menutup selama jeda alami setelah "Rin.", lalu bergerak lagi saat mengucapkan "Warung tetap sepi." dan menutup setelah kalimat selesai (lihat per beat). Kalimat Bu Rini terverifikasi: 7 kata dalam 3,23 dtk = 130,0 wpm tepat.

**Revisi v1 → v1.1 (per QC ChatGPT atas v1, REVISE 11 Des ~19:20 WIB) — 6/6 selesai:**
- [x] 1. B01: instruksi rambut Bu Rini diperbaiki — pertahankan sanggul hitam yang sudah ada di starting image; larangan hanya untuk rambut tambahan ("Preserve her existing black hair bun exactly as shown in the starting image. Do not add any extra hair, hairstyles, or hair accessories.").
- [x] 2. B02: koreksi instruksi rambut yang sama diterapkan.
- [x] 3. B01: catatan arah pan diperbaiki — kamera pan ke kiri, isi gambar bergeser ke kanan ~23px (jendela crop x=23→0); resep ffmpeg TIDAK dibalik; catatan "kasir dan Bu Rini tampak lebih ke kiri di akhir pan" dihapus; pembesaran tetap 5,76% yang diungkapkan jujur bukan kegagalan.
- [x] 4. B03: jeda mulut tertutup setelah "Rin." dijelaskan — instruksi mulut window-synchronized (bukan fonem), mulut tetap tertutup selama jeda alami setelah "Rin." sampai akhir jendela; tidak ada klaim generator bisa mengikuti audio TTS. [DIKOREKSI di v1.2: frasa "sampai akhir jendela" salah makna — mulut bergerak lagi untuk "Warung tetap sepi."; lihat Revisi v1.1 → v1.2.]
- [x] 5. Audio: Bu Rini memakai voice perempuan dewasa berbeda — avocado_v2:vg_id_f32 ("Considerate Bell", F, Indonesia, Warm); Pak Darma tetap avocado_v2:vg_id_m44.
- [x] 6. Audio assembly: konstruksi VO bed 10 detik dijelaskan — silence 0–2,55 dtk, TTS Bu Rini di 2,55 dtk, silence sampai 6,20 dtk, TTS Pak Darma di 6,20 dtk, silence sampai 10,00 dtk; lalu amix 2-input dengan ambience bed tanpa adelay.
Tidak ada perubahan lain: gerakan, timing, framing, teks dialog, dan bagian yang sudah PASS di v1 tidak diubah.

**Revisi v1.1 → v1.2 (per QC ChatGPT atas v1.1, REVISE MINOR 11 Des ~19:27 WIB) — 2/2 selesai:**
- [x] 1. B03: instruksi mulut diperbaiki — frasa v1.1 "and until the end of the window" salah makna (mulut akan tetap tertutup setelah "Rin." sampai akhir jendela, padahal setelah jeda Pak Darma masih mengucapkan "Warung tetap sepi."). Diganti dengan teks ChatGPT verbatim: "Mouth animation is window-synchronized, not phoneme-synchronized. The mouth moves gently during the dialogue window. Include a brief natural closed-mouth pause after the first sentence, corresponding to the pause after "Rin." The mouth remains still before the dialogue begins and after the final spoken word. Do not create lip shapes, teeth, or jaw movement. The final TTS recording will be aligned to this same dialogue window during editing." Mulut bergerak dalam tiga fase: bergerak saat "Aku sudah mencoba, Rin.", menutup selama jeda alami, bergerak lagi saat "Warung tetap sepi.", lalu menutup setelah kalimat selesai. Diterapkan di prompt B03 verbatim + semua bagian terkait (Koreksi hitungan, Pelajaran 3, tabel audio, bullet Video AI bisu, checklist B03). Instruksi mulut Bu Rini TIDAK diubah (bergerak lembut hanya 2,55–5,78 dtk, sudah PASS).
- [x] 2. Mixing: pengaman durasi aktual VO bed ditambahkan — ukur durasi aktual tiap file TTS sebelum membangun VO bed; hitung segmen silence dari durasi terukur agar Bu Rini mulai tepat di 2,55 dtk dan Pak Darma tepat di 6,20 dtk; pertahankan jeda alami di dalam TTS Pak Darma setelah "Rin."; jangan mempercepat atau time-stretch; bila file TTS melebihi jendelanya, regenerate atau sesuaikan delivery natural sebelum assembly; jangan tumpang-tindih dialog atau geser pembicara berikutnya; verifikasi VO bed akhir tepat 10,000 detik. Timeline final VO bed dinyatakan eksplisit (silence 0,00–2,55; TTS Bu Rini 2,55–5,78; jeda 5,78–6,20; TTS Pak Darma 6,20–9,89; silence akhir 9,89–10,00). Concat demuxer boleh dipakai, asalkan seluruh segmen memiliki parameter audio yang kompatibel dan hasil akhirnya tetap 10.000 detik.
Tidak ada perubahan lain: gerakan, timing, framing, teks dialog, resep pan/push-in, dan keempat item yang sudah PASS di v1.1 (rambut B01+B02, arah pan B01, voice Bu Rini avocado_v2:vg_id_f32, konsep VO bed) tidak diubah.

**Revisi v1.2 → v1.3 (per QC ChatGPT atas v1.2, REVISE MINOR 11 Des ~19:31 WIB) — 1/1 selesai:**
- [x] 1. Mixing: pengaman silence untuk TTS yang LEBIH PENDEK dari jendelanya ditambahkan — bila salah satu file TTS lebih pendek dari jendela timeline yang disediakan, pertahankan posisi mulai persisnya dan isi sisa waktu di dalam jendela itu dengan silence; jangan geser pembicara berikutnya lebih awal; jangan memendekkan jeda; verifikasi VO bed akhir tetap tepat 10,000 detik setelah menambahkan silence. Contoh: TTS Bu Rini selesai pada 5,65 dtk (bukan 5,78 dtk) → posisi mulai Pak Darma tetap 6,20 dtk, selisih 0,13 dtk diisi silence; TTS Pak Darma selesai sebelum 9,89 dtk → tambahkan silence setelah kalimat selesai sampai batas 9,89 dtk. Teks persis ChatGPT ditambahkan tepat setelah pengaman durasi aktual di bagian Mixing. Ini melengkapi konstruksi VO bed tanpa mengubah satu pun timing LOCK.
Tidak ada perubahan lain: instruksi mulut B03 (PASS di v1.2), pengaman durasi aktual VO bed (PASS di v1.2), instruksi rambut B01+B02, arah pan B01, voice Bu Rini avocado_v2:vg_id_f32, konsep VO bed, gerakan, timing, framing, teks dialog, hitungan kata Pak Darma (7 kata), resep pan/push-in, dan semua bagian lain yang sudah PASS tidak diubah.

**Pelajaran C01 + C02 yang diterapkan di sheet ini (wajib dibaca sebelum render):**
1. **Generator TIDAK bisa mengendalikan magnitudo zoom/push-in/pan secara presisi (terbukti C01-B02: prompt "~10%" menghasilkan ~2× di v1 dan ~50% di v2).** Karena itu, untuk B01 (pan ~23px) dan B03 (push-in ~8%), sheet ini memakai **jalur deterministik sebagai rencana UTAMA (bukan fallback): generate dengan kamera STATIS, lalu tambahkan gerakan kamera di editor (ffmpeg) dengan angka yang persis.** B02 sepenuhnya statis (generasi + editor). Jangan mengandalkan generator untuk besaran gerakan kamera.
2. **Starting image per beat = Final Cinematic Image beat itu sendiri (BUKAN frame terakhir beat sebelumnya).** C03 adalah pergantian shot (Medium Wide → Medium Two-Shot → Medium Close-Up). Cut antar-beat adalah pergantian shot standar, jadi kontinuitas dijaga lewat keadaan karakter (posisi kepala, posisi buku, kipas di tangan kanan, ekspresi) yang cocok di kedua sisi cut, bukan lewat framing yang identik.
3. **Mulut bergerak selama jendela dialog — BERBEDA dengan C02.** Di C02 mulut Pak Darma diam (garis sederhana, dialog murni VO). Di C03, A&M v1.1 LOCK mengharuskan mulut bergerak selama jendela dialog (Bu Rini 2,55–5,78 dtk; Pak Darma 6,20–9,89 dtk) dan diam di luar jendela itu. Sinkronisasi adalah **tingkat jendela, bukan fonem**: generator menganimasikan garis mulut sederhana membuka-menutup lembut di dalam jendela dialog, dan TTS dipasang pada jendela yang sama saat assembly. Untuk Pak Darma, mulut bergerak dalam tiga fase selama jendela 6,20–9,89 dtk: bergerak saat "Aku sudah mencoba, Rin.", menutup selama jeda alami setelah "Rin.", lalu bergerak lagi saat "Warung tetap sepi." dan menutup setelah kalimat selesai — generator tidak bisa mengikuti audio TTS (video digenerate tanpa audio), jadi instruksi mulut adalah sinkron jendela, bukan lip-sync fonem. Mulut tetap garis sederhana — tanpa bibir, gigi, atau gerakan rahang. Pembicara yang tidak berdialog mulutnya DIAM (Pak Darma di B02, Bu Rini di B03).
4. **Asap + bara:** asap tipis hanya dari panggangan; bara berdenyut redup dan TIDAK membesar jadi nyala api (pelajaran C01 final v1: panel belakang panggangan sempat membesar jadi bidang oranye — sudah diperbaiki dengan koreksi lokal deterministik di C01 v2; jangan ulangi di C03). Bila bara membesar saat generasi, perbaiki dengan koreksi lokal deterministik (masked merge frame awal), bukan dengan regenerate berulang.
5. **Pan editor dapat memotong properti kontinuitas di tepi frame (pelajaran C02-B03: pan 68px memotong kipas hampir habis, 35px aman).** Cek frame akhir pan B01 terhadap SEMUA properti LOCK (kipas, panggangan, kasir, buku), bukan hanya kepala/bahu.
6. **Audio bawaan generator selalu dibuang** (C01: B01 mean −43,1 dB, B02 mean −31,3 dB walau prompt minta silent). Semua audio (dialog TTS, SFX, musik) dipasang saat assembly.
7. **Bed ambience dibangun dari raw mix klip sebelumnya yang diperpanjang crossfade-loop, bukan stem mentah yang punya fade-in awal** (pelajaran C02: stem punya fade-in awal dan terbaca restart). Verifikasi level 100 ms pertama sama dengan bed C02 (lihat Audio Sheet).
8. **True peak diverifikasi setelah mux AAC** (overshoot ~0,16–0,22 dB; target WAV ~−1,3 sampai −1,5 dBTP bila batas akhir −1 dBTP).
**Rencana generasi:** 3 generasi video terpisah (satu per beat), masing-masing sesuai durasi beat, 16:9, SILENT (tanpa audio — semua audio dipasang saat editing). **Semua beat digenerate dengan kamera STATIS** (gerakan kamera ditambahkan di editor — lihat per beat). Urutan render: sheet v1.3 lolos review ChatGPT (PASS — BOLEH DIRENDER) → render B01 (2 dtk) → QC B01 frame demi frame → tambah pan editor → QC ulang → render B02 (4 dtk, statis) → QC B02 → render B03 (4 dtk, statis) → QC B03 → tambah push-in editor → QC ulang → gabungkan audio (dialog TTS + SFX + musik) → QC final C03. Baru lanjut C04 setelah C03 lolos QC visual + audio (jangan lanjut hanya karena semua video berhasil dihasilkan). **Jangan render B02 sebelum B01 lolos QC frame demi frame. Jangan render apa pun sebelum limit video harian generator dipastikan sudah reset (limit habis 11 Des sore, error 429 video_daily_budget_exhausted ~17:44 WIB — jangan mengulang generate setelah 429).**
**Aturan keras:** satu gerakan kamera per beat (di editor, bukan di generasi); B02 tanpa gerakan kamera sama sekali; jangan ubah komposisi, identitas, properti, atau blocking yang sudah LOCK; jangan tambahkan karakter, kendaraan, lampu baru, atau efek supernatural; jangan crossfade — semua transisi hard cut di editing. Pak Darma tetap berdiri di belakang panggangan selama seluruh klip — tidak berjalan, tidak berpindah tempat. Bu Rini hanya berjalan di B01; di B02 dan B03 ia diam di tempat. Jalan kampung tetap kosong — tidak ada kendaraan, lampu terang, pelanggan, atau karakter baru.

---

## C03-B01 — BU RINI MUNCUL DARI KASIR (0–2 detik)

**Starting image:** `b01-c03-b01-final-cinematic-image-v2.jpg`
**Kamera:** STATIS saat generasi. Pan ditambahkan di EDITOR (lihat di bawah) — JANGAN minta pan ke generator (pelajaran C01: generator tidak bisa mengendalikan besaran gerakan kamera).
**Komposisi (LOCK):** Medium Wide Shot. Pak Darma di belakang panggangan, sisi kiri komposisi. Bu Rini muncul dari area dekat kasir di sisi kanan. Panggangan di kiri depan. Ruang kosong kanan antara kasir dan panggangan terlihat jelas sebagai jalur berjalan. Dua meja dan bangku tetap di tengah, tidak berpindah. Jalan kampung kosong tetap terlihat di latar depan.

### Video prompt (image-to-video, bahasa Inggris) — GENERASI STATIS

> Animate this exact starting image into a 2-second silent 16:9 cinematic 3D animation.
>
> CAMERA LOCK: The camera is completely static for the entire clip. Keep the exact same camera position, framing, perspective, and composition from the first frame to the last frame. No pan, no tilt, no zoom, no push-in, no tracking, no shake, and no drift. (The slow pan to the left for this beat will be added in the editor, not by the generator.)
>
> CHARACTERS:
> • Bu Rini (dark green blouse, long skirt; preserve her existing black hair bun exactly as shown in the starting image — do not add any extra hair, hairstyles, or hair accessories; same round white head, two small black dot eyes, simple mouth as in the starting image; do not add eyebrows, a nose, eyelashes, or any extra facial details): she walks slowly from the cashier area on the right side of the frame toward the right side of the charcoal grill, moving to the LEFT across the screen. She walks at about 0.5–0.6 metres per second, covering about 0.7–0.9 metres in total, with small natural steps — both feet alternating on the ground, never floating or gliding. She eases gently to a stop beside the grill by the end of the clip, her body facing Pak Darma. Her expression is worried, gentle, and slightly tired — not angry. Her gaze stays toward Pak Darma while she walks. She holds exactly ONE closed brown debt book with BOTH hands in front of her stomach the whole time. The book stays closed, flat, and at stomach level; it never opens, flips, changes hands, or changes size. There is no second book anywhere.
> • Pak Darma (round white head, worn cream shirt, brown apron, dark sarong, standing behind the charcoal grill on the left; same two small black dot eyes and simple mouth as in the starting image; do not remove the eyes or mouth; do not add eyebrows, a nose, eyelashes, hair, or any extra facial details): he stays COMPLETELY still. His head stays bowed down toward the embers. His torso and feet do not move. His right hand holds the round flat bamboo fan LOW at his side — he does not lift, swing, or wave the fan; there is no fanning motion at all. Only the faintest ambient breathing. His mouth stays still; there is no dialogue in this beat.
>
> ENVIRONMENTAL MOTION:
> • Thin smoke rises continuously and slowly from the charcoal grill, gently curving as it rises. The smoke must remain thin and must not become a dense plume.
> • The grill contains only small, dim red-orange charcoal embers at the bottom. The dim embers pulse extremely subtly. Do not generate visible flame tongues, fire jets, large glowing orange areas, flying sparks, or an expanding fire. The wooden rear panel behind the grill must remain dark brown throughout.
> • The fog drifts extremely slowly. The moon stays fixed. All other lighting remains steady.
> • The two tables and benches in the middle, the cashier on the right, the wooden wall, the empty signboard, and the closed door stay completely still.
>
> Everything else remains completely still and unchanged.
>
> No other people, customers, silhouettes, animals, vehicles, additional buildings, new lights, new objects, or supernatural effects.
>
> Preserve the original composition and the exact placement of all existing objects. The fan must stay in Pak Darma's right hand in every frame. The book must stay in Bu Rini's hands in every frame.
>
> Silent video. No generated audio, dialogue, narration, text, subtitles, logos, or watermarks.

### Pan editor (deterministik, setelah generasi statis lolos QC)

- **Arah:** pan ke KIRI (mengikuti Bu Rini yang bergerak ke kiri layar).
- **Resep ffmpeg:** crop jendela 1180×704 yang bergeser dari x=23 menuju x=0 selama 2 detik (48 frame), lalu scale kembali ke 1248×704. Filter: `crop=1180:704:x='23-23*n/47':y=0,scale=1248:704:flags=lanczos,setsar=1` (n=0..47, pergeseran linear, kecepatan konstan sangat pelan).
- **Magnitudo:** pergeseran total ~23px (~1,8% lebar frame) — pan PENDEK sesuai A&M (proporsional terhadap pan 35px/3 dtk C02-B03). Arah kamera ke kiri; isi gambar bergeser ke kanan ~23px (jendela crop bergerak x=23→0).
- **CATATAN PENTING (sama seperti C02-B03):** crop 1180px yang diperbesar ke 1248px berarti ada **pembesaran tetap ~5,76% pada seluruh beat**, di samping pergeseran horizontal. Jadi hasil edit ini adalah **pan dengan pembesaran tetap ~5,76%, BUKAN pan murni** dengan ukuran gambar yang sama seperti sumber. Jangan menganggap resep ini sudah menghasilkan pan murni. Bila QC menemukan pembesaran ini mengganggu, kurangi pergeseran atau terima pembesaran sebagai bagian dari framing — jangan regenerate video dengan meminta pan ke generator.
- **Verifikasi:** pastikan framing awal = framing akhir kecuali pergeseran kamera ke kiri — selama kamera bergerak ke kiri, objek dan latar bergeser sedikit ke kanan pada frame (jendela crop bergerak x=23→0, jadi isi gambar bergeser ke kanan ~23px). Bu Rini tetap terlihat di sisi kanan dan bergerak ke kiri. Pastikan tidak ada tilt, zoom tambahan, atau lompatan; pastikan pan tidak memotong kipas, panggangan, kasir, atau buku di tepi frame (pelajaran C02-B03); pastikan skala gambar tidak berubah selama pan (selain pembesaran tetap 5,76% yang sudah dicatat).
- **Bila pan editor menimbulkan masalah** (misalnya objek penting terpotong di tepi), kurangi pergeseran total — jangan regenerate video dengan meminta pan ke generator.

### Gerakan per detik (acuan A&M v1.1)

| Waktu | Gerakan |
|---|---|
| 0,00–0,15 dtk | Bu Rini bersiap: tubuh sedikit condong ke arah jalur berjalan, buku stabil di depan perut. Pak Darma diam, kepala menunduk ke panggangan. |
| 0,15–0,55 dtk | Langkah pertama Bu Rini ke kiri layar menjauhi kasir. |
| 0,55–1,20 dtk | Langkah kedua + lanjutan perpindahan pendek menuju sisi kanan panggangan. |
| 1,20–1,70 dtk | Bu Rini memperlambat langkah dengan easing lembut. |
| 1,70–2,00 dtk | Bu Rini berhenti di sisi kanan panggangan, tubuh menghadap Pak Darma, buku tetap di depan perut. Pak Darma tetap diam, kipas rendah di tangan kanan. |

**Transisi:** hard cut pada 2,00 dtk ke B02 (pergantian shot ke Medium Two-Shot; Bu Rini sudah berhenti di sisi kanan panggangan di kedua sisi cut; buku di kedua tangan di depan perut; Pak Darma masih di belakang panggangan, kepala ke panggangan; kipas tetap di tangan kanan rendah).
**Output B01:** video statis 2 detik → tambah pan editor → video final 2 detik, 1248×704, 24fps, video-only (audio bawaan generator dibuang).

---

## C03-B02 — BU RINI MENYAMPAIKAN KEKHAWATIRAN (2–6 detik)

**Starting image:** `b01-c03-b02-final-cinematic-image-v2-1.jpg`
**Kamera:** STATIS sepenuhnya 4 detik — tanpa pan, zoom, dolly, tilt, atau reframing, baik di generasi maupun di editor.
**Komposisi (LOCK):** Medium Two-Shot. Pak Darma di kiri, di belakang panggangan. Bu Rini di kanan Pak Darma, jarak sekitar satu hingga satu setengah langkah. Buku utang terlihat jelas di tangan Bu Rini. Panggangan terlihat di kiri bawah. Kasir tetap di sisi kanan latar.

### Video prompt (image-to-video, bahasa Inggris) — GENERASI STATIS

> Animate this exact starting image into a 4-second silent 16:9 cinematic 3D animation.
>
> CAMERA LOCK: The camera is completely static for the entire clip. Keep the exact same camera position, framing, perspective, and composition from the first frame to the last frame. No pan, no tilt, no zoom, no push-in, no tracking, no shake, and no drift. (There is no camera movement at all in this beat — not by the generator and not in the editor.)
>
> CHARACTERS:
> • Bu Rini (dark green blouse, long skirt; preserve her existing black hair bun exactly as shown in the starting image — do not add any extra hair, hairstyles, or hair accessories; same round white head, two small black dot eyes, simple mouth as in the starting image; do not add eyebrows, a nose, eyelashes, or any extra facial details): she stands still at the right of the grill, facing Pak Darma, and does NOT walk or step again. From 0.35 to 1.10 seconds of this clip she slowly lifts the closed brown debt book with BOTH hands, both hands moving together, rising about 5–8 cm vertically from stomach level and stopping slightly higher than her stomach — a gentle, smooth lift with soft easing, no sudden movement. The book stays closed and flat; she does not open it or flip any page. She then holds the book slightly raised for the rest of the clip and does not lower it. Her expression is worried, gentle, and serious — not angry. Her eyes stay fixed; she does not blink excessively and does not change her gaze direction. She makes no large head movement while speaking. Her simple mouth opens and closes gently while she speaks (2.55–5.78 seconds of the full clip, i.e. 0.55–3.78 seconds of this beat) — the mouth is only a thin dark line that opens and closes softly; no lips, no teeth, no jaw movement. Her mouth stays still before 2.55 and after 5.78 seconds of the full clip.
> • Pak Darma (round white head, worn cream shirt, brown apron, dark sarong, standing behind the charcoal grill on the left; same two small black dot eyes and simple mouth as in the starting image; do not remove the eyes or mouth; do not add eyebrows, a nose, eyelashes, hair, or any extra facial details): from 0.35 to 1.10 seconds of this clip he slowly turns his head a SMALL amount toward Bu Rini on the right side of the screen — about 8–10 degrees only — with a gentle ease-in at the start and ease-out as he reaches the position, then he holds his head in that slightly turned direction for the rest of the clip. This is only the beginning of his attention, not a full turn. His torso, shoulders, hands, and feet stay completely still. His right hand keeps holding the round flat bamboo fan LOW at his side — he does not lift, swing, or wave the fan; there is no fanning motion at all. His mouth stays still throughout the entire clip; he does not speak in this beat. His expression is tired and beginning to pay attention.
>
> ENVIRONMENTAL MOTION:
> • Thin smoke rises slowly from the charcoal grill at the lower left. The smoke must remain thin and must not become a dense plume.
> • The grill contains only small, dim red-orange charcoal embers at the bottom. The dim embers pulse extremely subtly. Do not generate visible flame tongues, fire jets, large glowing orange areas, flying sparks, or an expanding fire. The wooden rear panel behind the grill must remain dark brown throughout.
> • The fog drifts extremely slowly. The moon stays fixed. All other lighting remains steady.
> • The cashier on the right, the tables and benches, the wooden wall, and the empty signboard stay completely still.
>
> No other people, customers, silhouettes, animals, vehicles, additional buildings, new lights, new objects, or supernatural effects. No physical contact between the two characters.
>
> Preserve the original composition and the exact placement of all existing objects. The fan must stay in Pak Darma's right hand in every frame. The book must stay in Bu Rini's hands in every frame.
>
> Silent video. No generated audio, dialogue, narration, text, subtitles, logos, or watermarks.

### Gerakan per detik (acuan A&M v1.1)

| Waktu | Gerakan |
|---|---|
| 2,00–2,35 dtk | Diam: Bu Rini jaga posisi buku di depan perut; Pak Darma diam, kepala masih ke panggangan. |
| 2,35–2,75 dtk | Bu Rini mulai mengangkat buku perlahan dengan kedua tangan; Pak Darma mulai mengalihkan kepala ke kanan layar menuju Bu Rini. |
| 2,75–3,10 dtk | Buku naik ~5–8 cm dari posisi awal; putaran kepala Pak Darma mencapai ~8–10°, lalu melambat. |
| 3,10–5,78 dtk | Bu Rini mempertahankan buku sedikit terangkat; mulut Bu Rini bergerak selama dialog; Pak Darma menahan arah kepala sedikit ke Bu Rini; mulut Pak Darma diam. |
| 5,78–5,90 dtk | Dialog selesai, mulut Bu Rini berhenti, buku tetap terangkat, Pak Darma tetap menatap Bu Rini. |
| 5,90–6,00 dtk | Keduanya menahan posisi tanpa gerakan tambahan. |

**Transisi:** hard cut pada 6,00 dtk ke B03 (pergantian shot ke Medium Close-Up; Pak Darma sudah sedikit menoleh ke Bu Rini ~8–10° di kedua sisi cut; Bu Rini tetap di kanan, buku masih sedikit terangkat; kipas tetap rendah di tangan kanan).
**Output B02:** video statis 4 detik, 1248×704, 24fps, video-only (audio bawaan generator dibuang). Tanpa gerakan kamera di editor.

---

## C03-B03 — PAK DARMA MENJAWAB (6–10 detik)

**Starting image:** `b01-c03-b03-final-cinematic-image-v2.jpg`
**Kamera:** STATIS saat generasi. Push-in ditambahkan di EDITOR (lihat di bawah) — JANGAN minta push-in ke generator (pelajaran C01: generator tidak bisa mengendalikan magnitudo zoom).
**Komposisi (LOCK):** Medium Close-Up Pak Darma. Bu Rini hanya tampak sebagian di foreground kanan (boleh sedikit blur), tetap memegang buku utang. Wajah Pak Darma menjadi fokus. Bentuk kepala dan sistem wajah tidak berubah.

### Video prompt (image-to-video, bahasa Inggris) — GENERASI STATIS

> Animate this exact starting image into a 4-second silent 16:9 cinematic 3D animation.
>
> CAMERA LOCK: The camera is completely static for the entire clip. Keep the exact same camera position, framing, perspective, and composition from the first frame to the last frame. No pan, no tilt, no zoom, no push-in, no tracking, no shake, and no drift. (The slow push-in for this beat will be added in the editor, not by the generator.)
>
> CHARACTERS:
> • Pak Darma (round white head, worn cream shirt, brown apron, in Medium Close-Up; same two small black dot eyes and simple mouth as in the starting image; do not remove the eyes or mouth; do not add eyebrows, a nose, eyelashes, hair, or any extra facial details): he starts with his head already turned slightly toward Bu Rini (about 8–10 degrees, carried over from the previous beat). From 0.20 to 1.15 seconds of this clip he continues turning his head toward Bu Rini, completing the turn smoothly and without any jerk — about 20–25 degrees total from his orientation at the start of this beat — so that his gaze is fully directed at Bu Rini. He does not turn past her direction, and he does not repeat the head movement during the dialogue. From 1.15 to 1.45 seconds his shoulders lower slowly by about 1–2 cm, then stay still; he does not slump deeply and does not look like he is crying. He then holds his gaze on Bu Rini for the rest of the clip. His simple mouth opens and closes gently while he speaks (6.20–9.89 seconds of the full clip, i.e. 0.20–3.89 seconds of this beat) — the mouth is only a thin dark line that opens and closes softly; no lips, no teeth, no jaw movement. Mouth animation is window-synchronized, not phoneme-synchronized. The mouth moves gently during the dialogue window. Include a brief natural closed-mouth pause after the first sentence, corresponding to the pause after "Rin." The mouth remains still before the dialogue begins and after the final spoken word. Do not create lip shapes, teeth, or jaw movement. The final TTS recording will be aligned to this same dialogue window during editing. His eyes stay on Bu Rini. His expression is tired, disappointed, and helpless — not angry, not crying, not horror.
> • Bu Rini (dark green blouse, black hair in a bun; seen partially in the right foreground, slightly blurred, holding exactly ONE closed brown debt book, slightly raised as in the starting image): she stays completely still in the right foreground — she does not walk, shift position, or change sides. The book stays visible in her hands and does not disappear. She does not speak in this beat, so her mouth stays still. She makes no extra hand movements and does not interrupt.
>
> ENVIRONMENTAL MOTION:
> • Thin smoke rises slowly from the grill, partly visible at the lower left. The smoke must remain thin and must not become a dense plume.
> • The grill contains only small, dim red-orange charcoal embers at the bottom. The dim embers pulse extremely subtly. Do not generate visible flame tongues, fire jets, large glowing orange areas, flying sparks, or an expanding fire. The wooden rear panel behind the grill must remain dark brown throughout.
> • The fog drifts extremely slowly. The moon stays fixed. All other lighting remains steady.
>
> No other people, customers, silhouettes, animals, vehicles, additional buildings, new lights, new objects, or supernatural effects.
>
> Preserve the original composition and the exact placement of all existing objects. The round flat bamboo fan stays in Pak Darma's right hand, low at his side (partly visible at the bottom edge, as in the starting image — do not bring it fully into frame and do not remove it). The book stays in Bu Rini's hands in every frame.
>
> Silent video. No generated audio, dialogue, narration, text, subtitles, logos, or watermarks.

### Push-in editor (deterministik, setelah generasi statis lolos QC)

- **Resep ffmpeg (sama seperti C02-B02 yang terbukti):** `zoompan=z='1+0.08*on/95':d=1:x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':s=1248x704:fps=24` (96 frame 24fps, on=0..95, z=1,00→1,08, crop terpusat).
- **Magnitudo:** 100% → 108% selama 4 detik, interpolasi linear, kecepatan konstan sangat pelan. Anchor terpusat (kepala Pak Darma di tengah frame; tanpa pan/tilt).
- **Headroom (terukur pada starting image):** 25,1% di atas kepala Pak Darma. Pada 108%, margin yang tersisa ~21,5% — kepala TIDAK terpotong (sudah dinyatakan PASS di QC FCI v2 + QC transisi B02→B03).
- **Verifikasi:** ukur lebar fitur wajah frame awal vs akhir (harus mengapit target 1,08×); pastikan framing akhir tetap Medium Close-Up (kepala utuh, Bu Rini + buku tetap terlihat di foreground kanan — jangan sampai seluruh tubuh/buku hilang karena pembesaran); pastikan tidak ada pan/tilt/drift; pastikan bagian atas kepala tidak terpotong dan masih punya margin aman.
- **Bila push-in editor menimbulkan masalah** (misalnya kepala terpotong atau buku hilang dari frame), kurangi magnitudo akhir sedikit (mis. 106%) — jangan regenerate video dengan meminta push-in ke generator. Hard gate: pada 108%, bagian atas kepala tidak boleh terpotong + masih harus memiliki margin aman.

### Gerakan per detik (acuan A&M v1.1)

| Waktu | Gerakan |
|---|---|
| 6,00–6,20 dtk | Pak Darma menahan posisi kepala dari akhir B02 (Bu Rini diam di foreground kanan, buku tetap terangkat). |
| 6,20–6,75 dtk | Pak Darma mulai melanjutkan putaran kepala menuju Bu Rini. |
| 6,75–7,15 dtk | Menyelesaikan putaran kepala, total ~20–25° dari orientasi awal B03; halus tanpa hentakan, tidak melewati arah Bu Rini, tanpa gerakan kepala berulang selama dialog. |
| 7,15–7,45 dtk | Bahu turun perlahan ~1–2 cm. |
| 7,45–9,89 dtk | Mempertahankan tatapan pada Bu Rini; mulut bergerak sesuai dialog; Bu Rini tetap diam, tidak menyela. |
| 9,89–10,00 dtk | Mulut berhenti; kepala dan bahu tetap pada posisi akhir; Bu Rini menahan posisi. |

**Transisi:** hard cut pada 10,00 dtk ke C04 (C04 membuka dengan sosok Ki Sasmita di kejauhan jalan).
**Output B03:** video statis 4 detik → tambah push-in editor → video final 4 detik, 1248×704, 24fps, video-only.

---

## AUDIO SHEET — C03 (dipasang saat editing, BUKAN di klip AI)

**Prinsip:** klip AI bisu; VO/SFX/musik dipasang saat assembly. Audio Bahasa Indonesia + SFX + musik (aturan proyek 11 Des 07:37 WIB). **Kontinuitas bed C01 → C02 → C03 (WAJIB): jangan memulai ulang bed audio saat C03 dimulai. Jangkrik, angin, dan drone A minor harus terasa BERLANJUT melewati cut C02 → C03. Jangan ada fade-in ulang yang membuat suasana terputus.** Bed audio C03 adalah kelanjutan bed C01–C02 (rekaman + level yang sama), bukan bed baru.

### Dialog / TTS (Bahasa Indonesia, ~130 wpm, jangan dipercepat)

| Waktu | Pembicara | Dialog | Catatan |
|---|---|---|---|
| 2,55–5,78 dtk (B02) | Bu Rini | "Mas, uang belanja? Utang kita jatuh tempo." | 7 kata, 3,23 dtk bicara, 130,0 wpm tepat. Voice: avocado_v2:vg_id_f32 ("Considerate Bell" — perempuan dewasa, Indonesia, Warm; dipilih dari daftar voice TTS yang tersedia, keluarga voice yang sama dengan Pak Darma vg_id_m44). Nada lembut + khawatir, serius, tidak menangis. Mulut bergerak hanya 2,55–5,78 dtk. Tahan reaksi 5,78–6,00 dtk (mulut berhenti, buku tetap terangkat). |
| 6,20–9,89 dtk (B03) | Pak Darma | "Aku sudah mencoba, Rin. Warung tetap sepi." | 7 kata (koreksi dari "8 kata" di A&M v1.1), jendela 3,69 dtk. Nada rendah, lelah, natural. **Jangan memotong jeda alami antara "Rin." dan "Warung"** — jeda itu menyerap kelonggaran ~0,46 dtk (7 kata pada 130 wpm butuh ~3,23 dtk). Mulut bergerak lembut selama jendela 6,20–9,89 dtk (sinkron tingkat jendela, bukan fonem) dalam tiga fase: bergerak saat "Aku sudah mencoba, Rin.", menutup selama jeda alami setelah "Rin.", bergerak lagi saat "Warung tetap sepi.", lalu menutup setelah kalimat selesai. Tahan akhir 9,89–10,00 dtk. Hard cut 10,00 dtk. |

- **TTS dibuat terpisah per pembicara** (dua klip TTS: satu Bu Rini, satu Pak Darma), Bahasa Indonesia. Bu Rini: voice avocado_v2:vg_id_f32 ("Considerate Bell" — perempuan dewasa, Indonesia, Warm; JANGAN pakai voice Pak Darma untuk Bu Rini). Pak Darma: voice avocado_v2:vg_id_m44 (tetap). Ditempatkan di timeline assembly pada waktu di atas; verifikasi kata-per-kata + volume per detik sebelum mux (aturan audio dub proyek).
- **Voice Bu Rini — DIPUTUSKAN per QC ChatGPT atas v1 (REVISE, 11 Des ~19:20 WIB):** Bu Rini memakai voice perempuan dewasa BERBEDA dari Pak Darma — avocado_v2:vg_id_f32 ("Considerate Bell", F, Indonesia, Warm; terverifikasi ada di daftar voice TTS via `tts voices`, keluarga voice yang sama dengan Pak Darma vg_id_m44 "Vibrant Boulder"). Karakteristik yang diminta ChatGPT: perempuan dewasa, lembut, hangat, khawatir, sedikit lelah. Catatan: tag deskriptif voice ini "Cheerful, Warm" — arahan penampilan (lembut/khawatir/sedikit lelah, tidak menangis, tidak terlalu dramatis, ~130 wpm) dibawa oleh teks + pacing TTS; dengarkan hasil TTS pertama Bu Rini sebelum mux untuk memastikan nadanya cocok. Timing dan teks dialog tidak berubah.
- **Video AI bisu** — dialog TIDAK ada di klip AI; gerakan mulut di video hanya sinkron tingkat jendela (mulut membuka-menutup lembut di dalam jendela dialog), bukan sinkron fonem. Untuk Pak Darma, mulut bergerak dalam tiga fase: bergerak saat "Aku sudah mencoba, Rin.", menutup selama jeda alami setelah "Rin.", lalu bergerak lagi saat "Warung tetap sepi." dan menutup setelah kalimat selesai. Dialog adalah VO yang dipasang saat assembly.

### SFX (sinkron dengan gambar)

| Waktu | SFX |
|---|---|
| 0,0–2,0 dtk (B01) | Langkah kaki Bu Rini pelan (dua langkah lembut, sinkron 0,15–0,55 dtk + 0,55–1,20 dtk) + suara kain sangat halus; bara arang berderak halus; angin malam + jangkrik sebagai bed (lanjutan C01–C02, tanpa restart). **Tidak ada SFX kipas** — Pak Darma tidak mengipasi di C03. |
| 2,0–2,55 dtk (B02 awal) | Ambience + persiapan dialog Bu Rini; bara kecil; angin; jangkrik berlanjut. |
| 2,55–5,78 dtk (B02) | Dialog Bu Rini + ambience lembut di belakang dialog (jangan menutupi dialog); bara kecil berderak halus. |
| 5,78–6,0 dtk (B02 akhir) | Jeda reaksi singkat; ambience saja. |
| 6,0–6,20 dtk (B03 awal) | Ambience + Pak Darma mulai merespons; bara kecil. |
| 6,20–9,89 dtk (B03) | Dialog Pak Darma + ambience lembut di belakang dialog; bara kecil berderak halus. |
| 9,89–10,0 dtk (B03 akhir) | Tahan ekspresi; ambience saja; hard cut 10,0 dtk. |
| Sepanjang klip | Jangkrik + angin malam sebagai bed (sama seperti C01–C02, BERLANJUT tanpa restart/fade-in ulang). |

- **SFX kipas TIDAK ADA di C03** (tidak ada gerakan kipasan di beat mana pun — berbeda dengan C02 yang punya satu sapuan di B01). Jangan menambahkan SFX kipas.
- **SFX langkah kaki hanya di B01** (Bu Rini berjalan 0–2 dtk). Di B02/B03 Bu Rini diam — tidak ada SFX langkah.
- Jangan membuat derak bara lebih keras dari yang diperlukan; bara tetap di bawah dialog.

### Musik

- Ambient minor sangat tipis (drone akor A minor rendah, sama seperti C01–C02), BERLANJUT dari C01–C02 tanpa restart.
- Tetap tipis sepanjang klip; volume TIDAK naik.
- Jangan memakai musik horor mengejutkan (tanpa sting, tanpa jump-scare, tanpa musik dramatis tiba-tiba saat dialog).

### Bed ambience — konstruksi (WAJIB, pelajaran C02)

- **Sumber:** raw mix C01 (`audio-mix-raw.wav`, 8,000 dtk, −26,60 LUFS) diperpanjang 8→10 dtk via crossfade-loop 0,3 dtk — resep yang sama dengan bed C02 (`audio-c02/bed-raw-10s.wav`). **BUKAN dari stem mentah** (stem punya fade-in awal dan terbaca restart).
- **Verifikasi level 100 ms pertama (terukur 11 Des, volumedetect):** bed ambience C02 (`audio-c02/ambience-bed-10s.wav`) mean −31,5 dB; raw mix C01 mean −32,0 dB — bed C02 berlanjut pada level penuh dari 0,0 dtk, tanpa fade-in/restart. **Bed C03 harus cocok dalam ~1 dB dengan nilai ini pada 100 ms pertama** (mean sekitar −31 sampai −32 dB).
- Bed berlanjut tanpa restart/fade-in ulang melewati ketiga beat dan melewati cut C02 → C03.

### Mixing (assembly)

- Target loudness: −14 LUFS (standar proyek).
- Batas true peak maksimum: −1 dBTP. **Pelajaran C01–C02:** karena encoding AAC menambah ~0,16–0,22 dB overshoot, targetkan true peak −1,3 sampai −1,5 dBTP di WAV sebelum mux agar hasil akhir AAC tetap di bawah −1 dBTP. Verifikasi true peak SETELAH mux AAC (overshoot C02: +0,20 dB).
- Dialog TTS harus jelas di atas bed (jangkrik + angin + bara di bawah dialog, bukan di atasnya).
- VO bed + ambience bed digabung via amix 2-input (tanpa adelay) — JANGAN amix 4-input + adelay (pelajaran audio dub: VO bergeser/hilang). Bangun SATU VO bed penuh 10 detik dulu — JANGAN menggabungkan kedua file TTS berurutan tanpa memperhitungkan posisi waktunya: silence 0–2,55 dtk, TTS Bu Rini pada posisi 2,55 dtk, silence sampai 6,20 dtk, TTS Pak Darma pada posisi 6,20 dtk, silence sampai 10,00 dtk. Setelah VO bed selesai, gabungkan dengan ambience bed menggunakan amix 2-input tanpa adelay — dengan begitu timing dialog tetap terkunci dan tidak bergeser. (VO bed dibangun via concat demuxer: silence + TTS Bu Rini + silence + TTS Pak Darma + silence = durasi penuh 10 dtk.) **Pengaman durasi aktual (WAJIB):** timeline final VO bed — silence 0,00–2,55 dtk; TTS Bu Rini 2,55–5,78 dtk; jeda 5,78–6,20 dtk; TTS Pak Darma 6,20–9,89 dtk; silence akhir 9,89–10,00 dtk. "Measure the actual duration of each generated TTS file before constructing the VO bed. Calculate the silence segments from the measured TTS durations so that Bu Rini starts exactly at 2.55 seconds and Pak Darma starts exactly at 6.20 seconds. Preserve the natural pause inside Pak Darma's TTS after "Rin.". Do not speed up or time-stretch either voice to force a fit. If a TTS file exceeds its assigned window, regenerate or adjust the natural delivery before assembly; do not silently overlap dialogue or shift the next speaker. Verify the final VO bed is exactly 10.000 seconds." Concat demuxer boleh dipakai, asalkan seluruh segmen memiliki parameter audio yang kompatibel dan hasil akhirnya tetap 10.000 detik. **Pengaman silence untuk TTS yang lebih pendek (WAJIB):** "If either TTS file is shorter than its assigned timeline window, preserve its exact start position and fill the remaining time inside that window with silence. Do not shift the next speaker earlier. Do not shorten the gap. Verify the final VO bed remains exactly 10.000 seconds after adding the silence." Contoh: TTS Bu Rini selesai pada 5,65 dtk (bukan 5,78 dtk) → posisi mulai Pak Darma tetap 6,20 dtk, selisih 0,13 dtk diisi silence; TTS Pak Darma selesai sebelum 9,89 dtk → tambahkan silence setelah kalimat selesai sampai batas 9,89 dtk.
- Verifikasi kata-per-kata dialog TTS + volume per detik sebelum mux (aturan audio dub proyek). Transkripsi hasil mux (faster-whisper) harus sama kata-per-kata dengan dialog LOCK.

---

## QC CHECKLIST — VIDEO RENDER C03 (cek pada video aktual, bukan gambar diam)

### B01 (0–2 dtk, statis → pan editor ke kiri ~23px)
- [ ] Kamera generasi benar-benar statis — tidak ada drift, zoom, atau goyangan (bandingkan frame 0,0 dtk vs 2,0 dtk SEBELUM pan editor).
- [ ] Bu Rini berjalan pelan ke kiri layar dari dekat kasir menuju sisi kanan panggangan (~0,5–0,6 m/dtk, ~0,7–0,9 m), langkah kecil wajar, kedua kaki menapak bergantian, tidak melayang/meluncur; berhenti dengan easing lembut di 1,70–2,00 dtk, tubuh menghadap Pak Darma.
- [ ] Buku tepat SATU, selalu kedua tangan, di depan perut, tertutup, tidak terbuka/terbalik/berpindah tangan/berubah ukuran; tidak ada buku tambahan di kasir/meja.
- [ ] Pak Darma DIAM: kepala tetap menunduk ke panggangan, torso + kaki tidak berpindah, tangan kanan tetap pegang kipas RENDAH, tidak mengangkat/mengayun/mengipas; hanya napas ambient sangat halus.
- [ ] Kipas tetap di tangan KANAN Pak Darma — kipas tidak berpindah tangan, tidak hilang, tidak jadi dua.
- [ ] Mata dan mulut kedua karakter tidak berubah (dua mata titik hitam + mulut sederhana tetap ada; tidak ada alis/hidung/bulu mata/rambut yang muncul).
- [ ] Mulut kedua karakter DIAM (tidak ada dialog di B01, tidak ada animasi bicara).
- [ ] Bu Rini tidak menembus meja/bangku; tidak berpindah ke kiri Pak Darma.
- [ ] Bara berdenyut redup — TIDAK membesar jadi api; tidak ada lidah api, semburan, area oranye besar, atau percikan; panel belakang panggangan tetap gelap (tidak oranye).
- [ ] Asap tipis naik terus-menerus dari panggangan dan melengkung tipis (tidak jadi plume padat).
- [ ] Pan editor: halus, linear, ke kiri, ~23px total; tanpa tilt, zoom tambahan, atau lompatan. Pan tidak memotong kipas, panggangan, kasir, atau buku di tepi frame.
- [ ] Skala gambar tidak berubah selama pan (selain pembesaran tetap ~5,76% yang sudah dicatat — bukan pan murni).
- [ ] Tidak ada karakter, kendaraan, lampu baru, atau objek baru yang muncul.
- [ ] Framing identik dengan Final Cinematic Image B01 (Medium Wide Shot, panggangan kiri depan, meja tengah, kasir kanan, jalan tampak).

### B02 (2–6 dtk, statis sepenuhnya)
- [ ] Kamera benar-benar statis — tidak ada drift, zoom, atau goyangan (bandingkan frame 2,0 dtk vs 6,0 dtk).
- [ ] 2,00–2,35 dtk: keduanya diam; buku di depan perut; kepala Pak Darma masih ke panggangan.
- [ ] 2,35–2,75 dtk: Bu Rini mulai mengangkat buku perlahan dengan kedua tangan; Pak Darma mulai mengalihkan kepala ke kanan menuju Bu Rini.
- [ ] 2,75–3,10 dtk: buku naik ~5–8 cm dari posisi awal; putaran kepala Pak Darma mencapai ~8–10°, lalu melambat.
- [ ] 3,10–5,78 dtk: buku dipertahankan sedikit terangkat; mulut Bu Rini bergerak selama dialog; Pak Darma menahan arah kepala sedikit ke Bu Rini; mulut Pak Darma DIAM.
- [ ] 5,78–6,00 dtk: mulut Bu Rini berhenti; buku tetap terangkat; Pak Darma tetap menatap Bu Rini; keduanya menahan posisi.
- [ ] Buku tidak diturunkan selama dialog; tidak membuka/membalik halaman; tetap satu, kedua tangan bersama (tidak terpisah).
- [ ] Pak Darma tidak mengangkat/mengipas kipas; Bu Rini tidak melangkah lagi; tanpa kontak fisik; tanpa gerakan torso besar/perubahan posisi kaki.
- [ ] Mulut Bu Rini HANYA bergerak 2,55–5,78 dtk; mulut Pak Darma diam sepanjang beat. Mata Bu Rini tetap (tidak berkedip berlebihan, tidak ubah arah tatapan).
- [ ] Ekspresi Bu Rini khawatir + lembut + serius (bukan marah); Pak Darma lelah + mulai memperhatikan.
- [ ] Bara berdenyut redup; panel belakang panggangan tetap gelap; asap tipis naik.
- [ ] Tidak ada karakter, kendaraan, lampu baru, atau objek baru yang muncul.
- [ ] Cut 2,0 dtk dari B01 mulus sebagai pergantian shot: keadaan karakter cocok (Bu Rini sudah berhenti di kanan panggangan + buku di depan perut + kepala Pak Darma ke panggangan di kedua sisi cut).

### B03 (6–10 dtk, statis → push-in editor 100%→108%)
- [ ] Generasi statis: kamera benar-benar statis (bandingkan frame awal vs akhir SEBELUM push-in editor).
- [ ] 6,00–6,20 dtk: Pak Darma menahan posisi kepala dari akhir B02; Bu Rini diam di foreground kanan, buku tetap terangkat.
- [ ] 6,20–6,75 dtk: Pak Darma mulai melanjutkan putaran kepala menuju Bu Rini.
- [ ] 6,75–7,15 dtk: putaran kepala selesai, total ~20–25° dari orientasi awal B03; halus tanpa hentakan, tidak melewati arah Bu Rini, tanpa gerakan kepala berulang selama dialog.
- [ ] 7,15–7,45 dtk: bahu turun perlahan ~1–2 cm; setelah itu diam; tidak membungkuk dalam, tidak terlihat menangis.
- [ ] 7,45–9,89 dtk: tatapan dipertahankan pada Bu Rini; mulut Pak Darma bergerak sesuai dialog; Bu Rini tetap diam, tidak menyela.
- [ ] 9,89–10,00 dtk: mulut berhenti; kepala + bahu tetap pada posisi akhir; Bu Rini menahan posisi.
- [ ] Mulut Pak Darma HANYA bergerak 6,20–9,89 dtk dalam tiga fase (bergerak saat "Aku sudah mencoba, Rin.", menutup selama jeda alami setelah "Rin.", bergerak lagi saat "Warung tetap sepi.", menutup setelah kalimat selesai); mulut Bu Rini DIAM sepanjang beat. Jeda alami antara "Rin." dan "Warung" tidak dipotong.
- [ ] Bu Rini tetap foreground kanan; tidak berjalan, menggeser, atau berubah sisi; buku tetap terlihat; tanpa gerakan mulut; tanpa gerakan tangan tambahan.
- [ ] Push-in editor: halus, konstan, 100%→108% total (ukur lebar fitur wajah awal vs akhir — harus mengapit target 1,08×); tanpa pan, tilt, atau lompatan.
- [ ] Framing akhir tetap Medium Close-Up: kepala Pak Darma UTUH (tidak terpotong, margin ~21,5% tersisa dari headroom 25,1%); Bu Rini + buku tetap terlihat di foreground kanan.
- [ ] Kipas tetap di tangan kanan Pak Darma (rendah, sebagian terlihat di tepi bawah seperti starting image — tidak dibawa penuh ke dalam frame, tidak dihilangkan).
- [ ] Bara berdenyut redup; panel belakang panggangan tetap gelap; asap tipis naik.
- [ ] Tidak ada karakter, kendaraan, lampu baru, atau objek baru yang muncul.
- [ ] Cut 6,0 dtk dari B02 mulus sebagai pergantian shot: keadaan karakter cocok (kepala Pak Darma sudah sedikit menoleh ~8–10° + buku sedikit terangkat di kedua sisi cut).

### Audio
- [ ] Bed C01–C02 (jangkrik + angin + drone A minor) BERLANJUT melewati cut C02 → C03 tanpa restart dan tanpa fade-in ulang (level 100 ms pertama cocok ~−31 sampai −32 dB mean).
- [ ] Dialog Bu Rini 2,55–5,78 dtk (7 kata, ~130 wpm, tidak dipercepat); dialog Pak Darma 6,20–9,89 dtk (7 kata, jendela 3,69 dtk, tidak dipercepat, jeda "Rin."–"Warung" utuh).
- [ ] Transkripsi hasil mux sama kata-per-kata dengan dialog LOCK.
- [ ] Dialog tetap lebih jelas daripada ambience (jangkrik + angin + bara di bawah dialog).
- [ ] SFX langkah kaki hanya di B01 (0–2 dtk); TIDAK ADA SFX kipas di C03.
- [ ] Tidak ada musik dramatis tiba-tiba / sting horor.

### Assembly
- [ ] Cut 2,0 dtk dan 6,0 dtk tidak memiliki crossfade (hard cut); cut 10,0 dtk ke C04 juga hard cut.
- [ ] Total durasi tepat 10 detik.
- [ ] Upscale 1920×1080, 24fps, H.264 + AAC stereo 48 kHz.
- [ ] Loudness −14 LUFS; true peak ≤ −1 dBTP (diukur SETELAH mux AAC).

### Umum
- [ ] 16:9, durasi per beat benar (B01 2 dtk, B02 4 dtk, B03 4 dtk), silent (audio bawaan generator dibuang bila ada).
- [ ] Tidak ada teks, subtitle, logo, atau watermark di video.
- [ ] Tidak ada efek supernatural (tanpa cahaya aneh, tanpa bayangan makhluk, tanpa Penunggu).
- [ ] Kipas bambu tetap di tangan kanan Pak Darma di SEMUA beat dan SEMUA frame.
- [ ] Tepat satu Pak Darma, satu Bu Rini, satu kipas, satu panggangan kotak kayu, satu buku utang tertutup cokelat di SEMUA beat.
- [ ] Jalan kampung tetap kosong di seluruh klip.

**Bila salah satu cek gagal:** jangan lanjut ke C04 — perbaiki prompt/generasi C03 dulu (aturan ChatGPT: jangan membuat banyak prompt sekaligus tanpa menguji hasil pertama; kegagalan gerakan atau konsistensi di satu beat harus diperbaiki sebelum pola kesalahan itu terbawa ke beat berikutnya). Pertahankan standar C01–C02: gerakan tidak berlebihan, kamera sesuai A&M, suara atmosfer tidak monoton, dan QC per beat sebelum lanjut.

---

## KOMPROMI / PENGUNGKAPAN (jujur ke ChatGPT — sudah diterima di QC sebelumnya, jangan dibuka ulang tanpa alasan)

1. **Bara B01 masih cukup terang (oranye)** walau terbatas di dalam kotak panggangan, tanpa lidah api/percikan — diterima di QC A&M v1.1. Prompt video memperkuat "bara kecil redup" di semua beat; bila bara membesar saat generasi, perbaiki dengan koreksi lokal deterministik, bukan regenerate berulang.
2. **B02 FCI v2.1 — dua oval pucat samar di kanan-atas bola Pak Darma** (bekas posisi mata lama yang dihapus pada face redraw deterministik) — terlihat terutama saat crop-zoom, di ukuran penuh hanya samar; diterima sebagai kompromi di QC FCI v2 (LOCK 3/3, 11 Des ~19:14 WIB). Satu localized AI edit tambahan pada bekas dua mata lama BOLEH dilakukan tetapi BUKAN keharusan untuk LOCK — tidak dilakukan, karena ChatGPT menyatakan tidak wajib.
3. **B03 FCI v2 — kipas sebagian terpotong di tepi bawah frame** (sama seperti still B03) — diterima di QC FCI v2. Prompt B03 menyatakan kipas tetap di tangan kanan rendah, sebagian terlihat di tepi bawah, jangan dibawa penuh ke dalam frame.
4. **B03 — buku sudah diperbaiki dari putih menjadi cokelat** (di FCI v2, diperbaiki vs still B03 yang bukunya tampak putih karena blur foreground + pencahayaan). Prompt B03 menyatakan buku cokelat tertutup.
5. **B01 FCI v2 — tangan kiri Pak Darma menjangkau panggangan** sebagai pose statis (bukan gerakan tambahan) — diterima di QC A&M/FCI.
6. **Limit video harian generator habis 11 Des sore** (error 429 video_daily_budget_exhausted ~17:44 WIB). Sheet ini ditulis dan di-QC dulu; render per beat HANYA setelah limit dipastikan sudah reset. Jangan mengulang generate setelah 429.
7. **Koreksi hitungan kata Pak Darma** (7 kata, bukan 8 seperti di A&M v1.1) — lihat header. Teks dialog + jendela timing tidak berubah; hanya label jumlah kata yang dikoreksi.
