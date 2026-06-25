# Facebook Ads Data Analysis

Python ile Facebook reklam verisi üzerinde yapılan keşifsel veri analizi. Günlük harcama ve ROMI trendleri, kampanya karşılaştırmaları, dağılım analizleri ve korelasyon görselleştirmeleri içerir.

---

## İçerik

- [Proje Hakkında](#proje-hakkında)
- [Kullanılan Kütüphaneler](#kullanılan-kütüphaneler)
- [Analiz Adımları](#analiz-adımları)
- [Kurulum](#kurulum)

---

## Proje Hakkında

Bu proje, `facebook_ads_data.csv` veri seti üzerinde Python ile yapılan bir veri analizi çalışmasıdır. Amaç; reklam harcamaları, dönüşüm değerleri ve ROMI (Return on Marketing Investment) metriklerini zaman ve kampanya bazında incelemektir.

**ROMI formülü:**
```
ROMI = (total_value - total_spend) / total_spend
```

---

## Kullanılan Kütüphaneler

| Kütüphane | Amaç |
|---|---|
| `pandas` | Veri okuma, gruplama, tarih dönüşümü |
| `matplotlib` | Zaman serisi ve bar grafikleri |
| `seaborn` | Box plot, histogram, ısı haritası, regresyon grafiği |

---

## Analiz Adımları

### 1. Zaman Serisi Analizi (2021)

Veri `ad_date` sütununa göre günlük olarak gruplandı. 2021 yılı için günlük toplam harcama ve ortalama ROMI hesaplandı.

Ham veri gürültülü olduğundan `rolling(10).mean()` ile 10 günlük hareketli ortalama uygulandı. Bu sayede kısa vadeli dalgalanmalar yerine genel trend okunabilir hale geldi.

### 2. Kampanya Karşılaştırması

Veriler `campaign_name` sütununa göre gruplandı. Her kampanya için toplam harcama ve genel ROMI hesaplanarak bar grafikleriyle görselleştirildi.

Bu adım, bütçenin hangi kampanyaya gittiğini ve hangi kampanyanın yatırım getirisinin daha yüksek olduğunu doğrudan karşılaştırma imkânı sunar.

### 3. Dağılım Analizi

**Box plot** ile her kampanyada günlük ROMI'nin dağılımı incelendi. Medyan değerleri, aykırı noktalar ve çeyrekler arası aralık kampanya bazında karşılaştırıldı.

**Histogram** ile tüm veri setindeki ROMI dağılımı görselleştirildi. KDE eğrisi eklenerek dağılımın şekli daha net okundu.

### 4. Korelasyon Isı Haritası

Tüm sayısal değişkenler arasındaki korelasyon `df.corr()` ile hesaplanıp ısı haritası olarak görselleştirildi.

`total_spend` ve `total_value` arasında güçlü pozitif bir korelasyon gözlemlendi. Bu ilişki `lmplot()` ile doğrusal regresyon grafiğiyle de doğrulandı.

---

## Kurulum

```bash
pip install pandas matplotlib seaborn
```

Notebook'u çalıştırmak için `facebook_ads_data.csv` dosyasını proje dizinine koyun ve `Blok4_Odev6.ipynb` dosyasını açın.
