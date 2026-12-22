# Hizlan

Linux/Bash, ağ/siber güvenlik komutları, SQL, başlangıç Python ve C++ parçalarıyla terminal ve kod kas hafızasını geliştirmeye yönelik, sıfır dış bağımlılıklı sade bir klavye hız testi ve komut hafıza aracı.

**Canlı Adres:** [alperenk.com/hizlan](https://alperenk.com/hizlan/)

![Hizlan — Hız testi modu](./docs/hiz-testi.png)

## Özellikler

- **İki çalışma modu:**
  - **Hız testi:** Günlük Linux, ağ, Python, C++ ve SQL bloklarında (99 öğe) çok satırlı, otomatik girintili (`Enter`) yazma pratiği.
  - **Hafıza:** Verilen göreve karşılık gelen komutu veya sorguyu ezberden yazma (180 görev), isteğe bağlı `Cevabı göster` / `Tab` desteği.
- **Kategoriler:** Tümü, Linux, Ağ, Python, C++, SQL.
- **Süreler:** `30s`, `60s` (varsayılan), `120s`, `180s`.
- **Sonuç ekranı:** WPM veya çözülen/seri, genel doğruluk, sembol doğruluğu, sade hız grafiği ve en çok zorlanılan tuşlar.
- **Güvenlik ve uyumluluk:** Katı CSP başlığı, `innerHTML` yerine `textContent` kullanımı, göreli `./` dosya yolları (`file://` ve alt dizin uyumlu), harici bağımlılık yok.

## Hafıza Modu

![Hizlan — Hafıza modu](./docs/hafiza.png)

## Kısayollar

- `Enter`: Hız testinde alt satıra geçiş (otomatik girinti) / Hafıza modunda çalıştır
- `Tab`: Hafıza modunda cevabı göster/gizle
- `Esc`: Testi sıfırla

## Yerel Çalıştırma

Doğrudan `index.html` dosyasını tarayıcıda açabilir veya yerel bir statik sunucu başlatabilirsiniz:

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

Ardından tarayıcıda `http://127.0.0.1:8765/` adresini açın.

## Lisans

[MIT](./LICENSE) © 2026 Alperen Karaoğlu
