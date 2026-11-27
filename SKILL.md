---
name: belgesel-panosu
description: Tek bir seslendirme dosyasından "kanıt panosu" tarzında, sinematik, Netflix havasında 1080p belgesel videosu üretir (dev pano üstünde kesintisiz kamera, raptiyeli fotoğraflar, daktilo notlar, kırmızı ip, el çizimi halkalar, damgalar, harita rotaları, sepya sessiz film ekleri, sentez ses tasarımı). Konu bulma, araştırma, metin, sahne planı, render ve kalite kontrolü dahil. Kullanıcı "bu skill'i kullan", "belgesel yap", "kanıt panosu videosu", "seslendirmemi belgesele çevir" dediğinde kullan. Remotion (Node) varsa onunla, yoksa Python + ffmpeg ile çalışır.
---

# Belgesel Panosu

Bir hikâyeyi dedektif panosu gibi anlatan belgesel videoları üretirsin: koyu bir pano, üstünde fotoğraflar ve notlar, aralarında kırmızı ipler; kamera bu panonun üstünde hiç kesmeden gezer, anlatıcı ne söylüyorsa o an o kart öne çıkar.

Hedef kalite: izleyici "bunu bir ekip mi yaptı?" desin. Her işaret söylenen kelimeyle aynı karede, hiçbir yazı kenarda kesilmiyor, hiçbir şey üst üste binmiyor.

Bu klasördeki rehberler:
- `references/stil.md` — görsel dil, sahne tarifleri (beat'ler), renkler, fontlar, tempo, ses. **Sahne planından önce oku.**
- `references/remotion.md` — Remotion ile kurulum ve bileşen mimarisi. **Remotion kullanacaksan render'dan önce oku.**
- `references/python.md` — Node yoksa Python + ffmpeg yolu.
- `references/kontrol.md` — kalite kontrolü, görsel/lisans kuralları. **Teslimden önce oku.**

## Altın kurallar
1. **Gerçeklik:** Her tarih, sayı, isim ve alıntı doğrulanmış bir kaynağa dayanır. Kaynaklar `kaynaklar.md` dosyasına yazılır ve videonun son kartında kısaca görünür. Doğrulayamadığını metne koyma.
2. **Gerçek kişiye sahte fotoğraf yok.** Gerçek insanlar için ya gerçek, lisansı uygun fotoğraf (kamu malı, CC) kullanılır ya da açıkça çizim olduğu belli olan portre (gravür, mürekkep, karakalem). Yapay zekâyla "arşiv fotoğrafı gibi" gerçek kişi üretme. Nesne, mekân ve atmosfer görselleri üretilebilir.
3. **Kesintisiz kamera:** Tek dünya, tek kamera. Kesme yok; sadece planlı iki dünya geçişi var: sepya ekine iris ile giriş/çıkış ve finalde glitch başlık.
4. **Kırmızı sadece anlam için:** ip, halka, alt çizgi, damga, raptiye, önemli etiket, final başlık. Başka hiçbir şey kırmızı değil.
5. **Ses ile kilit:** Halka, alt çizgi, damga ve kart girişleri söylendiği kelimenin ±3 karesinde başlar.
6. **Türkçe karakter:** ç ğ ı İ ö ş ü her fontta test edilir; desteklemeyen font kullanılmaz. Büyük harf dönüşümü `tr-TR` yerel ayarıyla yapılır (i → İ).
7. **Kullanıcının dosyalarına dokunma:** Sadece sana verilen çalışma klasöründe çalış.

## Akış (4 aşama)
Kullanıcı ileri bir aşamanın girdisini zaten verdiyse (konu, süre ya da ses dosyası) o aşamaları atla.

### Aşama 1 — Konu
Konu verilmediyse 3 başlık altında 5'er öneri sun, her biri bir cümle "neden iyi belgesel olur":
- **Bilim ve buluşlar** (bir icadın hikâyesi, bir keşif, bir hata sonucu bulunan şey)
- **Tarih ve gizem** (çözülmemiş olaylar, kayıp şeyler, büyük soygunlar)
- **Güncel olaylar** (son aylardan, önce internetten doğrula, kaynağını yaz)
İyi konu: belli bir tarih, belli yerler, belli kişiler, bir dönüm noktası ve "bugün bunun bizimle ne ilgisi var" bağı.

### Aşama 2 — Süre
60 sn ile 20 dk arası sor (60 sn, 90 sn, 3 dk, 5 dk, 10 dk, 20 dk ya da özel). Kelime hedefi:
- Türkçe: dakikada ~120 kelime (60 sn ≈ 120, 90 sn ≈ 180, 3 dk ≈ 360, 10 dk ≈ 1.200).
- İngilizce: dakikada ~140 kelime.

### Aşama 3 — Araştırma, hikâye, sahne planı, metin
1. Araştır ve doğrula; `kaynaklar.md` yaz (bilgi → kaynak linki).
2. Hikâye iskeleti: **kanca** (ilk 5 sn'de en çarpıcı an) → **bağlam** (dünya o gün nasıldı) → **adım adım olay** → **dönüm noktası** → **sonuç** → **bugüne bağ** (bu olay bugün kimin cebinde, evinde, telefonunda?).
3. Sahne planı (`sahne_plani.md`): her satır `zaman aralığı · beat adı · ne görünür · hangi kelimede tetiklenir`. Beat adları `references/stil.md`'de.
4. Temiz seslendirme metni (`seslendirme.txt`): sadece okunacak metin; zaman, etiket, köşeli parantez yok. Kopyalanıp herhangi bir seslendirme aracına yapıştırılabilir olmalı. Sayıları okunacağı gibi değil, normal yaz (TTS okur).
5. Kullanıcıya üç şeyi ver: hikâye özeti + sahne planı + temiz metin. Sonra ses dosyasını iste ("MP3 ya da WAV; istersen kendi fotoğraflarını da ekle").

### Aşama 4 — Video
1. **Ses ölçümü:** süreyi ölç (`ffprobe`). Kelime zamanları: Whisper (faster-whisper / whisper.cpp) varsa kelime düzeyinde zaman damgası al; yoksa sessizlik tespiti (`ffmpeg silencedetect`) + cümle uzunluğuna göre orantılı dağıtım. Sonucu `zamanlama.json` olarak kaydet: her cümle ve her tetik kelime için saniye.
2. **Görseller:** önce gerçek ve lisansı uygun kaynak ara (Wikimedia Commons, Library of Congress, NASA, ulusal arşivler). Her görseli `lisanslar.md`'ye yaz (dosya, kaynak sayfası, lisans, yazar). Bulamazsan nesne/mekân görselini üret (görsel üretme aracın varsa) ya da kodla çiz. Gerçek kişi için kural 2.
3. **Dünyayı kur:** pano yüzeyini seç (stil.md → Yüzeyler), kartları dünya koordinatlarına yerleştir. Kartlar arası en az 60 px boşluk; etiketler kart dışına taşıyorsa yönünü değiştir.
4. **Kamerayı yaz:** her beat için iki anahtar: kısa hareket (0,5–0,9 sn, yumuşak) + uzun yavaş kayma (aynı noktada %5–15 yakınlaşma). Zoom'u logaritmik aralıkta yumuşat.
5. **İşaretleri sese bağla:** halka/alt çizgi/damga/ip zamanlarını `zamanlama.json`'daki tetik kelimelerden al, elle saniye uydurma.
6. **Sepya eki** (fotoğrafı olmayan kritik an için, videoda en fazla 1–2 kez): stil.md → Sessiz film eki.
7. **Ses tasarımı:** anlatımın altında koyu drone + nabız, her olayda efekt (whoosh, daktilo, damga gümü, kâğıt, ip gerilmesi, projektör). Anlatım konuşurken müzik kısılır (sidechain). Son karışım −14 LUFS, tepe −1,5 dBTP.
8. **Kontrol:** `references/kontrol.md` adımlarını eksiksiz uygula (kare tablosu, taşma/çakışma ölçümü, ses seviyesi). Hata varsa düzelt ve tekrar kontrol et.
9. **Teslim:** `cikti/belgesel_1080p.mp4` + `kaynaklar.md` + `lisanslar.md` + kare tablosu. Kullanıcıya süre, çözünürlük, fps ve kullandığın kaynak sayısını söyle.

## Varyasyon istenirse
Aynı videonun iki sürümü istenirse (ör. gerçek fotoğraflı / çizim portreli) dünyayı ve kamerayı ortak tut, sadece görsel setini değiştir; iki ayrı MP4 ver.

## Yapma
- Sahte belge, sahte alıntı, sahte arşiv fotoğrafı yok.
- Şiddeti grafik gösterme; flaş, duman, silüet ve ara yazı yeter.
- Ekranda okunmayacak kadar küçük yazı yok (1080p'de en az 26 px).
- Kesme yok, beyaz flaş/geçiş efekti yağmuru yok, aynı damga iki kez yok.
