# Kalite kontrolü (teslimden önce, eksiksiz)

## 1. Kare tablosu
Her beat'in başından ve ortasından birer kare al, 4 sütunlu tabloya diz, büyük boyutta kendin bak. Şunlardan biri varsa düzelt ve tabloyu yeniden üret:
- Yazı ekran kenarında kesiliyor ya da 64 px güvenli alanın dışında.
- İki etiket, etiket ile yüz, damga ile başka kart üst üste biniyor.
- Halka ya da alt çizgi hedef satırdan birkaç pikselden fazla kaymış.
- İp bir yüzün ya da okunacak yazının üstünden geçiyor (ipler kart kenarına ya da raptiyeye bağlanır).
- Okunamayacak kadar küçük yazı (< 26 px) ya da düşük kontrast.
- Türkçe karakter kutu/soru işareti olarak görünüyor.
- Boş ya da tamamen siyah kare (planlı iris anları hariç).

## 2. Makine ölçümü (kodla)
- Her karede etiket kutularının ekran içinde olduğunu ve birbiriyle kesişmediğini hesapla; ihlal olan kareleri listele.
- Siyah/donmuş kare taraması: `ffmpeg -vf blackdetect`, `freezedetect`.
- Ses: `ffmpeg -af ebur128` ile −14 LUFS ±1, tepe ≤ −1,5 dBTP.
- Süre: video süresi ses süresinden en fazla 0,2 sn farklı.

## 3. Görsel ve lisans kuralları
- Gerçek kişi: gerçek ve lisansı uygun fotoğraf ya da açıkça çizim. Yapay "arşiv fotoğrafı" gibi gerçek kişi YOK.
- Her görsel `lisanslar.md`'de: dosya adı → kaynak sayfası → lisans → yazar.
- Lisansı belirsiz görseli kullanma.
- Üretilmiş nesne/mekân görselleri gerçek bir olayın kanıtıymış gibi sunulmaz (üstünde "belge" gibi sahte yazı yok).

## 4. Bilgi
- Ekrandaki her tarih, sayı ve isim `kaynaklar.md`'de bir kaynağa bağlı.
- Metindeki her iddia ekranda da doğru yazılmış (ses "1947" diyorsa kart "1947").

## 5. Teslim notu
Kullanıcıya: süre, çözünürlük, fps, ses seviyesi, kullanılan görsel sayısı (gerçek / üretilmiş / çizim), varsa bilinen kusur.
