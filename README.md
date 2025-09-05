# Physical Medicine & Rehabilitation Dataset Analysis

**İsim Soyisim:** [Yusuf Öcal]
**Email:** [yusuf.ocal.002@gmail.com]

## Proje Özeti

Bu proje, fiziksel tıp ve rehabilitasyon alanında bir veri bilimi analizi çalışmasıdır. 2235 gözlem ve 13 özellik içeren bir dataset üzerinde kapsamlı bir keşifsel veri analizi (EDA) ve veri ön işleme süreci gerçekleştirilmiştir. Projenin ana hedefi, veriyi makine öğrenmesi modelleri için hazır hale getirmektir.

### Dataset Özellikleri

- **Boyut:** 2235 gözlem, 13 özellik
- **Hedef Değişken:** TedaviSuresi (Treatment Duration)
- **Alan:** Fiziksel Tıp ve Rehabilitasyon

### Ana Özellikler
- `HastaNo`: Anonim hasta kimliği
- `Yas`: Yaş
- `Cinsiyet`: Cinsiyet
- `KanGrubu`: Kan grubu
- `Uyruk`: Uyruk
- `KronikHastalik`: Kronik hastalıklar (virgülle ayrılmış liste)
- `Bolum`: Departman/Klinik
- `Alerji`: Alerjiler
- `Tanilar`: Tanılar
- `TedaviAdi`: Tedavi adı
- `TedaviSuresi`: Tedavi süresi (seans sayısı)
- `UygulamaYerleri`: Uygulama bölgeleri
- `UygulamaSuresi`: Uygulama süresi

## Gerçekleştirilen Analizler

### 1. Keşifsel Veri Analizi (EDA)
- Veri yapısının incelenmesi
- Eksik değer analizi
- Değişken tiplerinin belirlenmesi
- Dağılım analizleri
- Görselleştirme (histogram, bar plot, box plot)

### 2. Veri Ön İşleme
- **Veri Temizleme:**
  - Kategorik verileri küçük harfe çevirme
  - Boşlukları temizleme
  - Duplikat kayıtları çıkarma
  - Tutarsız/anlamsız verileri temizleme

- **Eksik Değer İmpütasyonu:**
  - Cinsiyet: Mod ile doldurma
  - Kan Grubu: Mod ile doldurma
  - Kronik Hastalık: "yok" ile doldurma
  - Alerji: "yok" ile doldurma
  - Tanılar: TedaviAdi bazında en sık görülen tanı ile doldurma
  - UygulamaYerleri: TedaviAdi bazında en sık görülen uygulama yeri ile doldurma

- **Veri Dönüştürme:**
  - TedaviSuresi ve UygulamaSuresi'nden sayısal değer çıkarma
  - Kategorik kolonları genişletme (virgül, noktalı virgün ayrımları)

### 3. Feature Engineering
- **Yaş Kategorileri:** Yaş gruplarına göre kategorize etme
- **Gruplandırma İşlemleri:**
  - Kronik hastalıkları ana kategorilere gruplandırma
  - Uygulama yerlerini ana bölgelere gruplandırma
  - Alerjileri temizleme ve standardize etme
  - Tanıları ana gruplarına kategorize etme
- **Binary Features:** Major koşullar için binary özellikler oluşturma

### 4. Encoding
- **Ordinal Encoding:** Yaş kategorileri için
- **One-Hot Encoding:** Diğer kategorik değişkenler için

## Dosya Yapısı

```
├── README.md                                          # Bu dosya
├── case.txt                                          # Proje gereksinimleri
├── case_corrected.py                                 # Ana Python script
├── case_corrected.ipynb                              # Jupyter notebook
├── Talent_Academy_Case_DT_2025.xlsx                  # Orijinal dataset
├── Talent_Academy_Case_DT_2025_final.xlsx            # Final processed dataset (Excel)
├── Talent_Academy_Case_DT_2025_final.csv             # Final processed dataset (CSV)
├── EDA_ve_Preprocessing_Bulgulari.md                 # Detaylı analiz raporu
└── Metodoloji_ve_Dataset_Aciklamalari.md             # Metodoloji dökümanı
```

## Kurulum ve Çalıştırma

### Gereksinimler

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
```

### Kullanım

1. **Jupyter Notebook ile çalıştırma:**
   ```bash
   jupyter notebook case_corrected.ipynb
   ```

2. **Python script olarak çalıştırma:**
   ```bash
   python case_corrected.py
   ```

### Önemli Notlar

- Orijinal kod Google Colab için yazılmıştır
- Yerel çalıştırma için dosya yollarını düzenleyiniz:
  ```python
  # Google Colab yolu yerine:
  # excel_file_path = '/content/drive/MyDrive/Pusula/Talent_Academy_Case_DT_2025.xlsx'
  
  # Yerel yol kullanın:
  excel_file_path = 'Talent_Academy_Case_DT_2025.xlsx'
  ```

## Sonuçlar

### Dataset Boyutu Değişimi
- **Başlangıç:** 2235 gözlem, 13 özellik
- **Final:** 2226 gözlem, 72 özellik (temizleme ve feature engineering sonrası)

### Ana Çıktılar
1. **Temizlenmiş Dataset:** Eksik değerler giderildi, tutarsızlıklar düzeltildi
2. **Genişletilmiş Features:** Kategorik kolonlar genişletildi ve yeni binary features eklendi
3. **Encoded Dataset:** Makine öğrenmesi için hazır, sayısal format
4. **Gruplandırılmış Kategoriler:** Daha anlamlı kategori grupları

### Model Hazırlığı
Dataset artık aşağıdaki makine öğrenmesi görevleri için hazırdır:
- Regresyon analizi (TedaviSuresi tahmini)
- Sınıflandırma görevleri
- Clustering analizi
- Feature importance analizi

## Kullanılan Teknolojiler

- **Python 3.x**
- **Pandas:** Veri manipülasyonu ve analizi
- **NumPy:** Sayısal hesaplamalar
- **Matplotlib & Seaborn:** Veri görselleştirme
- **Scikit-learn:** Veri ön işleme ve encoding
- **OpenPyXL:** Excel dosya işlemleri

## Lisans

Bu proje eğitim amaçlı geliştirilmiştir.

## İletişim

Herhangi bir soru veya önerileriniz için lütfen [email adresiniz] adresinden iletişime geçin.
