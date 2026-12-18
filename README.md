# META_tabu — Tabu Arama ile Gezgin Satıcı Problemi (TSP)

Karamanoğlu Mehmetbey Üniversitesi, Veri Bilimi ve Analitiği Bölümü  
Python Programlama Dersi | 2026–2027 Güz Dönemi

---

## Grup Adı ve Üyeler

- **Grup Adı:** `META_tabu`
- **Üyeler:**
  1. **251108017** — Semanur Birdal ([GitHub](https://github.com/semanurbirdal))
  2. **251108023** — Nisa Karakele ([GitHub](https://github.com/nisakarakele))

---

## Algoritma: Tabu Arama (Tabu Search)

**Gezgin Satıcı Problemi (TSP)**, tüm şehirleri tam olarak bir kez ziyaret edip başlangıç şehrine dönen en kısa turu bulmayı amaçlar. Problem boyutu büyüdükçe tüm olası rotaları denemek imkânsız hale geldiği için metasezgisel yöntemler kullanılır. Bu projede sıfırdan kodlanan **Tabu Arama (Tabu Search)** algoritması `berlin52` (Optimum: `7542`) ve `kroA100` (Optimum: `21282`) TSPLIB veri setleri üzerinde test edilmiştir.

Algoritmanın temel bileşenleri:

- **Başlangıç Çözümü ve 2-opt Komşuluk Yapısı:** Rastgele bir tur ile başlanır. Her iterasyonda iki kenar çıkarılıp aradaki şehir dizisi ters çevrilerek (2-opt hamlesi) tüm komşu çözümlerin uzunluk farkı hesaplanır.
- **Tabu Listesi ve Tabu Süresi (*Tabu Tenure*):** Son yapılan hamlelerin tersi, belirli bir iterasyon sayısı (*tabu süresi*) boyunca yasaklanır. Böylece algoritmanın aynı çözümlere dönüp döngüye girmesi engellenir ve yerel minimumlardan çıkması sağlanır. Çalışmada `5`, `15` ve `30` değerleri karşılaştırılmıştır.
- **Aspirasyon Ölçütü (*Aspiration Criterion*):** Bir hamle tabu listesinde olsa bile o ana kadar bulunan en iyi tur uzunluğunu iyileştiriyorsa (yeni rekor kırıyorsa) yasağı aşarak kabul edilir.
- **Karşılaştırma Yöntemleri:** Aynı veri seti (`kroA100`, 10 bağımsız koşu) üzerinde **En Yakın Komşu**, **En Yakın Komşu + 2-opt** ve sıfırdan yazılmış **Genetik Algoritma** ile performans kıyaslaması yapılmıştır.

---

## Kodun Nasıl Çalıştığı

### 1. Kurulum

Gerekli kütüphaneleri yüklemek için proje ana dizininde aşağıdaki komutu çalıştırın:

```bash
pip install -r requirements.txt
```

*(Sadece `numpy`, `pandas` ve `matplotlib` kullanılır; hazır metasezgisel kütüphane kullanılmamıştır.)*

### 2. Çalıştırma

Python betiğini terminalden çalıştırmak için:

```bash
python kod/main.py
```

Jupyter Notebook sürümünü çalıştırmak için VS Code veya Jupyter'de `kod/TabuArama_TSP_Analiz.ipynb` dosyasını açıp **Run All (Tümünü Çalıştır)** seçeneğini kullanabilirsiniz.

### 3. `kod/main.py` İşleyiş Adımları

1. **Veri Okuma ve Doğrulama:** `veri/` klasöründeki `berlin52.tsp` ve `kroA100.tsp` koordinatlarını okur, TSPLIB `EUC_2D` standardına göre mesafe matrisini oluşturur ve `.opt.tour` dosyalarıyla optimum uzunlukları (`7542` ve `21282`) doğrular.
2. **Parametre ve Aspirasyon Analizi:** `kroA100` üzerinde `Tabu=5`, `Tabu=15`, `Tabu=30` (aspirasyon açık) ve `Tabu=15` (aspirasyon kapalı) ayarlarının her birini 10 kez çalıştırarak sonuçları ve iterasyon ilerlemesini raporlar.
3. **Yöntem Karşılaştırması:** En Yakın Komşu, En Yakın Komşu + 2-opt, Genetik Algoritma ve Tabu Arama (`Tenure=30`) yöntemlerini 10 koşuda karşılaştırıp En İyi, Ortalama, Standart Sapma, Optimumdan Sapma (%) ve Süre (s) metriklerini yazdırır.
4. **Çıktı Üretimi:** Tüm sayısal tabloları `sonuclar/` klasörüne `.csv` olarak, 4 zorunlu grafiği ise `grafikler/` klasörüne yüksek çözünürlüklü `.png` olarak kaydeder.

---

## Özet Deney Sonuçları (`kroA100`, 10 Koşu)

| Yöntem | En İyi | Ortalama | Std. Sapma | Sapma (%) | Süre (s) |
|---|---:|---:|---:|---:|---:|
| En Yakın Komşu | 25943 | 27077.70 | 866.72 | %27.23 | 0.001 |
| En Yakın Komşu + 2-opt | 21393 | 21897.70 | 442.62 | %2.89 | 0.054 |
| Genetik Algoritma | 31116 | 32974.90 | 1915.57 | %54.94 | 1.384 |
| **Tabu Arama (Tenure=30)** | **21480** | **21843.10** | **285.51** | **%2.64** | **1.285** |

---

## Klasör Yapısı

```text
META_tabu/
├── META_tabu_rapor.docx
├── META_tabu_Sunum.pptx
├── README.md
├── requirements.txt
├── veri/
│   ├── berlin52.tsp
│   ├── berlin52.opt.tour
│   ├── kroA100.tsp
│   └── kroA100.opt.tour
├── kod/
│   ├── main.py
│   └── TabuArama_TSP_Analiz.ipynb
├── grafikler/
│   ├── 1_en_iyi_tur.png
│   ├── 2_yakinsama_grafigi.png
│   ├── 3_parametre_karsilastirmasi.png
│   └── 4_yontem_karsilastirmasi.png
├── sonuclar/
│   ├── tablo_sonuclar.csv
│   └── tabu_parametre_sonuclari.csv
└── pdf/
    ├── Ali_2016_Concentric_Tabu_Search.pdf
    ├── Basu_2012_Tabu_Search_TSP_Survey.pdf
    ├── Glover_Laguna_Tabu_Search.pdf
    ├── Randall_Abramson_Parallel_Tabu_Search.pdf
    └── Suwannarongsri_2012_Adaptive_Tabu_Search.pdf
```

---

## İncelenen Literatür (`pdf/` Klasörü)

1. **Glover, F., & Laguna, M. (1997).** *Tabu Search* (`Glover_Laguna_Tabu_Search.pdf`)
2. **Randall, M., & Abramson, D. (2001).** *A General Parallel Tabu Search Algorithm For Combinatorial Optimisation Problems* (`Randall_Abramson_Parallel_Tabu_Search.pdf`)
3. **Basu, S. (2012).** *Tabu Search Implementation on Traveling Salesman Problem and Its Variations: A Literature Survey*. AJOR, 2, 163–173 (`Basu_2012_Tabu_Search_TSP_Survey.pdf`)
4. **Suwannarongsri, S., & Puangdownreong, D. (2012).** *Adaptive Tabu Search for Traveling Salesman Problems*. 6(2), 274–281 (`Suwannarongsri_2012_Adaptive_Tabu_Search.pdf`)
5. **Ali, Z. A. (2016).** *Concentric Tabu Search Algorithm for Solving Traveling Salesman Problem (TSP)*. Yüksek Lisans Tezi, Doğu Akdeniz Üniversitesi (`Ali_2016_Concentric_Tabu_Search.pdf`)
