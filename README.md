# My Grocery
Mobil uyumlu statik PWA. Kurulum veya npm gerekmez.

## Yerelde test
`index.html` dosyasını aç veya klasörde `python -m http.server 8000` çalıştır. HTTP localhost üzerinden çevrimdışı desteği test edebilirsin.

## GitHub Pages
1. GitHub'da `my-grocery` adlı public repository oluştur.
2. Bu klasörün içindeki dosyaları repository köküne yükle (index.html kökte olmalı).
3. Settings > Pages > Deploy from a branch > main > /(root) > Save.
4. Pages ekranındaki yayımlanan adresi iPhone'da Safari ile aç. Paylaş > Ana Ekrana Ekle. Varsa Open as Web App seçeneğini açık bırak.

Uygulamanın kodu ve başlangıç listesi public olur; sonradan eklenen ürünler ve işaretler cihazın yerel depolamasında kalır. Tarayıcı verilerini silmeden önce Yedek al özelliğini kullan. Çevrimdışı kullanım için önce HTTPS üzerinde çevrimiçiyken bir kez açılması ve önbelleğin kurulması gerekir. Cihazlar arasında otomatik senkronizasyon yoktur.
