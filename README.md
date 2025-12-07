# 🚀 TEKNOFEST 2025 - Yapay Zeka Destekli Adres Çözümleme Yarışması

<div align="center">

![TEKNOFEST](https://cdn.teknofest.org/media/upload/userFormUpload/teknofest-2024_dK4j.png)
*(Görsel temsilidir)*

**Hepsiburada İşbirliğiyle Düzenlenen Yapay Zeka Yarışması için Kapsamlı Çözüm Rehberi ve Kaynak Deposu**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Status](https://img.shields.io/badge/durum-aktif-success.svg)]()

</div>

---

## 📖 Hakkında

Bu repository, TEKNOFEST 2025 kapsamında düzenlenen **Yapay Zeka Destekli Adres Çözümleme Yarışması**na katılacak ekipler için bir rehber niteliğindedir. Adres verilerini temizleme, eşleştirme, normalizasyon ve çözümleme süreçlerinde kullanılabilecek açık kaynak araçları, stratejik yol haritalarını ve teknik kaynakları içerir.

> **⚠️ Önemli Not**: Yarışma şartnamesi ve detaylı kurallar `docs/` klasörü altındaki PDF dosyasında mevcuttur.

## �️ İçerik Haritası

*   **[docs/](docs/)**: Yarışma şartnamesi ve resmi dokümanlar.
*   **[yolharitası.md](yolharitası.md)**: Başlangıç seviyesi yol haritası ve strateji.
*   **[yol2.md](yol2.md)**: İleri seviye, ultra detaylı teknik yol haritası ve pipeline önerileri.
*   **[1_usaddress/](1_usaddress/)**: Referans amaçlı eklenen adres ayrıştırma kütüphanesi örneği.

---

## � Yol Haritası (Özet)

Bu proje size uçtan uca bir çözüm geliştirme süreci sunar. Detaylar için **[yol2.md](yol2.md)** dosyasını inceleyebilirsiniz.

### 1. 🔍 Derin Analiz ve Planlama
*   Sorunun doğasını anlama (Yapılandırılmamış metinler, hatalı girişler).
*   Veri setini analiz etme.
*   Türkiye adres sistemi terminolojisine hakim olma.

### 2. 🧹 Veri Ön İşleme
*   Türkçe karakter normalizasyonu.
*   Kısaltmaların genişletilmesi (Mah. -> Mahalle).
*   Gürültü temizleme (Regex).

### 3. 🧠 Bileşen Ayıklama (NER)
*   Rule-based yaklaşımlar.
*   Derin öğrenme modelleri (BERT, BiLSTM-CRF) ile varlık isimlendirme.
*   `[MAH]`, `[ILCE]`, `[SOK]` gibi etiketleme.

### 4. 🔗 Benzerlik ve Eşleştirme
*   Fuzzy matching (Levenshtein, Jaccard).
*   Vektör tabanlı benzerlik (Cosine Similarity).
*   Coğrafi doğrulama (GIS).

---

## 🛠️ Araçlar ve Teknolojiler

Projenizde kullanabileceğiniz önerilen açık kaynak kütüphaneler:

### � Adres Normalizasyonu
*   **[libpostal](https://github.com/openvenues/libpostal)**: Uluslararası adres parsing standardı.
*   **[usaddress](https://github.com/datamade/usaddress)**: Python tabanlı adres ayrıştırıcı (Repo içinde mevcut).

### 🧮 Benzerlik ve Temizlik
*   **[fuzzywuzzy](https://github.com/seatgeek/fuzzywuzzy)** / **[rapidfuzz](https://github.com/maxbachmann/RapidFuzz)**: Metin benzerliği.
*   **[dedupe](https://github.com/dedupeio/dedupe)**: Veri tekilleştirme.

### �️ Coğrafi İşlemler (GIS)
*   **[geopy](https://github.com/geopy/geopy)**: Geocoding işlemleri.
*   **[OSM Nominatim](https://github.com/osm-search/Nominatim)**: Açık kaynak adres çözümleme servisi.

---

## 🤝 Katkıda Bulunma

Bu proje topluluk katkısına açıktır! Eksik gördüğünüz bir araç veya kütüphane varsa eklemekten çekinmeyin.
Lütfen [CONTRIBUTING.md](CONTRIBUTING.md) dosyasını okuyun.

## 📄 Lisans

Bu proje [MIT Lisansı](LICENSE) altında lisanslanmıştır.

---

<div align="center">
  <b>TEKNOFEST 2025'te Başarılar Dileriz! �</b>
</div>