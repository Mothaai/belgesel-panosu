# Python yolu (Node yoksa)

Gerekenler: Python 3.10+, `numpy`, `pillow`, `opencv-python`, ffmpeg. (Gemini uygulamasının görev modu, claude.ai kod ortamı gibi yerlerde genelde hazırdır.)

## Mimari
- **Kodu her videoda baştan yazma.** Bir kez `motor.py` yaz, her video için sadece `sahne.json` değişsin (kartlar, etiketler, ipler, halkalar, rota, kamera anahtarları, tetik kelimeler). Model veriyi doldurur, motora dokunmaz; hatalar böyle azalır.
- Dünya: büyük bir numpy tuvali (ör. 6000×4000). Her karede kamera matrisi (`cv2.warpAffine`, merkez + zoom + açı) ile 1920×1080 kesit alınır.
- Kartlar Pillow ile RGBA olarak bir kez çizilir (kâğıt, gölge, fotoğraf, daktilo metin); her satırın piksel kutusu `meta` olarak saklanır. Karede kamera matrisi × kart matrisi ile yerleştirilir.
- İşaretler (halka, ip, alt çizgi, rota, etiket) her karede ekran koordinatında çizilir: dünya noktası → `ekrana(nokta, kamera)`.
- Gren: önceden üretilmiş 6–8 gürültü katmanı sırayla eklenir; vinyet sabit maske.
- Kareler `ffmpeg -f rawvideo -pix_fmt bgr24 -s 1920x1080 -r 30 -i -` borusuna yazılır. CPU çekirdeği kadar parçaya bölüp paralel render, sonra `concat`.

## Ses
- Alt katman ve efektler numpy ile sentezlenir (drone: birkaç düşük sinüs + yavaş genlik dalgası; güm: hızla düşen frekanslı sinüs + kısa gürültü; daktilo: 30 ms gürültü patlaması; whoosh: zarflı filtrelenmiş gürültü). `efekt_zamanlari.json` → `alt_katman.wav`.
- Karışım: `ffmpeg … sidechaincompress=threshold=0.05:ratio=6 … amix … loudnorm=I=-14:TP=-1.5`, H.264 + AAC 192k, `-movflags +faststart`.

## Kontrol
`motor.py kareler 3.2,8.5,14.0` gibi bir mod yaz: verilen saniyelerden tek kare üretip tablo yapsın. Tam render'dan önce bu tabloya bak (`references/kontrol.md`).
