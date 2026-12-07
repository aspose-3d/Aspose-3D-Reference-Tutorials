---
date: 2026-12-06
description: تعلم كيفية إنشاء كرة ثلاثية الأبعاد وتصدير ملف OBJ باستخدام Aspose.3D،
  المكتبة الرائدة بلغة Java 3D لتحويل النماذج ثلاثية الأبعاد.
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
linktitle: 'إنشاء كرة ثلاثية الأبعاد: تصدير OBJ باستخدام Aspose.3D'
og_description: إنشاء كرة ثلاثية الأبعاد وتصديرها كـ OBJ باستخدام Aspose.3D. يوضح
  هذا الدليل خطوة بخطوة إضافة كرة، ضبط نصف القطر، وحفظ النموذج بصيغة OBJ.
og_image_alt: 'Guide: create 3d sphere and export OBJ using Aspose.3D'
og_title: كيفية إنشاء كرة ثلاثية الأبعاد – تصدير OBJ باستخدام Aspose.3D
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
title: كيفية إنشاء كرة ثلاثية الأبعاد – تصدير OBJ باستخدام Aspose.3D
url: /ar/java/3d-objects-and-scenes/modify-sphere-radius/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# إنشاء كرة ثلاثية الأبعاد وتصديرها إلى OBJ

## مقدمة

في هذا الدرس ستتعلم كيفية **إنشاء كرة ثلاثية الأبعاد**، تعديل نصف قطرها، ثم **حفظها كملف OBJ** باستخدام مكتبة Aspose.3D Java. سنستعرض كل سطر من الشيفرة، نشرح لماذا كل خطوة مهمة، ونقدم لك نصائح عملية لتتمكن من دمج هذا التدفق في الألعاب، أدوات CAD، أو التصورات العلمية بثقة.

## إجابات سريعة
- **ما هو الهدف الرئيسي من هذا الدرس؟** لإظهار كيفية إنشاء كرة ثلاثية الأبعاد، تعديل حجمها، وتصدير النموذج كملف OBJ باستخدام Java.  
- **أي مكتبة توفر وظائف الـ 3D؟** Aspose.3D، دليل **مكتبة java 3d** كامل المميزات.  
- **كيف يمكنني تغيير حجم الكرة؟** استدعِ `sphere.setRadius(double)` على كائن `Sphere`.  
- **هل يمكنني كتابة ملف OBJ مباشرةً من Java؟** نعم—استخدم `scene.save("file.obj", FileFormat.WAVEFRONTOBJ)`.  
- **هل أحتاج إلى ترخيص للإنتاج؟** الإصدار التجريبي المجاني يكفي للتطوير؛ الترخيص الدائم مطلوب للاستخدام التجاري.

## ما هو Aspose.3D لـ Java؟

Aspose.3D لـ Java هي **مكتبة java 3d** شاملة تمكّن المطورين من إنشاء، تعديل، وتحويل ملفات 3D دون الاعتماد على مكتبات خارجية. تدعم أكثر من **50 صيغة إدخال وإخراج**—بما في ذلك OBJ، FBX، STL، وGLTF—مما يسمح بدمج سلس في أي خط أنابيب ثلاثي الأبعاد.

## لماذا تحويل 3D إلى OBJ؟

تصدير إلى OBJ يمنحك تمثيلًا نصيًا بسيطًا للجيومتري يمكن قراءته من أي أداة 3D، مما يجعله مثاليًا للنمذجة السريعة، تبادل الأصول عبر المنصات، وتسهيل تصحيح بيانات الرؤوس. نظرًا لأن ملفات OBJ خفيفة الوزن وقابلة للقراءة البشرية، يمكنك فحصها أو تعديلها باستخدام محرر نصوص بسيط عند الحاجة.

## المتطلبات المسبقة

- معرفة أساسية ببرمجة Java.  
- مكتبة Aspose.3D مثبتة – قم بتنزيلها من [وثائق Aspose.3D لـ Java](https://reference.aspose.com/3d/java/).  
- JDK 8 أو أحدث مثبت على جهاز التطوير الخاص بك.

## استيراد الحزم

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Sphere;

import java.io.IOException;
```

## كيف تعدل نصف قطر الكرة في Java؟

تقوم بتعديل نصف القطر عن طريق استدعاء طريقة `setRadius` على كائن `Sphere`، ثم إعادة حفظ المشهد؛ هذا يحدث تحديثًا للجيومتري قبل التصدير. العملية لا تستغرق سوى بضع أسطر من الشيفرة وتعمل مع أي قيمة ذات دقة مزدوجة تقوم بتوفيرها.

`Sphere` هو بديل هندسي يمثل كرة في Aspose.3D.

حمّل كائن `Sphere`، استدعِ `setRadius` بالقيمة المطلوبة، ثم احفظ المشهد كملف OBJ—يمكن تنفيذ هذا التدفق بالكامل في خمس خطوات مختصرة. النهج يعمل مع أي نصف قطر رقمي ويضمن أن ملف OBJ المُصدّر يعكس الحجم الدقيق الذي تحدده.

### الخطوة 1: تهيئة المشهد

```java
// ExStart:WorkingWithSphereRadius

// initialize a scene
Scene scene = new Scene();
```

**Definition anchor:** فئة `Scene` هي الحاوية العليا في Aspose.3D التي تحتفظ بالجيومتري، الأضواء، والكاميرات لنموذج 3D. إنشاء `Scene` يمنحك مساحة عمل يمكنك فيها إضافة وتعديل الكائنات.

إنشاء `Scene` يمنحك حاوية لجميع الجيومتري، الأضواء، والكاميرات. هنا سنقوم **بإضافة الكرة إلى المشهد** لاحقًا.

### الخطوة 2: تهيئة كرة

```java
// initialize a Sphere
Sphere sphere = new Sphere();
```

**Definition anchor:** فئة `Sphere` تمثل بديلًا هندسيًا للكرة مع نصف قطر، مركز، ومادة قابلة للتكوين. بشكل افتراضي يبدأ بنصف قطر 1.0.

كائن `Sphere` يبدأ بنصف قطر افتراضي قدره 1.0. فكر فيه كقماش فارغ للشكل الذي تريد تصديره.

### الخطوة 3: تعيين نصف القطر المطلوب

**Definition anchor:** طريقة `setRadius(double)` تحدد نصف قطر الكرة بنفس الوحدات المستخدمة في المشهد.  

```java
// set radius
sphere.setRadius(10);
```

هنا نكتب شيفرة **write obj file java**‑style التي تحدد نصف القطر الدقيق. استبدل `10` بأي قيمة `double` تتناسب مع متطلبات التصميم الخاصة بك.

### الخطوة 4: إضافة الكرة إلى المشهد

```java
// add sphere to the scene
scene.getRootNode().createChildNode(sphere);
```

هذا السطر **adds sphere to scene** بإنشاء عقدة فرعية تحت العقدة الجذرية. هذه هي اللحظة التي يصبح فيها الجيومتري جزءًا من رسم المشهد.

### الخطوة 5: تصدير النموذج كـ OBJ

```java
// save scene
scene.save("sphere.obj", FileFormat.WAVEFRONTOBJ);
```

**Definition anchor:** طريقة `save(String, FileFormat)` تكتب المشهد بالكامل إلى ملف بالصيغ المحددة.  

طريقة `save(String, FileFormat)` تكتب المشهد بالكامل إلى الملف المحدد باستخدام الصيغة المختارة، مثل OBJ. استدعاء `scene.save` **exports obj file java**‑style، فعليًا **save scene as obj**. يمكن فتح الملف `sphere.obj` الناتج في أي عارض 3D قياسي.

## المشكلات الشائعة والحلول

| المشكلة | الحل |
|-------|----------|
| **الكرة تظهر صغيرة جدًا في العارض** | تحقق من ضبط قيمة نصف القطر بشكل صحيح؛ تذكر أن الوحدات عشوائية ما لم تقم بتطبيق تحويل مقياس. |
| **ملف OBJ المُصدّر لا يحتوي على مادة** | Aspose.3D يكتب الجيومتري فقط؛ أضف مادة للكرة إذا كنت بحاجة إلى قوام (`sphere.setMaterial(...)`). |
| **استثناء الترخيص أثناء التشغيل** | تأكد من تحميل ملف ترخيص مؤقت أو دائم قبل إنشاء `Scene`. |

## الأسئلة المتكررة

**س: أين يمكنني العثور على الوثائق الخاصة بـ Aspose.3D لـ Java؟**  
ج: يمكنك الرجوع إلى [وثائق Aspose.3D لـ Java](https://reference.aspose.com/3d/java/) للحصول على إرشادات شاملة.

**س: كيف يمكنني تنزيل Aspose.3D لـ Java؟**  
ج: قم بتنزيل المكتبة من صفحة الإصدارات: [Download Aspose.3D for Java](https://releases.aspose.com/3d/java/).

**س: هل هناك نسخة تجريبية مجانية متاحة لـ Aspose.3D لـ Java؟**  
ج: نعم، استكشف الميزات باستخدام نسخة تجريبية مجانية عبر زيارة [Aspose.3D Free Trial](https://releases.aspose.com/).

**س: أين يمكنني الحصول على الدعم لـ Aspose.3D لـ Java؟**  
ج: انضم إلى مجتمع Aspose عبر [Aspose.3D Support Forum](https://forum.aspose.com/c/3d/18) للحصول على المساعدة والنقاشات.

**س: كيف يمكنني الحصول على ترخيص مؤقت لـ Aspose.3D؟**  
ج: احصل على ترخيص مؤقت بزيارة [Temporary License](https://purchase.aspose.com/temporary-license/).

**س: هل يمكنني استخدام هذا الشيفرة مع صيغ 3D أخرى مثل STL؟**  
ج: بالتأكيد – فقط غيّر قيمة تعداد `FileFormat` عند استدعاء `scene.save`، مثلًا `FileFormat.STL`.

**آخر تحديث:** 2026-12-06  
**تم الاختبار مع:** Aspose.3D for Java 24.11  
**المؤلف:** Aspose

## دروس ذات صلة

- [كيفية تعيين القواعد على الكائنات ثلاثية الأبعاد في Java باستخدام Aspose.3D Java API](/3d/java/geometry/set-up-normals-on-3d-objects/)
- [كيفية تضمين نسيج في FBX باستخدام Java – تطبيق المواد على الكائنات ثلاثية الأبعاد باستخدام Aspose.3D](/3d/java/geometry/apply-materials-to-3d-objects/)
- [كيفية تغيير اتجاه السطح وتصدير OBJ في Java](/3d/java/3d-scenes-and-models/change-plane-orientation/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}