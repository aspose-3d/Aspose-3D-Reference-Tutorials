---
date: 2026-12-06
description: เรียนรู้วิธีกำหนดหน่วยและส่งออกซีนเป็น FBX ใน Java ด้วย Aspose.3D คู่มือขั้นตอนต่อขั้นตอนนี้แสดงการตั้งค่า
  application name, measurement units, และการดึงข้อมูล 3D scene information
images:
- /java/3d-scenes-and-models/get-scene-information/og-image.png
keywords:
- how to define units
- add custom metadata
- export scene to fbx
- how to export fbx
- export ascii fbx
lastmod: 2026-12-06
linktitle: วิธีบันทึก FBX และดึงข้อมูล 3D Scene Info ใน Java
og_description: เรียนรู้วิธีกำหนดหน่วยและส่งออกซีนเป็น FBX ใน Java ด้วย Aspose.3D
  คู่มือครอบคลุมการตั้งค่า application name, measurement units, และการดึงข้อมูล 3D
  scene info ในไม่กี่ขั้นตอน
og_image_alt: Guide showing how to define units and export a 3D scene to FBX using
  Aspose.3D Java
og_title: วิธีกำหนดหน่วยและส่งออกซีนเป็น FBX ใน Java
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
title: วิธีกำหนดหน่วยและส่งออกซีนเป็น FBX ใน Java
url: /th/java/3d-scenes-and-models/get-scene-information/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีกำหนดหน่วยและส่งออกฉากเป็น FBX ใน Java

## บทนำ

หากคุณกำลังมองหาคู่มือที่ชัดเจนและทำตามได้จริงเกี่ยวกับ **วิธีกำหนดหน่วย** และ **การส่งออกฉากเป็น FBX** พร้อมกับการดึงข้อมูลเมตาดาต้าที่เป็นประโยชน์จากฉาก 3D ของคุณ คุณมาถูกที่แล้ว ในบทเรียนนี้เราจะเดินผ่านทุกขั้นตอนโดยใช้ไลบรารี **Aspose.3D for Java**: ตั้งแต่การสร้างฉาก, **การตั้งชื่อแอปพลิเคชัน**, **การกำหนดหน่วยวัด**, จนถึง **การส่งออกฉากเป็น FBX** ในตอนท้ายคุณจะได้ไฟล์ FBX ที่พร้อมใช้งานซึ่งบรรจุข้อมูลสินทรัพย์ที่คุณต้องการสำหรับกระบวนการต่อไป

## คำตอบสั้น
- **เป้าหมายหลักคืออะไร?** ส่งออกฉากเป็น FBX ที่มีข้อมูลสินทรัพย์ที่กำหนดเอง  
- **ใช้ไลบรารีอะไร?** Aspose.3D for Java  
- **ต้องการไลเซนส์หรือไม่?** การทดลองใช้ฟรีทำงานสำหรับการพัฒนา; ต้องมีไลเซนส์เชิงพาณิชย์สำหรับการใช้งานจริง  
- **สามารถเปลี่ยนหน่วยวัดได้หรือไม่?** ได้ – ใช้ `setUnitName` และ `setUnitScaleFactor`  
- **ไฟล์ผลลัพธ์บันทึกไว้ที่ไหน?** ที่เส้นทางที่คุณระบุใน `scene.save(...)`  

## ข้อกำหนดเบื้องต้น

ก่อนที่เราจะเริ่ม, โปรดตรวจสอบว่าคุณมี:

- ความเข้าใจที่มั่นคงในไวยากรณ์พื้นฐานของ Java  
- **Aspose.3D for Java** ที่ดาวน์โหลดและเพิ่มลงในโปรเจคของคุณ (คุณสามารถรับได้จาก [หน้าดาวน์โหลด Aspose 3D](https://releases.aspose.com/3d/java/))  
- IDE Java ที่คุณชื่นชอบ (IntelliJ IDEA, Eclipse, NetBeans ฯลฯ) ที่ตั้งค่าอย่างถูกต้อง  

## นำเข้าแพ็กเกจ

ในไฟล์ซอร์ส Java ของคุณ, ให้ import คลาสของ Aspose.3D ที่ให้การจัดการฉากและการสนับสนุนรูปแบบไฟล์  

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
```

> **เคล็ดลับ:** ควรรักษารายการ import ให้เหลือน้อยที่สุดเพื่อหลีกเลี่ยงการพึ่งพาที่ไม่จำเป็นและปรับปรุงเวลาในการคอมไพล์  

## วิธีกำหนดหน่วยสำหรับฉาก 3D?

`AssetInfo` คืออ็อบเจ็กต์ที่เก็บเมตาดาต้าระดับฉาก เช่น หน่วย, ชื่อแอปพลิเคชัน, และข้อมูลผู้ใช้ที่กำหนดเอง คุณกำหนดหน่วยโดยเรียก `scene.getAssetInfo().setUnitName("yourUnit")` และ `scene.getAssetInfo().setUnitScaleFactor(value)` ซึ่งบอกให้ Aspose.3D ทราบสเกลของโลกจริงสำหรับแต่ละเวอร์เทกซ์ของเรขาคณิต, ทำให้แอปพลิเคชันต่อไปสามารถตีความโมเดลได้อย่างถูกต้อง  

อ็อบเจ็กต์ `AssetInfo` จะเก็บชื่อหน่วยและสเกลแฟกเตอร์, และเป็นส่วนหนึ่งของคอนเทนเนอร์เมตาดาต้าของฉาก  

## ขั้นตอนการบันทึกไฟล์ FBX คืออะไร?

เพื่อบันทึกฉากเป็นไฟล์ FBX คุณต้องสร้าง `Scene`, ตั้งค่าเมตาดาต้าสินทรัพย์ที่ต้องการ, กำหนดหน่วยวัด, แล้วเรียก `scene.save(path, FileFormat.FBX7500ASCII)` ลำดับนี้จะเขียนเรขาคณิต, วัสดุ, และเมตาดาต้าเข้าไปในไฟล์ ASCII FBX ที่สามารถตรวจสอบหรือนำเข้าโดยเครื่องมือต่อไปได้  

### ขั้นตอนที่ 1: เริ่มต้นฉาก 3D

คลาส `Scene` เป็นคอนเทนเนอร์ระดับบนของ Aspose.3D ที่แทนฉาก 3D ทั้งหมด, รวมถึงเรขาคณิต, แสง, กล้อง, และเมตาดาต้า ขั้นแรกให้สร้างอ็อบเจ็กต์ `Scene` ว่างเปล่า ซึ่งจะเป็นคอนเทนเนอร์สำหรับเรขาคณิต, แสง, กล้อง, และเมตาดาต้าสินทรัพย์ทั้งหมด  

```java
// ExStart:AddAssetInformationToScene
Scene scene = new Scene();
```

### วิธีตั้งชื่อแอปพลิเคชันใน Java

อ็อบเจ็กต์ `AssetInfo` เก็บเมตาดาต้าเช่น ชื่อแอปพลิเคชัน, ผู้จำหน่าย, และเวอร์ชันของฉาก การเพิ่มเมตาดาต้ากำหนดเองช่วยให้เครื่องมือต่อไปสามารถระบุแหล่งที่มาของไฟล์ได้ ใช้ `AssetInfo` เพื่อ **ตั้งชื่อแอปพลิเคชัน** (และผู้จำหน่าย) ก่อนบันทึกไฟล์  

```java
scene.getAssetInfo().setApplicationName("Egypt");
scene.getAssetInfo().setApplicationVendor("Manualdesk");
```

> **ทำไมจึงสำคัญ:** หลาย pipeline จะกรองหรือแท็กสินทรัพย์ตามแอปพลิเคชันที่มาจาก, ทำให้ขั้นตอนนี้เป็นสิ่งจำเป็นสำหรับโครงการขนาดใหญ่  

### ขั้นตอนที่ 3: กำหนดหน่วยวัด

ระบบหน่วยกำหนดสเกลของโลกจริงของฉาก; Aspose.3D ให้คุณระบุชื่อหน่วยและสเกลแฟกเตอร์สัมพันธ์กับเมตร ในตัวอย่างนี้เราใช้หน่วยอียิปต์โบราณที่เรียกว่า “pole” พร้อมสเกลแฟกเตอร์กำหนดเอง  

```java
scene.getAssetInfo().setUnitName("pole");
scene.getAssetInfo().setUnitScaleFactor(0.6);
```

> **เคล็ดลับ:** ปรับ `unitScaleFactor` ให้ตรงกับขนาดจริงของโมเดลของคุณ; 1.0 แสดงการแมป 1‑ต่อ‑1 กับหน่วยที่เลือก  

### ขั้นตอนที่ 4: ส่งออกฉากเป็น FBX

เมื่อข้อมูลสินทรัพย์ถูกแนบแล้ว, เราบันทึกฉากเป็นไฟล์ FBX ตัวเลือก `FileFormat.FBX7500ASCII` จะสร้างไฟล์ ASCII FBX ที่มนุษย์อ่านได้, ซึ่งสะดวกสำหรับการดีบัก  

```java
String MyDir = "Your Document Directory";
MyDir = MyDir + "InformationToScene.fbx";
scene.save(MyDir, FileFormat.FBX7500ASCII);
System.out.println("\nAsset information added successfully to Scene.\nFile saved at " + MyDir);
// ExEnd:AddAssetInformationToScene
```

> **จำไว้:** แทนที่ `"Your Document Directory"` ด้วยเส้นทางแบบ absolute หรือเส้นทางสัมพันธ์กับไดเรกทอรีทำงานของโปรเจคของคุณ  

## ทำไมต้องส่งออกฉากเป็น FBX ด้วย Aspose.3D?

Aspose.3D รองรับ **รูปแบบไฟล์เข้าและออกกว่า 50 แบบ** และสามารถประมวลผลฉากหลายร้อยหน้าโดยไม่ต้องโหลดไฟล์ทั้งหมดเข้าสู่หน่วยความจำ, ให้คุณควบคุมไฟล์ที่ส่งออกได้อย่างเต็มที่—เมตาดาต้า, หน่วย, และเรขาคณิต—โดยไม่ต้องใช้แอปพลิเคชันสร้าง 3D ขนาดใหญ่ สิ่งนี้ทำให้การสร้างสินทรัพย์อัตโนมัติ, การประมวลผลเป็นชุด, และการแปลงบนเซิร์ฟเวอร์ทำได้เร็วและเชื่อถือได้  

## กรณีการใช้งานทั่วไป

- **Pipeline สินทรัพย์เกม** – ฝังข้อมูลผู้สร้างโดยตรงในไฟล์ FBX เพื่อการติดตามเวอร์ชัน  
- **การแสดงผลสถาปัตยกรรม** – เก็บหน่วยเฉพาะโครงการเพื่อหลีกเลี่ยงข้อผิดพลาดการสเกลเมื่อนำเข้าไปยังเครื่องเรนเดอร์  
- **การรายงานอัตโนมัติ** – สร้างไฟล์ FBX แบบทันทีพร้อมเมตาดาต้าที่เครื่องมือวิเคราะห์ต่อไปสามารถอ่านได้  
- **บริการ 3D บนคลาวด์** – สร้างและส่งออกฉากโดยโปรแกรมโดยไม่ต้องใช้ GUI, เหมาะสำหรับแพลตฟอร์ม SaaS  

## การแก้ไขปัญหาและเคล็ดลับ

| ปัญหา | วิธีแก้ |
|-------|----------|
| **ไม่พบไฟล์หลังบันทึก** | ตรวจสอบว่า `MyDir` ชี้ไปยังโฟลเดอร์ที่มีอยู่และแอปพลิเคชันของคุณมีสิทธิ์เขียน |
| **หน่วยแสดงผลไม่ถูกต้องในโปรแกรมดูภายนอก** | ตรวจสอบ `unitScaleFactor` อีกครั้ง; โปรแกรมดูบางตัวคาดหวังเมตรเป็นหน่วยฐาน |
| **เมตาดาต้าสินทรัพย์หายไป** | ตรวจสอบว่าคุณเรียก `scene.getAssetInfo()` **ก่อน** บันทึก; การเปลี่ยนแปลงหลัง `save()` จะไม่ถูกบันทึก |
| **คอขวดประสิทธิภาพในฉากขนาดใหญ่** | ใช้ `scene.optimize()` ก่อนบันทึกเพื่อลดการใช้หน่วยความจำ |
| **ไฟล์ ASCII FBX มีขนาดใหญ่เกินไป** | เปลี่ยนเป็น FBX แบบไบนารีโดยใช้ `FileFormat.FBX7500` (ดู FAQ) |

## คำถามที่พบบ่อย

**ถาม: ฉันจะเปลี่ยนรูปแบบผลลัพธ์เป็น binary FBX ได้อย่างไร?**  
ตอบ: แทนที่ `FileFormat.FBX7500ASCII` ด้วย `FileFormat.FBX7500` เมื่อเรียก `scene.save(...)`  

**ถาม: ฉันสามารถเพิ่มเมตาดาต้ากำหนดผู้ใช้ที่กำหนดเองนอกเหนือจากฟิลด์สินทรัพย์ที่มีอยู่ได้หรือไม่?**  
ตอบ: ได้, ใช้ `scene.getUserData().add("Key", "Value")` เพื่อฝังคู่คีย์‑ค่าเพิ่มเติม  

**ถาม: Aspose.3D รองรับรูปแบบการส่งออกอื่นเช่น OBJ หรือ GLTF หรือไม่?**  
ตอบ: รองรับ. เพียงเปลี่ยนค่า enum `FileFormat` เป็น `OBJ` หรือ `GLTF2` ตามต้องการ  

**ถาม: ต้องการเวอร์ชัน Java ใด?**  
ตอบ: Aspose.3D for Java รองรับ Java 8 ขึ้นไป  

**ถาม: สามารถโหลด FBX ที่มีอยู่, แก้ไขข้อมูลสินทรัพย์, แล้วบันทึกใหม่ได้หรือไม่?**  
ตอบ: แน่นอน. โหลดไฟล์ด้วย `new Scene("input.fbx")`, แก้ไข `scene.getAssetInfo()`, แล้วบันทึก  

---

**อัปเดตล่าสุด:** 2026-12-06  
**ทดสอบด้วย:** Aspose.3D for Java 24.11  
**ผู้เขียน:** Aspose  

## บทเรียนที่เกี่ยวข้อง

- [ลดขนาดไฟล์ 3D – บีบอัดฉากด้วย Aspose.3D for Java](/3d/java/3d-scenes-and-models/compress-3d-scenes/)
- [วิธีตั้งค่าสี vector3 ใน Java: เปลี่ยนสี Diffuse และจัดการคุณสมบัติ 3D ในฉาก Java ด้วย Aspose.3D](/3d/java/3d-scenes-and-models/managing-3d-properties-scenes/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}