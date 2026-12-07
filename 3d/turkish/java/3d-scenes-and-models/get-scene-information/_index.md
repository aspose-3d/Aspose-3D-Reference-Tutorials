---
date: 2026-12-06
description: Aspose.3D kullanarak Java'da birimleri tanımlamayı ve bir sahneyi FBX
  olarak dışa aktarmayı öğrenin. Bu adım adım kılavuz, uygulama adının ayarlanması,
  ölçüm birimlerinin belirlenmesi ve 3D sahne bilgilerinin alınmasını gösterir.
images:
- /java/3d-scenes-and-models/get-scene-information/og-image.png
keywords:
- how to define units
- add custom metadata
- export scene to fbx
- how to export fbx
- export ascii fbx
lastmod: 2026-12-06
linktitle: Java'da FBX Kaydetme ve 3D Sahne Bilgilerini Alma
og_description: Aspose.3D ile Java'da birimleri tanımlamayı ve bir sahneyi FBX olarak
  dışa aktarmayı öğrenin. Kılavuz, uygulama adının ayarlanması, ölçüm birimlerinin
  belirlenmesi ve birkaç adımda 3D sahne bilgilerinin alınmasını kapsar.
og_image_alt: Guide showing how to define units and export a 3D scene to FBX using
  Aspose.3D Java
og_title: Java'da birimleri tanımlama ve sahneyi FBX olarak dışa aktarma
schemas:
- author: Aspose
  dateModified: '2026-12-06'
  description: Learn how to define units and export a scene to FBX in Java using Aspose.3D.
    This step‑by‑step guide shows setting the application name, measurement units,
    and retrieving 3D scene information.
  headline: How to define units and export scene to FBX in Java
  type: TechArticle
- description: Learn how to define units and export a scene to FBX in Java using Aspose.3D.
    This step‑by‑step guide shows setting the application name, measurement units,
    and retrieving 3D scene information.
  name: How to define units and export scene to FBX in Java
  steps:
  - name: initialize a 3D scene
    text: The `Scene` class is Aspose.3D's top‑level container that represents an
      entire 3D scene, including geometry, lights, cameras, and metadata. First, create
      an empty `Scene` object. This will be the container for all geometry, lights,
      cameras, and asset metadata.
  - name: define measurement units
    text: The unit system determines the real‑world scale of the scene; Aspose.3D
      lets you specify a unit name and a scale factor relative to meters. In this
      example we use an ancient Egyptian unit called “pole” with a custom scale factor.
      > **Tip:** Adjust `unitScaleFactor` to match the real‑world size of yo
  - name: export scene to FBX
    text: Now that the asset information is attached, we save the scene as an FBX
      file. The `FileFormat.FBX7500ASCII` option produces a human‑readable ASCII FBX,
      which is handy for debugging. > **Remember:** Replace `"Your Document Directory"`
      with an absolute path or a path relative to your project's working
  type: HowTo
- description: Frequently asked questions about defining units and exporting FBX with
    Aspose.3D for Java.
  name: Frequently asked questions
  questions:
  - answer: Replace `FileFormat.FBX7500ASCII` with `FileFormat.FBX7500` when calling
      `scene.save(...)`.
    question: How do I change the output format to binary FBX?
  - answer: Yes, use `scene.getUserData().add("Key", "Value")` to embed additional
      key‑value pairs.
    question: Can I add custom user‑defined metadata beyond the built‑in asset fields?
  - answer: It does. Simply change the `FileFormat` enum to `OBJ` or `GLTF2` as needed.
    question: Does Aspose.3D support other export formats like OBJ or GLTF?
  - answer: Aspose.3D for Java supports Java 8 and later.
    question: What version of Java is required?
  - answer: Absolutely. Load the file with `new Scene("input.fbx")`, modify `scene.getAssetInfo()`,
      then save.
    question: Is it possible to load an existing FBX, modify its asset info, and resave?
  type: FAQPage
second_title: Aspose.3D Java API
tags:
- export scene to fbx
- Aspose.3D
- Java 3D
- define units
- 3D asset metadata
title: Java'da birimleri tanımlama ve sahneyi FBX olarak dışa aktarma
url: /tr/java/3d-scenes-and-models/get-scene-information/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java'da birimleri tanımlama ve sahneyi FBX olarak dışa aktarma

## Giriş

Eğer **birimleri nasıl tanımlayacağınızı** ve **bir sahneyi FBX olarak dışa aktaracağınızı** net, uygulamalı bir rehber arıyorsanız ve 3D sahnelerinizden faydalı meta verileri çıkarmak istiyorsanız doğru yerdesiniz. Bu öğreticide **Aspose.3D for Java** kütüphanesini kullanarak her adımı adım adım göstereceğiz: bir sahne oluşturma, **uygulama adını ayarlama**, **ölçüm birimlerini tanımlama** ve nihayet **sahneyi FBX olarak dışa aktarma**. Sonunda, sonraki işlem hatları için ihtiyaç duyduğunuz varlık bilgilerini taşıyan kullanıma hazır bir FBX dosyanız olacak.

## Hızlı cevaplar
- **Birincil hedef nedir?** FBX içinde özel varlık bilgileri içeren bir sahneyi dışa aktarmak.  
- **Hangi kütüphane kullanılıyor?** Aspose.3D for Java.  
- **Lisans gerekli mi?** Geliştirme için ücretsiz deneme yeterlidir; üretim için ticari lisans gerekir.  
- **Ölçü birimlerini değiştirebilir miyim?** Evet – `setUnitName` ve `setUnitScaleFactor` kullanın.  
- **Çıktı nerede kaydedilir?** `scene.save(...)` içinde belirttiğiniz yola.  

## Önkoşullar

Başlamadan önce şunlara sahip olun:

- Java çekirdek sözdizimi konusunda sağlam bir anlayış.  
- **Aspose.3D for Java**'ı indirin ve projenize ekleyin (resmi [Aspose 3D indirme sayfası](https://releases.aspose.com/3d/java/) üzerinden alabilirsiniz).  
- Favori Java IDE'niz (IntelliJ IDEA, Eclipse, NetBeans vb.) düzgün şekilde yapılandırılmış.

## Paketleri içe aktar

Java kaynak dosyanızda, sahne işleme ve dosya‑formatı desteği sağlayan Aspose.3D sınıflarını içe aktarın.

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
```

> **Pro tip:** Gereksiz bağımlılıkları önlemek ve derleme sürelerini iyileştirmek için içe aktarma listesini minimal tutun.

## 3D sahne için birimler nasıl tanımlanır?

`AssetInfo` sahne‑seviyesi meta verileri (birimler, uygulama adı, özel kullanıcı verileri vb.) tutan nesnedir. Birimleri `scene.getAssetInfo().setUnitName("yourUnit")` ve `scene.getAssetInfo().setUnitScaleFactor(value)` çağırarak tanımlarsınız. Bu, Aspose.3D'e her geometri noktasının gerçek‑dünya ölçeğini bildirir ve ardından gelen uygulamaların modeli doğru yorumlamasını sağlar.

`AssetInfo` nesnesi birim adını ve ölçek faktörünü saklar ve sahnenin meta veri konteynerinin bir parçasıdır.

## FBX dosyası kaydetme süreci nedir?

Bir sahneyi FBX dosyası olarak kaydetmek için bir `Scene` oluşturur, istenen varlık meta verilerini ayarlarsınız, ölçüm birimini tanımlarsınız ve ardından `scene.save(path, FileFormat.FBX7500ASCII)` çağırırsınız. Bu sıralama geometriyi, materyalleri ve meta verileri okunabilir bir ASCII FBX dosyasına yazar; böylece araçlarla incelenebilir veya içe aktarılabilir.

### Adım 1: 3D sahneyi başlatma

`Scene` sınıfı Aspose.3D'in üst‑seviye konteyneridir ve tüm geometri, ışıklar, kameralar ve meta verileri temsil eder. İlk olarak boş bir `Scene` nesnesi oluşturun. Bu, tüm geometri, ışık, kamera ve varlık meta verileri için konteyner olacaktır.

```java
// ExStart:AddAssetInformationToScene
Scene scene = new Scene();
```

### Java'da uygulama adını nasıl ayarlarsınız

`AssetInfo` nesnesi sahne için uygulama adı, satıcı ve sürüm gibi meta verileri saklar. Özel meta veriler eklemek, dosyanın kaynağını aşağı akış araçlarının tanımasını sağlar. Dosyayı kaydetmeden önce **uygulama adını** (ve satıcıyı) **set** etmek için `AssetInfo` nesnesini kullanın.

```java
scene.getAssetInfo().setApplicationName("Egypt");
scene.getAssetInfo().setApplicationVendor("Manualdesk");
```

> **Neden önemli:** Birçok işlem hattı varlıkları kaynak uygulamaya göre filtreler veya etiketler; bu adım büyük projeler için hayati öneme sahiptir.

### Adım 3: ölçü birimlerini tanımlama

Birim sistemi sahnenin gerçek‑dünya ölçeğini belirler; Aspose.3D bir birim adı ve metreye göre bir ölçek faktörü belirtmenize izin verir. Bu örnekte “pole” adlı antik Mısır birimini özel bir ölçek faktörüyle kullanıyoruz.

```java
scene.getAssetInfo().setUnitName("pole");
scene.getAssetInfo().setUnitScaleFactor(0.6);
```

> **İpucu:** `unitScaleFactor` değerini modellerinizin gerçek‑dünya boyutuna göre ayarlayın; 1.0 seçilen birimle 1‑to‑1 eşleşmeyi temsil eder.

### Adım 4: sahneyi FBX olarak dışa aktarma

Varlık bilgileri eklendikten sonra sahneyi bir FBX dosyası olarak kaydediyoruz. `FileFormat.FBX7500ASCII` seçeneği insan tarafından okunabilir bir ASCII FBX üretir; bu, hata ayıklama için kullanışlıdır.

```java
String MyDir = "Your Document Directory";
MyDir = MyDir + "InformationToScene.fbx";
scene.save(MyDir, FileFormat.FBX7500ASCII);
System.out.println("\nAsset information added successfully to Scene.\nFile saved at " + MyDir);
// ExEnd:AddAssetInformationToScene
```

> **Unutmayın:** `"Your Document Directory"` ifadesini mutlak bir yol ya da projenizin çalışma dizinine göre bir göreceli yol ile değiştirin.

## Neden Aspose.3D ile sahneyi FBX olarak dışa aktarmalısınız?

Aspose.3D **50+ giriş ve çıkış formatını** destekler ve dosyanın tamamını belleğe yüklemeden çok sayfalı sahneleri işleyebilir; bu sayede dışa aktarılan dosya üzerinde tam kontrol (meta veri, birimler, geometri) elde edersiniz ve ağır bir 3D tasarım uygulamasına ihtiyaç duymazsınız. Bu, otomatik varlık üretimi, toplu işleme ve sunucu‑tarafı dönüşümlerini hızlı ve güvenilir kılar.

## Yaygın kullanım senaryoları

- **Oyun varlık hatları** – sürüm takibi için yaratıcı bilgilerini doğrudan FBX dosyalarına gömün.  
- **Mimari görselleştirme** – render motorlarına aktarırken ölçekleme hatalarını önlemek için proje‑özel birimleri saklayın.  
- **Otomatik raporlama** – aşağı akış analiz araçlarının okuyabileceği meta verilerle anlık FBX dosyaları oluşturun.  
- **Bulut tabanlı 3D hizmetleri** – GUI olmadan programatik olarak sahneler oluşturup dışa aktarın, SaaS platformları için mükemmel.

## Sorun giderme ve ipuçları

| Sorun | Çözüm |
|-------|----------|
| **Kaydetme sonrası dosya bulunamadı** | `MyDir`'nin mevcut bir klasöre işaret ettiğini ve uygulamanızın yazma izinlerine sahip olduğunu doğrulayın. |
| **Birmler dış araçta hatalı görünüyor** | `unitScaleFactor`'ı iki kez kontrol edin; bazı görüntüleyiciler temel birim olarak metre bekler. |
| **Varlık meta verileri eksik** | `scene.getAssetInfo()` **kaydetmeden önce** çağırdığınızdan emin olun; `save()` sonrası yapılan değişiklikler kalıcı olmaz. |
| **Büyük sahnelerde performans darboğazı** | Bellek kullanımını azaltmak için kaydetmeden önce `scene.optimize()` kullanın. |
| **ASCII FBX çok büyük** | `FileFormat.FBX7500` kullanarak ikili FBX'e geçin (SSS'ye bakın). |

## Sıkça sorulan sorular

**S: FBX'i ikili formata nasıl değiştiririm?**  
A: `scene.save(...)` çağırırken `FileFormat.FBX7500ASCII` yerine `FileFormat.FBX7500` kullanın.

**S: Yerleşik varlık alanlarının ötesinde özel kullanıcı‑tanımlı meta veri ekleyebilir miyim?**  
A: Evet, ek anahtar‑değer çiftlerini gömmek için `scene.getUserData().add("Key", "Value")` kullanın.

**S: Aspose.3D OBJ veya GLTF gibi diğer dışa aktarma formatlarını destekliyor mu?**  
A: Destekler. Gerektiğinde `FileFormat` enum'ını `OBJ` veya `GLTF2` olarak değiştirmeniz yeterlidir.

**S: Hangi Java sürümü gereklidir?**  
A: Aspose.3D for Java, Java 8 ve üzeri sürümleri destekler.

**S: Mevcut bir FBX dosyasını yükleyip varlık bilgilerini değiştirip tekrar kaydetmek mümkün mü?**  
A: Kesinlikle. Dosyayı `new Scene("input.fbx")` ile yükleyin, `scene.getAssetInfo()`'ı değiştirin ve ardından kaydedin.

---

**Son Güncelleme:** 2026-12-06  
**Test Edilen:** Aspose.3D for Java 24.11  
**Yazar:** Aspose

## İlgili öğreticiler

- [3D Dosya Boyutunu Azalt – Aspose.3D for Java ile Sahne Sıkıştırma](/3d/java/3d-scenes-and-models/compress-3d-scenes/)
- [Java'da vector3 rengini ayarlama: Diffuse Rengini Değiştir ve Aspose.3D kullanarak Java Sahnelerinde 3D Özellikleri Yönet](/3d/java/3d-scenes-and-models/managing-3d-properties-scenes/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}