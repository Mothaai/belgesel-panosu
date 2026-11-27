# Remotion yolu

Node 18+ varsa bu yolu kullan. Kurulum: boş klasörde `npx create-video@latest --blank` (ya da elle `remotion`, `@remotion/cli`, `react`, `react-dom`), 1920×1080, 30 fps.

## Dosya düzeni
```
src/
  Root.tsx            kompozisyon (süre = ses süresi × 30)
  Belgesel.tsx        ana bileşen: Dunya + Kamera + KatmanlarUstu + Ses
  veri/sahne.ts       TEK VERİ DOSYASI: kartlar, etiketler, ipler, halkalar, rota, kamera anahtarları
  veri/zamanlama.json ses ölçümünden gelen cümle/kelime zamanları
  parca/Kart.tsx      fotoğraf ve not kartı (kâğıt, gölge, eğim, giriş animasyonu)
  parca/Not.tsx       daktilo not; her satırın kutusunu ölçüp dışarı verir
  parca/Etiket.tsx    siyah bantlı daktilo etiket + raptiyeye çizgi
  parca/Ip.tsx        kırmızı ip (SVG path, sarkma eğrisi, çizilme animasyonu)
  parca/Halka.tsx     titrek el çizimi halka (SVG path, strokeDashoffset ile çizilir)
  parca/Damga.tsx     damga (doku maskeli, çarpma + sarsıntı)
  parca/Harita.tsx    harita + kesikli rota + şehir noktaları
  parca/AraYazi.tsx, YilKarti.tsx, Tez.tsx, BaslikGlitch.tsx, Sayac.tsx
  parca/SepyaEki.tsx  sessiz film eki (iris, kaynayan çizgi, film işlemi)
  parca/Doku.tsx      gren (her kare farklı tohumlu SVG feTurbulence ya da canvas), vinyet, titreme
public/
  ses/seslendirme.mp3, ses/alt_katman.wav, img/…, font/…
```

## Kamera
- Dünya tek bir `div` (ör. 6000×4000 px). Kamera `transform: translate(-cx, -cy) scale(z) rotate(r)` ile uygulanır, merkez ekran ortası.
- `veri/sahne.ts` içinde `kamera: [{t, x, y, z, r}]`. Ara değer: `interpolate` + `Easing.inOut(Easing.cubic)`; zoom'u `Math.exp(lerp(log z1, log z2))` ile yumuşat.
- Paralaks: arka katman `x*0.95`, ön katman `x*1.06` gibi farklı çarpanlarla kayar.
- Sarsıntı: damga anında 9 karelik sönümlü sinüs (±8 px / z).

## Hassas işaretleme (göz kararı koordinat YOK)
- Kart merkezi, boyutu ve açısı veride. Kart üstündeki bir noktayı dünya koordinatına çeviren tek fonksiyon yaz: `kartNoktasi(kart, u, v)` → `u, v ∈ [-0.5, 0.5]`, dönüşü kartın açısıyla hesaplar. İp uçları ve raptiyeler bununla bulunur.
- Not kartındaki her satırın kutusunu render sırasında ölç (`measureText` ya da sabit genişlikli mono font ile karakter sayısı × genişlik) ve `satirKutusu(not, i)` olarak dışarı ver. Halka ve alt çizgi bu kutudan hesaplanır, açı kartla aynı.
- Harita şehirleri: haritaya önce numaralı ızgara çiz, bir kare al, gözle değil ızgaradan oku, `harita.sehirler` içine yaz.
- Etiket yerleşimi: etiketin ekran kutusunu kameradan hesapla; ekran kenarına 64 px'ten yakınsa ya da başka etiket/yüzle kesişiyorsa yönünü çevir (sağ ↔ sol, üst ↔ alt). Bu kontrolü kodda yap, elle değil.

## Zamanlama
- Her beat `tetik: "kelime"` ile tanımlanır; çalışırken `zamanlama.json`'dan saniyeye çevrilir. Kelime bulunamazsa derleme hatası ver (sessizce kaydırma).
- Kart girişi tetikten 3 kare önce başlar (göz önce görsün), halka/alt çizgi tetikle aynı karede başlar.

## Render
- Önce kareler: `npx remotion still` ile her beat'in ortasından 1 kare → `kontrol/kare_XX.png`, sonra hepsini bir tabloya diz (`kontrol/kare_tablosu.png`) ve kendin bak.
- Sonra tam render: `npx remotion render Belgesel cikti/belgesel_1080p.mp4 --codec h264 --crf 18`.
- Ses karışımını Remotion içinde yap (`<Audio>` katmanları, `volume` fonksiyonuyla ducking) ya da ffmpeg ile sonradan (`sidechaincompress` + `loudnorm=I=-14:TP=-1.5`).
