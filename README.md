# OMNI V43.0 — Professional Instagram Audit & Growth Hack Station

<p align="center">
  <img src="https://img.shields.io/badge/Release-v43.0_Stable-00ff88?style=for-the-badge&logo=instagram&logoColor=white" alt="Release">
  <img src="https://img.shields.io/badge/Security-Pure_Client_Side-00e5ff?style=for-the-badge&logo=shield&logoColor=white" alt="Security">
  <img src="https://img.shields.io/badge/License-Proprietary-ff3040?style=for-the-badge" alt="License">
  <img src="https://img.shields.io/badge/Developer-Faik_Lazo%C4%9Flu-ffd700?style=for-the-badge" alt="Developer">
</p>

---

## 📌 Executive Summary / Proje Özeti

**OMNI V43.0**, Instagram web istemcisi üzerinde çalışan, üçüncü taraf sunuculara veya veritabanlarına ihtiyaç duymadan, hesap güvenliğini %100 yerel (client-side) sandbox sınırları içerisinde koruyan **Yapay Zeka Destekli bir Profil Denetim ve Organik Büyüme İstasyonudur.**

Piyasadaki diğer otomasyon sistemlerinin aksine OMNI; şifrenizi, API anahtarlarınızı veya çerezlerinizi (cookies) asla dışarı aktarmaz. Doğrudan tarayıcınızın kendi authenticated (oturum açılmış) oturumunu kullanarak Instagram'ın masaüstü web servisleriyle simüle edilmiş organik insan hareketleri üzerinden haberleşir.

---

## 🕵️ Key Core Features & System Logic / Temel Modüller ve Çalışma Mantığı

| Modül Adı (Module Name) | Teknik Altyapı (Technical Logic) | Nasıl Çalışır? (How it Works?) |
| :--- | :--- | :--- |
| **🎯 AI Target Audit Card** | Heuristic Profile Evaluation | **TR:** Profil oranlarını analiz ederek hesabı otomatik sınıflandırır (🌟 Popüler Marka, 💎 Mega Fenomen vb.) ve sponsorluk değerlemesini hesaplar.<br>**ENG:** Analyzes follow ratios, classifies profile authority, and evaluates real sponsorship pricing. |
| **🛍️ Buyer Lead Extractor** | NLP Keyword Scanning | **TR:** Rakip hesapların yorumlarını tarayarak "fiyat", "sipariş" gibi satın alma niyeti belirten potansiyel sıcak müşterileri önünüze serer.<br>**ENG:** Scrapes competitor comments for intent keywords to reveal hot transactional leads. |
| **🕒 Sabotage Matrix** | Time-Series Posting Analysis | **TR:** Rakip paylaşımlarının saatlerini analiz eder. Erişim gücünü kırmanız için rakipten 15 dakika önce paylaşım yapmanızı önerir.<br>**ENG:** Analyzes competitor publishing hours and schedules a "sabotage post" 15 minutes prior. |
| **🛡️ Premium+ Speed Engine** | Fuzzy Delay Calibration | **TR:** Gecikmeler arasına mikro-dalgalanmalar ekler. Her 10 işlemde bir 15 saniye dinlenerek spam algoritmalarını bloke eder.<br>**ENG:** Introduces micro-fluctuations and anti-spam kalkanı rests to bypass bot detectors. |
| **💔 Live Unfollowers Tracker** | Local DB Snapshot Differential | **TR:** Yerel tarayıcı hafızasını kullanarak, son analizinizden sonra sizi takipten çıkan son kişileri fotoğraflarıyla listeler.<br>**ENG:** Compares local follow-snapshots across sessions to pinpoint precisely who unfollowed you. |

---

## 🛠️ Installation & Execution / Kurulum ve Çalıştırma

### For Non-Developers (Kullanıcılar İçin Kolay Kurulum):
1. Bilgisayarınızdan Google Chrome veya modern bir tarayıcı açın.
2. [Instagram Web](https://www.instagram.com) adresine gidip profilinize giriş yapın.
3. Klavyeden `F12` (Mac için `Cmd + Option + I`) tuşuna basarak **Geliştirici Araçları (Developer Tools)** panelini açın.
4. **Console (Konsol)** sekmesine tıklayın.
5. Depomuzdaki `omni_v43_master.js` kodunun tamamını kopyalayın, konsola yapıştırın ve `Enter` tuşuna basın.
6. OMNI Büyüme İstasyonu ekranınızın ortasında parlayan kurumsal paneliyle hazır olacaktır.

### For Developers (Geliştiriciler İçin Entegrasyon):
Yazılımı sürekli çalışır kılmak veya bir eklenti projesine entegre etmek için `omni_v43_master.js` dosyasını bir **Tampermonkey** betiği olarak yükleyebilir veya doğrudan Chrome Extension arka plan script'i olarak deploy edebilirsiniz.

---

## 🔒 Security & Privacy / %100 Veri Güvenliği Garantisi

Yazılımın mimarisi gereği:
*   **Sıfır Sunucu (Zero-Server):** Verileriniz hiçbir bulut sunucuya aktarılmaz, tamamıyla bilgisayarınızın RAM belleğinde ve yerel depolama (`localStorage`) alanında işlenir.
*   **Sıfır Şifre (Zero-Password):** Şifreniz asla sorgulanmaz. Tarayıcınızdaki aktif oturum üzerinden güvenlik sertifikalı sorgular gönderilir.

---

## ⚖️ Legal Disclaimer, Terms of Use & Copyright
*This project is proprietary software owned exclusively by Faik Lazoğlu.*

*   **Telif Hakkı (TR):** Bu yazılımın tüm fikri ve sınai mülkiyet hakları münhasıran **Faik Lazoğlu**'na aittir. Geliştiricinin yazılı izni olmaksızın kodların kopyalanması, satılması, ticari projelerde alt lisans olarak dağıtılması veya markasızlaştırılması (white-label) kesinlikle yasaktır. İhlal durumunda 5846 Sayılı FSEK uyarınca yasal süreç işletilecektir.
*   **Copyright (ENG):** All source code, UI designs, and analytical algorithms of OMNI are owned solely by **Faik Lazoğlu**. Commercial redistribution, re-licensing, or cloning without express written permission is strictly prohibited and protected under global DMCA frameworks.
*   *Please read the full [TERMS_OF_USE_AND_COPYRIGHT.txt](TERMS_OF_USE_AND_COPYRIGHT.txt) file for legally binding conditions.*

---

## ✉️ Contact & Commercial Licensing / İletişim ve Ticari İşbirlikleri

Yazılımın kurumsal entegrasyonu, ajans lisansları ve özel geliştirme talepleriniz için geliştirici ile doğrudan iletişime geçebilirsiniz:

*   **Developer / Owner:** Faik Lazoğlu
*   **GitHub Profile:** [Faik Lazoğlu on GitHub](https://github.com/faiklazoglu)
