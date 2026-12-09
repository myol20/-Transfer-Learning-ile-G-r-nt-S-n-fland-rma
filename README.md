| Görsel Dosyası | Gerçek Sınıf | Tahmin Edilen Sınıf | Güven Oranı | Sonuç |
| :--- | :--- | :--- | :--- | :--- |
| `test_elma_1.jpg` | `elma` | `elma` | %99,1 | DOĞRU |
| `test_muz_1.jpg` | `muz` | `muz` | %99,8 | DOĞRU |
| `test_portakal_1.jpg` | `portakal` | `portakal` | %91,7 | DOĞRU |
| `test_elma_2.jpg` | `elma` | `elma` | %99,4 | DOĞRU |
| `test_elma_zor.jpg` | `elma` | `elma` | %74,9 | DOĞRU |
| `test_portakal_zor.jpg` | `portakal` | `elma` | %62,2 | YANLIŞ |

# Transfer Learning ile Görüntü Sınıflandırma (Meyve Sınıflandırma Uygulaması)

Bu proje, **Transfer Learning** yaklaşımı ve **MobileNetV2** derin öğrenme mimarisi kullanılarak geliştirilmiş bir görüntü sınıflandırma uygulamasıdır. Çalışma Google Colab üzerinde (T4 GPU ile) yapılandırılmış, **elma**, **muz** ve **portakal** olmak üzere **3 farklı sınıf** için eğitilmiş ve eğitimde hiç görmediği örnekler üzerinde test edilmiştir.

---

## 1. Problemin Tanımı ve Ödev Kapsamı

Bu uygulamanın amacı, farklı meyve türlerine ait `224x224` boyutundaki RGB görüntüleri **3 sınıf** (`elma`, `muz`, `portakal`) altında otomatik olarak sınıflandırmaktır.

Çalışma kapsamında şu hedefler gerçekleştirilmiştir:
* En az 3 sınıf içeren bir görüntü veri seti hazırlamak ve eğitim/doğrulama/test olarak ayrıştırmak,
* Önceden eğitilmiş hazır bir görüntü modeli (`MobileNetV2`) kullanarak Transfer Learning uygulamak,
* Modeli eğitmek ve doğruluk/kayıp metrikleri ile eğitim sonucunu görselleştirmek,
* Modelin daha önce görmediği örnekler üzerinde en az 5 tahmin yapmak ve doğru/yanlış tahminleri incelemek,
* Elde edilen sonuçları, hata nedenlerini ve geliştirme önerilerini değerlendirmek.

---

## 2. Veri Seti ve Klasör Yapısı

Projede `elma`, `muz` ve `portakal` sınıflarından oluşan 3 sınıflı bir görüntü veri seti kullanılmıştır. Veri seti, modelin eğitim sırasında görmediği bağımsız test görsellerini de içerecek şekilde düzenlenmiştir:

* **Eğitim seti (`dataset/train`):** Her sınıf için 24 görsel (toplam 72 görsel).
* **Doğrulama seti (`dataset/val`):** Her sınıf için 8 görsel (toplam 24 görsel).
* **Test seti (`test_ornekleri`):** Eğitim ve doğrulama aşamalarında hiç kullanılmamış 6 görsel (`test_elma_1.jpg`, `test_muz_1.jpg`, `test_portakal_1.jpg`, `test_elma_2.jpg`, `test_elma_zor.jpg`, `test_portakal_zor.jpg`).

Klasör dizilimi:

```text
dataset/
 ├── train/
 │    ├── elma/
 │    ├── muz/
 │    └── portakal/
 └── val/
      ├── elma/
      ├── muz/
      └── portakal/
test_ornekleri/
 ├── test_elma_1.jpg
 ├── test_muz_1.jpg
 ├── test_portakal_1.jpg
 ├── test_elma_2.jpg
 ├── test_elma_zor.jpg
 └── test_portakal_zor.jpg****

| Değerlendirme Başlığı | Açıklama |
| :--- | :--- |
| **Seçilen Problem** | `elma`, `muz` ve `portakal` sınıflarından oluşan 3 sınıflı meyve görüntü sınıflandırma problemi. |
| **Kullanılan Veri Seti** | `train` (sınıf başı 24), `val` (sınıf başı 8) ve hiç görülmemiş `test_ornekleri` (6 görsel) klasörlerinden oluşan 3 sınıflı veri seti. |
| **Hazır Model** | ImageNet ağırlıklı `MobileNetV2` (`include_top=False`, dondurulmuş taban) ve üzerine `GlobalAveragePooling2D`, `Dropout(0.2)` ile `softmax` katmanı. |
| **Model Tercih Nedeni** | Hafif mimarisi, Colab'da hızlı eğitilmesi ve az veriyle transfer learning yaparken etkili özellik çıkarımı sunması. |
| **Başarı Sonucu** | 12 epoch sonunda `%98,61` eğitim ve `%95,83` doğrulama doğruluğu; test setinde `5/6` (`%83,3`) doğru tahmin. |
| **Hata Yapılan Örnek** | Yalnızca `test_portakal_zor.jpg` örneğinde (`%62,2` güvenle `elma` tahmini); kırmızıya kayan renk tonu ve sınırlı veri çeşitliliği nedeniyle. |
| **Geliştirme Önerileri** | Daha büyük ve gerçek fotoğraflı veri seti, üst katmanlarda `fine-tuning` ve `confusion matrix` ile detaylı hata analizi. |
