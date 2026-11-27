# Stil rehberi — Belgesel Panosu

## 1. Dil (her videoda)
- **Tek dünya, tek kamera.** Dev bir yüzey (ör. 6000×4000 birim). Kamera itme, çekme, kaydırma ve ±2° hafif yatma yapar; asla kesmez.
- **Derinlik:** 3 katman. Arka: yüzey dokusu ve harita. Orta: kartlar. Ön: bazen kameranın önünden geçen bulanık bir kâğıt kenarı ya da toz. Kamera kayarken katmanlar farklı hızda kayar (paralaks %3–8). Odakta olmayan kartlar hafif bulanık (2–4 px).
- **Kartlar:** ±2–7° eğik, yumuşak gölge (aşağı 12–18 px, bulanıklık 20–30 px), krem kâğıt kenarı. Fotoğraflarda ince beyaz çerçeve. Kart gelince hafif "yerine oturma" (overshoot %4).
- **Tipografi:** iki aile.
  - Daktilo (mono): etiketler, notlar, belge metni. Önerilen: *Courier Prime*, *IBM Plex Mono*, *JetBrains Mono* (hepsinde Türkçe var).
  - Kalın serif: yıllar, başlıklar, ara yazılar, tez cümlesi. Önerilen: *Playfair Display*, *Libre Caslon*, *Source Serif* (Türkçe var).
  - İndirilen fontu kullanmadan önce "ÇĞİÖŞÜ çğıöşü" yazdırıp karede kontrol et.
- **Doku:** gren (her karede değişen gürültü, σ 5–8), vinyet (%35–45), çok hafif ışık titremesi (±%2).
- **Renk:** tek vurgu rengi kırmızı `#C8322B`. Kâğıt `#EAE2D0`, mürekkep `#2B2620`, yüzeye göre zemin (aşağıda).

## 2. Beat tarifleri (sahne planında bu adları kullan)
| Beat | Ne olur | Süre |
|---|---|---|
| `YIL_KARTI` | Pano kararır, sıcak ışık parlar, üstte küçük gün/ay, ortada iri serif yıl; rakamlar sayaç gibi dönüp doğru yıla oturur; iki yanda ince çizgi | 2–3 sn |
| `FOTO_GELIR` | Fotoğraf kartı aşağıdan kayıp yerine oturur, kamera yavaşça ona yaklaşır | 0,5 sn giriş + bekleme |
| `ISIM_ETIKETI` | Siyah bant üstünde daktilo etiket harf harf yazılır (sn'de ~20 harf, sonunda yanıp sönen `_`), ince kırmızı çizgiyle kartın raptiyesine bağlanır | 1–2 sn |
| `BELGE_ODAK` | Kamera hızlıca bir nota/belgeye kayar (whip), anahtar satırın etrafına titrek kırmızı halka çizilir | 0,6 sn kayma + 0,4 sn çizim |
| `ALTI_CIZILI` | Anahtar satırın altına kırmızı fırça çizgisi soldan sağa çekilir | 8–15 kare |
| `BAGLA` | Kırmızı ip A raptiyesinden B'ye gerilir, hafif sarkar, uçlarda raptiye | 0,6–0,9 sn |
| `DAMGA` | "ONAYLANDI / REDDEDİLDİ / GİZLİ / PATENT" gibi damga büyükten küçüğe çarparak iner, kamera 0,3 sn sarsılır, 2 karelik RGB kayması | 0,3 sn, videoda en fazla 2 kez |
| `HARITA_ROTA` | Harita üstünde kesikli kırmızı rota çizilir, şehir noktaları sırayla yanar, hedefin etrafına halka | 1–2 sn |
| `SAYAC` | Büyük sayı sıfırdan hedefe sayar (ör. "17.468 tüp"), yanında küçük birim | 1–1,5 sn |
| `ARA_YAZI` | Siyah kart, çift ince çerçeve, köşelerde kırmızı nokta, ortada serif cümle ("Üç gün sonra.") | 2–3 sn |
| `SEPYA_EKI` | Sessiz film eki (bölüm 4) | 4–10 sn |
| `TEZ` | Pano kararır; daktiloyla "eski fikir" yazılır, üstü kırmızıyla çizilir, altına iri serif "yeni gerçek" yazılır, sonuna kırmızı nokta | 3–5 sn |
| `AG_ACILIR` | Kamera geri çekilip bütün panoyu gösterir; sönmüş tüm etiketler geri gelir | 2–3 sn |
| `BASLIK_GLITCH` | Kırmızı serif başlık + altında tarih/yer; 4–6 karelik glitch dilimleri, sonra siyaha iner | 2–3 sn |

**Tempo:** başta beat başına 4–6 sn, doruğa doğru 2–3 sn. Etiketler göründükten ~7 sn sonra söner (pano kalabalıklaşmasın); `AG_ACILIR`'da hepsi geri gelir.

## 3. Yüzeyler (konuya göre bir tane seç)
| Yüzey | Görünüş | Uygun konu |
|---|---|---|
| Harita Panosu | Koyu petrol yeşili (`#14302E`), üstünde soluk harita, ince ızgara | Yerler arası olaylar |
| Laboratuvar Defteri | Eskimiş sepya kâğıt: ortası sıcak sepya (`#CDB892`), kenarlara doğru kararır (`#6B5236`); soluk kareli çizgiler, sararmış lekeler, kahve halkası, mavi-siyah mürekkep çizimler | Bilim ve buluşlar |
| Gazete Masası | Koyu ahşap, gazete kupürleri, fosforlu kalem | Siyaset, haber |
| Dosya Klasörü | Kömür gri, polaroidler, maskeleme bandı | Biyografi |
| Kara Tahta | Yeşil-siyah, tebeşir notlar, beyaz bant | Gizem, suç |

**Zemin her yüzeyde vintage görünür:** düz krem, beyaz ya da temiz kâğıt zemin YOK. Laboratuvar Defteri gibi açık yüzeyde bile zemin sararmış sepya kâğıttır, vinyet en az %40, film greni ve hafif kâğıt dokusu her karede. Kartlar zeminden bir ton açık kalır ki okunsun.

## 4. Sessiz film eki (SEPYA_EKI)
Fotoğrafı olmayan dramatik an için (ilk kez çalışan cihaz, gece laboratuvar, bir karar anı).
- **Renk:** sepya kâğıt `#E2D0AC`, mürekkep `#34261A`; kırmızı sadece rota/hedef halkası/özne etiketi.
- **Çizim:** düz silüetler, kalın titrek kontur. "Kaynayan çizgi": konturlar her 2 karede bir 1–2 px rastgele oynar (12 fps hissi). Sadece vurgu anında (kıvılcım, flaş) 30 fps'e çık.
- **Film işlemi:** gren σ≈12, titreme ±%7, 0–2 dikey çizik, toz lekeleri, kare kayması (gate weave, 1–2 px), ağır vinyet.
- **Yapı:** iris açılış → şematik çizim/harita → iris → yandan görünüm sahnesi (karakterler silüet) → ARA_YAZI → iris kapanış → panoya dönüş.
- **Ses:** projektör tıkırtısı (sn'de 24), hışırtı; pano efektleri yarıya iner.

## 5. Ses tasarımı
- Alt katman: 50–130 Hz arası yavaş dalgalanan drone, 1,2 sn'de bir yumuşak nabız; gerilim anlarında %50 yükselir.
- Efektler: kamera kayması = whoosh; etiket = daktilo tıkı (her harf); damga = derin güm; halka = kalem/kâğıt sürtmesi; ip = kısa gerilme sesi; yıl kartı = düşük vuruş.
- Sentezle üret (numpy / Web Audio / sox) ya da lisansı uygun efekt kullan; indirdiğin efektin lisansını `lisanslar.md`'ye yaz.
- Konuşma varken alt katman ve müzik −12 dB'e iner (sidechain / ducking). Son karışım −14 LUFS.

## 6. Kapanış
Son 6–8 sn: `TEZ` → `AG_ACILIR` → `BASLIK_GLITCH`. Ardından 2–3 sn'lik sade kaynak kartı (küçük daktilo, "Kaynaklar: …", görsel lisansları).
