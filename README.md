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
