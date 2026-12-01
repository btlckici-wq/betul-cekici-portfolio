# Betül Çekici — Portfolio

Saf HTML/CSS/JS statik site. React veya build adımı yok; bu klasör doğrudan yayına hazır.

## Vercel'e yükleme (GitHub üzerinden)
1. github.com → New repository → ad: `betul-cekici-portfolio` → Create.
2. "uploading an existing file" bağlantısına tıkla, bu klasörün İÇİNDEKİ her şeyi
   (index.html, img, videos, vercel.json, thumb.jpg, README.md) sürükle → Commit changes.
3. vercel.com → Add New → Project → GitHub reposunu seç → Import.
4. Framework Preset: **Other**. Build Command ve Output Directory boş kalsın → Deploy.
5. Site `betul-cekici-portfolio.vercel.app` gibi bir adreste yayında. Settings → Domains'ten kendi alan adını bağlayabilirsin.

## Güncelleme
- İçerikler `index.html` sonundaki **DÜZENLEME ALANI** bölümünde (işler, deneyim, linkler).
- GitHub'da dosyayı değiştirip commit edince Vercel siteyi otomatik günceller.

## Not
Yayına girince `index.html` içindeki `og:image` değerini tam adresle değiştir
(ör. `https://betul-cekici-portfolio.vercel.app/thumb.jpg`) — WhatsApp/LinkedIn önizlemeleri için.
