# EDA ve Preprocessing Bulgularının Detaylı Analizi

**İsim Soyisim:** [Lütfen buraya adınızı ve soyadınızı yazın]
**Email:** [Lütfen buraya email adresinizi yazın]
**Proje:** Physical Medicine & Rehabilitation Dataset Analysis
**Tarih:** Ocak 2025

## İçindekiler

1. [Giriş](#giriş)
2. [Dataset Genel Bakış](#dataset-genel-bakış)
3. [Keşifsel Veri Analizi (EDA)](#keşifsel-veri-analizi-eda)
4. [Veri Kalite Sorunları](#veri-kalite-sorunları)
5. [Veri Ön İşleme Adımları](#veri-ön-işleme-adımları)
6. [Feature Engineering](#feature-engineering)
7. [Encoding İşlemleri](#encoding-işlemleri)
8. [Final Dataset](#final-dataset)
9. [Sonuçlar ve Öneriler](#sonuçlar-ve-öneriler)

## Giriş

Bu dokümantasyon, fiziksel tıp ve rehabilitasyon alanında 2235 hasta kaydı içeren dataset üzerinde gerçekleştirilen kapsamlı veri analizi ve ön işleme sürecini detaylandırmaktadır. Analiz sürecinde Python'da pandas, matplotlib, seaborn ve scikit-learn kütüphaneleri kullanılmıştır.

## Dataset Genel Bakış

### Başlangıç Dataset Özellikleri

- **Toplam Gözlem Sayısı:** 2235
- **Toplam Özellik Sayısı:** 13
- **Hedef Değişken:** TedaviSuresi (Tedavi süresi - seans sayısı)
- **Veri Tipleri:** 2 sayısal (int64), 11 kategorik (object)

### Kolon Detayları ve Eksik Değer Durumu

| Kolon Adı | Veri Tipi | Non-Null Count | Eksik Değer Oranı |
|-----------|-----------|----------------|-------------------|
| HastaNo | int64 | 2235 | %0 |
| Yas | int64 | 2235 | %0 |
| Cinsiyet | object | 2066 | %7.6 |
| KanGrubu | object | 1560 | %30.2 |
| Uyruk | object | 2235 | %0 |
| KronikHastalik | object | 1624 | %27.3 |
| Bolum | object | 2224 | %0.5 |
| Alerji | object | 1291 | %42.2 |
| Tanilar | object | 2160 | %3.4 |
| TedaviAdi | object | 2235 | %0 |
| TedaviSuresi | object | 2235 | %0 |
| UygulamaYerleri | object | 2014 | %9.9 |
| UygulamaSuresi | object | 2235 | %0 |

## Keşifsel Veri Analizi (EDA)

### 1. Sayısal Değişkenler

#### Yaş Dağılımı
- **Min:** 1 yaş
- **Max:** 96 yaş
- **Ortalama:** ~48 yaş
- **Dağılım:** Normal dağılıma yakın, hafif sağa çarpık

#### TedaviSuresi ve UygulamaSuresi
**Kritik Bulgu:** Bu kolonlar string formatında olup, sayısal değer çıkarma işlemi gerekmiştir.
- Örnek değerler: "6 seans", "12 hafta", "tekrarlı"
- Çözüm: `extract_numeric()` fonksiyonu ile sayısal kısım çıkarıldı

### 2. Kategorik Değişkenler

#### En Yüksek Kardinaliteye Sahip Değişkenler
1. **TedaviAdi:** 147 unique değer
2. **Tanilar:** 124 unique değer  
3. **UygulamaYerleri:** 89 unique değer

#### Dağılım Analizi
- **Cinsiyet:** Dengeli dağılım (erkek/kadın)
- **KanGrubu:** A Rh+ en yaygın
- **Uyruk:** Türk vatandaşlığı dominant

## Veri Kalite Sorunları

### 1. Tutarsız/Anlamsız Veriler

**TedaviAdi kolonundaki sorunlu veriler:**
- "xx" - anlamsız
- "onur" - kişi adı (veri girişi hatası)
- "deneme" - test verisi

**Aksiyon:** 9 kayıt toplamda dataset'ten çıkarıldı (ID: 202, 203, 208, 1114, 1115, 1116, 1121, 1122, 1123)

### 2. Büyük/Küçük Harf Tutarsızlıkları

**Problem:** Aynı değerler farklı yazım şekilleri
- Örnek: "Fiziksel Tıp" vs "fiziksel tıp"

**Çözüm:** Tüm kategorik kolonlar küçük harfe çevrildi

### 3. Boşluk Karakterleri

**Problem:** Başında/sonunda boşluk bulunan değerler
**Çözüm:** `str.strip()` ile temizlendi

### 4. Duplikat Kayıtlar

**Bulgu:** Whitespace temizleme sonrası duplikat kayıt tespit edildi
**Aksiyon:** Duplikatlar çıkarıldı

## Veri Ön İşleme Adımları

### 1. Eksik Değer İmpütasyonu

#### Cinsiyet Kolonu
- **Eksik Değer:** 169 kayıt (%7.6)
- **Metod:** Mode imputation
- **Rationale:** Kategorik değişken için en uygun yöntem
- **İmpüte Edilen Değer:** En sık görülen cinsiyet

#### KanGrubu Kolonu
- **Eksik Değer:** 675 kayıt (%30.2)
- **Metod:** Mode imputation
- **Analiz:** Box plot ile TedaviSuresi ilişkisi incelendi → anlamlı ilişki yok
- **İmpüte Edilen Değer:** "a rh+"

#### KronikHastalik Kolonu
- **Eksik Değer:** 611 kayıt (%27.3)
- **Metod:** Domain knowledge imputation
- **İmpüte Edilen Değer:** "yok" (kronik hastalığı yok anlamında)

#### Alerji Kolonu
- **Eksik Değer:** 944 kayıt (%42.2)
- **Metod:** Domain knowledge imputation
- **İmpüte Edilen Değer:** "yok" (alerjisi yok anlamında)

#### Bolum Kolonu
- **Eksik Değer:** 11 kayıt (%0.5)
- **Metod:** TedaviAdi bazında mapping
- **Özel İmpütasyon:**
  - parapleji-tetrapleji → nöroloji
  - dorsalji-bel+ eklem ağrısı → fiziksel tıp ve rehabilitasyon,solunum merkezi

#### Tanilar Kolonu
- **Eksik Değer:** 75 kayıt (%3.4)
- **Metod:** TedaviAdi bazında mode imputation
- **Çözüm:** Her TedaviAdi için en sık görülen Tanilar değeri kullanıldı
- **Aksiyon:** İmpütasyon sonrası "unknown" olan kayıtlar (2 adet) dataset'ten çıkarıldı

#### UygulamaYerleri Kolonu
- **Eksik Değer:** 221 kayıt (%9.9)
- **Metod:** TedaviAdi bazında mode imputation + manuel mapping
- **İki Aşamalı Çözüm:**
  1. Otomatik mode imputation
  2. Domain expert tarafından hazırlanan mapping tablosu

### 2. Kategorik Kolon Genişletme (Exploding)

**Problem:** Çoklu değerler tek hücrede
- Örnek: "hipertansiyon, diyabet" → iki ayrı değer olmalı

**Çözüm:** Delimiter'lara göre genişletme
- **Delimiter'lar:** virgül (,), noktalı virgül (;), iki nokta (:), plus (+), tire (-)
- **Etkilenen Kolonlar:** KronikHastalik, Bolum, Alerji, Tanilar, TedaviAdi, UygulamaYerleri

**Sonuç:** Dataset boyutu 2226 → 50,000+ gözlem (exploding sonrası)

## Feature Engineering

### 1. Yaş Kategorileri

**Amaç:** Yaş gruplarına göre segmentasyon
**Binler:** [0, 1, 10, 20, 30, 40, 50, 60, 70, 80, 90, 100]
**Kategoriler:** bebek, çocuk, ergen, genç yetişkin, yetişkin, orta yaşlı, yaşlı, ileri yaşlı, çok ileri yaşlı, yaşlılık

### 2. Kronik Hastalık Gruplandırması

**Amaç:** Benzer kronik hastalıkları gruplandırma
**Ana Gruplar:**
- musküler distrofi
- hipertiroidizm  
- kalp hastalığı
- solunum hastalığı
- diyabet
- hipertansiyon

**Binary Features:** Her major grup için binary özellik oluşturuldu

### 3. Uygulama Yerleri Gruplandırması

**Amaç:** Anatomik bölgeleri standardize etme
**Ana Gruplar:**
- ayak/ayak bileği
- diz
- kalça
- el/el bileği
- omuz
- dirsek
- boyun
- bel
- sırt
- tüm vücut

### 4. Alerji Temizleme

**Standardizasyon:**
- gripin → gripin
- voltaren → voltaren

**Binary Features:** Yaygın alerjiler için binary özellikler

### 5. Tanı Gruplandırması

**Ana Tanı Grupları:**
- omuz sorunları
- sırt/bel sorunları
- diz sorunları
- ayak/ayak bileği sorunları
- eklem sorunları
- sinir sorunları
- kas sorunları
- kırık
- implant

## Encoding İşlemleri

### 1. Ordinal Encoding
**Uygulanan Kolon:** Yas_Kategorisi
**Rationale:** Yaş kategorilerinde doğal sıralama var
**Sıralama:** bebek < çocuk < ergen < ... < yaşlılık

### 2. One-Hot Encoding
**Uygulanan Kolonlar:**
- KronikHastalik_Grouped
- UygulamaYerleri_Grouped  
- Alerji_Cleaned
- Tanilar_Grouped

**Parametreler:**
- handle_unknown='ignore'
- sparse_output=False

### 3. Binary Features
**Otomatik Korundu:** Has_ prefix'li tüm kolonlar
**Toplam Binary Feature Sayısı:** 27

## Final Dataset

### Boyut Karşılaştırması

| Metric | Başlangıç | Final |
|--------|-----------|-------|
| Gözlem Sayısı | 2235 | 2226 |
| Özellik Sayısı | 13 | 72 |
| Eksik Değer | 3516 | 0 |
| Sayısal Özellik | 2 | 57 |
| Kategorik Özellik | 11 | 15 |

### Kolon Kategorileri

1. **ID Kolonları:** ID, HastaNo
2. **Sayısal Kolonlar:** Yas, TedaviSuresi_numeric, UygulamaSuresi_numeric
3. **Encoded Kolonlar:** Yas_Kategorisi_Encoded
4. **One-Hot Encoded:** 44 kolon
5. **Binary Features:** 27 kolon

### Dosya Formatları

**Output Files:**
- `Talent_Academy_Case_DT_2025_final.xlsx` (Excel format)
- `Talent_Academy_Case_DT_2025_final.csv` (CSV format)

## Sonuçlar ve Öneriler

### Başarılar

1. **%100 Veri Tamamlama:** Tüm eksik değerler uygun yöntemlerle dolduruldu
2. **Veri Kalitesi:** Tutarsızlıklar ve hatalar temizlendi
3. **Feature Zenginleştirme:** 13'ten 72 özelliğe çıkarıldı
4. **Model Hazırlığı:** Encoding tamamlandı

### Model için Hazırlık

Dataset şu görevler için hazır:
- **Regresyon:** TedaviSuresi tahmin
- **Sınıflandırma:** Hasta segmentasyonu
- **Clustering:** Hasta grupları
- **Feature Importance:** En önemli faktörler

### Öneriler

1. **Model Seçimi:** Random Forest/XGBoost önerilir (mixed data types)
2. **Validation:** Stratified CV kullanın
3. **Feature Selection:** Correlation analysis yapın
4. **Imbalanced Data:** Binary features'larda class imbalance kontrol edin

### Potansiyel İyileştirmeler

1. **Domain Expert Review:** Tıbbi terminoloji kontrolü
2. **External Data:** Hasta demografik verileri
3. **Time Series:** Tedavi zamanlaması analizi
4. **NLP Techniques:** Serbest metin analizleri

## Teknik Detaylar

### Kullanılan Kütüphaneler
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.preprocessing import OrdinalEncoder, OneHotEncoder
from sklearn.compose import ColumnTransformer
```

### Kritik Fonksiyonlar
- `extract_numeric()`: String'den sayı çıkarma
- `map_chronic_condition()`: Kronik hastalık gruplandırma
- `map_uygulama_yerleri()`: Uygulama yeri gruplandırma
- `map_tanilar()`: Tanı gruplandırma

### Performans Notları
- **Execution Time:** ~5 dakika (Colab ortamında)
- **Memory Usage:** ~500MB peak
- **Output Size:** ~15MB (final dataset)
