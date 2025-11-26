# 🧭 Adres Eşleştirme Hackathon - Ultra Detaylı Yol Haritası

## 🚀 Giriş

Adres eşleştirme (address matching), özellikle lojistik ve e-ticaret sektörlerinde **kritik öneme sahip** bir problemdir. Türkiye özelinde ele alındığında ise adres formatlarının düzensizliği, yazım hataları, kısaltmalar ve farklı veri kaynaklarının kullanılması gibi nedenlerle bu sorun daha da karmaşık hâle gelmektedir.

Bu yol haritası, adres verisiyle ilgili tüm zorlukları sistematik bir yaklaşımla ele alan **uçtan uca bir çözüm geliştirme rehberi** sunar. Hackathon’da hem teknik jüriyi hem de demo sunumlarında kullanıcı deneyimi odaklı düşünen jüriyi etkileyecek çözümler üretebilmek için aşağıdaki adımları dikkatle uygulamalısınız.

---

## 📍 1. AŞAMA: DERİN ANALİZ VE PLANLAMA

### 🎯 Hedef:

* Sorunun doğasını anlamak
* Çözüm mimarisi kurgulamak
* Veriye yaklaşımı sistematize etmek

### 🔬 Sorunun Temel Zorlukları:

1. **Yapılandırılmamış adres metinleri**
2. **Eksik/bozuk bileşenler (örneğin sadece bina adı girilmiş)**
3. **Farklı biçimlerde girilmiş aynı adres**
4. **Coğrafi referansların eksik ya da hatalı oluşu**
5. **Standardizasyonun olmaması**

### 🔗 Ön Hazırlık:

* Veri setine dair tüm formatları örnekle (CSV, JSON, raw metin)
* Türkiye adres sistemi terminolojisini çıkar (il, ilçe, mahalle, cadde, sokak, site, blok, no, kat)
* Kullanılacak yazılım araçları, modeller ve kütüphaneler listesini hazırla

---

## 🔧 2. AŞAMA: VERİ ÖN İŞLEME & STANDARTLAŞTIRMA

### 🧹 Temel Adımlar:

1. Küçük harfe çevirme
2. Türkçe karakterleri normalize etme (ç→c, ı→i vb. opsiyonel)
3. Noktalama işaretlerini silme veya normalize etme
4. Gereksiz boşlukları silme
5. Regex ile adres şablonlarını çıkartma
6. Kısaltmaları açma ("mh." → "mahalle", "cd." → "cadde")
7. Sözlük tabanlı eşleşme düzeltmeleri (örnek: "ist" → "İstanbul")

### 🧾 Kısaltma Genişletme Sözlüğü:

* "sk" → "sokak"
* "cd" → "cadde"
* "blv" → "bulvar"
* "apt" → "apartman"
* "mah" → "mahalle"
* "no" → "numara"

### 🧠 NLP Tabanlı Normalizasyon:

* BERT/DistilBERT tabanlı modelle embedding üret
* Token classification ile segmentasyon (örneğin sokak adı, bina no, ilçe gibi)
* POS tagging ile adres bileşenlerinin türünü tanımlama

---

## 🧠 3. AŞAMA: ADRES BİLEŞEN AYIKLAMA (ENTITY SEGMENTATION)

### 👓 Yaklaşımlar:

* Rule-based regex ve dil modeli birleşimi
* BiLSTM-CRF tabanlı named entity recognition (NER)
* Transformer (BERT / BERTurk) + token classification

### 🎲 Etiketler:

* \[MAH], \[SOK], \[ILCE], \[IL], \[BINA\_NO], \[APT], \[KAT], \[DAIRE]

### 📌 Örnek:

```
Giriş: "Barış mah. 2. sk no:15 kat:3 daire:5 Ümraniye İstanbul"
Çıktı:
[MAH: Barış], [SOK: 2. sokak], [NO: 15], [KAT: 3], [DAIRE: 5], [ILCE: Ümraniye], [IL: İstanbul]
```

---

## 🔍 4. AŞAMA: BENZERLİK VE EŞLEŞTİRME

### 🔁 Teknikler:

* Levenshtein Distance
* Cosine Similarity (TF-IDF ya da embedding ile)
* FuzzyWuzzy / RapidFuzz
* Jaccard / Sørensen–Dice coefficient
* Sentence-BERT benzerlikleri (Türkçe için fine-tune)
* Siamese BERT modeli ile karşılaştırma

### 🌍 Coğrafi Doğrulama:

* Enlem-boylam karşılaştırması (Haversine metriği)
* DBSCAN ile mekânsal kümeleme
* Harita görselleştirmesi ile kontrol (Folium, Mapbox, GeoPandas)

---

## 🧬 5. AŞAMA: VERİ ARTIRIMI (DATA AUGMENTATION)

### 📦 Stratejiler:

* Kısaltma – uzun yazım varyasyonları üret
* Noktalama eksik/yanlış varyasyonları üret
* Rakamlarla sözcüklerin karıştığı örnekler üret ("5. sokak" → "Beşinci Sk.")
* Karakter bozulmaları simülasyonu ("Mahallesi" → "Mahalesi")
* Karışık bileşen sıralı versiyonlar ("İstanbul, Ümraniye, Barış mah" → "Barış mah Ümraniye İstanbul")

---

## 🧱 6. AŞAMA: PIPELINE MİMARİSİ VE MODEL EĞİTİMİ

### 📊 Önerilen Pipeline:

1. Veri okuma (CSV, JSON, API)
2. Temizlik ve normalize
3. Bileşen ayırıcı (segmentasyon)
4. Embedding çıkarımı (BERT)
5. Benzerlik skoru hesaplama
6. Coğrafi eşleme
7. Eşleşme ID’si üretimi
8. Log sistemi
9. Güven skoru hesaplama

### 📈 Model Eğitim:

* Train/Val/Test split (60/20/20)
* Grid search ile parametre optimizasyonu
* Cross-validation ile overfitting kontrolü
* ROC-AUC, F1-Score, Precision, Recall ölçümleri

---

## 💡 7. AŞAMA: DİĞER AKILLI BİLEŞENLER

### 📘 Confidence Score

* Metinsel benzerlik + coğrafi mesafe ağırlıklı ortalama
* Adres bileşeni eksikliği oranı (örneğin sadece mahalle varsa skor düşürülür)

### 🗂️ Loglama Sistemi

* Her adresin geçirdiği değişiklikleri sırayla kaydet
* Orijinal – düzeltilmiş karşılaştırma

### 📤 Örnek Çıktı Formatı:

```json
{
  "orijinal_adres": "Bar mah. 2. sk 15 umrnye ist",
  "düzenlenmiş_adres": "Barış Mahallesi 2. Sokak No:15 Ümraniye İstanbul",
  "bileşenler": {
    "mahalle": "Barış",
    "sokak": "2. Sokak",
    "no": "15",
    "ilçe": "Ümraniye",
    "il": "İstanbul"
  },
  "confidence": 0.92,
  "eşleşme_id": "grp_2481"
}
```

---

## 🧪 8. AŞAMA: DEMO ARAYÜZ VE SUNUM

### 🎛️ Arayüz Bileşenleri:

* Adres girişi alanı
* Temizlenmiş adres gösterimi
* Confidence Score
* Log geçmişi
* Harita üzerinde adresin gösterimi

### 🧑‍⚖️ Jüriye Hitap Edecek Noktalar:

* Gerçek hayatta çalışabilirlik
* Performans / Doğruluk oranları
* Modülerlik / API’ye dönüşebilirlik
* Açıklanabilirlik ve hata toleransı
* Yaratıcılık ve özgünlük (örneğin: dış veri kaynaklarıyla otomatik tamamlama)

---

## 🛠️ KÜTÜPHANELER VE ARAÇLAR (GENİŞ)

* **NLP**: transformers, sentence-transformers, spaCy (tr), trnlp, NLTK
* **Veri Bilimi**: pandas, numpy, scikit-learn, seaborn, matplotlib
* **Benzerlik**: fuzzywuzzy, rapidfuzz, textdistance
* **GIS**: geopy, haversine, folium, geopandas, osmnx
* **UI**: Streamlit, Gradio, Flask
* **MLOps**: Docker, MLflow, Weights\&Biases (loglama)

---

## 🎯 9. AŞAMA: EKİP VE ROLLER

| Rol               | Sorumluluk                                 |
| ----------------- | ------------------------------------------ |
| NLP Uzmanı        | Segmentasyon, embedding, metin modeli      |
| Veri Bilimci      | Feature engineering, modelleme, validasyon |
| Coğrafi Uzman     | Lat-Long eşleştirme, harita entegrasyonu   |
| Backend Developer | API geliştirme, arayüz bağlantıları        |
| UI/UX Designer    | Demo arayüz tasarımı                       |
| Teknik Yazar      | Rapor, README, sunum                       |

---

## 🔚 SON SÖZ

Adres matching, sadece bir NLP problemi değil; aynı zamanda **coğrafi, yapısal ve veri kalitesi** sorunlarını da içeren kompleks bir sorundur. Bu yüzden çözümünüzde mümkün olduğunca farklı yaklaşımları harmanlayın.

🔎 "Veriyi anlayan kazanır."

⚙️ "Sadece çalışan değil, sürdürülebilir ve açıklanabilir sistemler kurun."

🚀 Hackathon’da başarı sizinle olsun!
