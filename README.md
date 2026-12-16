# BMM4111 Makine Öğrenmesi — Dönem Ödevi
**Bir Veri Kümesi, Üç Problem: Sınıflandırma, Regresyon ve Kümeleme**

- **Öğrenci:** Mertcan Aydemir — 202313709075
- **Ders:** BMM4111 Makine Öğrenmesi, Balıkesir Üniversitesi Bilgisayar Mühendisliği
- **Veri kümesi:** FIFA 22 Complete Player Dataset — `players_22.csv` (Stefano Leone, Kaggle)

Aynı FIFA 22 oyuncu verisi üzerinde üç problem çözülmüştür:

| Görev | Hedef | Seçilen model (CV ile) | Test sonucu |
|---|---|---|---|
| Sınıflandırma | Mevki grubu (Defans / Orta saha / Forvet) | ANN (MLP) | macro F1 = 0,867 (baseline 0,194) |
| Regresyon | Piyasa değeri (`value_eur`) | Karar ağacı | R² = 0,932, MAPE = %3,6 |
| Kümeleme | — (gözetimsiz) | K-means, k = 3 | Silhouette = 0,266 |

## Veri

Veri dosyası lisans ve boyut (13 MB) nedeniyle depoya eklenmemiştir. Kaggle'dan indirin:

https://www.kaggle.com/datasets/stefanoleone992/fifa-22-complete-player-dataset

İndirilen zip dosyasından yalnızca **`players_22.csv`** gereklidir.

## Çalıştırma

### Google Colab
1. `BMM4111_FIFA_ML.ipynb` dosyasını Colab'da açın (*Dosya → Defteri yükle* veya *GitHub* sekmesi).
2. Soldaki **Files** panelinden `players_22.csv` dosyasını yükleyin.
3. *Çalışma zamanı → Tümünü çalıştır*. Toplam süre yaklaşık 5 dakikadır.

### Yerel bilgisayar
```bash
pip install -r requirements.txt
# players_22.csv dosyasını notebook ile aynı klasöre koyun
jupyter notebook BMM4111_FIFA_ML.ipynb
```

## Yeniden üretilebilirlik

Tüm rastgele işlemler (train/test bölmesi, CV katları, modeller, K-means) `SEED = 42` ile sabitlenmiştir. Notebook baştan sona çalıştırıldığında rapordaki sayılar aynen elde edilir. Notebook, çıktılarıyla birlikte (çalıştırılmış hâliyle) depoya eklenmiştir.

## Deney tasarımı özeti

- Veri, ön işlemeden önce bir kez %80 eğitim / %20 test olarak (mevki grubuna göre stratified) bölünmüştür; sınıflandırma ve regresyon aynı bölmeyi kullanır.
- `StandardScaler` ve `OneHotEncoder` bir `Pipeline` içindedir; yalnızca eğitim verisinden öğrenilir.
- Model ayarları yalnızca eğitim kümesinde 5 katlı çapraz doğrulama ile seçilmiş, test kümesi en sonda bir kez kullanılmıştır.
- Hedefe sızan sütunlar çıkarılmıştır: mevki puanları (`st`, `cb`, …) ve `player_positions` (sınıflandırma); `release_clause_eur` ve `wage_eur` (regresyon). Bir görevin hedefi diğerinde özellik olarak kullanılmamıştır.

## Klasör yapısı

```
BMM4111-FIFA-ML/
├── BMM4111_FIFA_ML.ipynb     # Tüm kod (yorum satırlı), çalıştırılmış hâliyle
├── requirements.txt          # Gerekli Python kütüphaneleri
├── ciktilar/                 # Notebook'un ürettiği tablolar (CSV) ve şekiller (PNG)
└── rapor/
    └── BMM4111_Rapor_Ekler_Tablolar_ve_Sekiller.pdf   # Raporun ek sayfaları
```

## Notebook bölümleri

0. Kurulum ve yeniden üretilebilirlik
1. Veri tanıma (eksik ve aykırı değerler, dağılımlar, sınıf dağılımı)
2. Ortak hazırlık (kalecilerin çıkarılması, özellik türetme, tek train/test bölmesi)
3. Sınıflandırma: baseline, karar ağacı, KNN, ANN; ANN mimari denemesi; karmaşıklık matrisi; aşırı uyum eğrisi
4. Regresyon: log dönüşümlü hedef; baseline, doğrusal regresyon, karar ağacı, KNN, ANN; gerçek–tahmin grafiği
5. Kümeleme: K-means, dirsek yöntemi ve silhouette, küme profilleri, PCA görselleştirmesi
6. Rapor tablolarının kaydedilmesi
