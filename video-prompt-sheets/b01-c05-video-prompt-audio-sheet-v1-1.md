# B01-C05 — Tawaran Pesugihan
## Video Prompt + Audio Sheet v1.1

**Status:** v1.1 — dua koreksi audit ChatGPT 12 Des ~08:43 WIB diterapkan (timing mulut Ki B01; timing otomasi lowshelf B03/B04 deterministik). C04 FINAL LOCK (12 Des ~08:41 WIB). Sheet ini untuk audit teks ChatGPT sebelum render beat mana pun. Satu beat dirender, QC, baru lanjut beat berikutnya.
**Durasi:** 10 detik, 4 beat 2+4+2+2 (B01 0–2, B02 2–6, B03 6–8, B04 8–10), cut to black di 10,0 dtk (editing).
**Starting image per beat (FCI C05):**
- B01: `b01-c05-b01-final-cinematic-image-v1.jpg` (2096×1184) — Medium Close-Up Ki besar tengah-kanan; Darma sebagian foreground kiri; panggangan kotak kayu bawah-kiri DENGAN tusuk sate di atasnya + bara merah; Rini kecil background kanan memegang buku terbuka.
- B02: `b01-c05-b02-final-cinematic-image-v1.jpg` (2048×1152) — Medium Two-Shot; Darma kiri (kipas rendah tangan kanan, mulut sedikit terbuka terkejut); Ki tengah-kanan telapak tangan terbuka terangkat ke arah Darma; panggangan bawah-tengah bara terang + percikan kecil; Rini background kanan buku terbuka.
- B03: `b01-c05-b03-final-cinematic-image-v1.jpg` (2048×1152) — Close-Up kepala+bahu Ki; background gelap blur, bulan; tidak ada karakter lain.
- B04: `b01-c05-b04-final-cinematic-image-v1-2.jpg` (2096×1184) — Medium Close-Up Darma kiri-tengah; Ki sebagian foreground kanan (belakang kepala+bahu); Rini background kanan buku terbuka; panggangan bawah bara; busur kipas bawah-kiri di tangan Darma.
**Acuan LOCK:** A&M C05 v1.1 final (dialog dipadatkan: "Warungmu bisa ramai." / "Orang datang berbondong-bondong. Uangmu takkan habis." / "Kekayaan punya harga." / "Kamu harus siap membayarnya." — semua diucapkan Ki; Darma diam total).
**Aturan keras (pelajaran C04):** generasi statis per beat (push-in B02/B03 di editor, bukan generator); prompt selaras FCI apa adanya (jangan menuntut objek/posisi yang tidak ada di FCI); identitas wajah dikunci eksplisit; satu definisi framing per beat; audio generator dibuang; render satu beat → QC hard gate → baru beat berikutnya; 429 = berhenti tanpa retry sendiri.

---

## C05-B01 (0–2 dtk, statis)

### Video prompt (image-to-video, bahasa Inggris) — GENERASI STATIS

> Animate this exact starting image into a 2-second silent 16:9 cinematic 3D animation.
>
> FIRST FRAME MATCH LOCK — HIGHEST PRIORITY
> The supplied image is the exact visual reference and starting frame. Reproduce its composition faithfully. Do not redesign, rearrange, reconstruct, or widen the scene. Preserve the exact: Medium Close-Up framing; Ki Sasmita large in the center-right foreground facing Pak Darma; Pak Darma partially visible in the left foreground; the rectangular wooden grill at the bottom-left with satay skewers resting on it exactly as shown; Bu Rini smaller in the right background holding one open book; the stall, moon, and nighttime lighting.
>
> STATIC CAMERA LOCK
> The camera is completely locked on a fixed tripod for the entire clip. Absolutely no pull-back, zoom, push-in, pan, tilt, reframing, shake, or drift. Preserve the exact framing and relative character sizes throughout.
>
> ABSOLUTE FACE IDENTITY LOCK
> Ki Sasmita and Pak Darma each have a perfectly plain, smooth, white spherical head with exactly two small black dot eyes and one simple black mouth. Absolutely no eyebrows, eyebrow lines, dark marks above the eyes, hair, eyelashes, nose, wrinkles, or additional facial details, at every head angle. Bu Rini has the same plain spherical head design with her original black hair tied in one neat bun; no eyebrows or additional facial details. Do not embellish, reinterpret, or humanize any face.
>
> CHARACTERS:
> • Ki Sasmita (elderly male stickman, plain black shirt with normal collar, black trousers, no hood, no robe): stands completely still, facing Pak Darma, calm and cold. His simple mouth moves subtly and naturally throughout the spoken line, approximately from 0.2 seconds to 1.6 seconds, then closes and remains still until the end of the clip. His head and body remain completely still. No exaggerated lip movement. No hand gestures. His eyes stay on Pak Darma.
> • Pak Darma (worn cream shirt, brown apron, partial left foreground): stands still, listening, facing Ki. His mouth stays completely still; he does not speak.
> • Bu Rini (dark green blouse, long skirt, right background): stands still holding exactly one open book with both hands. Her mouth stays still; she does not approach.
>
> ENVIRONMENT: thin smoke rises slowly from the grill; embers glow exactly as in the starting image — no open flame, no growing glow, no sparks burst. The satay skewers on the grill stay exactly in place; do not add, remove, or move any skewer. Fog drifts extremely slowly; the moon stays fixed; lighting steady.
>
> No other people, customers, silhouettes, animals, vehicles, new objects, red eyes, or supernatural effects. No physical contact between characters.
>
> Silent video. No generated audio, dialogue, narration, text, subtitles, logos, or watermarks.

### QC hard gate B01
Frame t=0 / 0,5 / 1,0 / 1,9: komposisi = FCI; kamera statis; identitas bersih (tanpa alis); tusuk sate tetap di panggangan persis FCI; bara tidak membesar jadi api; Rini + buku terbuka tetap; mulut Darma/Rini diam; durasi kerja tepat 2,000 dtk / 48 frame.

---

## C05-B02 (2–6 dtk, statis → push-in editor)

### Video prompt (image-to-video, bahasa Inggris) — GENERASI STATIS

> Animate this exact starting image into a 4-second silent 16:9 cinematic 3D animation.
>
> FIRST FRAME MATCH LOCK — HIGHEST PRIORITY
> The supplied image is the exact visual reference and starting frame. Reproduce its composition faithfully. Do not redesign, rearrange, reconstruct, or widen the scene. Preserve the exact: Medium Two-Shot framing; Pak Darma on the left holding the round bamboo fan low in his right hand; Ki Sasmita center-right with one open palm raised toward Pak Darma exactly as shown; the rectangular wooden grill at the bottom-center with glowing embers; Bu Rini smaller in the right background holding one open book; the stall, tables, moon, and nighttime lighting.
>
> STATIC CAMERA LOCK
> The camera is completely locked on a fixed tripod for the entire clip. Absolutely no pull-back, zoom, push-in, pan, tilt, reframing, shake, or drift. Preserve the exact framing and relative character sizes throughout.
>
> ABSOLUTE FACE IDENTITY LOCK
> Ki Sasmita and Pak Darma each have a perfectly plain, smooth, white spherical head with exactly two small black dot eyes and one simple black mouth. Absolutely no eyebrows, eyebrow lines, dark marks above the eyes, hair, eyelashes, nose, wrinkles, or additional facial details, at every head angle. Bu Rini has the same plain spherical head design with her original black hair tied in one neat bun; no eyebrows or additional facial details. Do not embellish, reinterpret, or humanize any face.
>
> CHARACTERS:
> • Ki Sasmita (elderly male stickman, plain black shirt with normal collar, black trousers): stands still facing Pak Darma. His raised open palm stays raised and steady for the first half of the clip, then lowers slowly and calmly back to his side during the second half. The hand never touches the grill or embers. His simple mouth moves subtly as if speaking calmly, with one short pause in the middle, then closes near the end. Calm, confident, unhurried; he does not smile.
> • Pak Darma (worn cream shirt, brown apron, dark sarong, left): stands still behind the grill, fan held low and still in his right hand, no fanning motion. Surprised and beginning to be tempted; his mouth stays slightly parted and still — he does not speak, does not smile, does not nod.
> • Bu Rini (dark green blouse, long skirt, right background): stands still holding exactly one open book with both hands, watching suspiciously. Her mouth stays still; she does not approach.
>
> ENVIRONMENT: thin smoke rises slowly from the grill; embers glow exactly as in the starting image — no open flame, no growing glow. Fog drifts extremely slowly; the moon stays fixed; lighting steady.
>
> No other people, customers, silhouettes, animals, vehicles, new objects, money appearing, red eyes, or supernatural effects. No physical contact between characters.
>
> Silent video. No generated audio, dialogue, narration, text, subtitles, logos, or watermarks.

### Push-in editor (setelah QC statis PASS)
Slow push-in konstan 100%→103% bottom anchor selama 4 dtk (zoompan z='1+0.03*on/95', 96 frame) — magnitudo usulan, menunggu audit. Verifikasi kepala utuh, Rini+buku terlihat, kipas tidak terpotong aneh.

### QC hard gate B02
Frame t=0 / 1,0 / 2,0 / 3,0 / 3,9: komposisi = FCI; telapak Ki terangkat paruh pertama lalu turun perlahan, tidak menyentuh panggangan; kipas Darma rendah diam; identitas bersih; bara tidak membesar; Rini+buku tetap; kamera statis sebelum push-in; durasi 4,000 dtk / 96 frame.

---

## C05-B03 (6–8 dtk, statis → push-in editor)

### Video prompt (image-to-video, bahasa Inggris) — GENERASI STATIS

> Animate this exact starting image into a 2-second silent 16:9 cinematic 3D animation.
>
> FIRST FRAME MATCH LOCK — HIGHEST PRIORITY
> The supplied image is the exact visual reference and starting frame. Reproduce its composition faithfully. Do not redesign, rearrange, reconstruct, or widen the scene. Preserve the exact: Close-Up framing of Ki Sasmita's head and shoulders filling most of the frame; the dark blurred nighttime background; the moon; the existing warm light on the lower part of his head. No other character enters the frame.
>
> STATIC CAMERA LOCK
> The camera is completely locked on a fixed tripod for the entire clip. Absolutely no pull-back, zoom, push-in, pan, tilt, reframing, shake, or drift.
>
> ABSOLUTE FACE IDENTITY LOCK
> Ki Sasmita has a perfectly plain, smooth, white spherical head with exactly two small black dot eyes and one simple black mouth. Absolutely no eyebrows, eyebrow lines, dark marks above the eyes, hair, eyelashes, nose, wrinkles, or additional facial details. Do not embellish, reinterpret, or humanize his face. Expression only through the simple mouth shape and head posture.
>
> CHARACTER:
> • Ki Sasmita (elderly male stickman, plain black shirt with normal collar): his head lowers very slightly at the start, then returns to looking toward Pak Darma off-frame. His simple mouth moves subtly as if speaking one short calm sentence, then closes. Cold, serious, controlled; he does not smile, does not frown with eyebrows, does not threaten. His body stays still.
>
> ENVIRONMENT: fog drifts extremely slowly in the blurred background; the moon stays fixed; lighting steady exactly as in the starting image. No new light, no glowing eyes, no supernatural effect.
>
> No other people, silhouettes, animals, new objects, text, or effects.
>
> Silent video. No generated audio, dialogue, narration, text, subtitles, logos, or watermarks.

### Push-in editor (setelah QC statis PASS)
Slow push-in sangat pelan 100%→102% center anchor selama 2 dtk (48 frame) — magnitudo usulan, menunggu audit. Kepala tidak boleh terpotong.

### QC hard gate B03
Frame t=0 / 0,5 / 1,0 / 1,9: Close-Up = FCI; hanya Ki di frame; identitas bersih; kepala menunduk sangat sedikit lalu kembali; kamera statis sebelum push-in; durasi 2,000 dtk / 48 frame.

---

## C05-B04 (8–10 dtk, statis)

### Video prompt (image-to-video, bahasa Inggris) — GENERASI STATIS

> Animate this exact starting image into a 2-second silent 16:9 cinematic 3D animation.
>
> FIRST FRAME MATCH LOCK — HIGHEST PRIORITY
> The supplied image is the exact visual reference and starting frame. Reproduce its composition faithfully. Do not redesign, rearrange, reconstruct, or widen the scene. Preserve the exact: Medium Close-Up framing with Pak Darma large in the left-center foreground; Ki Sasmita partially visible in the right foreground (back of his head and shoulder only); Bu Rini smaller in the right background holding one open book; the grill with embers at the bottom; the partial bamboo fan arc at the bottom-left in Pak Darma's hand; the stall and nighttime lighting.
>
> STATIC CAMERA LOCK
> The camera is completely locked on a fixed tripod for the entire clip. Absolutely no pull-back, zoom, push-in, pan, tilt, reframing, shake, or drift.
>
> ABSOLUTE FACE IDENTITY LOCK
> Pak Darma has a perfectly plain, smooth, white spherical head with exactly two small black dot eyes and one simple black mouth. Absolutely no eyebrows, eyebrow lines, dark marks above the eyes, hair, eyelashes, nose, or additional facial details. Bu Rini has the same plain spherical head design with her original black hair tied in one neat bun; no eyebrows or additional facial details. Ki Sasmita's visible head remains a plain white sphere with no facial features visible from behind. Do not embellish, reinterpret, or humanize any face.
>
> CHARACTERS:
> • Pak Darma (worn cream shirt, brown apron): stands completely still behind the grill, fan held low and still, staring at Ki. Shocked, confused, tempted, afraid. His mouth stays closed and completely still — he does not speak, does not nod, does not agree, does not smile.
> • Ki Sasmita (right foreground, back of head and shoulder only): completely still. He does not turn around and does not reveal his face.
> • Bu Rini (dark green blouse, long skirt, right background): stands still holding exactly one open book with both hands, worried, watching both men. Her mouth stays still; she does not approach.
>
> ENVIRONMENT: thin smoke and tiny sparks rise slowly from the grill embers exactly as in the starting image — no open flame, no growing glow. Fog drifts extremely slowly; lighting steady.
>
> No other people, customers, silhouettes, animals, vehicles, new objects, red eyes, or supernatural effects. No physical contact between characters.
>
> Silent video. No generated audio, dialogue, narration, text, subtitles, logos, or watermarks.

### QC hard gate B04
Frame t=0 / 0,5 / 1,0 / 1,9: komposisi = FCI; Darma diam mulut tertutup; Ki tidak berputar/menampakkan wajah; Rini+buku tetap; identitas bersih; kamera statis; durasi 2,000 dtk / 48 frame. Cut to black di assembly (10,0 dtk).

---

## AUDIO SHEET — C05 (assembly)

- **Bed:** kelanjutan fase dari C04. Bed C04 mulai di posisi sumber 2,0 dtk + 10 dtk → fase akhir ≈4,0 dtk dalam siklus 8 dtk. Bed C05 mulai di posisi sumber **4,0 dtk**: Segmen A mix[4,0–8,0] (4,0 dtk) + Segmen B mix[0,0–6,3] (6,3 dtk), crossfade 0,3 dtk di output 3,7–4,0, total 10,000 dtk. Drone A minor hanya di dalam bed; tidak ada track kedua. Verifikasi sambungan C04→C05 (RMS 100 ms, tanpa penurunan >1 dB/klik).
- **Dialog TTS Ki** (suara pria tua rendah, pelan, tenang — voice baru, belum dipilih; Darma vg_id_m44 dan Rini vg_id_f32 tidak dipakai di C05): D1 0,2–1,6 "Warungmu bisa ramai."; D2 2,1–3,54 "Orang datang berbondong-bondong." + jeda 0,4 + 3,94–5,38 "Uangmu takkan habis."; D3 6,4–7,8 "Kekayaan punya harga."; D4 8,0–9,72 "Kamu harus siap membayarnya." Tempo target 125–140 wpm; TTS tidak dipercepat paksa — bila durasi alami meleset, geser penempatan dalam beat, ungkapkan.
- **SFX:** derak bara + angin sudah di dalam bed. Tidak ada langkah kaki (tidak ada yang berjalan), tidak ada SFX kipas.
- **Musik:** otomasi lowshelf 120 Hz pada bed (timing deterministik, koreksi audit): B01 (0–2 dtk) 0 dB; B02 (2–6 dtk) ramp 0→+2 dB; B03 (6,0–8,0 dtk) tahan +2 dB; B04 (8,0–9,5 dtk) ramp halus +2→+3 dB; B04 (9,5–10,0 dtk) tahan +3 dB. Tepat 10,0 dtk cut to black dan audio berhenti bersama gambar — tanpa fade-out setelah cut, interupsi disengaja.
- **Mix:** bed + VO bed amix 2-input normalize=0; loudnorm −14 LUFS, TP ≤−1 dBTP setelah mux AAC (target WAV −1,4).

## Urutan produksi
Audit teks sheet ini → render B01 → QC → B02 → QC → push-in B02 → B03 → QC → push-in B03 → B04 → QC → assembly + audio + cut to black → C05 FINAL QC. C05 selesai = 5/28 klip.
