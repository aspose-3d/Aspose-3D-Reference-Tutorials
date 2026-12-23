---
date: 2026-12-23
description: تعلم كيفية إنشاء keyframe animation في Java باستخدام Aspose.3D، إضافة
  خصائص animation، بناء keyframes باستخدام linear interpolation، وتصدير ملفات FBX
  المتحركة لـ Unity أو Blender.
images:
- /java/animations/add-animation-properties-to-scenes/og-image.png
keywords:
- create keyframe animation java
- linear interpolation 3d
- export animated fbx
- add animation properties
lastmod: 2026-12-23
linktitle: كيفية تحريك المشاهد ثلاثية الأبعاد في Java باستخدام Aspose.3D
og_description: 'إنشاء keyframe animation في Java باستخدام Aspose.3D: يوضح هذا الدليل
  خطوة بخطوة إضافة خصائص animation، بناء keyframes باستخدام linear interpolation،
  وتصدير ملف FBX متحرك بالكامل لـ Unity أو Blender.'
og_image_alt: Developer guide showing how to animate 3D scenes in Java with Aspose.3D
og_title: إنشاء keyframe animation في Java باستخدام مكتبة Aspose.3D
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
title: كيفية تحريك المشاهد ثلاثية الأبعاد في Java باستخدام Aspose.3D
url: /ar/java/animations/add-animation-properties-to-scenes/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية تحريك المشاهد ثلاثية الأبعاد في جافا باستخدام Aspose.3D

## مقدمة

في هذا الدرس ستتعلم **كيفية تحريك ثلاثي الأبعاد** للكائنات في تطبيق جافا باستخدام Aspose.3D. سنبدأ بإنشاء مشهد، بناء شبكة بسيطة، ربط خصائص الرسوم المتحركة، تعريف الإطارات المفتاحية باستخدام الاستيفاء الخطي، وأخيرًا تصدير النتيجة كملف FBX متحرك. في النهاية ستحصل على ملف FBX جاهز للاستخدام يعمل في Unity أو Blender أو أي عارض ثلاثي الأبعاد حديث.

## إجابات سريعة
- **ما المكتبة التي تشغل الرسوم المتحركة؟** Aspose.3D for Java، محرك ثلاثي الأبعاد مكتوب بالكامل بجافا.  
- **هل يمكنني تصدير النتيجة كملف FBX؟** نعم – العينة تحفظ ملف `FBX7500ASCII` يحتفظ بجميع الإطارات المفتاحية.  
- **هل أحتاج إلى ترخيص مدفوع لتجربة هذا؟** لا؛ الإصدار التجريبي المجاني يعمل للتطوير؛ يلزم ترخيص تجاري للاستخدام في الإنتاج.  
- **ما نسخة جافا المطلوبة؟** جافا 8 أو أحدث.  
- **هل الاستيفاء خطي أم منحني؟** كلاهما مدعومان؛ يمكنك اختيار `Interpolation.LINEAR` للحركة الخطية أو `Interpolation.BEZIER` للمنحنيات السلسة.

## ما هو الاستيفاء الخطي ثلاثي الأبعاد؟

الاستيفاء الخطي ثلاثي الأبعاد هو حساب القيم المتوسطة للتحويل بين إطاريّن مفتاحيين باستخدام صيغة خطية. في Aspose.3D تختار `Interpolation.LINEAR` عند إضافة إطار مفتاحي، وتقوم المحرك تلقائيًا بإنشاء حركة ثابتة السرعة بين الإطارات. يعمل ذلك بأخذ قيم التحويل البداية والنهاية وحساب نسبة بناءً على الوقت المنقضي، مما ينتج انتقالًا سلسًا ومتوقعًا مثاليًا للحركات البسيطة.

## لماذا إضافة خصائص الرسوم المتحركة إلى المشهد؟

إضافة خصائص الرسوم المتحركة تحول الهندسة الثابتة إلى محتوى ديناميكي يمكن إعادة استخدامه في الألعاب أو المحاكاة أو تصورات المنتجات. باستخدام Aspose.3D يمكنك تحريك العديد من العقد بشكل مستقل، تصدير ملفات FBX متحركة بالكامل، والحفاظ على سير العمل بالكامل في جافا دون الحاجة إلى DLLs أصلية.

## لماذا استخدام Aspose.3D للرسوم المتحركة؟

يدعم Aspose.3D **12+** تنسيقات تصدير — بما في ذلك FBX و OBJ و 3MF و STL و GLTF — بحيث يمكنك استهداف أي خط أنابيب. تعمل المكتبة على JVM فقط، مما يلغي الاعتماد على المكتبات الأصلية. كما توفر ثلاثة أوضاع استيفاء (BEZIER، LINEAR، STEP) وواجهة برمجة تطبيقات كاملة لمخطط المشهد تتيح لك التعامل مع العقد، الشبكات، المواد، والرسوم المتحركة من خلال نموذج كائن موحد.

## المتطلبات المسبقة

- معرفة أساسية ببرمجة جافا.  
- Aspose.3D for Java مثبت – قم بتنزيله من [release page](https://releases.aspose.com/3d/java/).  
- إعداد Maven أو Gradle لتجميع مشروع العينة.  

## استيراد الحزم

في ملف مصدر جافا الخاص بك، استورد مساحات الأسماء الأساسية لـ Aspose.3D والفئة المساعدة `Common` التي تبني شبكة مكعب بسيطة. توفر فئة `Common` طرقًا ثابتة لإنشاء هندسة أساسية مثل مكعب وحدة.

```java
import com.aspose.threed.*;
```

الآن بعد أن أصبحت مساحات الأسماء جاهزة، دعنا نبدأ في بناء المشهد.

## الخطوة 1: تهيئة المشهد

`Scene` هو الحاوية العليا في Aspose.3D التي تحتفظ بجميع العقد، الشبكات، الأضواء، وبيانات الرسوم المتحركة.  
فئة `Scene` هي الحاوية العليا في Aspose.3D التي تحتفظ بجميع العقد، الشبكات، الأضواء، وبيانات الرسوم المتحركة.

```java
// Initialize scene object
Scene scene = new Scene();
```

## الخطوة 2: إنشاء شبكة باستخدام مُنشئ المضلع

`Mesh` يمثل مجموعة من الرؤوس، الوجوه، والاتجاهات التي تُعرّف كائنًا ثلاثي الأبعاد.  
فئة `Mesh` تمثل مجموعة من الرؤوس، الوجوه، والاتجاهات التي تُعرّف كائنًا ثلاثي الأبعاد.

```java
Mesh mesh = new Mesh();
```

## الخطوة 3: إنشاء عقدة مكعب مع إزاحة

`Node` هو عنصر في مخطط المشهد يمكنه احتواء شبكة وخصائص التحويل الخاصة بها (الإزاحة، الدوران، المقياس).  
`Node` هو عنصر في مخطط المشهد يمكنه حمل شبكة وخصائص التحويل (الإزاحة، الدوران، المقياس). هنا نرفق شبكة المكعب إلى عقدة جديدة ونضعها في الأصل.

```java
// Each cube node has its own translation
Node cube1 = scene.getRootNode().createChildNode("cube1", mesh);
```

## الخطوة 4: العثور على خاصية الإزاحة

`AnimationBindPoint` يربط خاصية محددة — مثل الإزاحة — بمنحنى الرسوم المتحركة، مما يتيح للمحرك تعديل تلك الخاصية بمرور الوقت.  
**نقطة الربط** (bind point) تربط خاصية محددة — مثل الإزاحة — بمنحنى الرسوم المتحركة. من خلال تحديد نقطة ربط الإزاحة، يمكنك تمكين المحرك من تعديل موضع العقدة بمرور الوقت.

```java
// Find translation property on node's transform object
Property translation = cube1.getTransform().findProperty("Translation");
```

## الخطوة 5: إنشاء منحنى رسوم متحركة للمحور X

`AnimationCurve` يخزن سلسلة من الإطارات المفتاحية لمكوّن واحد (X أو Y أو Z). المنحنى أدناه يحدد ثلاثة إطارات مفتاحية عند 0 ث، 3 ث، و5 ث. الأولان يستخدمان BEZIER لتسهيل سلس، بينما الإطار المفتاحي الأخير يستخدم LINEAR لعرض الاستيفاء الخطي ثلاثي الأبعاد.  
منحنى الرسوم المتحركة يخزن سلسلة من الإطارات المفتاحية لمكوّن واحد (X أو Y أو Z). المنحنى أدناه يحدد ثلاثة إطارات مفتاحية عند 0 ث، 3 ث، و5 ث.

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

## الخطوة 6: تكرار للمكوّن Z

`AnimationCurve` يمكن أيضًا إنشاؤه للمحور Z لإضافة عمق إلى مسار الحركة. تحريك المحور Z يضيف عمقًا لحركة المكعب، مما يخلق مسارًا ثلاثي الأبعاد أكثر ديناميكية. نفس منطق نقطة الربط والمنحنى ينطبق، ولكن بقيم تحرك المكعب إلى الأمام وإلى الخلف.

```java
// Repeat the process for the Z component
KeyframeSequence kfsZ = new KeyframeSequence();
kfsZ.add(0, 10.0f, Interpolation.BEZIER);
kfsZ.add(3, -10.0f, Interpolation.BEZIER);
kfsZ.add(5, 0.0f, Interpolation.LINEAR);

// Bind the keyframe sequence to the Z channel of the same bind point
bp.bindKeyframeSequence("Z", kfsZ);
```

## كيفية تصدير FBX متحرك

استدعاء `scene.save(...)` مع `FileFormat.FBX7500ASCII` يكتب جميع منحنيات الرسوم المتحركة، نقاط الربط، والإطارات المفتاحية في حاوية FBX واحدة. `FileFormat` هو تعداد يحدد صيغ الإخراج المدعومة، بما في ذلك `FBX7500ASCII`. تأكد من وجود دليل الهدف وأن لديك صلاحية كتابة؛ وإلا سيطرح عملية الحفظ استثناءً.

```java
// Specify the directory for saving the 3D scene
String MyDir = "Your Document Directory";
MyDir = MyDir + "PropertyToDocument.fbx";

// Save 3D scene in the supported file formats
scene.save(MyDir, FileFormat.FBX7500ASCII);
```

يمكن فتح الملف المُنشأ في Blender أو Unity أو Autodesk Maya أو أي عارض يدعم صيغة FBX، مما يتيح لك معاينة الرسوم المتحركة فورًا.

## المشكلات الشائعة والحلول

| العَرَض | السبب المحتمل | الحل |
|---------|--------------|-----|
| لا توجد حركة مرئية | تم إضافة الإطارات المفتاحية إلى المكوّن الخطأ (مثلاً “Y” بدلاً من “X”) | تحقق من اسم المكوّن في `bindKeyframeSequence`. |
| القفزات في الرسوم المتحركة | خلط BEZIER و LINEAR بشكل غير صحيح | حافظ على استيفاء متسق لحركة أكثر سلاسة، أو اضبط المماس يدويًا. |
| عدم حفظ الملف | مسار الدليل غير صالح | تأكد من أن `MyDir` يشير إلى مجلد قابل للكتابة وموجود وينتهي بـ `.fbx`. |

### نصيحة احترافية
عند العمل مع مشاهد كبيرة، فعّل `scene.setLazyLoading(true)` للحفاظ على انخفاض استهلاك الذاكرة. هذا الخيار يحمل الهندسة عند الطلب بدلاً من إبقاء النموذج بالكامل في الذاكرة.

## الأسئلة المتكررة

**س: هل يمكنني استخدام Aspose.3D للمشاريع التجارية؟**  
ج: نعم. اشترِ ترخيصًا تجاريًا من [Aspose purchase page](https://purchase.aspose.com/buy).

**س: هل يتوفر نسخة تجريبية مجانية؟**  
ج: بالتأكيد. قم بتنزيل نسخة تجريبية من [Aspose releases page](https://releases.aspose.com/).

**س: أين يمكنني الحصول على الدعم؟**  
ج: انضم إلى المجتمع في [Aspose.3D Forum](https://forum.aspose.com/c/3d/18) للحصول على مساعدة من الموظفين ومطوريين آخرين.

**س: كيف أحصل على ترخيص تقييم مؤقت؟**  
ج: اطلب [temporary license](https://purchase.aspose.com/temporary-license/) لإزالة قيود وقت التشغيل أثناء الاختبار.

**س: هل هناك المزيد من الدروس؟**  
ج: نعم — استكشف كامل [Aspose.3D documentation](https://reference.aspose.com/3d/java/) للسيناريوهات المتقدمة مثل الرسوم المتحركة الهيكلية، الأهداف المتغيرة، والظلال المخصصة.

## الخلاصة

أنت الآن تعرف **كيفية تحريك ثلاثي الأبعاد** للكائنات في جافا باستخدام Aspose.3D: إنشاء مشهد، ربط خصائص الإزاحة، تعريف تسلسلات الإطارات المفتاحية بالاستيفاء الخطي، وتصدير ملف FBX متحرك. جرّب الدوران، التحجيم، أو عدة عقد لبناء رسوم متحركة أغنى للألعاب أو المحاكاة أو تصورات المنتجات. تذكر قياس الأداء عند التعامل مع مئات الإطارات المفتاحية؛ يمكن لـ Aspose.3D معالجة ملفات تصل إلى 500 ألف رأس و10 آلاف إطار مفتاحي مع الحفاظ على أقل من 2 جيجابايت من الذاكرة على جهاز تطوير عادي.

---

**آخر تحديث:** 2026-12-23  
**تم الاختبار مع:** Aspose.3D for Java 24.12 (latest)  
**المؤلف:** Aspose

## الدروس ذات الصلة

- [إنشاء ملف FBX باستخدام Aspose.3D لجافا – درس رسومات ثلاثية الأبعاد](/3d/java/load-and-save/create-empty-3d-document/)
- [حفظ المشاهد ثلاثية الأبعاد في جافا باستخدام Aspose.3D – تحويل ملفات 3D بكفاءة](/3d/java/load-and-save/save-3d-scenes/)
- [تصدير نموذج إلى FBX باستخدام الكواتيرنيونات في جافا باستخدام Aspose.3D](/3d/java/geometry/transform-3d-nodes-with-quaternions/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}