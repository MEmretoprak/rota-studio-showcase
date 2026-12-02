<div align="center">

# Rota Studio

### Küçük İşletmeler İçin Çift Dilli Web Sitesi Üretici ve Yerel CRM / Denetim Paneli

[🇬🇧 English](README.md) | 🇹🇷 **Türkçe**

[![Durum](https://img.shields.io/badge/Kaynak_Kod-Private-1f2937?style=for-the-badge&logo=github)](https://github.com/MEmretoprak)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Testler](https://img.shields.io/badge/Birim_%26_HTTP_Testleri-19%2F19_Ge%C3%A7ti-16a34a?style=for-the-badge)](https://github.com/MEmretoprak)
[![Responsive](https://img.shields.io/badge/Responsive-Mobil_%26_Masa%C3%BCst%C3%BC-0ea5e9?style=for-the-badge)](https://github.com/MEmretoprak)

</div>

---

> [!NOTE]
> **Vitrin (Showcase) Reposu:** **Rota Studio** projesinin kaynak kodları gizli (private) tutulmaktadır. Bu herkese açık repo; yazılımın mimarisini, içerik doğrulama kurallarını, şablon üretim motorunu ve otomatik test kapsamını belgelemektedir.

---

## Proje Özeti

**Rota Studio**, küçük işletmeler (oto bakım servisleri, butik bungalov tesisleri vb.) için özelleştirilmiş, mobil uyumlu **Türkçe ve İngilizce** web siteleri üreten; aynı panel üzerinden aday keşfi, site denetimi, teklif taslağı ve satış takip süreçlerini yöneten yerel bir Python web uygulamasıdır.

Katı **içerik doğrulama kapıları (verification gate)** ile geliştirilen motor, doğrulanmamış veya eksik işletme bilgilerinin otomatik olarak yayına girmesini engeller. Tüm üretim yolları **19 adet otomatik birim & HTTP testi** ve mobil (`390×844`) / masaüstü (`1440×900`) tarayıcı kontrolleriyle doğrulanmıştır.

---

## Temel Özellikler

- **Çok Mimarili Şablon Motoru (`site_template.py` & `bungalov_template.py`):**
  - **5 farklı tasarım mimarisinde** (`Atelier`, `Editorial`, `Garage`, `Lodge`, `Retreat`) bağımsız, responsive HTML/CSS/JS web siteleri üretir.
  - Doğal **Türkçe ve İngilizce** içerik desteği sunar.
- **Katı İçerik Doğrulama Kapısı (`eligible()`):**
  - Hızlı üretim ve toplu üretim dahil her akışta işletmeye ait gerçek kaynak, hizmet listesi, iletişim kanalı ve somut gözlem şartı arar.
  - Eksik veya doğrulanmamış kayıtları varsayılan metinle doldurmak yerine gerekçesiyle güvenli biçimde atlar.
- **Yerel CRM ve Satış Takip Paneli (`http://127.0.0.1:8765`):**
  - Aday keşfi ve CSV içe/dışa aktarım.
  - Site denetim notları, teklif taslağı oluşturma ve takip kayıtları.
  - Otomatik spam göndermeyen, kullanıcı kontrollü WhatsApp / e-posta taslak düğmeleri.
- **Otomatik Test ve Responsive Doğrulama:**
  - Python `unittest` ile `19/19` geçen birim ve HTTP testleri (`test_app.py`).
  - `390×844` mobil ve `1440×900` masaüstü ekranlarında sıfır konsol hatası ve sıfır yatay taşma doğrulaması.

---

## Sistem Mimarisi

```mermaid
flowchart LR
    UI["Yerel Web Paneli (HTML / CSS / JS)"] -->|HTTP REST| App["Python Web Sunucusu ve Kontrolcü (app.py)"]
    App --> Gate["Doğrulama ve Uygunluk Kapısı"]
    Gate -->|Doğrulanmış İşletme Verisi| Tpl["Şablon Üreticiler (site_template.py & bungalov_template.py)"]
    Gate -->|Eksik Kayıt| Skip["Yapılandırılmış Atlama Raporu"]
    App --> DB[("Yerel SQLite Veri Deposu")]
    Tpl --> Out["Responsive Çift Dilli Siteler (5 Tasarım Mimarisi)"]
    Tests["19 Birim & HTTP Testi (test_app.py)"] -.-> App
    Tests -.-> Gate
```

---

## Teknoloji Yığını

| Katman | Teknolojiler |
| :--- | :--- |
| **Backend ve Sunucu** | Python 3.10+, Yerel HTTP Sunucusu, SQLite |
| **Şablon ve Arayüz** | Modüler HTML5 / CSS3 / Vanilla JS, 5 Responsive Tasarım Mimarisi |
| **Veri ve İş Akışı** | CSV İçe/Dışa Aktarım, Aday ve Denetim Takibi |
| **Kalite Güvence** | Python `unittest` (`19/19` Birim & HTTP Testi), Mobil/Masaüstü Tarayıcı Doğrulaması |

---

## İletişim ve Demo

Teknik detaylar veya demo için [GitHub (@MEmretoprak)](https://github.com/MEmretoprak) üzerinden iletişime geçebilirsiniz.
