---
date: 2026-12-23
description: Aspose temporary license'ı kullanarak Java'da 3D offset cylinders oluşturmayı,
  child nodes eklemeyi ve modeli OBJ olarak dışa aktarmayı öğrenin.
images:
- /java/cylinders/creating-cylinders-with-offset-top/og-image.png
keywords:
- aspose temporary license
- aspose 3d java
- offset cylinder java
- export obj java
- 3d scene generation
lastmod: 2026-12-23
linktitle: Java'da Aspose temporary license ile offset cylinders oluşturun
og_description: Aspose temporary license'ın Java'da Aspose.3D ile offset‑top cylinders
  oluşturmanıza, child nodes eklemenize ve sahneyi değerlendirme amacıyla OBJ formatına
  dışa aktarmanıza nasıl olanak sağladığını keşfedin.
og_image_alt: 'Developer guide: Java code to create a cylinder with offset top and
  export OBJ using Aspose.3D'
og_title: Java'da Aspose temporary license ile offset cylinders oluşturun
schemas:
- author: Aspose
  dateModified: '2026-12-23'
  description: Learn how to use an Aspose temporary license to generate 3D offset
    cylinders in Java, add child nodes, and export the model as OBJ.
  headline: Create offset cylinders in Java with an Aspose temporary license
  type: TechArticle
- description: Learn how to use an Aspose temporary license to generate 3D offset
    cylinders in Java, add child nodes, and export the model as OBJ.
  name: Create offset cylinders in Java with an Aspose temporary license
  steps:
  - name: Create a Java 3D scene
    text: '`Scene` is the top‑level container that holds all nodes, meshes, lights,
      and cameras in a 3‑D environment.'
  - name: Initialize cylinder with offset top
    text: '`Cylinder` represents a cylindrical mesh and provides properties such as
      radius, height, and offset.'
  - name: Add child node Java – attach the first cylinder
    text: '`Node` is an element in the scene graph that can hold geometry and transformations.'
  - name: Java export OBJ – save the scene as OBJ
    text: '`FileFormat` enumerates the supported export formats such as OBJ, STL,
      and FBX.'
  type: HowTo
- questions:
  - answer: Yes, it works seamlessly with Eclipse, IntelliJ IDEA, NetBeans, and other
      IDEs.
    question: Is Aspose.3D compatible with different Java IDEs?
  - answer: Absolutely! Use the `Material` class to assign textures and surface properties.
    question: Can I apply textures to the created 3D objects?
  - answer: Various licensing models are available; you can explore them **[Aspose
      purchase page](https://purchase.aspose.com/buy)**.
    question: Are there licensing options for Aspose.3D?
  - answer: Join the **[Aspose.3D community forum](https://forum.aspose.com/c/3d/18)**
      for support and discussion.
    question: How can I get help or share experiences?
  - answer: Yes, an **aspose temporary license** can be obtained for evaluation **[temporary
      license request page](https://purchase.aspose.com/temporary-license/)**.
    question: Is a temporary license available for testing?
  type: FAQPage
second_title: Aspose.3D Java API
tags:
- generate 3d
- aspose.3d
- java cylinder offset
title: Java'da Aspose temporary license ile offset cylinders oluşturun
url: /tr/java/cylinders/creating-cylinders-with-offset-top/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java'da Aspose geçici lisansı ile ofset silindirler oluşturma

## Giriş

Eğer Java tabanlı bir 3D sahnede özel bir ofset üst ile **silindir oluşturma** nesneleri oluşturmak istiyorsanız, Aspose.3D süreci basitleştirir. Bu öğreticide sahneyi kurmaktan son modeli OBJ dosyası olarak dışa aktarmaya kadar her adımı adım adım göstereceğiz— böylece ofset‑üst silindirleri uygulamalarınıza güvenle entegre edebilirsiniz. Kılavuzun sonunda **aspose temporary license**'ın bu özellikleri tam bir satın alma olmadan değerlendirmenizi nasıl sağladığını da anlayacaksınız.

## Hızlı cevaplar
- **Hangi kütüphane kullanılıyor?** Aspose.3D for Java  
- **Bir silindirin üstünü ofsetleyebilir miyim?** Yes, via `setOffsetTop`  
- **Java'da bir child node nasıl eklenir?** Call `createChildNode` on the root node  
- **Hangi formata dışa aktarabilirim?** Wavefront OBJ (`export obj file`)  
- **Test için lisansa ihtiyacım var mı?** An **aspose temporary license** is available for evaluation  

## Aspose geçici lisansı nedir?

Bir Aspose geçici lisansı, Aspose.3D for Java'nın tam özellik setini sınırlı bir süre için (genellikle 30 gün) açan ücretsiz bir değerlendirme anahtarıdır ve tüm değerlendirme filigranlarını kaldırır. Herhangi bir JVM uyumlu ortamda kullanılabilir, böylece tam bir lisans satın almadan geliştirme ve test sırasında üretim‑hazır 3D dosyaları oluşturabilirsiniz.

## Aspose.3D for Java neden kullanılmalı?

Aspose.3D for Java, düşük seviyeli mesh verilerini manipüle etme ihtiyacını ortadan kaldıran yüksek seviyeli bir API sağlar, **30+** dışa aktarım formatını destekler ve herhangi bir JVM üzerinde çalışır; bu da çapraz platform 3D üretimini hızlı ve güvenilir kılar. Kütüphane ayrıca yerleşik sahne‑grafik hiyerarşileri sunar, böylece altyapıdan çok geometriye odaklanabilirsiniz.

## Önkoşullar

- **Java Development Kit (JDK)** – uyumlu bir sürüm yüklü.  
- **Aspose.3D for Java library** – resmi siteden en son JAR'ı indirin **[Aspose.3D for Java download page](https://releases.aspose.com/3d/java/)**.  
- Tercih ettiğiniz bir IDE (Eclipse, IntelliJ IDEA, NetBeans, vb.).

## Paketleri içe aktar

İşte aşağıdaki importlar, bir silindir oluşturmak ve dışa aktarmak için gereken temel Aspose.3D sınıflarını getirir.

`Scene`, `Cylinder`, `Node` ve `FileFormat` gibi temel Aspose.3D sınıflarını 3‑D nesnelerle çalışmak için içe aktarın.  
```java
import com.aspose.threed.Cylinder;
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Vector3;


import java.io.IOException;
```

## Adım adım kılavuz

### Adım 1: Java 3D sahnesi oluşturma

`Scene`, 3‑D ortamda tüm düğümleri, mesh'leri, ışıkları ve kameraları tutan üst‑seviye konteynerdir.

`Scene`, tüm düğümleri, mesh'leri, ışıkları ve kameraları tutan kök konteyneri temsil eder.  
```java
// ExStart:1
// Create a scene
Scene scene = new Scene();
// ExEnd:1
```

### Adım 2: Ofset üst ile silindiri başlatma

`Cylinder`, bir silindirik mesh'i temsil eder ve yarıçap, yükseklik ve ofset gibi özellikler sunar.

`Cylinder`, yarıçap, yükseklik ve isteğe bağlı üst ofset özelliklerine sahip bir silindirik mesh tanımlar.  
```java
// ExStart:2
// Initialize cylinder
Cylinder cylinder1 = new Cylinder(2, 2, 10, 20, 1, false);
// Set OffsetTop
cylinder1.setOffsetTop(new Vector3(5, 3, 0));
// ExEnd:2
```

### Adım 3: Java’da child node ekle – ilk silindiri ekle

`Node`, sahne grafiğinde geometri ve dönüşümleri tutabilen bir öğedir.

`Node`, sahne grafiğinde geometri içerebilen ve çeviri, döndürme ya da ölçekleme gibi dönüşümleri uygulayabilen bir öğedir.  
```java
// ExStart:3
// Create ChildNode
scene.getRootNode().createChildNode(cylinder1).getTransform().setTranslation(10, 0, 0);
// ExEnd:3
```

### Adım 4: İkinci silindiri başlatma (ofset yok)

`Cylinder`, ofset olmadan da örneklenebilir ve standart düz kenarlı bir şekil oluşturur.

`Cylinder`, ofset olmadan da örneklenebilir ve standart düz kenarlı bir şekil oluşturur.  
```java
// ExStart:4
// Initialize second cylinder without customized OffsetTop
Cylinder cylinder2 = new Cylinder(2, 2, 10, 20, 1, false);
// ExEnd:4
```

### Adım 5: Java’da child node ekle – ikinci silindiri ekle

`Node`, yine geometriyi gruplandırmaya izin verir ve hiyerarşik sahne yapısını mümkün kılar.

`Node`, yine geometriyi gruplandırmaya izin verir ve hiyerarşik sahne yapısını mümkün kılar.  
```java
// ExStart:5
// Create ChildNode
scene.getRootNode().createChildNode(cylinder2);
// ExEnd:5
```

### Adım 6: Java OBJ dışa aktar – sahneyi OBJ olarak kaydet

`FileFormat`, OBJ, STL ve FBX gibi desteklenen dışa aktarım formatlarını listeler.

`FileFormat`, sahneleri kaydetmek için OBJ, STL ve FBX gibi desteklenen dışa aktarım formatlarını listeler.  
```java
// ExStart:6
// Save
scene.save("Your Document Directory" + "CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ);
// ExEnd:6
```

## Java'da 3D modeli nasıl oluşturur ve OBJ olarak dışa aktarırız

Scene'i oluşturduktan sonra `scene.save("path/CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ)` komutunu çağırın. Bu komut, tüm geometri, malzeme tanımları ve dönüşüm verilerini içeren tam bir Wavefront OBJ dosyası yazar. Geçerli bir Aspose geçici lisansı uygulandığı için dışa aktarılan dosyada değerlendirme filigranı bulunmaz ve doğrudan sonraki uygulamalarda veya ek işleme için kullanılabilir.

## Gerçek dünya kullanım örnekleri

- **Mimari görselleştirme:** Ofset‑üst silindirler, tavana doğru incelen sütunları modeller.  
- **Mekanik parçalar:** Üst yüzeyi kasıtlı olarak kaydırılmış pistonlar veya dişli muhafazaları oluşturun.  
- **Oyun varlıkları:** Anında çeşitli sütun şekilleri üretin, el yapımı mesh ihtiyacını azaltır.

## Yaygın sorunlar ve çözümler

| Sorun | Sebep | Çözüm |
|-------|--------|-----|
| **OBJ dosyası boş** | Scene doğru kaydedilmemiş veya yol hatalı. | Çıktı dizininin var olduğunu ve yazma izniniz olduğunu doğrulayın. |
| **Ofset uygulanmadı** | Eski bir Aspose.3D sürümü kullanılıyor. | `setOffsetTop` desteklenen en son kütüphaneye güncelleyin. |
| **Child node görünmüyor** | Dönüşüm uygulanmadı. | Child node oluşturduktan sonra `getTransform().setTranslation` çağırdığınızdan emin olun. |

## Sıkça sorulan sorular

**S: Aspose.3D farklı Java IDE'leriyle uyumlu mu?**  
C: Evet, Eclipse, IntelliJ IDEA, NetBeans ve diğer IDE'lerle sorunsuz çalışır.

**S: Oluşturulan 3D nesnelere doku uygulayabilir miyim?**  
C: Kesinlikle! Dokular ve yüzey özelliklerini atamak için `Material` sınıfını kullanın.

**S: Aspose.3D için lisans seçenekleri var mı?**  
C: Çeşitli lisans modelleri mevcuttur; **[Aspose satın alma sayfasını](https://purchase.aspose.com/buy)** inceleyebilirsiniz.

**S: Yardım nasıl alabilirim veya deneyimlerimi paylaşabilirim?**  
C: Destek ve tartışma için **[Aspose.3D topluluk forumuna](https://forum.aspose.com/c/3d/18)** katılın.

**S: Test için geçici bir lisans mevcut mu?**  
C: Evet, değerlendirme için **aspose temporary license** **[geçici lisans talep sayfasından](https://purchase.aspose.com/temporary-license/)** alınabilir.

---

**Son güncelleme:** 2026-12-23  
**Test edildiği sürüm:** Aspose.3D for Java 24.12 (latest)  
**Yazar:** Aspose

---

## İlgili öğreticiler

- [Aspose.3D for Java ile Silindir Modelleri Nasıl Oluşturulur](/3d/java/cylinders/)
- [Aspose.3D for Java kullanarak silindir fan şekli nasıl oluşturulur](/3d/java/cylinders/creating-fan-cylinders/)
- [Aspose.3D ile Java’da Child Node Oluşturma ve FBX Dışa Aktarma](/3d/java/geometry/build-node-hierarchies/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}