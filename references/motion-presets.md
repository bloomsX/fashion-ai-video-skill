# Motion Reference Presets — Fashion AI Video Tool

Dua video referensi yang di-download user 29 Nov 2026, di-breakdown frame-by-frame
dari contact sheet (8 frame per video). Dipakai sebagai preset "Referensi Gerakan"
di Space Fashion AI Video Tool. Prompt Seedance siap copy, Bahasa Inggris.

Sumber video:
- Derry Alfano — `~/workspace/reference-videos/motion-control-fashion-derry/derry-motion-control-fashion.mp4`
  (14,6 dtk, 720x1280, 30fps; versi 60fps+mute: `derry-motion-control-fashion-60fps-muted.mp4`)
  Contact sheet: `motion-control-fashion-derry/derry-contact.jpg`
- Klan Anime — `~/workspace/reference-videos/motion-control-fashion-klan-anime/klan-anime-motion-control-fashion.mp4`
  (18,6 dtk, 1440x2560, 30fps; versi 60fps+mute sedang diproses)
  Contact sheet: `motion-control-fashion-klan-anime/klan-contact.jpg`

---

## Preset 1 — Derry: Dance Gesture Ceria (14,6 dtk)

**Suasana:** Kamar terang, pintu lemari coklat gelap di belakang, meja kayu.
**Outfit:** Jaket putih zip-up bordir bunga merah/pink + kupu-kupu kuning, kerah &
manset navy, hem scalloped; jeans biru muda; tas selempang putih quilted rantai emas;
hijab hitam.
**Kamera:** STATIC, locked medium shot (pinggang ke atas), frontal, TANPA gerakan kamera.
**Gerakan (0–14 dtk):** Kedua tangan di atas kepala/hijab → tunjuk ke bawah dengan
kedua jari telunjuk → double thumbs-up di depan dada → peace sign (V) tangan kiri →
tangan saling menggenggam di depan dada → kepalan tangan di dada sambil goyang
(dance) → goyang dengan kedua kepalan di dada. Ceria, ritmis, senyum terus, energi
lip-sync.

**Prompt Seedance (copy):**
```
A cheerful young woman in a black hijab, wearing a white zip-up jacket with red and pink floral embroidery and yellow butterflies, navy collar and cuffs, scalloped hem, light blue jeans, and a white quilted crossbody bag with a gold chain, dancing playfully in a bright indoor room with dark brown wardrobe doors behind her. Static locked medium shot, waist-up, frontal, no camera movement. Motion sequence: both hands on top of her head, then point down with both index fingers, then double thumbs-up at her chest, then a peace sign with her left hand, then clasp her hands together, then a playful fist pump dance, swaying with both fists at her chest. Big bright smile throughout, rhythmic and energetic, natural realistic movement. Keep her face, black hijab, embroidered jacket, jeans, and bag exactly the same in every frame. Realistic cinematic rendering, soft daylight, stable details.
Negative prompt: no identity changes, no face swapping, no clothing changes, no body proportion changes, no additional characters, no invented gestures, no random camera movements, no distorted hands, no extra fingers.
```

---

## Preset 2 — Klan Anime: Pose Elegan + Push-In (18,6 dtk)

**Suasana:** Ruangan minimalis dinding abu-abu, pintu kayu dengan topi pink & gantungan
baju di belakang.
**Outfit:** Atasan coklat gelap lengan panjang fitted, rok midi taupe form-fitting,
hijab abu-abu muda bermotif, kacamata hitam frame kotak.
**Kamera:** Slow steady DOLLY-IN / PUSH-IN, dari medium-full shot ke close-up,
frontal, halus.
**Gerakan (0–18 dtk):** Tangan kanan di hijab, tangan kiri di pinggul → kedua tangan
di pinggul → tangan kanan ke pipi → tangan kanan di dada → tangan kanan ke sisi
hijab → lengan kanan terentang ke samping → close-up lambaian kecil + senyum lebar.
Anggun, pelan, percaya diri.

**Prompt Seedance (copy):**
```
An elegant young woman in a light gray patterned hijab and black rectangular glasses, wearing a dark brown long-sleeve fitted top and a taupe form-fitting midi skirt, posing gracefully in a minimalist gray room with a wooden door behind her. Slow steady dolly-in / push-in camera, from a medium-full shot to a close-up, frontal, smooth. Motion sequence: right hand on her hijab with left hand on her hip, then both hands on her hips, then right hand to her cheek, then right hand on her chest, then right hand to the side of her hijab, then right arm extended out to the side, ending in a close-up with a small wave and a big warm smile. Slow, graceful, confident posing, natural realistic movement. Keep her face, gray hijab, glasses, brown top, and taupe skirt exactly the same in every frame. Realistic cinematic rendering, soft even lighting, stable details.
Negative prompt: no identity changes, no face swapping, no clothing changes, no body proportion changes, no additional characters, no invented gestures, no random camera movements, no distorted hands, no extra fingers.
```

---

## Catatan pemakaian (untuk Space)

- Tiap preset: kartu dengan judul, durasi, suasana, outfit, kamera, urutan gerakan,
  dan SATU kotak copy untuk prompt Seedance + negative prompt.
- Pasangkan dengan prompt PRECISE MOTION CONTROL yang sudah ada di Space: tempel
  prompt preset ini, lalu tempel foto model + foto produk sebagai reference image,
  dan video referensi sebagai motion reference di Seedance/Dreamina.
- Output lock: 1080x1920, 60fps, 9:16.
