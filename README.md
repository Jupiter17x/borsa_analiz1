# Borsa Analiz - Hazır Proje

Bu proje, sana daha önce oluşturduğum **Borsa Analiz** React bileşenini içeren, Vercel'e veya yerelde çalıştırmaya hazır bir paket içerir.

## İçerik
- `src/components/BorsaAnaliz.jsx` : Ana uygulama bileşeni (grafikler, indikatörler).
- `src/App.js`, `src/index.js` : React başlangıç dosyaları.
- `.env` : (DİKKAT) Alpha Vantage API anahtarını içerir. Vercel'e deploy ederken bu dosyayı kullanmak yerine Vercel Dashboard üzerinden ENV değişkeni eklemeni şiddetle tavsiye ederim.

## Yerelde çalıştırma
1. Node.js (LTS) kurulu olduğundan emin ol.
2. Klasöre gir ve bağımlılıkları yükle:
   ```
   npm install
   ```
3. Uygulamayı başlat:
   ```
   npm start
   ```
4. Tarayıcıda `http://localhost:3000` adresini aç.

## Vercel'e yükleme
- GitHub'a yükle ve Vercel'e bağla (veya Vercel'in *Import Project* ile ZIP yükle).
- Vercel Dashboard'da `REACT_APP_ALPHA_VANTAGE_KEY` adında bir environment variable oluştur ve anahtarını oraya yapıştır. (Daha güvenli)

## Güvenlik Notu
Sağlanan `.env` dosyası geliştirme kolaylığı içindir. Ancak **kamuya açık repo/host**'larda API anahtarlarını `.env` içinde paylaşma. Vercel/the hosting servisin environment variables bölümünü kullan.
