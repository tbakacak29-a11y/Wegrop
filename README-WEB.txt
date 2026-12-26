WEGROP MOTION STUDIO - WEB PAKETI

Bu paket, mevcut Electron uygulamasının tarayıcıda açılabilen HTML arayüzünü statik web barındırma için hazırlar.

YAYINLAMA (Netlify - kolay yol)
1. https://app.netlify.com adresinde hesap açın.
2. Bu klasörü (index.html, netlify.toml, vercel.json) Netlify'a sürükleyip bırakın veya GitHub deposuna bağlayın.
3. Netlify size geçici bir *.netlify.app adresi verir.
4. Domain ayarlarından sahip olduğunuz .online alan adını bağlayın.

ALTERNATİF (Vercel)
1. Klasörü GitHub deposuna yükleyin.
2. https://vercel.com üzerinden New Project ile depoyu içe aktarın.
3. Deploy edin ve Project Settings > Domains bölümünden alan adınızı ekleyin.

ÖNEMLİ
- Bu paket web'e yayınlanabilir bir başlangıçtır; internet sitesini kendiliğinden yayınlamaz ve alan adı satın almaz.
- wegrop.online alan adının müsaitliği bu işlemde kontrol edilmedi.
- Ekran paylaşımı, mikrofon ve kamera gibi tarayıcı özellikleri HTTPS ve kullanıcı izni gerektirir.
- Supabase URL/anon anahtarı ve veritabanı politikaları doğru yapılandırılmalıdır. Servis anahtarı (service_role) asla tarayıcıya konmamalıdır.
- Electron'a özgü yerel dosya erişimi ve Windows paketleme web sürümünde aynı şekilde çalışmaz; tarayıcı dosya seçicisi/indirme davranışlarıyla sınırlandırılır.
- Web yayını öncesinde gerçek kullanıcılarla oturum, yükleme, medya oynatma, sohbet ve ekran paylaşımı uçtan uca test edilmelidir.
