# 🌐 Web Sitesi Olarak Yayınla

## HIZLI YOL (5 dakika) - Netlify

### 1. GitHub Hesabı
- https://github.com/signup (ücretsiz)
- Email doğrula

### 2. Repository Oluştur
- "New Repository" tıkla
- İsim: `news-monitor`
- "Public" seç
- Create

### 3. Dosyaları Hazırla

**A) Bilgisayarında klasör oluştur:**
```bash
mkdir news-monitor-web
cd news-monitor-web
```

**B) İçine 3 dosya koy:**

#### **1. package.json**
```json
{
  "name": "news-monitor",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "lucide-react": "latest"
  },
  "scripts": {
    "build": "react-scripts build",
    "start": "react-scripts start"
  },
  "devDependencies": {
    "react-scripts": "5.0.1"
  }
}
```

#### **2. public/index.html**
```html
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>📡 Haber Takip Merkezi - 12 Kanallı</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: system-ui, -apple-system, sans-serif;
            background: #0a0e27;
        }
    </style>
</head>
<body>
    <div id="root"></div>
    <script src="../src/index.js"></script>
</body>
</html>
```

#### **3. src/App.jsx**
news-monitor-FIXED.jsx dosyasının içeriğini buraya yapıştır

#### **4. src/index.js**
```javascript
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<App />);
```

---

## ADIM ADIM: GIT İLE YÜKLE

### Terminal'de çalıştır:
```bash
cd news-monitor-web
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/SENIN_KULLANICI_ADI/news-monitor.git
git push -u origin main
```

---

## NETLIFY'E BAĞLA (Otomatik Yayın)

### 1. Netlify'e Git
- https://netlify.com
- GitHub ile giriş yap

### 2. "Add New Site" → "Import an existing project"
- GitHub bağlantı yap
- `news-monitor` repo seç

### 3. Deploy Settings:
```
Build command: npm run build
Publish directory: build
```

### 4. Deploy

**Bitti!** 2-3 dakika sonra live link alırsın:
```
https://senin-proje-123.netlify.app
```

---

## ALTERNATIF: Vercel (Daha Hızlı)

### 1. https://vercel.com git
- GitHub ile giriş yap

### 2. "Import Project"
- GitHub repo seç
- Deploy

**Link:** 30 saniye sonra hazır

---

## KENDİ SUNUCUNDA (Advanced)

### VPS (Hetzner, DigitalOcean, vb.)

```bash
# SSH ile bağlan
ssh root@SUNUCU_IP

# Node.js kur
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Projeyi klon
git clone https://github.com/SENIN_KULLANICI_ADI/news-monitor.git
cd news-monitor
npm install
npm run build

# PM2 (background'da çalıştırmak için)
npm install -g pm2
pm2 start npm --name news-monitor -- start

# Nginx (reverse proxy)
sudo apt install nginx
# /etc/nginx/sites-available/default'ı düzenle:
# proxy_pass http://localhost:3000;
```

---

## DOMAIN EKLE

### Adım 1: Domain Satın Al
- godaddy.com
- namecheap.com
- (TÜRKİYE) kayıt.com.tr

### Adım 2: Netlify/Vercel'de DNS Ayarla
- Site Settings → Domain Management
- "Add Domain" tıkla
- Nameservers'ı dönem sağlayıcınıza kopyala

**Örnek:** `haber-takip-merkezi.com` → `https://haber-takip-merkezi.com`

---

## HTTPS/SSL (Otomatik)

Netlify & Vercel **otomatik** Let's Encrypt sertifikası verir.
Kendi sunucunda: Certbot ile yapılandır
```bash
sudo certbot --nginx -d sitemin.com
```

---

## CORS SORUNU ÇÖZÜMÜ

YouTube embed'ler zaten working. Eğer başka API kullanırsan:

```javascript
// CORS proxy (optional)
const proxyUrl = 'https://cors-anywhere.herokuapp.com/';
const actualUrl = proxyUrl + 'https://api.example.com/data';

fetch(actualUrl)
  .then(r => r.json())
  .then(d => console.log(d))
```

---

## PERFORMANCE TİPLERİ

12 kanal = yüksek bandwidth. Optimize et:
1. **Video kalitesi** → 360p default
2. **Auto-refresh** → 30sn yerine 60sn
3. **CDN** → Netlify/Vercel kullan (otomatik)

---

## MONITORING & STATS

### Netlify Analytics
- Site Analytics → görüntülemeler, trafik
- Realtime logs → hata debug

### Console Errors (Tarayıcı)
- F12 açıp Console sekmesine bak
- Hata var mı check et

---

## ŞUNU YAPMA

❌ Sunucu IP'sini public etme  
❌ API key'lerini kod içine yapıştırma  
❌ Unlimited bandwidth hesap saydığını düşünme  
❌ CORS proxy olmadan 3rd party API çekme  

---

## SONUÇ

| Seçenek | Süre | Ücret | Zorluk |
|---------|------|-------|--------|
| **Netlify** | 5 min | Ücretsiz | Çok kolay ✅ |
| **Vercel** | 3 min | Ücretsiz | Çok kolay ✅ |
| **VPS** | 30 min | $5/ay+ | Orta |
| **Kendi PC** | 10 min | Elektrik | Kolay |

**ÖNERİ:** Netlify ile başla, domain ekle, bitir.

---

## CANLIYA ALINDIKTAN SONRA

1. **HTTPS** check et (🔒 görülmesi lazım)
2. **YouTube embed'ler** çalışıyor mu test et
3. **Mobile** responsive mi check et
4. **Kanal ekle/sil** feature'leri test et
5. **Kayıt** özelliği çalışıyor mu test et

---

Hangi yolu tercih ediyorsun? Adım adım yardım ederim.
