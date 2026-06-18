# Ece Pilates

Ece Pilates stüdyosu için hazırlanmış statik web sitesi.

## Sayfalar

| Dosya | Açıklama |
|-------|----------|
| `index.html` | Ana sayfa |
| `uyelik-kayit.html` | Üye kayıt formu |
| `uyelik-giris.html` | Üye giriş formu |

## Proje Yapısı

```
├── index.html
├── uyelik-kayit.html
├── uyelik-giris.html
├── css.css
├── uyelik.css
├── uyelik-giris.css
├── images/
└── videos/
```

## Yerel Çalıştırma

Dosyaları tarayıcıda açabilir veya basit bir sunucu kullanabilirsiniz:

```bash
# Python ile
python -m http.server 8000

# Node.js ile (npx)
npx serve .
```

Ardından `http://localhost:8000` adresine gidin.

## GitHub Pages ile Yayınlama

1. Bu klasörü GitHub reposuna yükleyin
2. Repo **Settings → Pages** bölümüne gidin
3. **Source** olarak `main` branch ve `/ (root)` klasörünü seçin
4. Site `https://kullaniciadi.github.io/repo-adi/` adresinde yayınlanır

## Notlar

- Formlar şu an yalnızca ön yüz (frontend) olarak çalışır; backend bağlantısı yoktur.
- Görseller `images/`, hero videosu `videos/` klasöründedir.
