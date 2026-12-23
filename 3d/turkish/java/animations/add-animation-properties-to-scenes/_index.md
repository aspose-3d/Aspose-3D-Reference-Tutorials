---
date: 2026-12-23
description: Aspose.3D ile Java'da keyframe animation oluşturmayı, animation özelliklerini
  eklemeyi, linear interpolation kullanarak keyframe'ler oluşturmayı ve Unity veya
  Blender için animated FBX dosyalarını dışa aktarmayı öğrenin.
images:
- /java/animations/add-animation-properties-to-scenes/og-image.png
keywords:
- create keyframe animation java
- linear interpolation 3d
- export animated fbx
- add animation properties
lastmod: 2026-12-23
linktitle: Java ile Aspose.3D kullanarak 3D sahneleri nasıl canlandırılır
og_description: 'Aspose.3D ile Java''da keyframe animation: bu adım adım kılavuz,
  animation özelliklerini eklemeyi, linear interpolation kullanarak keyframe''ler
  oluşturmayı ve Unity veya Blender için tam olarak animated FBX dosyasını dışa aktarmayı
  gösterir.'
og_image_alt: Developer guide showing how to animate 3D scenes in Java with Aspose.3D
og_title: Java ile Aspose.3D kütüphanesini kullanarak keyframe animation oluşturma
schemas:
- author: Aspose
  dateModified: '2026-12-23'
  description: Learn how to animate 3D scenes in Java using Aspose.3D, add animation
    properties, create keyframes, and export animated FBX files with linear interpolation
    3d techniques.
  headline: How to animate 3D scenes in Java with Aspose.3D
  type: TechArticle
- questions:
  - answer: Yes. Purchase a commercial license on the [Aspose purchase page](https://purchase.aspose.com/buy).
    question: Can I use Aspose.3D for commercial projects?
  - answer: Absolutely. Download a trial from the [Aspose releases page](https://releases.aspose.com/).
    question: Is a free trial available?
  - answer: Join the community at the [Aspose.3D Forum](https://forum.aspose.com/c/3d/18)
      for help from staff and other developers.
    question: Where can I get support?
  - answer: Request a [temporary license](https://purchase.aspose.com/temporary-license/)
      to remove runtime restrictions during testing.
    question: How do I obtain a temporary evaluation license?
  - answer: Yes—explore the full [Aspose.3D documentation](https://reference.aspose.com/3d/java/)
      for advanced scenarios such as skeletal animation, morph targets, and custom
      shaders.
    question: Are there more tutorials?
  type: FAQPage
second_title: Aspose.3D Java API
tags:
- animate 3d java
- Aspose.3D
- linear interpolation
- FBX export
- Java animation tutorial
title: Java ile Aspose.3D kullanarak 3D sahneleri nasıl canlandırılır
url: /tr/java/animations/add-animation-properties-to-scenes/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java ile Aspose.3D'de 3D sahneleri nasıl canlandırılır

## Giriş

Bu öğreticide, Aspose.3D kullanarak bir Java uygulamasında **3D nesneleri nasıl canlandırılır** öğreneceksiniz. Bir sahne oluşturarak, basit bir ağ (mesh) inşa ederek, animasyon özelliklerini bağlayarak, doğrusal enterpolasyonlu anahtar kareler tanımlayarak ve sonunda sonucu animasyonlu bir FBX dosyası olarak dışa aktararak başlayacağız. Sonunda Unity, Blender veya herhangi bir modern 3D görüntüleyicide çalışan, kullanıma hazır bir FBX elde edeceksiniz.

## Hızlı cevaplar
- **Animasyonu hangi kütüphane güçlendirir?** Aspose.3D for Java, saf Java 3‑D motoru.  
- **Sonucu FBX olarak dışa aktarabilir miyim?** Evet – örnek, tüm anahtar kareleri koruyan bir `FBX7500ASCII` dosyası kaydeder.  
- **Bunu denemek için ücretli lisansa ihtiyacım var mı?** Geliştirme için ücretsiz deneme çalışır; üretim kullanımı için ticari lisans gereklidir.  
- **Hangi Java sürümü gereklidir?** Java 8 veya daha yeni.  
- **Enterpolasyon doğrusal mı yoksa spline mı?** İkisi de desteklenir; düz hat hareketi için `Interpolation.LINEAR`, pürüzsüz eğriler için `Interpolation.BEZIER` seçebilirsiniz.

## Doğrusal enterpolasyon 3D nedir?

Doğrusal enterpolasyon 3D, iki anahtar kare arasında doğrusal bir formül kullanarak ara dönüşüm değerlerini hesaplamaktır. Aspose.3D'de bir anahtar kare eklerken `Interpolation.LINEAR` seçersiniz ve motor, kareler arasında otomatik olarak sabit hızlı bir hareket üretir. Başlangıç ve bitiş dönüşüm değerlerini alıp geçen zamana göre bir oran hesaplayarak çalışır, bu da basit hareketler için sorunsuz, öngörülebilir bir geçiş sağlar.

## Bir sahneye animasyon özellikleri eklemek neden önemlidir?

Animasyon özellikleri eklemek, statik geometrileri oyunlar, simülasyonlar veya ürün görselleştirmeleri gibi dinamik içeriklere dönüştürür. Aspose.3D ile birçok düğümü bağımsız olarak canlandırabilir, tamamen animasyonlu FBX dosyaları dışa aktarabilir ve tüm iş akışını yerel DLL'lere ihtiyaç duymadan saf Java içinde tutabilirsiniz.

## Animasyon için Aspose.3D neden kullanılmalı?

Aspose.3D **12+** dışa aktarma formatını destekler—FBX, OBJ, 3MF, STL ve GLTF dahil—bu sayede herhangi bir pipeline hedeflenebilir. Kütüphane yalnızca JVM üzerinde çalışır, yerel bağımlılıkları ortadan kaldırır. Ayrıca üç enterpolasyon modu (BEZIER, LINEAR, STEP) ve düğümler, ağlar, materyaller ve animasyonları tek, tutarlı bir nesne modeli üzerinden yönetmenizi sağlayan tam bir sahne‑graf API'si sunar.

## Önkoşullar

- Java programlama temelleri.  
- Aspose.3D for Java yüklü – indirmek için [release page](https://releases.aspose.com/3d/java/) adresini ziyaret edin.  
- Örnek projeyi derlemek için Maven veya Gradle kurulmuş.  

## Paketleri içe aktar

Java kaynak dosyanızda, temel Aspose.3D ad alanlarını ve basit bir küp ağı (mesh) oluşturan yardımcı `Common` sınıfını içe aktarın. `Common` sınıfı, bir birim küp gibi temel geometriler üretmek için statik yöntemler sağlar.

```java
import com.aspose.threed.*;
```

Ad alanları hazır olduğuna göre, sahneyi oluşturmaya başlayalım.

## Adım 1: sahneyi başlat

`Scene`, tüm düğümleri, ağları, ışıkları ve animasyon verilerini tutan Aspose.3D'nin üst‑seviye konteyneridir.  
`Scene` sınıfı, tüm düğümleri, ağları, ışıkları ve animasyon verilerini tutan Aspose.3D'nin üst‑seviye konteyneridir.

```java
// Initialize scene object
Scene scene = new Scene();
```

## Adım 2: çokgen oluşturucu ile ağ (mesh) oluştur

`Mesh`, bir 3‑D nesneyi tanımlayan köşe, yüz ve normal koleksiyonunu temsil eder.  
`Mesh` sınıfı, bir 3‑D nesneyi tanımlayan köşe, yüz ve normal koleksiyonunu temsil eder.

```java
Mesh mesh = new Mesh();
```

## Adım 3: çeviri (translation) ile küp düğümü oluştur

`Node`, bir mesh ve onun dönüşüm özelliklerini (çeviri, döndürme, ölçek) içerebilen bir sahne‑graf öğesidir.  
`Node`, sahne grafinde bir mesh ve onun dönüşüm özelliklerini (çeviri, döndürme, ölçek) tutabilen bir öğedir. Burada küp ağını yeni bir düğüme ekliyor ve kök noktasına (origin) konumlandırıyoruz.

```java
// Each cube node has its own translation
Node cube1 = scene.getRootNode().createChildNode("cube1", mesh);
```

## Adım 4: çeviri (translation) özelliğini bul

`AnimationBindPoint`, çeviri gibi belirli bir özelliği bir animasyon eğrisine bağlar ve motorun bu özelliği zaman içinde değiştirmesini sağlar.  
**Bind noktası**, çeviri gibi belirli bir özelliği bir animasyon eğrisine bağlar. Çeviri bind noktasını bulduğunuzda, motorun düğümün konumunu zaman içinde değiştirmesini sağlarsınız.

```java
// Find translation property on node's transform object
Property translation = cube1.getTransform().findProperty("Translation");
```

## Adım 5: x ekseni için animasyon eğrisi oluştur

`AnimationCurve`, tek bir bileşen (X, Y veya Z) için bir dizi anahtar kare saklar. Aşağıdaki eğri, 0 s, 3 s ve 5 s zamanlarında üç anahtar kare tanımlar. İlk ikisi pürüzsüz geçiş için BEZIER kullanırken, son anahtar kare doğrusal enterpolasyonu göstermek için LINEAR kullanır.  
`AnimationCurve`, tek bir bileşen (X, Y veya Z) için bir dizi anahtar kare sakar.  
Aşağıdaki eğri, 0 s, 3 s ve 5 s zamanlarında üç anahtar kare tanımlar.

```java
// Create an animation node for the scene
AnimationNode animNode = new AnimationNode("TranslationAnimation");

// Create a bind point for the translation property on the cube's transform
BindPoint bp = animNode.createBindPoint(cube1.getTransform(), "Translation");

// Create the animation curve on the X component of the translation
KeyframeSequence kfsX = new KeyframeSequence();

// Add keyframes for X component
kfsX.add(0, 10.0f, Interpolation.BEZIER);
kfsX.add(3, 20.0f, Interpolation.BEZIER);
kfsX.add(5, 30.0f, Interpolation.LINEAR);

// Bind the keyframe sequence to the X channel of the bind point
bp.bindKeyframeSequence("X", kfsX);
```

## Adım 6: z bileşeni için tekrarlayın

`AnimationCurve`, hareket yoluna derinlik eklemek için Z ekseni için de oluşturulabilir. Z eksenini canlandırmak, küpün hareketine derinlik katarak daha dinamik bir 3‑D yol oluşturur. Aynı bind‑nokta ve eğri mantığı uygulanır, ancak küpü ileri ve geri hareket ettiren değerlerle.

```java
// Repeat the process for the Z component
KeyframeSequence kfsZ = new KeyframeSequence();
kfsZ.add(0, 10.0f, Interpolation.BEZIER);
kfsZ.add(3, -10.0f, Interpolation.BEZIER);
kfsZ.add(5, 0.0f, Interpolation.LINEAR);

// Bind the keyframe sequence to the Z channel of the same bind point
bp.bindKeyframeSequence("Z", kfsZ);
```

## Animasyonlu FBX nasıl dışa aktarılır

`scene.save(...)` metodunu `FileFormat.FBX7500ASCII` ile çağırmak, tüm animasyon eğrilerini, bind noktalarını ve anahtar kareleri tek bir FBX konteynerine yazar. `FileFormat`, `FBX7500ASCII` dahil desteklenen çıktı formatlarını tanımlayan bir enumdur. Hedef dizinin mevcut olduğundan ve yazma izniniz olduğundan emin olun; aksi takdirde kaydetme işlemi bir istisna fırlatır.

```java
// Specify the directory for saving the 3D scene
String MyDir = "Your Document Directory";
MyDir = MyDir + "PropertyToDocument.fbx";

// Save 3D scene in the supported file formats
scene.save(MyDir, FileFormat.FBX7500ASCII);
```

Oluşturulan dosya, Blender, Unity, Autodesk Maya veya FBX formatını destekleyen herhangi bir görüntüleyicide açılabilir ve animasyonu anında önizlemenizi sağlar.

## Yaygın sorunlar ve çözümler

| Belirti | Muhtemel neden | Çözüm |
|---------|----------------|-------|
| Hareket görünmüyor | Anahtar kareler yanlış bileşene eklendi (ör. “Y” yerine “X”) | `bindKeyframeSequence` içinde bileşen adını doğrulayın. |
| Animasyon atlıyor | BEZIER ve LINEAR karışımı hatalı | Daha akıcı hareket için enterpolasyonu tutarlı tutun veya teğetleri manuel ayarlayın. |
| Dosya kaydedilmedi | Geçersiz dizin yolu | `MyDir`'in mevcut, yazılabilir bir klasöre işaret ettiğinden ve `.fbx` ile bittiğinden emin olun. |

### Pro ipucu
Büyük sahnelerle çalışırken, bellek kullanımını düşük tutmak için `scene.setLazyLoading(true)` özelliğini etkinleştirin. Bu seçenek, tüm modeli RAM'de tutmak yerine geometrileri ihtiyaç duyulduğunda yükler.

## Sıkça sorulan sorular

**Q: Aspose.3D'yi ticari projelerde kullanabilir miyim?**  
A: Evet. Ticari lisansı [Aspose satın alma sayfasından](https://purchase.aspose.com/buy) satın alabilirsiniz.

**Q: Ücretsiz deneme mevcut mu?**  
A: Kesinlikle. [Aspose sürüm sayfasından](https://releases.aspose.com/) bir deneme sürümü indirebilirsiniz.

**Q: Destek nereden alınabilir?**  
A: Personelden ve diğer geliştiricilerden yardım almak için [Aspose.3D Forum](https://forum.aspose.com/c/3d/18) topluluğuna katılın.

**Q: Geçici değerlendirme lisansı nasıl alınır?**  
A: Test sırasında çalışma zamanı kısıtlamalarını kaldırmak için bir [geçici lisans](https://purchase.aspose.com/temporary-license/) isteyin.

**Q: Başka öğreticiler var mı?**  
A: Evet—iskelet animasyonu, morf hedefleri ve özel gölgelendiriciler gibi ileri senaryolar için tam [Aspose.3D belgelerini](https://reference.aspose.com/3d/java/) inceleyin.

## Sonuç

Artık Java'da Aspose.3D ile **3D nesneleri nasıl canlandırılır** biliyorsunuz: bir sahne oluşturun, çeviri özelliklerini bağlayın, doğrusal enterpolasyonlu anahtar kare dizileri tanımlayın ve animasyonlu bir FBX dosyası dışa aktarın. Oyunlar, simülasyonlar veya ürün görselleştirmeleri için daha zengin animasyonlar oluşturmak üzere döndürme, ölçekleme veya birden fazla düğümle deneyler yapın. Yüzlerce anahtar kareyle çalışırken performansı profillemeyi unutmayın; Aspose.3D, tipik bir geliştirme makinesinde 2 GB RAM altında 500 k köşe ve 10 k anahtar kare içeren dosyaları işleyebilir.

---

**Last Updated:** 2026-12-23  
**Tested With:** Aspose.3D for Java 24.12 (latest)  
**Author:** Aspose

## İlgili öğreticiler

- [Aspose.3D for Java ile FBX Dosyası Oluştur – 3D Grafik Öğreticisi](/3d/java/load-and-save/create-empty-3d-document/)
- [Aspose.3D ile Java'da 3D Sahneleri Kaydet – 3D Dosyalarını Verimli Dönüştür](/3d/java/load-and-save/save-3d-scenes/)
- [Aspose.3D kullanarak Java'da Kuaterniyonlarla Modeli FBX'e Dışa Aktar](/3d/java/geometry/transform-3d-nodes-with-quaternions/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}