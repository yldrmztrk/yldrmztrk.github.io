# BTC SOL Simülasyon Kıyası — web app (v2.0)

Canlı adres: https://yldrmztrk.github.io/btc-sim/ (noindex, kişisel takip aracı; hiçbir yerden linklenmez).
Tek dosya: index.html (düz HTML/CSS/JS, dış kütüphane yok). Veri toplanmaz.

- Gerçek fiyatlar: sayfa açılınca Binance public API'den (api.binance.com, yedek data-api.binance.vision)
  BTCUSDT ve SOLUSDT günlük mumları çekilir, sayfa açıkken her dakika yenilenir. Bugünün değeri anlık fiyattır.
- Simülasyon: Instagram kai_maric1998 "What if Bitcoin do this till 2030?" reel'inden kare kare okunan
  günlük BTC kapanışları (6 Ağu 2026 – 11 May 2028), index.html içindeki SIM dizisinde.
- 6 Aralık 2026 öncesi her şey gerçek fiyat (HIST, ayrıca gömülü yedek). Simülasyon 6 Ara 2026'dan başlar.
- SOL simülasyonu: SOL = 56,63 × (BTC_sim ÷ 43.079)^1,3; bant beta 1,1–1,5. Çıkış: 5 Ara 2026 kapanışları.
- Kıyas 1 Mayıs 2028'e kadar. Süre düğmeleri: 1h, 2h, 4h (varsayılan), 2a, 6a, 12a, Tümü; pencere bugünü (ya da kıyasın ilk n gününü) kapsar, sonuna %15 ileri bakış eklenir. Altta günlük sapma çubuk grafiği.
- Sürüm değişince index.html'deki iki sürüm yazısını (şu an v2.1.1) birlikte artır.
