# GEV Games web sitesi

GitHub Pages'te yayınlanan, tek sayfalık statik bir site.

```
index.html            ← site + oyun listesi (SİTE AYARLARI bloğu)
assets/logo.png       ← üstteki logo
assets/favicon.png    ← tarayıcı sekmesindeki ikon
assets/apple-touch-icon.png
assets/ringflow.jpg   ← Ringflow tanıtım görseli
```

## İlk kurulum

1. github.com'da hesap aç ya da hesabına giriş yap.
2. Sağ üstten **+ → New repository**'ye tıkla.
   - **Repository name:**
     - Adresin `gevgames.github.io` olsun istiyorsan repo adını tam olarak `gevgames.github.io` yap. Bu adres için GitHub kullanıcı adının ya da organizasyonunun adının `gevgames` olması gerekir.
     - Kullanıcı adın farklıysa repoya istediğin adı ver, ör. `gevgames-site`. Adres `kullaniciadin.github.io/gevgames-site` olur.
   - **Public** seçili olsun. **Create repository**'ye bas.
3. Açılan sayfada **uploading an existing file** linkine tıkla. `index.html`, `README.md` ve `assets` klasörünü birlikte sürükleyip bırak, sonra **Commit changes**'e bas.
4. **Settings → Pages** menüsünü aç.
   - **Source:** Deploy from a branch
   - **Branch:** `main` / `(root)` → **Save**
5. 1–2 dakika sonra sayfanın üstünde site adresin görünür. Bu adresi Play Console'daki **Web sitesi** alanına yapıştırabilirsin.

## Oyun eklemek veya değiştirmek

1. GitHub'da `index.html`'i aç ve sağ üstteki **kalem (Edit)** simgesine tıkla.
2. `SİTE AYARLARI` bloğundaki `games` listesine yeni bir `{ ... }` bloğu ekle ya da var olanı düzenle.
3. Yeni bir görsel ekleyeceksen önce `assets` klasörüne yükle (**Add file → Upload files**). Sonra `image: 'assets/dosya-adi.jpg'` yaz.
4. **Commit changes**'e bas. Site 1–2 dakika içinde güncellenir.

## İleride kendi alan adını bağlamak (ör. gevgames.com)

1. **Settings → Pages → Custom domain** kısmına `www.gevgames.com` yaz ve **Save**'e bas.
2. Alan adını aldığın firmanın DNS panelinde şu kayıtları ekle:
   - `www` için **CNAME** → `kullaniciadin.github.io`
   - `@` (çıplak alan adı) için 4 adet **A** kaydı:
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
3. DNS kayıtları birkaç saat içinde yayılır. Sonra Pages ayarlarında **Enforce HTTPS** kutusunu işaretle.
