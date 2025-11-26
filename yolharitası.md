# 🧭 Adres Eşleştirme Hackathon - Genişletilmiş Yol Haritası

## 🚀 Giriş

Bu doküman, "Adres Verisinin Eşleştirilmesi (Address Matching)" temalı hackathon için hazırlanan **genişletilmiş** bir teknik ve stratejik yol haritasıdır. Hackathon süresince ekiplerin hem ön değerlendirme hem de uygulama geliştirme aşamalarında karşılaşacakları teknik problemleri çözebilmesi ve etkili bir çözüm geliştirmesi adına detaylı adımlar sunulmaktadır.

Bu yol haritası üç temel bölüme ayrılmıştır:

1. Ön Değerlendirme Aşaması (Problem tanımı + çözüm önerisi)
2. Uygulama Geliştirme Aşaması (Pipeline kurulumu, model eğitimi)
3. Demo & Sunum Hazırlığı (Açıklanabilirlik, loglama, confidence scoring, demo)

---

## 1️⃣ Ön Değerlendirme Aşaması

### 🎯 Amaç:

Katılımcıların adres eşleştirme problemini doğru analiz edebildiklerini, uygun teknolojik yaklaşımlar belirlediklerini ve ekip olarak bu süreci yürütebilecek teknik kapasiteye sahip olduklarını göstermek.

### 📌 Görev Listesi:

* 🔍 Problem analiz dokümanı hazırla
* 🧠 NLP, GIS ve ML teknolojileri üzerine literatür taraması yap
* 🗺️ Türkçe adreslerdeki sorun türlerini sınıflandır (bozukluk, eksiklik, kısaltma vs.)
* 🔨 Kullanılacak veri ön işleme adımlarını listele
* 📐 Pipeline mimarisi diyagramı çiz
* 👨‍💻 Ekip üyelerinin görev dağılımını yap

### 📄 Proje Önerisi İçeriği:

* **Problem Tanımı**: Gerçek dünyada adres verilerinde karşılaşılan problemler
* **Çözüm Yaklaşımı**: NLP + GIS + ML birleşimi ile hibrit bir mimari önerisi
* **Veri Ön İşleme**: Tokenization, lowercasing, kısaltma açılımı, regex ile temizlik
* **Modelleme**:

  * TR-BERT + NER ile bileşen çıkarımı
  * Cosine Similarity + clustering
  * Geolocation kontrolü ile eşleştirme doğruluğu arttırımı
* **Pipeline**: CRUD + preprocess + normalize + parse + cluster + validate + log

### 🧠 NLP Teknikleri:

* Rule-based tokenizer ve parser (regex ile mahalle, ilçe vb.)
* Türkçe NER modelleri (SpaCy, BERTurk, Stanza)
* Word2Vec / FastText / BERT embedding'leriyle similarity hesaplama
* Levenshtein / Jaccard / Sorensen benzerlik ölçütleri

### 🌍 Coğrafi Teknikler:

* Enlem-boylam ile lokasyon kümeleme (DBSCAN)
* Haversine mesafesi ile yakınlık ölçümü
* Eksik bileşen tamamlama (Nominatim API, OpenStreetMap)

---

## 2️⃣ Uygulama Geliştirme Aşaması

### 🧱 Aşamalar:

1. **Ham Veriyi Keşfet**: JSON/CSV analiz et, hangi alanlar var?
2. **Ön İşleme Süreci**:

   * Boşluk normalize et
   * Kısaltmaları aç
   * Karakter setini tek tip hale getir (UTF-8 vs.)
   * Stopword temizliği ve kök bulma
   * Bileşenlere ayırma (Mahalle, Cadde, No, İlçe, İl)
3. **Benzerlik Modeli Kur**:

   * TF-IDF + Cosine Similarity
   * Sentence Embeddings (TRBERT / distilBERT)
   * Lat-Long ile doğrulama
   * Text clustering (HDBSCAN / Agglomerative Clustering)
4. **Eşleştirme Sistemi**:

   * Aynı fiziksel lokasyona ait çoklu kayıtların birleştirilmesi
   * En doğru temsil seçimi (adres temizliği sonrası confidence score’a göre)
5. **Loglama + Görselleştirme**:

   * Her adres için yapılan değişikliklerin listelenmesi
   * Güven skoru çıktısı (0–1 arası)
   * Hangi adres hangi gruba eşlendi?

### 🤖 Derin Öğrenme Yaklaşımları:

* BERT tabanlı encoder ile adres embedding çıkarımı
* Siamese Network ile çiftli adres karşılaştırma modeli
* Sequence Labeling (NER): Mahalle, Cadde, BinaNo vs.
* Multi-task learning: hem bileşen çıkar hem de sınıflandır

### 🧬 Veri Artırımı Stratejileri:

* Kısaltma/uzun yazım kombinasyonları üret (Mah → Mh., Mh. → Mahalle)
* Noktalama varyasyonları üret
* Karakter hataları simüle et (ö → o, ı → i)
* Ters bileşen sıralı adresler oluştur

### 🔀 Pipeline Detayları:

1. Veri Alma
2. Adres Normalizasyonu
3. Tokenizasyon & POS tagging (varsa)
4. Adres Bileşeni Segmentasyonu
5. Coğrafi Bilgi Doğrulaması
6. Eşleştirme & Kümeleme
7. Loglama & Raporlama

---

## 3️⃣ Demo & Sunum Hazırlığı

### 🖥️ UI/UX

* Streamlit veya Gradio arayüzüyle adres girip düzeltilmiş adres + eşleşme sonucu göster
* Yanında confidence score + log çıktısı göster
* “Düzeltilen alanlar” veya “Eksik alanlar tahmini” sekmesi

### 📈 Raporlama:

* Precision / Recall / F1 Score çıktısı
* Doğruluk haritası: eşleşen/yanlış eşleşen adres sayısı
* Kümeleme sonrası toplam eşsiz adres sayısı

### 📘 Teknik Rapor İçeriği:

* Kullanılan modellerin neden seçildiği
* Pipeline mimarisi ve adımların işlevi
* Karşılaşılan problemler ve çözümler
* API/dosya/arayüz örnek çıktıları
* Model doğrulama stratejisi (train/test/val split, cross-validation vs.)

---

## 🛠️ Araç ve Kütüphaneler

| Kategori | Araç/Kütüphane                                |
| -------- | --------------------------------------------- |
| NLP      | spaCy, NLTK, TRBERT, transformers, fuzzywuzzy |
| ML       | scikit-learn, xgboost, lightgbm, hdbscan      |
| Coğrafi  | geopy, geocoder, folium, haversine            |
| Arayüz   | Streamlit, Gradio, Flask                      |
| Diğer    | pandas, numpy, regex, matplotlib, seaborn     |

---

## 👥 Ekip Önerisi

| Rol                 | Görev                                        |
| ------------------- | -------------------------------------------- |
| NLP Mühendisi       | Metin temizleme, bileşen çıkarımı, embedding |
| Veri Bilimci        | Benzerlik modelleri, scoring, clustering     |
| Backend Geliştirici | API, veri akışı, arayüz bağlantıları         |
| Coğrafi Veri Uzmanı | Lat-Long işleme, OSM/Nominatim kullanımı     |
| Teknik Yazar        | Raporlar, dokümantasyon, sunum               |

---

## 🔚 Kapanış ve Tavsiyeler

Hackathon sürecinde dikkat edilmesi gereken en önemli noktalar:

* Veriye hâkimiyet: Sorunun doğasına uygun feature'lar belirleyin
* Açıklanabilirlik: Her düzeltmenin arkasında bir mantık/log olmalı
* Modülerlik: Kodlarınız tek fonksiyon değil, modüller haline getirilmeli
* Demo: Sonuçlarınızı görselleştirerek fark yaratın
* Orijinallik: Farklı veri kaynaklarını entegre etme, yaratıcı çözümler önerin

🎯 Unutmayın: En iyi çözüm sadece doğru değil, aynı zamanda sürdürülebilir, esnek ve açıklanabilir olan çözümdür. Başarı sizinle olsun!

---
