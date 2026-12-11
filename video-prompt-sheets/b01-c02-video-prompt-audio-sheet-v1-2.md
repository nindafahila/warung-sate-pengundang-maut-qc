# B01 — C02 PAK DARMA MENUNGGU
## Video Prompt + Audio Sheet v1.2

**Klip:** B01-C02 — Pak Darma Menunggu
**Durasi:** 10 detik (0–10 dtk), 3 beat
**Starting image per beat (LOCK):**
- B01 (0–3 dtk): `b01-c02-final-cinematic-image-v1-3.jpg` (Medium Wide Shot, Pak Darma di belakang panggangan kiri depan, kipas di tangan kanan, meja tengah, kasir kanan, jalan kampung tampak)
- B02 (3–7 dtk): `b01-c02-b02-final-cinematic-image-v1-1.jpg` (Medium Close-Up wajah Pak Darma, bagian atas panggangan terlihat di bawah frame, background warung gelap blur)
- B03 (7–10 dtk): `b01-c02-b03-final-cinematic-image-v1-2.jpg` (Over-the-Shoulder, bahu/kepala Pak Darma foreground kiri, jalan kampung kosong background)
**Acuan LOCK:** B01 Scene Design Sheet C02 v1.1 · A&M C02 v1 · Final Cinematic Image C02 v1-3 / B02 v1-1 / B03 v1-2
**Karakter:** Pak Darma (kepala bola putih polos, kemeja krem lusuh, celemek cokelat, sarung gelap). **Kipas bambu tetap di tangan kanannya selama seluruh klip — tidak dilepas, tidak hilang, tidak berpindah tangan.**
**Dialog:** Pak Darma, satu kalimat utuh yang terbagi dua beat — "Sudah hampir tengah malam..." (B02, ~4,0 dtk, selesai paling lambat 6,5 dtk) dan "...tapi satu orang pun belum datang." (B03, 7,3–9,9 dtk, jeda 0,2 dtk di tengah). TTS dibuat terpisah (voice Pak Darma: rendah, lelah, alami) dan dipasang saat assembly. **Video AI bisu.**
**Revisi v1.1 (dari review ChatGPT 11 Des ~15:53 WIB, verdict REVISE SHEET SEBELUM RENDER):**
1. **B03 pan — perjelas pembesaran tetap:** arah pan ke kanan + 68px TIDAK berubah, tetapi ditambahkan catatan bahwa crop 1180px yang diperbesar ke 1248px berarti ada pembesaran tetap ~5,76% pada seluruh beat, di samping pergeseran horizontal — jadi ini BUKAN pan murni. Jangan menganggap resep ini sudah menghasilkan pan murni.
2. **Identitas wajah (WAJIB):** frasa "round white featureless head" di B01 dan B02 DIGANTI dengan teks persis ChatGPT (dua mata titik hitam kecil + mulut sederhana yang sama seperti di starting image; jangan hapus mata/mulut; jangan tambah alis/hidung/bulu mata/rambut). Alasannya: kata "featureless" berisiko membuat generator menghilangkan mata dan mulut, padahal sistem wajah LOCK justru mengharuskan keduanya. Ditambahkan instruksi mulut tetap diam di B02 (tidak ada gerakan bibir / animasi bicara — dialog dipasang terpisah sebagai VO).
3. **Gerakan kipas B01 (REVISE):** dibuat deterministik — TEPAT SATU sapuan lateral lambat terkendali dari kiri ke kanan selama 2 detik pertama, lalu berhenti dan beristirahat sedikit lebih rendah di tangan kanan pada detik terakhir. Bukan kipasan bolak-balik berulang. Siku kanan relatif stabil; gerakan terbatas pada lengan bawah + pergelangan tangan; jangan angkat kipas di atas dada.
4. **Pencegahan bara membesar (REVISE):** teks penguat ditambahkan di B01, B02, dan B03 — panggangan hanya berisi bara kecil redup di dasar; bara boleh sedikit lebih terang selama satu sapuan kipas, lalu kembali ke level redup semula; jangan ada lidah api, semburan api, area oranye besar, percikan terbang, atau api yang membesar; panel belakang kayu tetap cokelat tua; asap tetap tipis. Di B01, bara TIDAK diminta menyala jauh lebih terang hanya karena kipas bergerak — perubahannya harus sangat kecil dan tetap redup.
5. **Timing dialog B03 (WAJIB):** dialog B03 dimulai 7,3 dtk (BUKAN 8,0 dtk) — "...tapi satu orang pun" 7,3–8,9 dtk, jeda kecil 8,9–9,1 dtk, "belum datang." 9,1–9,9 dtk, hard cut 10,0 dtk. Target ~150 kata per menit (6 kata dalam 2,4 dtk waktu bicara + jeda 0,2 dtk). Timing lama 8,0–9,5 dtk akan memaksa ~240 kata per menit — terlalu cepat untuk Pak Darma yang lelah, rendah, dan alami. B02 juga diberi batas akhir dialog yang jelas: mulai ~4,0 dtk, selesai paling lambat 6,5 dtk.
6. **Audio sheet:** ditambahkan kontinuitas bed C01 — jangkrik, angin, dan drone A minor harus terasa BERLANJUT melewati cut C01 → C02 (jangan memulai ulang bed, jangan ada fade-in ulang yang membuat suasana terputus). SFX kipas hanya dinaikkan saat gerakan kipas benar-benar terjadi; derak bara jangan dibuat lebih keras dari yang diperlukan.
7. **QC checklist:** ditambahkan pemeriksaan per beat dari review ChatGPT (satu ayunan kipas; mata + mulut stabil; mulut tidak bergerak; pan tidak memotong bahu/kepala; skala gambar tidak berubah selama pan; bed C01 berlanjut tanpa restart; dialog selesai sebelum cut; cut tanpa crossfade; total durasi tepat 10 dtk).
**Revisi v1.2 (dari review ChatGPT 11 Des ~15:55 WIB, verdict REVISE MINOR — belum render B01):**
- **HANYA SATU perbaikan: kontinuitas gerakan kipas B01 → B02.** Enam dari tujuh kelompok revisi v1.1 sudah PASS (pan B03 + pembesaran tetap 5,76%; identitas wajah B01/B02; mulut diam B02/B03; satu ayunan kipas B01; pencegahan bara; timing dialog B02/B03; kontinuitas audio + QC checklist). Satu-satunya yang FAIL: B02 masih menyebut "one last fanning motion" pada 3,0–4,0 dtk, yang bisa dibaca generator sebagai kipasan TAMBAHAN setelah satu ayunan di B01 — bertentangan dengan keputusan satu ayunan saja yang baru dikunci.
- **Perbaikan:** di prompt B02, instruksi kipas diganti dengan teks persis ChatGPT (kipas tetap di tangan kanan dalam posisi istirahat rendah yang sudah ada; TIDAK ADA gerakan kipasan tambahan di beat ini; jangan angkat/ayun/lambaikan kipas; bila kipas/tangan di luar frame starting image, biarkan di luar frame; tangan kanan tetap rileks dan diam). Baris tabel B02 3,0–4,0 dtk diganti dengan teks persis ChatGPT (push-in editor mulai dari 100%; kipas sudah berhenti sejak akhir B01 dan tetap di tangan kanan dalam posisi istirahat rendah; tidak ada kipasan tambahan/ayunan/gerakan tangan baru; kepala masih menunduk; mulut tetap diam). Di tabel SFX, SFX kipas pada interval 3,0–4,0 dtk B02 DIHAPUS — SFX kipas hanya terdengar pada 0–2 dtk B01, sinkron dengan satu sapuan yang benar-benar terjadi.
- **Yang TIDAK berubah (disetujui ChatGPT, jangan diubah):** push-in B02 100% → 108% (anchor tengah); pan B03 68px + pembesaran tetap 5,76% yang diakui terbuka; starting image per beat (Final Cinematic Image masing-masing); timing dialog persis seperti v1.1 (jangan kembalikan dialog B03 ke 8,0–9,5 dtk); kontinuitas bed audio C01 (jangkrik + angin + drone A minor).
**Pelajaran C01 yang diterapkan di sheet ini (wajib dibaca sebelum render):**
1. **Generator TIDAK bisa mengendalikan magnitudo zoom/push-in secara presisi (terbukti C01-B02: prompt "~10%" menghasilkan ~2× di v1 dan ~50% di v2).** Karena itu, untuk B02 (push-in ~8% per A&M) dan B03 (pan pendek), sheet ini memakai **jalur deterministik sebagai rencana UTAMA (bukan fallback): generate dengan kamera STATIS, lalu tambahkan gerakan kamera di editor (ffmpeg) dengan angka yang persis.** Efek akhirnya sama dengan A&M (push-in pelan / pan pelan), tetapi magnitudonya terkendali penuh. Jangan mengandalkan generator untuk besaran gerakan kamera.
2. **Starting image per beat = Final Cinematic Image beat itu sendiri (BUKAN frame terakhir beat sebelumnya).** Berbeda dengan C01 (satu framing berlanjut), C02 adalah pergantian shot (Medium Wide → Medium Close-Up → Over-the-Shoulder). Cut antar-beat adalah pergantian shot standar, jadi kontinuitas dijaga lewat keadaan karakter (posisi kepala, kipas di tangan kanan, ekspresi) yang cocok di kedua sisi cut, bukan lewat framing yang identik. (Disetujui ChatGPT: keputusan ini PASS.)
3. **Asap + bara:** asap tipis hanya dari panggangan; bara berdenyut redup dan TIDAK membesar jadi nyala api (pelajaran C01 final v1: panel belakang panggangan sempat membesar jadi bidang oranye — sudah diperbaiki dengan koreksi lokal deterministik di C01 v2; jangan ulangi di C02). Bila bara membesar saat generasi, perbaiki dengan koreksi lokal deterministik (maskedmerge frame awal), bukan dengan regenerate berulang.
4. **Audio bawaan generator selalu dibuang** (C01: B01 mean −43,1 dB, B02 mean −31,3 dB walau prompt minta silent). Semua audio (dialog TTS, SFX, musik) dipasang saat assembly.
**Rencana generasi:** 3 generasi video terpisah (satu per beat), masing-masing sesuai durasi beat, 16:9, SILENT (tanpa audio — semua audio dipasang saat editing). **Semua beat digenerate dengan kamera STATIS** (gerakan kamera ditambahkan di editor — lihat per beat). Urutan render: sheet v1.2 sudah lolos review ChatGPT (PASS — BOLEH DIRENDER, 11 Des ~15:57 WIB) → render B01 (3 dtk) → QC B01 frame demi frame → render B02 (statis) → QC B02 → tambah push-in editor → QC ulang → render B03 (statis) → QC B03 → tambah pan editor → QC ulang → gabungkan audio (dialog TTS + SFX + musik) → QC final C02. Baru lanjut C03 setelah C02 lolos QC visual + audio (jangan lanjut hanya karena semua video berhasil dihasilkan). **Jangan render B02 sebelum B01 lolos QC frame demi frame.**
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
> CHARACTER — Pak Darma: Pak Darma has the exact same round white head and simple facial design as shown in the starting image: two small black dot eyes and the same simple mouth. Preserve the original facial proportions and placement exactly. Do not remove the eyes or mouth. Do not add eyebrows, a nose, eyelashes, hair, or any extra facial details. Do not alter his head shape, costume, or body proportions. He wears a worn cream shirt, a brown apron, and a dark sarong, standing behind the charcoal grill in the left foreground.
>
> CHARACTER MOTION:
> • His right hand holds the round flat bamboo fan. The bamboo fan performs exactly ONE slow, controlled lateral sweep from left to right over the first two seconds, then stops and rests slightly lower in his right hand for the final second. This is one single fanning stroke, not repeated back-and-forth waving. Keep his right elbow relatively stable; the movement is limited to a gentle forearm and wrist motion. Do not raise the fan above chest level. Do not change his standing position.
> • His left hand stays close to the grill without touching the embers.
> • His feet stay planted. He does not walk, step, or change position. His body stays behind the grill the whole time.
> • His head stays bowed down, eyes looking at the embers. He does not look at the road yet.
>
> ENVIRONMENTAL MOTION:
> • Thin smoke rises continuously and slowly from the charcoal grill, gently curving as it rises. The smoke must remain thin and must not become a dense plume.
> • The grill contains only small, dim red-orange charcoal embers at the bottom. Existing embers may brighten very slightly during the single fanning motion, then return to their original dim level. Do not generate visible flame tongues, fire jets, large glowing orange areas, flying sparks, or an expanding fire. The wooden rear panel behind the grill must remain dark brown throughout.
> • Moonlight and all other lighting remain steady.
>
> Everything else remains completely still and unchanged: the warung structure, roof, empty signboard, closed door, tables, benches, cashier table, dirt road, and background trees.
>
> No other people, customers, silhouettes, animals, vehicles, additional buildings, new lights, new objects, or supernatural effects.
>
> Preserve the original composition and the exact placement of all existing objects. The fan must stay in his right hand in every frame.
>
> Silent video. No generated audio, dialogue, narration, text, subtitles, logos, or watermarks.

### Gerakan per detik (acuan A&M v1 + revisi v1.1)

| Waktu | Gerakan |
|---|---|
| 0,0–2,0 dtk | SATU sapuan kipas: kipas bambu di tangan kanan bergerak pelan menyamping dari kiri ke kanan (satu gerakan terkendali, bukan bolak-balik berulang). Siku kanan relatif stabil; gerakan terbatas pada lengan bawah + pergelangan tangan. Tangan kiri tetap dekat panggangan tanpa menyentuh bara. Kedua kaki tetap berpijak, tidak melangkah. Mata mengarah ke bawah, ke bara. Bara menyala SANGAT SEDIKIT lebih terang selama sapuan, lalu kembali redup. |
| 2,0–3,0 dtk | Kipas berhenti dan beristirahat sedikit lebih rendah di tangan kanan. Bara kembali ke level redup semula dan berderak kecil. Kepala tetap menunduk ke bara. |

**Transisi:** hard cut pada 3,0 dtk ke B02 (pergantian shot ke Medium Close-Up; kepala Pak Darma masih menunduk di kedua sisi cut; kipas tetap di tangan kanan).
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
> CHARACTER — Pak Darma: Pak Darma has the exact same round white head and simple facial design as shown in the starting image: two small black dot eyes and the same simple mouth. Preserve the original facial proportions and placement exactly. Do not remove the eyes or mouth. Do not add eyebrows, a nose, eyelashes, hair, or any extra facial details. Do not alter his head shape, costume, or body proportions. He wears a worn cream shirt and a brown apron, in Medium Close-Up, top of the grill visible at the bottom of the frame.
>
> CHARACTER MOTION:
> • 0,0–1,0 dtk (3,0–4,0 dtk klip): his head stays bowed down toward the embers. The bamboo fan remains held in Pak Darma's right hand in its existing low resting position. There is NO additional fanning motion in this beat. Do not perform another fanning stroke. Do not raise, swing, or wave the fan. If the fan or hand is outside the starting image frame, keep it outside the frame; do not bring it into view. His right hand remains relaxed and still.
> • 1,0–2,0 dtk (4,0–5,0 dtk klip): his head slowly lifts up toward the empty village road. His gaze shifts from the embers to the road. His shoulders stay lowered (tired). No other body movement.
> • 2,0–4,0 dtk (5,0–7,0 dtk klip): his head stays lifted, eyes fixed on the road. No further body movement. His expression is weary, disappointed, trying to stay patient — not angry, not crying.
> • His mouth remains still throughout the entire clip. There is no lip movement or speaking animation. All dialogue will be added separately as voice-over during editing.
>
> ENVIRONMENTAL MOTION:
> • Thin smoke rises slowly from the grill at the bottom of the frame. The smoke must remain thin and must not become a dense plume.
> • The grill contains only small, dim red-orange charcoal embers at the bottom. The dim orange embers pulse extremely subtly. Do not generate visible flame tongues, fire jets, large glowing orange areas, flying sparks, or an expanding fire. The wooden rear panel behind the grill must remain dark brown throughout.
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
| 3,0–4,0 dtk | Push-in editor mulai dari 100%. Kipas sudah berhenti sejak akhir B01 dan tetap berada di tangan kanan dalam posisi istirahat rendah. Tidak ada kipasan tambahan, ayunan, atau gerakan tangan baru. Kepala masih menunduk ke arah bara. Mulut tetap diam. |
| 4,0–5,0 dtk | Kepala Pak Darma perlahan terangkat ke arah jalan kosong. Tatapan beralih dari bara ke jalan kampung. Dialog mulai: "Sudah hampir tengah malam..." — nada rendah, lelah, alami, bukan marah. |
| 5,0–6,5 dtk | Push-in berlanjut. Kepala tetap terangkat, mata mengarah ke jalan. Dialog selesai diucapkan (paling lambat 6,5 dtk). Bahu tetap turun (lelah), tidak ada gerakan tubuh lain. |
| 6,5–7,0 dtk | Push-in selesai di 108%. Kepala tetap terangkat menatap jalan. Tidak ada dialog. Tidak ada gerakan tubuh tambahan. |

**Transisi:** hard cut pada 7,0 dtk ke B03 (pergantian shot ke Over-the-Shoulder; kepala Pak Darma sudah terangkat menatap jalan di kedua sisi cut; torso tidak ikut berputar).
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
> CHARACTER MOTION — Pak Darma (seen from behind/side, his shoulder and part of his head in the left foreground, looking at the empty village road; same round white head, two small black dot eyes, simple mouth, worn cream shirt, brown apron):
> • He does NOT walk. His body stays facing the grill. ONLY his head and gaze are directed at the road (his torso and shoulders do not turn).
> • His head stays turned toward the road for the entire beat. No additional body movement.
> • His expression (visible in profile) is disappointed; hope is fading. Not excessive despair.
> • His mouth remains still throughout the entire clip. There is no lip movement or speaking animation. All dialogue will be added separately as voice-over during editing.
>
> ENVIRONMENTAL MOTION:
> • Thin smoke rises slowly from the grill (visible at the lower left, behind his shoulder). The smoke must remain thin and must not become a dense plume.
> • The grill contains only small, dim red-orange charcoal embers at the bottom. The dim orange embers pulse extremely subtly. Do not generate visible flame tongues, fire jets, large glowing orange areas, flying sparks, or an expanding fire. The wooden rear panel behind the grill must remain dark brown throughout.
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
- **CATATAN PENTING (dari review ChatGPT v1):** crop 1180px yang diperbesar ke 1248px berarti ada **pembesaran tetap ~5,76% pada seluruh beat**, di samping pergeseran horizontal. Jadi hasil edit ini adalah **pan dengan pembesaran tetap ~5,76%, BUKAN pan murni** dengan ukuran gambar yang sama seperti sumber. Jangan menganggap resep ini sudah menghasilkan pan murni. Bila QC menemukan pembesaran ini mengganggu (misalnya bahu/kepala terpotong), kurangi pergeseran atau terima pembesaran sebagai bagian dari framing — jangan regenerate video dengan meminta pan ke generator.
- **Verifikasi:** pastikan framing awal = framing akhir kecuali pergeseran ke kanan (jalan lebih terlihat di kanan, bahu Pak Darma sedikit lebih ke kiri); pastikan tidak ada tilt, zoom tambahan, atau lompatan; pastikan jalan tetap kosong dan tidak ada objek baru yang masuk dari tepi kanan; pastikan pan tidak memotong bahu atau kepala Pak Darma; pastikan skala gambar tidak berubah selama pan (selain pembesaran tetap 5,76% yang sudah dicatat).
- **Bila pan editor menimbulkan masalah** (misalnya objek penting terpotong di tepi), kurangi pergeseran total (mis. 48px) — jangan regenerate video dengan meminta pan ke generator.

### Gerakan per detik (acuan A&M v1 + revisi v1.1)

| Waktu | Gerakan |
|---|---|
| 7,0–7,3 dtk | Pan editor mulai. Pak Darma TIDAK berjalan; tubuh tetap menghadap panggangan. HANYA kepala dan pandangan yang mengarah ke jalan (torso dan bahu tidak ikut berputar). Belum ada dialog. |
| 7,3–8,9 dtk | Pan berlanjut. Dialog bagian pertama: "...tapi satu orang pun" — nada lelah, rendah, alami. Kepala tetap menghadap jalan. |
| 8,9–9,1 dtk | Jeda kecil (0,2 dtk). Pan berlanjut. Tidak ada dialog. |
| 9,1–9,9 dtk | Dialog bagian kedua: "belum datang." — nada tetap lelah dan kecewa. Pan selesai di posisi akhir. Pak Darma tetap memandangi jalan yang kosong. |
| 9,9–10,0 dtk | Tidak ada dialog. Tidak ada gerakan tubuh tambahan. Hard cut pada 10,0 dtk. |

**Transisi:** hard cut pada 10,0 dtk ke C03 (C03 membuka dengan Bu Rini menghampiri Pak Darma).
**Output B03:** video statis 3 detik → tambah pan editor → video final 3 detik, 1248×704, 24fps, video-only.

---

## AUDIO SHEET — C02 (dipasang saat editing, BUKAN di klip AI)

**Prinsip:** klip AI bisu; VO/SFX/musik dipasang saat assembly. Audio Bahasa Indonesia + SFX + musik (aturan proyek 11 Des 07:37 WIB). **Kontinuitas bed C01 → C02 (WAJIB, dari review ChatGPT v1.1): jangan memulai ulang bed audio C01 saat C02 dimulai. Jangkrik, angin, dan drone A minor harus terasa BERLANJUT melewati cut C01 → C02. Jangan ada fade-in ulang yang membuat suasana terputus.** Bed audio C02 adalah kelanjutan bed C01 (rekaman + level yang sama), bukan bed baru.

### Dialog / TTS (Pak Darma — voice rendah, lelah, alami, bukan marah)

| Waktu | Dialog | Catatan |
|---|---|---|
| ~4,0–6,5 dtk (B02) | "Sudah hampir tengah malam..." | Nada rendah, lelah, alami. Masuk saat kepala Pak Darma terangkat ke jalan (4,0–5,0 dtk). Selesai paling lambat 6,5 dtk. Satu kalimat dengan B03 — beri jeda natural di akhir (tanda "..."). |
| 7,3–8,9 dtk (B03) | "...tapi satu orang pun" | Bagian pertama kalimat B03. Nada lelah, rendah, alami. Target ~150 kata per menit. |
| 8,9–9,1 dtk (B03) | (jeda kecil 0,2 dtk) | Jeda natural di tengah kalimat, sebelum bagian akhir. |
| 9,1–9,9 dtk (B03) | "belum datang." | Bagian kedua kalimat B03. Nada tetap lelah dan kecewa. Selesai 9,9 dtk, sebelum hard cut 10,0 dtk. Jangan dipaksakan bertempo cepat hanya agar selesai sebelum 9,5 dtk (catatan QC ChatGPT di A&M); timing baru 7,3–9,9 dtk memberi 2,4 dtk waktu bicara untuk 6 kata (~150 wpm) + jeda 0,2 dtk. |

- **TTS dibuat terpisah per bagian** (tiga klip TTS: satu untuk B02, dua untuk B03 — atau satu klip B03 dengan jeda 0,2 dtk di tengah), voice Pak Darma (avocado_v2:vg_id_m44, Bahasa Indonesia). Ditempatkan di timeline assembly pada waktu di atas; verifikasi kata-per-kata + volume per detik sebelum mux (aturan audio dub proyek).
- **Video AI bisu** — dialog TIDAK ada di klip AI; mulut Pak Darma adalah garis sederhana yang tetap diam (tidak ada lip-sync). Dialog adalah VO yang dipasang saat assembly.

### SFX (sinkron dengan gambar)

| Waktu | SFX |
|---|---|
| 0,0–2,0 dtk (B01) | Kipas bambu menggesek udara selama SATU sapuan (sinkron dengan gerakan kipas 0,0–2,0 dtk); bara arang berderak halus; angin malam + jangkrik sebagai bed (lanjutan C01, tanpa restart). |
| 2,0–3,0 dtk (B01) | Kipas berhenti (tidak ada SFX kipas); bara berderak kecil; angin + jangkrik berlanjut. |
| 3,0–4,0 dtk (B02 awal) | Kipas sudah berhenti (tidak ada SFX kipas); bara kecil; angin; jangkrik berlanjut. |
| 4,0–6,5 dtk (B02) | Bara kecil; angin; suara malam tetap terdengar di belakang dialog (jangan menutupi dialog). |
| 6,5–7,0 dtk (B02 akhir) | Bara kecil; angin; jangkrik; tidak ada dialog. |
| 7,0–10,0 dtk (B03) | Angin malam sedikit lebih terdengar; jangkrik; bara panggangan. Musik ambient tetap lembut. |
| Sepanjang klip | Jangkrik + angin malam sebagai bed (sama seperti C01, BERLANJUT tanpa restart/fade-in ulang). |

- **SFX kipas hanya dinaikkan saat gerakan kipas benar-benar terjadi** (0,0–2,0 dtk B01 — satu sapuan). Di B02 tidak ada SFX kipas (kipas sudah berhenti sejak akhir B01). Jangan membuat derak bara lebih keras dari yang diperlukan.

### Musik

- Ambient minor sangat tipis (drone akor A minor rendah, sama seperti C01), BERLANJUT dari C01 tanpa restart.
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
- [ ] Kipas melakukan TEPAT SATU ayunan lambat (0,0–2,0 dtk, kiri ke kanan), lalu berhenti sedikit lebih rendah (2,0–3,0 dtk) — tidak ada kipasan bolak-balik berulang; siku kanan relatif stabil; kipas tidak diangkat di atas dada.
- [ ] Kipas tetap di tangan KANAN Pak Darma — kipas tidak berpindah tangan, tidak hilang, tidak jadi dua.
- [ ] Mata dan mulut Pak Darma tidak berubah (dua mata titik hitam + mulut sederhana tetap ada; tidak ada alis/hidung/bulu mata/rambut yang muncul).
- [ ] Tangan kiri tetap dekat panggangan tanpa menyentuh bara; kaki tidak melangkah; tubuh tetap di belakang panggangan.
- [ ] Kepala tetap menunduk ke bara (tidak menoleh ke jalan dulu).
- [ ] Bara menyala SANGAT SEDIKIT lebih terang selama satu sapuan kipas, lalu kembali berdenyut redup — TIDAK membesar jadi api; tidak ada lidah api, semburan, area oranye besar, atau percikan; panel belakang panggangan tetap gelap (tidak oranye).
- [ ] Asap tipis naik terus-menerus dari panggangan dan melengkung tipis (tidak jadi plume padat).
- [ ] Tidak ada karakter, kendaraan, lampu baru, atau objek baru yang muncul.
- [ ] Framing identik dengan Final Cinematic Image B01 (Medium Wide Shot diagonal, panggangan kiri depan, meja tengah, kasir kanan, jalan tampak).
- [ ] Stabilitas properti: bentuk atap, papan nama kosong, pintu tertutup, meja, bangku, dan panggangan tidak berubah bentuk selama video berjalan.
- [ ] Asap berasal dari panggangan yang benar — bukan dari atap, tanah, atau lokasi lain.
- [ ] Kestabilan cahaya: bulan tetap stabil; cahaya bara tidak menghasilkan flicker kasar pada seluruh bangunan.

### B02 (3–7 dtk, statis → push-in editor 100%→108%)
- [ ] Generasi statis: kamera benar-benar statis (bandingkan frame awal vs akhir SEBELUM push-in editor).
- [ ] Kepala Pak Darma terangkat perlahan ke arah jalan pada 4,0–5,0 dtk (tidak mendadak, tidak terlalu cepat).
- [ ] Kipas tetap diam di tangan kanan dalam posisi istirahat rendah (tidak ada kipasan tambahan pada 3,0–4,0 dtk) — kipas tidak hilang, tidak diangkat, tidak diayun.
- [ ] Bahu tetap turun (lelah); tidak ada gerakan tubuh lain (tidak melangkah, tidak berputar).
- [ ] Bentuk kepala, jarak mata, dan posisi mulut tetap stabil selama push-in; mulut TIDAK bergerak (tidak ada animasi bicara).
- [ ] Push-in editor: halus, konstan, ~8% total (ukur lebar fitur wajah/panggangan awal vs akhir — harus mengapit target 1,08×); tanpa pan, tilt, atau lompatan.
- [ ] Framing akhir tetap Medium Close-Up (wajah tidak terpotong, panggangan tetap terlihat di bawah frame).
- [ ] Bara berdenyut redup; panel belakang panggangan tetap gelap; asap tipis naik dari panggangan di bawah frame.
- [ ] Tidak ada karakter, kendaraan, lampu baru, atau objek baru yang muncul.
- [ ] Cut 3,0 dtk dari B01 mulus sebagai pergantian shot: keadaan karakter cocok (kepala menunduk + kipas di tangan kanan di kedua sisi cut).

### B03 (7–10 dtk, statis → pan editor ke kanan ~68px)
- [ ] Generasi statis: kamera benar-benar statis (bandingkan frame awal vs akhir SEBELUM pan editor).
- [ ] Pak Darma TIDAK berjalan; tubuh tetap menghadap panggangan; HANYA kepala/pandangan ke jalan (torso dan bahu tidak ikut berputar).
- [ ] Pan editor: halus, konstan, ke kanan, ~68px total (~5,5% lebar frame); tanpa tilt, zoom tambahan, atau lompatan. Pan tidak memotong bahu atau kepala Pak Darma.
- [ ] Skala gambar tidak berubah selama pan (selain pembesaran tetap ~5,76% yang sudah dicatat — bukan pan murni).
- [ ] Framing akhir: jalan lebih terlihat di kanan, bahu Pak Darma sedikit lebih ke kiri; tidak ada objek penting yang terpotong di tepi.
- [ ] Jalan tetap kosong — tidak ada manusia, kendaraan, atau lampu baru yang masuk frame.
- [ ] Bara berdenyut redup; panel belakang panggangan tetap gelap; asap tipis naik.
- [ ] Tidak ada karakter, kendaraan, lampu baru, atau objek baru yang muncul.
- [ ] Cut 7,0 dtk dari B02 mulus sebagai pergantian shot: keadaan karakter cocok (kepala sudah terangkat menatap jalan di kedua sisi cut; torso tidak ikut berputar).

### Audio
- [ ] Bed C01 (jangkrik + angin + drone A minor) BERLANJUT melewati cut C01 → C02 tanpa restart dan tanpa fade-in ulang.
- [ ] Dialog B02 selesai paling lambat 6,5 dtk; dialog B03 selesai 9,9 dtk (sebelum hard cut 10,0 dtk).
- [ ] Dialog tetap lebih jelas daripada ambience (jangkrik + angin + bara di bawah dialog).
- [ ] SFX kipas hanya terdengar saat gerakan kipas benar-benar terjadi.

### Assembly
- [ ] Cut 3,0 dtk dan 7,0 dtk tidak memiliki crossfade (hard cut).
- [ ] Total durasi tepat 10 detik.

### Umum
- [ ] 16:9, durasi per beat benar (B01 3 dtk, B02 4 dtk, B03 3 dtk), silent (audio bawaan generator dibuang bila ada).
- [ ] Tidak ada teks, subtitle, logo, atau watermark di video.
- [ ] Tidak ada efek supernatural (tanpa cahaya aneh, tanpa bayangan makhluk).
- [ ] Kipas bambu tetap di tangan kanan Pak Darma di SEMUA beat dan SEMUA frame.
- [ ] Jalan kampung tetap kosong di seluruh klip.

**Bila salah satu cek gagal:** jangan lanjut ke C03 — perbaiki prompt/generasi C02 dulu (aturan ChatGPT: jangan membuat banyak prompt sekaligus tanpa menguji hasil pertama; kegagalan gerakan atau konsistensi di satu beat harus diperbaiki sebelum pola kesalahan itu terbawa ke beat berikutnya). Pertahankan standar C01: gerakan tidak berlebihan, kamera sesuai A&M, suara atmosfer tidak monoton, dan QC per beat sebelum lanjut.
