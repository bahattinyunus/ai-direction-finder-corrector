<div align="center">

# 🛰️ AI Direction Finder Corrector
### *TEKNOFEST 2026 | Sinyal Optimizasyonu & Derin Öğrenme*

[![Version](https://img.shields.io/badge/version-4.0.0-cyan.svg?style=for-the-badge)](https://github.com/bahattinyunus/ai-direction-finder-corrector)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg?style=for-the-badge&logo=python)](https://img.shields.io/badge/python-3.10%2B-blue.svg)
[![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com/)
[![Mission Control](https://img.shields.io/badge/Mission-Tactical--v4.0-orange.svg?style=for-the-badge)](https://github.com/bahattinyunus/ai-direction-finder-corrector)

**ai-direction-finder-corrector v4.0**, "Tactical Mission Control" sürümü ile sistemi bir harekat kontrol merkezine dönüştürür. Çeşitli harekat ortamları ve otonom kalibrasyon yetenekleri ile en zorlu EW senaryolarına hazırdır.

---

</div>

## 🧬 Teknik Derin Bakış (Deep Dive)

Bu proje, donanımsal ölçümlerdeki non-linear hataları "kara kutu" olarak modellemek yerine, fiziksel sinyal karakteristiklerini yapay sinir ağları ile normalize eder.

### 1. Mission Profiles & Scenarios (`data_gen.py`)
Sistem artık farklı harekat ortamlarını (Environments) simüle edebilir:
- **Desert Storm:** Düşük gürültü, minimum yansıma (Ideal koşullar).
- **Urban Shield:** Çok yüksek multipath (yansıma) ve bina kaynaklı sapmalar.
- **Deep Sea:** Yüksek Rayleigh fading ve değişken gürültü profilleri.

### 2. Autonomous Calibration Engine (`app.js`)
Sistem, tahmin doğruluğunu anlık olarak izler:
- **Auto-Retrain:** AI hata payı (MAE) belirlenen eşiği (8.0°) geçtiğinde, sistem arka planda o anki ortama uygun verilerle kendini otomatik olarak yeniden eğitir.
- **Tactical Alerts:** Sistem durumu, kalibrasyon süreçleri ve kritik hatalar taktik arayüz üzerinden anlık olarak bildirilir.

### 3. Signal Classification (`server.py`)
AI artık sadece yön değil, sinyal karakteristiğini de analiz eder:
- **Heuristic Classification:** SNR, kararlılık ve TDOA paternlerine göre sinyalleri **RADAR**, **JAMMER** veya **COMM** olarak sınıflandırır.

## 🛠️ Yazılım Mimarisi

```mermaid
graph TD
    subgraph "Tactical Core"
        DG[data_gen.py] -->|Mission Scenarios| DFC[df_corrector.py]
        DFC -->|Classification| MDL[models/v4.0_tactical.pth]
    end
    
    subgraph "Backend API (FastAPI)"
        MDL --> SRV[server.py]
        SRV -->|Signal Metadata| JS[app.js]
    end
    
    subgraph "Mission Control UI"
        JS --> AC[Auto-Calibration Logic]
        AC --> SRV
        JS --> RDR[Tactical Multi-Target Radar]
        JS --> UI[Scenario Selection & Alerts]
    end
```

## 🚀 Hızlı Başlangıç

### 1. Gereksinimleri Yükleyin
```bash
pip install -r requirements.txt
```

### 2. Backend Sunucusunu Başlatın
```bash
python server.py
```

### 3. Frontend'i Açın
`index.html` dosyasını tarayıcıda açın. AI modeli otomatik yüklenecek ve gerçek zamanlı düzeltme başlayacaktır.

### 4. Modeli Yeniden Eğitme
Dashboard üzerinden **"RETRAIN AI"** butonuna basarak modeli güncel parametrelerle eğitebilirsiniz.

---

<p align="center">
  <b>TEKNOFEST 2026 İnsansız Sistemler Grubu</b><br>
  <i>"Hassasiyet Tesadüf Değildir."</i>
</p>

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>🛰️ AI Direction Finder Corrector — YAPAY ZEKA</h3>

<p>
  <i>Akıllı sistemler, veri ve geleceğin teknolojileri için geliştirilen öncü çalışma.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/ai-direction-finder-corrector#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-YAPAY%20ZEKA-C8102E?style=for-the-badge" alt="PROJECT FOCUS: YAPAY ZEKA" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/ai-direction-finder-corrector#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
