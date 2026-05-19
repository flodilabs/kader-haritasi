# Kader Haritası — Gizlilik & Koşullar

Bu klasör, GitHub'a yüklenip Vercel ile deploy edilecek statik HTML dosyalarını içerir.

## Dosyalar

- `index.html` — Ana sayfa (ücretsiz, opsiyonel)
- `privacy.html` — Gizlilik Politikası
- `terms.html` — Kullanım Koşulları
- `vercel.json` — URL routing (`/privacy` ve `/terms` clean URL'leri için)

## Vercel'e Deploy Etme — Adım Adım

### 1) GitHub'a Yükle

Yeni bir GitHub reposu oluştur (örnek: `kader-haritasi-legal`):

```bash
# Bu legal klasöründe terminal aç
cd legal
git init
git add .
git commit -m "Initial commit — privacy & terms"
git branch -M main
git remote add origin https://github.com/KULLANICI_ADIN/kader-haritasi-legal.git
git push -u origin main
```

### 2) Vercel'de Deploy Et

1. [vercel.com](https://vercel.com) giriş yap (GitHub ile bağlanabilirsin)
2. **Add New → Project** tıkla
3. GitHub repon'u seç
4. **Framework Preset**: "Other"
5. **Root Directory**: olduğu gibi bırak (boş)
6. **Build Settings**: değişiklik yapma
7. **Deploy** tıkla

⏳ ~30 saniye sonra şu URL'lerin hazır olur:
- `https://kader-haritasi-legal.vercel.app/` — ana sayfa
- `https://kader-haritasi-legal.vercel.app/privacy` — gizlilik
- `https://kader-haritasi-legal.vercel.app/terms` — koşullar

### 3) Custom Domain (Opsiyonel)

Eğer `kader-haritasi.com` gibi kendi domain'in varsa:
- Vercel proje ayarlarından **Domains** sekmesine git
- Domain'ini ekle
- DNS kayıtlarını Vercel'in gösterdiği gibi güncelle

### 4) Uygulamaya URL'leri Ekle

URL'ler hazır olunca bana ileti — şu dosyada güncelleyeceğim:

`src/screens/SettingsScreen.tsx`:
```ts
const PRIVACY_URL = 'https://YOUR-VERCEL-URL.vercel.app/privacy';
const TERMS_URL = 'https://YOUR-VERCEL-URL.vercel.app/terms';
```

## Önizleme

Yerelde test etmek için:
```bash
cd legal
npx serve .
# http://localhost:3000 aç
```

## Düzenleme

HTML dosyalarını doğrudan düzenleyebilirsin. Stil değişiklikleri için `<style>` tagları içindeki CSS'i güncelle. Tüm dosyalar kendi içinde bağımsız.

---

İletişim: burakerolonline@gmail.com
