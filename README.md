# WeazelLink

FiveM telefonuna eklemek için görsel/video yükleyip kalıcı link veren sayfa (Cloudinary).

- `index.html` – sayfanın tamamı (GitHub Pages ile yayınlanır)
- `database.rules.json` – eski Firebase kuralları; sayfa artık Firebase kullanmıyor

Videolar iki link verir: yalnızca görsel kabul eden telefonlar için hareketli WebP (ilk 8 saniye, sessiz) ve tam WebM.
Geçmiş, kullanıcının tarayıcısında (`localStorage`) saklanır.
