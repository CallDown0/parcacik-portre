# Parçacık portre

Fotoğraf yükle, içindeki insan arka plandan ayrılıp parçacıklarla çizilsin. Fotoğraf tarayıcıda işlenir. Kullanıcı portreyi paylaşmak isterse yalnızca arka planı silinmiş hâli Supabase'e yüklenir ve 24 saat sonra silinir.

Site: https://calldown0.github.io/parcacik-portre/

- `index.html`: sayfanın tamamı
- `qr.png`: sitenin QR kodu
- `lib/`: insan ayırma aracı ve modeli (MediaPipe, Apache 2.0)
- `lib/qrcode.js`: QR üretici (qrcode-generator, MIT)
- `lib/yuz.webp`: ana sayfadaki yüzün yüzey haritası (MediaPipe canonical face model, Apache 2.0)
