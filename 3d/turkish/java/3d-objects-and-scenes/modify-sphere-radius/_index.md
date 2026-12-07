---
date: 2026-12-06
description: Aspose.3D kullanarak 3D küre oluşturmayı ve OBJ dosyası olarak dışa aktarmayı
  öğrenin, 3D modelleri dönüştürmek için lider Java 3D kütüphanesi.
images:
- /java/3d-objects-and-scenes/modify-sphere-radius/og-image.png
keywords:
- create 3d sphere
- convert 3d to obj
- how to export obj
- set sphere radius
- save 3d as obj
- write obj file
lastmod: 2026-12-06
linktitle: '3D küre oluştur: Aspose.3D ile OBJ dışa aktarımı'
og_description: Aspose.3D ile 3D küre oluşturun ve OBJ olarak dışa aktarın. Bu adım
  adım kılavuz, bir küre eklemeyi, yarıçapını ayarlamayı ve modeli OBJ formatında
  kaydetmeyi gösterir.
og_image_alt: 'Guide: create 3d sphere and export OBJ using Aspose.3D'
og_title: 3D küre nasıl oluşturulur – Aspose.3D ile OBJ dışa aktarımı
schemas:
- author: Aspose
  dateModified: '2026-12-06'
  description: Learn how to create 3d sphere and export OBJ file using Aspose.3D,
    the leading Java 3D library for converting 3D models.
  headline: 'Create 3d sphere: Export OBJ with Aspose.3D'
  type: TechArticle
- description: Learn how to create 3d sphere and export OBJ file using Aspose.3D,
    the leading Java 3D library for converting 3D models.
  name: 'Create 3d sphere: Export OBJ with Aspose.3D'
  steps:
  - name: Initialize a Scene
    text: '**Definition anchor:** The `Scene` class is Aspose.3D''s top‑level container
      that holds geometry, lights, and cameras for a 3D model. Creating a `Scene`
      gives you a workspace where you can add and manipulate objects. Creating a `Scene`
      gives you a container for all geometry, lights, and cameras. This'
  - name: Initialize a Sphere
    text: '**Definition anchor:** The `Sphere` class represents a geometric sphere
      primitive with a configurable radius, center, and material. By default it starts
      with a radius of 1.0. A `Sphere` object starts with a default radius of 1.0.
      Think of it as a blank canvas for the shape you want to export.'
  - name: Set the Desired Radius
    text: The `setRadius(double)` method updates the sphere’s size by assigning a
      new radius value in the same units used by the scene. Here we **write obj file
      java**‑style code that sets the exact radius. Replace `10` with any `double`
      value that matches your design requirements.
  - name: Add Sphere to the Scene
    text: This line **adds sphere to scene** by creating a child node under the root
      node. It’s the moment the geometry becomes part of the scene graph.
  - name: Export the Model as OBJ
    text: The `save(String, FileFormat)` method writes the entire scene to the specified
      file using the chosen format, such as OBJ. Calling `scene.save` **exports obj
      file java**‑style, effectively **save scene as obj**. The generated `sphere.obj`
      can be opened in any standard 3D viewer.
  type: HowTo
- questions:
  - answer: You can refer to the [Aspose.3D for Java documentation](https://reference.aspose.com/3d/java/)
      for comprehensive guidance.
    question: Where can I find the documentation for Aspose.3D for Java?
  - answer: 'Download the library from the releases page: [Download Aspose.3D for
      Java](https://releases.aspose.com/3d/java/).'
    question: How do I download Aspose.3D for Java?
  - answer: Yes, explore the features with a free trial by visiting [Aspose.3D Free
      Trial](https://releases.aspose.com/).
    question: Is there a free trial available for Aspose.3D for Java?
  - answer: Join the Aspose community at [Aspose.3D Support Forum](https://forum.aspose.com/c/3d/18)
      for assistance and discussions.
    question: Where can I get support for Aspose.3D for Java?
  - answer: Get a temporary license by visiting [Temporary License](https://purchase.aspose.com/temporary-license/).
    question: How can I obtain a temporary license for Aspose.3D?
  type: FAQPage
second_title: Aspose.3D Java API
tags:
- create 3d sphere
- export OBJ
- Aspose.3D
- java 3d
- 3d conversion
- modify sphere radius
title: 3D küre nasıl oluşturulur – Aspose.3D ile OBJ dışa aktarımı
url: /tr/java/3d-objects-and-scenes/modify-sphere-radius/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 3D küre oluşturma ve OBJ'ye dışa aktarma

## Giriş

Bu öğreticide **3d küre oluşturmayı**, yarıçapını ayarlamayı ve ardından Aspose.3D Java kütüphanesini kullanarak **3d'yi obj olarak kaydetmeyi** öğreneceksiniz. Kodun her satırını adım adım inceleyecek, her adımın neden önemli olduğunu açıklayacak ve bu iş akışını oyunlara, CAD araçlarına veya bilimsel görselleştirmelere güvenle entegre edebilmeniz için pratik ipuçları vereceğiz.

## Hızlı Yanıtlar
- **Bu öğreticinin ana hedefi nedir?** Java kullanarak 3d küre oluşturmayı, boyutunu değiştirmeyi ve modeli OBJ olarak dışa aktarmayı göstermek.  
- **Hangi kütüphane 3D işlevselliğini sağlar?** Aspose.3D, tam özellikli **java 3d library tutorial**.  
- **Küre boyutunu nasıl değiştiririm?** `Sphere` örneği üzerinde `sphere.setRadius(double)` metodunu çağırın.  
- **OBJ dosyasını doğrudan Java'dan yazabilir miyim?** Evet—`scene.save("file.obj", FileFormat.WAVEFRONTOBJ)` kullanın.  
- **Üretim için lisansa ihtiyacım var mı?** Geliştirme için ücretsiz deneme yeterlidir; ticari kullanım için kalıcı lisans gereklidir.

## Aspose.3D for Java nedir?

Aspose.3D for Java, geliştiricilerin harici bağımlılıklar olmadan 3D dosyaları oluşturmasına, düzenlemesine ve dönüştürmesine olanak tanıyan kapsamlı bir **java 3d library**'dir. **50'den fazla giriş ve çıkış formatını** destekler—OBJ, FBX, STL ve GLTF dahil—ve herhangi bir 3‑D iş akışına sorunsuz entegrasyon sağlar.

## Neden 3D'yi OBJ'ye dönüştürmeliyiz?

OBJ'ye dışa aktarmak, herhangi bir 3D araç tarafından okunabilen evrensel olarak desteklenen, düz metin tabanlı bir geometri temsili sağlar; bu da hızlı prototipleme, platformlar arası varlık değişimi ve vertex verilerinin kolay hata ayıklaması için idealdir. OBJ dosyaları hafif ve insan tarafından okunabilir olduğundan, gerektiğinde basit bir metin düzenleyicisiyle inceleyebilir veya değiştirebilirsiniz.

## Önkoşullar

- Temel Java programlama bilgisi.  
- Aspose.3D kütüphanesi yüklü – [Aspose.3D for Java documentation](https://reference.aspose.com/3d/java/) adresinden indirin.  
- Geliştirme makinenizde JDK 8 veya daha yeni bir sürüm yüklü.

## Paketleri içe aktar

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Sphere;

import java.io.IOException;
```

## Java'da küre yarıçapını nasıl değiştiririz?

Yarıçapı, bir `Sphere` örneği üzerinde `setRadius` metodunu çağırarak ve ardından sahneyi yeniden kaydederek değiştirirsiniz; bu, dışa aktarmadan önce geometriyi günceller. İşlem sadece birkaç satır kod gerektirir ve sağladığınız herhangi bir çift hassasiyetli değer için çalışır.

`Sphere`, Aspose.3D içinde bir küreyi temsil eden geometrik bir ilkelerdir.

`Sphere` nesnesini yükleyin, istediğiniz değerle `setRadius` metodunu çağırın ve ardından sahneyi OBJ olarak kaydedin—bu tüm iş akışı beş kısa adımda gerçekleştirilebilir. Yaklaşım herhangi bir sayısal yarıçap için çalışır ve dışa aktarılan OBJ'nin belirttiğiniz tam boyutu yansıtmasını garanti eder.

### Adım 1: Bir sahne başlatma

```java
// ExStart:WorkingWithSphereRadius

// initialize a scene
Scene scene = new Scene();
```

**Definition anchor:** `Scene` sınıfı, bir 3D model için geometri, ışıklar ve kameraları tutan Aspose.3D'nin üst‑seviye kapsayıcısıdır. Bir `Scene` oluşturmak, nesneleri ekleyip manipüle edebileceğiniz bir çalışma alanı sağlar.

Bir `Scene` oluşturmak, tüm geometri, ışık ve kameralar için bir kapsayıcı sağlar. Bu, daha sonra **add sphere to scene** ifadesini kullanarak küre ekleyeceğimiz yerdir.

### Adım 2: Bir küre başlatma

```java
// initialize a Sphere
Sphere sphere = new Sphere();
```

**Definition anchor:** `Sphere` sınıfı, yapılandırılabilir bir yarıçap, merkez ve malzemeye sahip geometrik bir küre ilkesini temsil eder. Varsayılan olarak 1.0 yarıçapla başlar.

Bir `Sphere` nesnesi varsayılan olarak 1.0 yarıçapla başlar. Bunu dışa aktarmak istediğiniz şekil için boş bir tuval olarak düşünün.

### Adım 3: İstenen yarıçapı ayarlama

**Definition anchor:** `setRadius(double)` metodu, kürenin yarıçapını sahnede kullanılan aynı birimlerde ayarlar.  

```java
// set radius
sphere.setRadius(10);
```

Burada **write obj file java**‑stilinde kod yazarak tam yarıçapı ayarlıyoruz. `10` değerini, tasarım gereksinimlerinize uygun herhangi bir `double` değerle değiştirin.

### Adım 4: Küreyi sahneye ekleme

```java
// add sphere to the scene
scene.getRootNode().createChildNode(sphere);
```

Bu satır, kök düğüm altında bir alt düğüm oluşturarak **adds sphere to scene** işlemini gerçekleştirir. Geometrinin sahne grafiğinin bir parçası haline geldiği an budur.

### Adım 5: Modeli OBJ olarak dışa aktarma

```java
// save scene
scene.save("sphere.obj", FileFormat.WAVEFRONTOBJ);
```

**Definition anchor:** `save(String, FileFormat)` metodu, tüm sahneyi belirtilen formatta bir dosyaya yazar.  

`save(String, FileFormat)` metodu, tüm sahneyi OBJ gibi seçilen formatı kullanarak belirtilen dosyaya yazar. `scene.save` çağrısı **exports obj file java**‑stilinde çalışır ve etkili bir şekilde **save scene as obj** gerçekleştirir. Oluşturulan `sphere.obj` herhangi bir standart 3D görüntüleyicide açılabilir.

## Yaygın sorunlar ve çözümler

| Sorun | Çözüm |
|-------|----------|
| **Küre görüntüleyicide çok küçük görünüyor** | Yarıçap değerinin doğru ayarlandığını doğrulayın; bir ölçekleme dönüşümü uygulamadığınız sürece birimlerin keyfi olduğunu unutmayın. |
| **Dışa aktarılan OBJ'de malzeme yok** | Aspose.3D yalnızca geometri yazar; doku gerekiyorsa küreye bir malzeme ekleyin (`sphere.setMaterial(...)`). |
| **Çalışma zamanında lisans istisnası** | `Scene` oluşturulmadan önce geçici veya kalıcı bir lisans dosyasının yüklendiğinden emin olun. |

## Sıkça Sorulan Sorular

**S: Aspose.3D for Java dokümantasyonunu nereden bulabilirim?**  
C: Kapsamlı rehberlik için [Aspose.3D for Java documentation](https://reference.aspose.com/3d/java/) adresine bakabilirsiniz.

**S: Aspose.3D for Java'ı nasıl indirebilirim?**  
C: Kütüphaneyi sürüm sayfasından indirin: [Download Aspose.3D for Java](https://releases.aspose.com/3d/java/).

**S: Aspose.3D for Java için ücretsiz deneme mevcut mu?**  
C: Evet, [Aspose.3D Free Trial](https://releases.aspose.com/) adresini ziyaret ederek özellikleri ücretsiz deneme ile keşfedebilirsiniz.

**S: Aspose.3D for Java için destek nereden alabilirim?**  
C: Yardım ve tartışmalar için [Aspose.3D Support Forum](https://forum.aspose.com/c/3d/18) adresindeki Aspose topluluğuna katılın.

**S: Aspose.3D için geçici bir lisans nasıl alabilirim?**  
C: [Temporary License](https://purchase.aspose.com/temporary-license/) adresini ziyaret ederek geçici bir lisans edinin.

**S: Bu kodu STL gibi diğer 3D formatlarıyla kullanabilir miyim?**  
C: Kesinlikle – `scene.save` çağırırken `FileFormat` enumunu değiştirin, örneğin `FileFormat.STL`.

---

**Son Güncelleme:** 2026-12-06  
**Test Edilen Versiyon:** Aspose.3D for Java 24.11  
**Yazar:** Aspose

## İlgili öğreticiler

- [Java'da Aspose.3D Java API Kullanarak 3D Nesnelerde Normaller Nasıl Ayarlanır](/3d/java/geometry/set-up-normals-on-3d-objects/)
- [Java ile FBX'e Doku Gömme – Aspose.3D Kullanarak 3D Nesnelere Malzeme Uygulama](/3d/java/geometry/apply-materials-to-3d-objects/)
- [Java'da Düzlem Yönelimini Değiştirme ve OBJ'ye Dışa Aktarma](/3d/java/3d-scenes-and-models/change-plane-orientation/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}