# Çizim Öğretmenim – ders sesleri

Çizim Öğretmenim uygulamasının ders seslendirmeleri. Uygulama, çocuğun diline ait sesleri buradan indirir ve cihazda saklar.

- `icerik.json`: dosya listesi
- `dersler/<ders>/ses/<dil>/`: ders sesleri
- `sesler/sandik/<dil>/`: ünite sandığı sesleri

Dosyalar `tool/paketle.py` ile üretilir; elle düzenlemeyin.

## Uygulama tanıtım filmi (tanitim/film)

Uygulama önce `tanitim/film/surum.json` dosyasını okur (`{"surum": N, "diller": [...]}`), sonra `<dil>-v<N>.mp4` dosyasını indirir. Dil yoksa `en` kullanılır.

Güncelleme sırası: önce yeni `<dil>-v<N+1>.mp4` dosyalarını yükle, SONRA `surum.json` içindeki `surum` değerini artır. Eski dosyaları silme (eski sürümler önbellekte onları kullanabilir).
