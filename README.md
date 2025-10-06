# n11 Search – JMeter & WebDriver (UI) Testi

Bu repo, JMeter (5.6.3) ve jp@gc WebDriver eklentisi ile n11.com üzerinde
CSV’den anahtar kelime okuyup arama yapan bir senaryoyu içerir.

## İçerik
- `n11_search.jmx` : Test planı
- `keywords.csv`   : `keyword` kolonu ile arama verisi
- `README.md`      : Bu dosya

## Çalıştırma (özet)
1. JMeter'ı aç ve `n11_search.jmx` dosyasını yükle.
2. `CSV Data Set Config` → **Filename** alanında `keywords.csv` seçili olsun.
3. `jp@gc - Chrome Driver Config` içinde:
   - `Path to Driver`: `/opt/homebrew/bin/chromedriver`
   - `Create a new Browser at the start of each iteration` **işaretli**
4. `UI Search` sampler içindeki Groovy script, `keyword` ile arama yapar.
5. Testi çalıştır: **Start** (▶)

## Notlar
- Tarayıcı/ChromeDriver major versiyonları uyumlu olmalı (örn. ikisi de 141).
- 403/Cloudflare engeli için gerçek tarayıcı (WebDriver) yolu izlenir.
- 500 `no such window` görürsen, her iterasyonda yeni browser aç ayarını kullan.
