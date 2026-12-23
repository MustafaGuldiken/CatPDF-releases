# CatPDF

**Türkçe** · [English](#english)

Windows için hızlı açılan, az kaynak kullanan bir PDF okuyucu ve düzenleyici.

## İndirme

En son sürümü [Releases](https://github.com/MustafaGuldiken/CatPDF-releases/releases/latest) sayfasından indirin: `CatPDF-Setup-<sürüm>.exe`.

- **Sistem gereksinimi:** Windows 10 sürüm 2004 (derleme 19041) veya üstü, 64 bit (x64). Başka bir şey kurmanız gerekmez.
- **Arayüz dilleri:** Türkçe, English, Español, Deutsch, Français, Svenska.
- **Güncellemeler:** Kurulan program yeni sürümleri bu sayfadan kendisi denetler ve kurar. Bu özellik *Dosya ▸ Ayarlar*'dan kapatılabilir.

### İndirilen dosyayı doğrulama

Her kurulum dosyasının yanında bir `.sha256` dosyası bulunur. PowerShell'de:

```powershell
Get-FileHash .\CatPDF-Setup-1.0.0.exe -Algorithm SHA256
```

Çıkan değer `.sha256` dosyasındaki değerle aynı olmalıdır.

## Lisans

CatPDF kaynak kodu kapalı bir yazılımdır. Kullanım koşulları kurulum sırasında gösterilen lisans sözleşmesindedir (EULA).
Bu depo yalnızca kurulum dosyalarını içerir.

© 2026 Mustafa Güldiken. Tüm hakları saklıdır.

---

## English

A fast-starting, lightweight PDF reader and editor for Windows.

### Download

Download the latest version from the [Releases](https://github.com/MustafaGuldiken/CatPDF-releases/releases/latest) page: `CatPDF-Setup-<version>.exe`.

- **Requirements:** Windows 10 version 2004 (build 19041) or later, 64-bit (x64). Nothing else needs to be installed.
- **Languages:** Türkçe, English, Español, Deutsch, Français, Svenska.
- **Updates:** the installed program checks this page for new versions and installs them itself. This can be turned off in *File ▸ Settings*.

### Verifying the download

Every installer comes with a `.sha256` file. In PowerShell:

```powershell
Get-FileHash .\CatPDF-Setup-1.0.0.exe -Algorithm SHA256
```

The value must match the one in the `.sha256` file.

### License

CatPDF is closed-source software. Its terms of use are in the licence agreement (EULA) shown during setup.
This repository contains only the installers.

© 2026 Mustafa Güldiken. All rights reserved.
