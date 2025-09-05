# Metodoloji ve Dataset Açıklamaları

**İsim Soyisim:** [Lütfen buraya adınızı ve soyadınızı yazın]
**Email:** [Lütfen buraya email adresinizi yazın]
**Proje:** Physical Medicine & Rehabilitation Dataset Analysis
**Tarih:** Ocak 2025

## İçindekiler

1. [Proje Metodolojisi](#proje-metodolojisi)
2. [Dataset Detaylı Açıklaması](#dataset-detaylı-açıklaması)
3. [Veri Toplama ve Kaynak](#veri-toplama-ve-kaynak)
4. [Analiz Yaklaşımı](#analiz-yaklaşımı)
5. [Karar Verme Süreçleri](#karar-verme-süreçleri)
6. [Kalite Güvencesi](#kalite-güvencesi)
7. [Sınırlamalar ve Varsayımlar](#sınırlamalar-ve-varsayımlar)
8. [Etik Değerlendirmeler](#etik-değerlendirmeler)

## Proje Metodolojisi

### Genel Yaklaşım

Bu proje **CRISP-DM (Cross-Industry Standard Process for Data Mining)** metodolojisini takip etmektedir:

1. **Business Understanding:** Fiziksel tıp ve rehabilitasyon alanında tedavi süresini etkileyen faktörlerin analizi
2. **Data Understanding:** 2235 hastane kaydının kapsamlı incelenmesi
3. **Data Preparation:** Veri temizleme, dönüştürme ve feature engineering
4. **Modeling:** (Model oluşturma bu projede kapsam dışı)
5. **Evaluation:** (Model değerlendirme bu projede kapsam dışı)
6. **Deployment:** (Model deployment bu projede kapsam dışı)

### Analiz Pipeline'ı

```
Raw Data → EDA → Quality Assessment → Cleaning → 
Feature Engineering → Encoding → Model-Ready Dataset
```

### Kullanılan Standartlar

- **PEP 8:** Python kod standartları
- **Data Science Best Practices:** Reproducible research ilkeleri
- **Documentation Standards:** Kapsamlı dokümantasyon
- **Version Control:** GitHub repository yönetimi

## Dataset Detaylı Açıklaması

### Dataset Bağlamı

**Domain:** Fiziksel Tıp ve Rehabilitasyon
**Hasta Popülasyonu:** Türkiye'deki fizik tedavi hastanesi kayıtları
**Zaman Dilimi:** Belirtilmemiş (retrospektif analiz)
**Veri Türü:** Elektronik sağlık kayıtları (EHR)

### Kolon Detayları ve İş Anlamları

#### 1. Demografik Bilgiler

**HastaNo (int64)**
- **Açıklama:** Anonim hasta kimlik numarası
- **Aralık:** 1-2235
- **İş Anlamı:** Her hasta için unique identifier
- **Veri Kalitesi:** %100 dolu, unique değerler

**Yas (int64)**
- **Açıklama:** Hastanın yaşı
- **Aralık:** 1-96 yaş
- **Dağılım:** Normal dağılıma yakın
- **İş Anlamı:** Yaş tedavi planlamasında kritik faktör
- **Özel Durumlar:** 1 yaşında bebek hastalar mevcut

**Cinsiyet (object)**
- **Açıklama:** Hastanın cinsiyeti
- **Değerler:** erkek, kadın
- **Eksik Veri:** %7.6 (169 kayıt)
- **İş Anlamı:** Fizyoterapide cinsiyet-spesifik yaklaşımlar

**Uyruk (object)**
- **Açıklama:** Hastanın uyruğu
- **Dominant Değer:** "türk" (%95+)
- **İş Anlamı:** Demografik analiz ve hizmet planlama

#### 2. Tıbbi Bilgiler

**KanGrubu (object)**
- **Açıklama:** Hastanın kan grubu
- **Değerler:** A Rh+, O Rh+, B Rh+, AB Rh+, vb.
- **Eksik Veri:** %30.2 (675 kayıt)
- **İş Anlamı:** Acil durumlar ve cerrahi operasyonlar için kritik

**KronikHastalik (object)**
- **Açıklama:** Hastanın kronik hastalık listesi
- **Format:** Virgülle ayrılmış liste
- **Eksik Veri:** %27.3 (611 kayıt)
- **İş Anlamı:** Tedavi planını doğrudan etkiler
- **Örnekler:** "hipertansiyon, diyabet", "musküler distrofi"

**Alerji (object)**
- **Açıklama:** Hastanın alerji listesi
- **Format:** Virgülle ayrılmış liste
- **Eksik Veri:** %42.2 (944 kayıt)
- **İş Anlamı:** İlaç ve tedavi seçiminde kritik
- **Örnekler:** "polen, toz", "novalgin", "voltaren"

#### 3. Tedavi Bilgileri

**Bolum (object)**
- **Açıklama:** Tedavinin yapıldığı departman/klinik
- **Eksik Veri:** %0.5 (11 kayıt)
- **İş Anlamı:** Uzmanlık alanı ve tedavi türü göstergesi
- **Ana Değerler:** "fiziksel tıp ve rehabilitasyon", "nöroloji"

**Tanilar (object)**
- **Açıklama:** Hastanın tanı listesi
- **Format:** Virgülle ayrılmış liste
- **Eksik Veri:** %3.4 (75 kayıt)
- **İş Anlamı:** Tedavi protokolünün temelini oluşturur
- **Örnekler:** "dorsalji", "gonartroz", "omuzun darbe sendromu"

**TedaviAdi (object)**
- **Açıklama:** Uygulanan tedavi adı
- **Kardinalite:** 147 unique değer
- **Eksik Veri:** %0 (tam dolu)
- **İş Anlamı:** Spesifik tedavi protokolü
- **Örnekler:** "dorsalji-boyun+trapez", "kondromalezi patella-1"

#### 4. Uygulama Detayları

**TedaviSuresi (object → numeric)**
- **Original Format:** "6 seans", "12 hafta", "tekrarlı"
- **Transformed:** Numeric değer (seans sayısı)
- **İş Anlamı:** **TARGET VARIABLE** - Tedavi etkinliği ölçümü
- **Kritik Önem:** Model için hedef değişken

**UygulamaYerleri (object)**
- **Açıklama:** Tedavinin uygulandığı vücut bölgeleri
- **Format:** Virgülle ayrılmış liste
- **Eksik Veri:** %9.9 (221 kayıt)
- **İş Anlamı:** Anatomik lokalizasyon bilgisi
- **Örnekler:** "sol diz bölgesi", "omuz", "tüm vücut bölgesi"

**UygulamaSuresi (object → numeric)**
- **Original Format:** "20 dakika", "45 dk", "sürekli"
- **Transformed:** Numeric değer (dakika)
- **İş Anlamı:** Seans yoğunluğu göstergesi

## Veri Toplama ve Kaynak

### Kaynak Sistem
- **Elektronik Sağlık Kayıtları (EHR)**
- **Hastane Bilgi Yönetim Sistemi**
- **Fizyoterapi Departman Kayıtları**

### Veri Kalite Sorunları

#### 1. Sistematik Sorunlar
- **Eksik Veri:** Belirli kolonlarda yüksek oranda eksik veri
- **Format Tutarsızlığı:** Aynı bilgi farklı formatlarda girilmiş
- **Standardizasyon Eksikliği:** Tıbbi terminoloji tutarsızlıkları

#### 2. İnsan Kaynaklı Hatalar
- **Yanlış Giriş:** "onur", "deneme" gibi test verileri
- **Büyük/Küçük Harf:** Tutarsız yazım
- **Ekstra Boşluklar:** Başında/sonunda boşluk karakterleri

#### 3. Sistem Sınırlamaları
- **Free Text Fields:** Standardize edilmemiş serbest metin
- **Multi-value Fields:** Tek hücrede çoklu değer
- **Numeric vs Text:** Sayısal değerlerin text olarak saklanması

## Analiz Yaklaşımı

### 1. Keşifsel Veri Analizi (EDA)

#### Yaklaşım
- **Univariate Analysis:** Her değişkenin ayrı ayrı incelenmesi
- **Bivariate Analysis:** Target ile ilişkilerin incelenmesi
- **Multivariate Analysis:** Değişkenler arası korelasyonlar

#### Görselleştirme Stratejisi
- **Sayısal Değişkenler:** Histogram, box plot, scatter plot
- **Kategorik Değişkenler:** Bar plot, count plot
- **İlişki Analizi:** Correlation heatmap, pair plot

#### Statistical Tests
- **Normalite Testi:** Shapiro-Wilk
- **Korelasyon Analizi:** Pearson/Spearman
- **Ki-kare Testi:** Kategorik değişken ilişkileri

### 2. Veri Ön İşleme Stratejisi

#### Missing Value Handling
- **MCAR (Missing Completely at Random):** Mode/Mean imputation
- **MAR (Missing at Random):** Predictive imputation
- **MNAR (Missing Not at Random):** Domain knowledge imputation

#### Feature Engineering Prensipleri
- **Domain Expertise:** Tıbbi bilgi odaklı gruplandırmalar
- **Statistical Significance:** İstatistiksel anlamlılık kontrolleri
- **Business Logic:** İş mantığına uygun kategoriler

#### Encoding Strategies
- **Ordinal:** Doğal sıralama olan kategoriler için
- **One-Hot:** Nominal kategorik değişkenler için
- **Binary:** Boolean özellikler için

### 3. Kalite Kontrol Pipeline'ı

```python
def quality_check_pipeline(df):
    # 1. Missing value assessment
    missing_report = df.isnull().sum()
    
    # 2. Duplicate detection
    duplicates = df.duplicated().sum()
    
    # 3. Outlier detection
    outliers = detect_outliers(df)
    
    # 4. Data type validation
    type_issues = validate_data_types(df)
    
    # 5. Business rule validation
    business_rule_violations = check_business_rules(df)
    
    return QualityReport(missing_report, duplicates, outliers, 
                        type_issues, business_rule_violations)
```

## Karar Verme Süreçleri

### 1. Missing Value Strategy Decisions

#### Cinsiyet - Mode Imputation
**Rationale:** 
- Düşük eksik veri oranı (%7.6)
- Target ile anlamlı ilişki yok
- Mode güvenli yaklaşım

#### KanGrubu - Mode Imputation
**Rationale:**
- Orta düzey eksik veri (%30.2)
- Tedavi süresi ile ilişki analizi yapıldı
- Box plot analizi anlamlı ilişki göstermedi

#### KronikHastalik - Domain Knowledge
**Rationale:**
- Eksik değer = "hastalığı yok" mantığı
- Tıbbi domain'de common practice
- "yok" değeri iş mantığına uygun

#### Tanilar - Predictive Imputation
**Rationale:**
- TedaviAdi ile güçlü ilişki
- Her tedavi spesifik tanılarla ilişkili
- Tıbbi açıdan mantıklı mapping

### 2. Feature Engineering Decisions

#### Yaş Kategorileri
**Rationale:**
- Tıbbi literatürdeki yaş grupları
- Fizyoterapide yaş-spesifik yaklaşımlar
- Pediatrik, geriatrik ayrımları

#### Anatomik Gruplandırmalar
**Rationale:**
- Tıbbi terminoloji standardizasyonu
- Kas-iskelet sistemi anatomisi
- Tedavi protokollerindeki bölgesel yaklaşım

#### Binary Features
**Rationale:**
- Machine learning algoritmaları için uygun
- Presence/absence mantığı
- Feature importance analizi için ideal

### 3. Encoding Strategy Decisions

#### Ordinal vs One-Hot
**Decision Matrix:**

| Özellik | Kardinalite | Sıralama | Seçilen Encoding |
|---------|-------------|----------|------------------|
| Yaş Kategorisi | 10 | Var | Ordinal |
| Kronik Hastalık | 25 | Yok | One-Hot |
| Tanı Grubu | 15 | Yok | One-Hot |
| Uygulama Yeri | 20 | Yok | One-Hot |

## Kalite Güvencesi

### 1. Data Validation Rules

```python
VALIDATION_RULES = {
    'age_range': (1, 120),
    'treatment_duration_min': 1,
    'required_fields': ['HastaNo', 'Yas', 'TedaviAdi'],
    'categorical_formats': {
        'Cinsiyet': ['erkek', 'kadın'],
        'Uyruk': ['türk', 'diğer']
    }
}
```

### 2. Automated Quality Checks

- **Referential Integrity:** ID fields uniqueness
- **Range Validation:** Numeric fields within expected ranges
- **Format Validation:** String fields format consistency
- **Business Rules:** Domain-specific rule validation

### 3. Manual Review Process

- **Medical Terminology Review:** Tıbbi terim standardizasyonu
- **Domain Expert Validation:** Sağlık alanı uzmanı kontrolü
- **Statistical Sanity Check:** İstatistiksel anlamlılık kontrolleri

## Sınırlamalar ve Varsayımlar

### 1. Dataset Sınırlamaları

#### Temporal Information
- **Sınırlama:** Tedavi tarihleri bulunmuyor
- **Etki:** Zaman serisi analizi yapılamıyor
- **Çözüm:** Cross-sectional analiz

#### Sample Bias
- **Sınırlama:** Tek hastane verisi
- **Etki:** Genellenebilirlik sınırlı
- **Çözüm:** Bulgular hastane-spesifik olarak yorumlanmalı

#### Missing Demographics
- **Sınırlama:** Sosyoekonomik bilgiler yok
- **Etki:** Confounding variables kontrolü sınırlı
- **Çözüm:** Mevcut değişkenlerle analiz

### 2. Metodolojik Varsayımlar

#### Missing Data Mechanism
- **Varsayım:** Missing values mostly MAR
- **Gerekçe:** Sistemik eksik veri pattern'leri
- **Risk:** MNAR durumunda bias riski

#### Feature Independence
- **Varsayım:** One-hot encoded features independent
- **Gerekçe:** Encoding strategy requires independence
- **Risk:** Multicollinearity potansiyeli

#### Temporal Stability
- **Varsayım:** Treatment protocols stable over time
- **Gerekçe:** Cross-sectional data modeling
- **Risk:** Time-varying effects missed

### 3. Technical Assumptions

#### Memory Constraints
- **Varsayım:** Single machine processing sufficient
- **Current:** 50K rows, 72 features manageable
- **Scaling:** Distributed processing needed for larger datasets

#### Tool Limitations
- **Pandas:** Memory-based operations
- **Sklearn:** Assumption of numeric features
- **Matplotlib:** Static visualization only

## Etik Değerlendirmeler

### 1. Hasta Gizliliği

#### Anonymization
- **Uygulama:** HastaNo anonimize edilmiş
- **Kontrol:** Personally identifiable information yok
- **Risk Assessment:** Re-identification riski minimal

#### Data Minimization
- **Prensip:** Sadece gerekli veriler kullanıldı
- **Uygulama:** Demografik bilgiler sınırlı tutuldu
- **Benefit:** Privacy protection maximized

### 2. Bias ve Fairness

#### Demographic Bias
- **Risk:** Yaş, cinsiyet, etnik bias potansiyeli
- **Mitigation:** Balanced analysis yaklaşımı
- **Monitoring:** Subgroup analysis yapılmalı

#### Treatment Bias
- **Risk:** Hastane-spesifik tedavi protokolleri
- **Awareness:** Findings interpretasyonunda dikkate alınmalı
- **Limitation:** Genellenebilirlik sınırlı

### 3. Responsible AI

#### Transparency
- **Dokümantasyon:** Tüm süreçler detaylandırıldı
- **Reproducibility:** Code ve metodoloji paylaşıldı
- **Auditability:** Decision logic documented

#### Accountability
- **Data Quality:** Kalite kontrol süreçleri uygulandı
- **Validation:** Multiple validation strategies
- **Monitoring:** Continuous quality assessment

## Sonuç ve Öneriler

### Metodolojik Başarılar

1. **Comprehensive EDA:** Veri yapısı tamamen anlaşıldı
2. **Quality-First Approach:** Kalite odaklı temizleme
3. **Domain-Driven Engineering:** Tıbbi bilgi rehberli feature engineering
4. **Systematic Validation:** Çok katmanlı doğrulama

### Gelecek Çalışmalar İçin Öneriler

1. **Temporal Analysis:** Tedavi tarihleri eklenerek longitudinal analiz
2. **Multi-site Study:** Çoklu hastane verisi ile genellenebilirlik
3. **Clinical Validation:** Sağlık uzmanlarıyla sonuç doğrulaması
4. **Real-time Pipeline:** Canlı veri akışı için pipeline adaptasyonu

### Methodology Best Practices

1. **Documentation First:** Her karar gerekçesiyle dokümantlandırılmalı
2. **Domain Expertise:** Sağlık alanı uzmanları sürece dahil edilmeli
3. **Iterative Approach:** Sürekli iyileştirme yaklaşımı
4. **Quality Gates:** Her aşamada kalite kontrol noktaları

Bu metodoloji dokümanı, projenin her aşamasında alınan kararların şeffaf bir şekilde belgelenmesini ve gelecekteki benzer projelere rehberlik etmesini sağlamak amacıyla hazırlanmıştır.
