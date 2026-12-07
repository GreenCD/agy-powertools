<div align="center">
  <img src="assets/logo.svg" width="72" height="72" alt="Agy Powertools Logo" />
  <h1>Agy Powertools</h1>
  <p><strong>Antigravity 2.0 için yerel geliştirme ve üretkenlik eklentisi</strong></p>
  <p>13 arayüz dili, bağlam ve kullanım istatistikleri, çoklu hesap geçişi, kota tahmini, TUN'suz proxy, SSH / WSL2 ve üçüncü parti model alt ajanları</p>
  <p>v2.19.18 | MIT License | Antigravity 2.33+ | Node.js &gt;= 22.13 | Windows / macOS / Linux</p>
  <p><strong>Türkçe</strong> | <a href="README_EN.md">English Documentation</a></p>
</div>

> **Kaynak / Upstream:** Bu depo, [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools) projesinin **MIT Lisansı** ([LICENSE](LICENSE)) altında alınmış bireysel aynasıdır (`upstream` olarak bağlıdır).

<p align="center">
  <img src="docs/images/hero-workspace.png" alt="Agy Powertools Arayüzü" width="100%" />
</p>

> Antigravity 2.0'ın yerel hata ayıklama (CDP) arayüzüne bağlanarak yerel oturum veritabanlarını ve logları güvenli şekilde okur; istemci kurulum dosyalarını değiştirmez.

---

## Öne Çıkan Özellikler

- **Çoklu Dil Desteği:** Türkçe dahil 13 arayüz dili yerelleştirmesi.
- **Bağlam ve Kota Takibi:** Girdi kutusu yanında bağlam dağılımı, hız/önbellek grafikleri, 5 saatlik ve haftalık kota göstergeleri.
- **Çoklu Hesap & Kota Yönetimi:** Hesaplar arası hızlı geçiş ve gerçek zamanlı durum izleme.
- **Üçüncü Parti Sağlayıcılar (`ai-providers.json`):** Özel API sağlayıcılarını ve modellerini tanımlama; [agy-supplier-models](https://github.com/GreenCD/agy-supplier-models) eklentisi ile doğrudan sohbet kutusundan kullanabilme.
- **Gelişmiş Sohbet Araçları:** Mesaj içi düzenleme/dallandırma, özel CSS, yerel takvim görünümü ve üst proje/Git çubuğu.

---

## Kurulum

### Windows (PowerShell)
```powershell
$plugins = Join-Path $HOME '.gemini\config\plugins'
git clone https://github.com/GreenCD/agy-powertools.git (Join-Path $plugins 'agy-powertools')
```

### macOS / Linux / WSL
```sh
git clone https://github.com/GreenCD/agy-powertools.git "$HOME/.gemini/config/plugins/agy-powertools"
```

Eklentiyi Antigravity Eklenti Yöneticisi üzerinden etkinleştirip pencereyi yeniden başlatın. Detaylı İngilizce belgeler, ekran görüntüleri ve sürüm notları için [README_EN.md](README_EN.md) dosyasını inceleyebilirsiniz.

---

## Lisans

Bu proje **MIT Lisansı** ile lisanslanmıştır. Telif hakkı ve lisans metni için [LICENSE](LICENSE) dosyasına bakın (`Copyright (c) 2026 WhiteBr1ck and contributors`).
