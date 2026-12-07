---
date: 2026-12-06
description: Aspose.3D का उपयोग करके Java में units को परिभाषित करने और scene को FBX
  में निर्यात करने का तरीका सीखें। यह चरण‑दर‑चरण गाइड application name सेट करने, measurement
  units, और 3D scene information प्राप्त करने को दर्शाता है।
images:
- /java/3d-scenes-and-models/get-scene-information/og-image.png
keywords:
- how to define units
- add custom metadata
- export scene to fbx
- how to export fbx
- export ascii fbx
lastmod: 2026-12-06
linktitle: Java में FBX को Save और 3D Scene Info को Retrieve करने का तरीका
og_description: Aspose.3D के साथ Java में units को परिभाषित करने और scene को FBX में
  निर्यात करने का तरीका सीखें। गाइड में कुछ चरणों में application name सेट करना, measurement
  units, और 3D scene info को retrieve करना शामिल है।
og_image_alt: Guide showing how to define units and export a 3D scene to FBX using
  Aspose.3D Java
og_title: Java में units को परिभाषित करने और scene को FBX में निर्यात करने का तरीका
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
title: Java में units को परिभाषित करने और scene को FBX में निर्यात करने का तरीका
url: /hi/java/3d-scenes-and-models/get-scene-information/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java में यूनिट्स को परिभाषित करने और सीन को FBX में एक्सपोर्ट करने का तरीका

## परिचय

यदि आप स्पष्ट, व्यावहारिक मार्गदर्शिका की तलाश में हैं कि **यूनिट्स को परिभाषित करने का तरीका** और **सीन को FBX में एक्सपोर्ट करना** कैसे किया जाए, साथ ही अपने 3D सीन से उपयोगी मेटाडेटा निकालते हुए, तो आप सही जगह पर आए हैं। इस ट्यूटोरियल में हम **Aspose.3D for Java** लाइब्रेरी का उपयोग करके हर चरण को समझेंगे: सीन बनाना, **एप्लिकेशन नाम सेट करना**, **मापन इकाइयों को परिभाषित करना**, और अंत में **सीन को FBX में एक्सपोर्ट करना**। अंत तक आपके पास एक तैयार‑उपयोगी FBX फ़ाइल होगी जिसमें वह एसेट जानकारी होगी जो आपको डाउनस्ट्रीम पाइपलाइन के लिए चाहिए।

## त्वरित उत्तर

- **मुख्य लक्ष्य क्या है?** एक सीन को FBX में एक्सपोर्ट करना जिसमें कस्टम एसेट जानकारी हो।  
- **कौन सी लाइब्रेरी उपयोग की गई है?** Aspose.3D for Java।  
- **क्या मुझे लाइसेंस चाहिए?** विकास के लिए एक फ्री ट्रायल काम करता है; उत्पादन के लिए एक कमर्शियल लाइसेंस आवश्यक है।  
- **क्या मैं मापन इकाइयों को बदल सकता हूँ?** हाँ – `setUnitName` और `setUnitScaleFactor` का उपयोग करें।  
- **आउटपुट कहाँ सहेजा जाता है?** उस पथ में जिसे आप `scene.save(...)` में निर्दिष्ट करते हैं।  

## पूर्वापेक्षाएँ

शुरू करने से पहले, सुनिश्चित करें कि आपके पास है:

- कोर Java सिंटैक्स की ठोस समझ।  
- **Aspose.3D for Java** डाउनलोड किया हुआ और आपके प्रोजेक्ट में जोड़ा हुआ (आप इसे आधिकारिक [Aspose 3D download page](https://releases.aspose.com/3d/java/) से प्राप्त कर सकते हैं)।  
- आपका पसंदीदा Java IDE (IntelliJ IDEA, Eclipse, NetBeans, आदि) सही ढंग से कॉन्फ़िगर किया हुआ।  

## पैकेज इम्पोर्ट करें

अपने Java स्रोत फ़ाइल में, Aspose.3D क्लासेज़ को इम्पोर्ट करें जो सीन हैंडलिंग और फ़ाइल‑फ़ॉर्मेट समर्थन प्रदान करती हैं।

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
```

> **प्रो टिप:** अनावश्यक निर्भरताओं से बचने और कंपाइल समय सुधारने के लिए इम्पोर्ट सूची को न्यूनतम रखें।

## 3D सीन के लिए यूनिट्स को कैसे परिभाषित करें?

`AssetInfo` वह ऑब्जेक्ट है जो सीन‑स्तर का मेटाडेटा रखता है जैसे कि यूनिट्स, एप्लिकेशन नाम, और कस्टम यूज़र डेटा। आप यूनिट्स को `scene.getAssetInfo().setUnitName("yourUnit")` और `scene.getAssetInfo().setUnitScaleFactor(value)` को कॉल करके परिभाषित करते हैं। यह Aspose.3D को हर जियोमेट्री वर्टेक्स के वास्तविक‑विश्व स्केल के बारे में बताता है, जिससे डाउनस्ट्रीम एप्लिकेशन मॉडल को सही ढंग से समझते हैं।

`AssetInfo` ऑब्जेक्ट यूनिट नाम और स्केल फैक्टर को संग्रहीत करता है, और यह सीन के मेटाडेटा कंटेनर का हिस्सा है।

## FBX फ़ाइल को सहेजने की प्रक्रिया क्या है?

एक सीन को FBX फ़ाइल के रूप में सहेजने के लिए आप एक `Scene` बनाते हैं, इच्छित एसेट मेटाडेटा सेट करते हैं, मापन इकाई को परिभाषित करते हैं, और फिर `scene.save(path, FileFormat.FBX7500ASCII)` को कॉल करते हैं। यह क्रम जियोमेट्री, मैटेरियल्स, और मेटाडेटा को एक ASCII FBX में लिखता है जिसे डाउनस्ट्रीम टूल्स द्वारा निरीक्षण या इम्पोर्ट किया जा सकता है।

### चरण 1: 3D सीन को इनिशियलाइज़ करें

`Scene` क्लास Aspose.3D का टॉप‑लेवल कंटेनर है जो पूरी 3D सीन को दर्शाता है, जिसमें जियोमेट्री, लाइट्स, कैमरा, और मेटाडेटा शामिल हैं। सबसे पहले, एक खाली `Scene` ऑब्जेक्ट बनाएं। यह सभी जियोमेट्री, लाइट्स, कैमरा, और एसेट मेटाडेटा के लिए कंटेनर होगा।

```java
// ExStart:AddAssetInformationToScene
Scene scene = new Scene();
```

### Java में एप्लिकेशन नाम कैसे सेट करें

`AssetInfo` ऑब्जेक्ट सीन के लिए एप्लिकेशन नाम, विक्रेता, और संस्करण जैसे मेटाडेटा संग्रहीत करता है। कस्टम मेटाडेटा जोड़ने से डाउनस्ट्रीम टूल्स फ़ाइल के स्रोत की पहचान कर सकते हैं। फ़ाइल सहेजने से पहले `AssetInfo` ऑब्जेक्ट का उपयोग करके **एप्लिकेशन नाम सेट करें** (और विक्रेता)।

```java
scene.getAssetInfo().setApplicationName("Egypt");
scene.getAssetInfo().setApplicationVendor("Manualdesk");
```

> **यह क्यों महत्वपूर्ण है:** कई पाइपलाइन एसेट्स को मूल एप्लिकेशन के आधार पर फ़िल्टर या टैग करती हैं, जिससे यह चरण बड़े प्रोजेक्ट्स के लिए आवश्यक बन जाता है।

### चरण 3: मापन इकाइयों को परिभाषित करें

यूनिट सिस्टम सीन के वास्तविक‑विश्व स्केल को निर्धारित करता है; Aspose.3D आपको मीटर के सापेक्ष एक यूनिट नाम और स्केल फैक्टर निर्दिष्ट करने देता है। इस उदाहरण में हम एक प्राचीन मिस्र की इकाई “pole” का उपयोग कर रहे हैं जिसमें कस्टम स्केल फैक्टर है।

```java
scene.getAssetInfo().setUnitName("pole");
scene.getAssetInfo().setUnitScaleFactor(0.6);
```

> **टिप:** `unitScaleFactor` को अपने मॉडलों के वास्तविक‑विश्व आकार से मिलाने के लिए समायोजित करें; 1.0 चुनी हुई इकाई के साथ 1‑to‑1 मैपिंग दर्शाता है।

### चरण 4: सीन को FBX में एक्सपोर्ट करें

अब जब एसेट जानकारी जुड़ गई है, हम सीन को FBX फ़ाइल के रूप में सहेजते हैं। `FileFormat.FBX7500ASCII` विकल्प एक मानव‑पठनीय ASCII FBX बनाता है, जो डिबगिंग के लिए उपयोगी है।

```java
String MyDir = "Your Document Directory";
MyDir = MyDir + "InformationToScene.fbx";
scene.save(MyDir, FileFormat.FBX7500ASCII);
System.out.println("\nAsset information added successfully to Scene.\nFile saved at " + MyDir);
// ExEnd:AddAssetInformationToScene
```

> **याद रखें:** `"Your Document Directory"` को एक पूर्ण पथ या आपके प्रोजेक्ट की कार्य निर्देशिका के सापेक्ष पथ से बदलें।

## Aspose.3D के साथ सीन को FBX में एक्सपोर्ट क्यों करें?

Aspose.3D **50+ इनपुट और आउटपुट फ़ॉर्मेट** का समर्थन करता है और पूरी फ़ाइल को मेमोरी में लोड किए बिना सैकड़ों‑पृष्ठों वाले सीन को प्रोसेस कर सकता है, जिससे आपको एक्सपोर्टेड फ़ाइल—मेटाडेटा, यूनिट्स, और जियोमेट्री—पर पूर्ण नियंत्रण मिलता है, बिना किसी भारी 3D ऑथरिंग एप्लिकेशन की आवश्यकता के। यह स्वचालित एसेट जनरेशन, बैच प्रोसेसिंग, और सर्वर‑साइड कन्वर्ज़न को तेज़ और विश्वसनीय बनाता है।

## सामान्य उपयोग केस

- **गेम एसेट पाइपलाइन** – संस्करण ट्रैकिंग के लिए निर्माता जानकारी को सीधे FBX फ़ाइलों में एम्बेड करें।  
- **आर्किटेक्चरल विज़ुअलाइज़ेशन** – रेंडरिंग इंजन में इम्पोर्ट करते समय स्केलिंग त्रुटियों से बचने के लिए प्रोजेक्ट‑विशिष्ट यूनिट्स को स्टोर करें।  
- **ऑटोमेटेड रिपोर्टिंग** – मेटाडेटा के साथ ऑन‑द‑फ़्लाई FBX फ़ाइलें जनरेट करें जिन्हें डाउनस्ट्रीम एनालिटिक्स टूल्स पढ़ सकते हैं।  
- **क्लाउड‑आधारित 3D सेवाएँ** – GUI के बिना प्रोग्रामेटिकली सीन बनाएं और एक्सपोर्ट करें, जो SaaS प्लेटफ़ॉर्म के लिए उपयुक्त है।  

## समस्या निवारण और टिप्स

| Issue | Solution |
|-------|----------|
| **सेव के बाद फ़ाइल नहीं मिली** | `MyDir` यह सुनिश्चित करने के लिए जांचें कि वह एक मौजूदा फ़ोल्डर की ओर इशारा कर रहा है और आपका एप्लिकेशन लिखने की अनुमति रखता है। |
| **बाहरी व्यूअर में यूनिट्स गलत दिख रहे हैं** | `unitScaleFactor` को दोबारा जांचें; कुछ व्यूअर बेस यूनिट के रूप में मीटर की अपेक्षा करते हैं। |
| **एसेट मेटाडेटा गायब है** | सुनिश्चित करें कि आप `scene.getAssetInfo()` **सेव करने से पहले** कॉल करें; `save()` के बाद किए गए परिवर्तन स्थायी नहीं होंगे। |
| **बड़े सीन पर प्रदर्शन बाधा** | मेमोरी उपयोग कम करने के लिए सेव करने से पहले `scene.optimize()` का उपयोग करें। |
| **ASCII FBX बहुत बड़ा है** | `FileFormat.FBX7500` का उपयोग करके बाइनरी FBX में स्विच करें (FAQ देखें)। |

## अक्सर पूछे जाने वाले प्रश्न

**प्रश्न: आउटपुट फ़ॉर्मेट को बाइनरी FBX में कैसे बदलें?**  
**उत्तर:** `scene.save(...)` कॉल करते समय `FileFormat.FBX7500ASCII` को `FileFormat.FBX7500` से बदलें।

**प्रश्न: बिल्ट‑इन एसेट फ़ील्ड्स के अलावा कस्टम यूज़र‑डिफाइंड मेटाडेटा जोड़ सकता हूँ?**  
**उत्तर:** हाँ, अतिरिक्त की‑वैल्यू पेयर्स एम्बेड करने के लिए `scene.getUserData().add("Key", "Value")` का उपयोग करें।

**प्रश्न: क्या Aspose.3D OBJ या GLTF जैसे अन्य एक्सपोर्ट फ़ॉर्मेट्स को सपोर्ट करता है?**  
**उत्तर:** हाँ। आवश्यकतानुसार `FileFormat` एनोम को `OBJ` या `GLTF2` में बदलें।

**प्रश्न: किस Java संस्करण की आवश्यकता है?**  
**उत्तर:** Aspose.3D for Java Java 8 और उसके बाद के संस्करणों को सपोर्ट करता है।

**प्रश्न: क्या मौजूदा FBX को लोड करके उसकी एसेट जानकारी संशोधित कर फिर से सहेजना संभव है?**  
**उत्तर:** बिल्कुल। फ़ाइल को `new Scene("input.fbx")` से लोड करें, `scene.getAssetInfo()` को संशोधित करें, फिर सहेजें।

---

**अंतिम अपडेट:** 2026-12-06  
**परीक्षण किया गया:** Aspose.3D for Java 24.11  
**लेखक:** Aspose

## संबंधित ट्यूटोरियल

- [3D फ़ाइल आकार कम करें – Aspose.3D for Java के साथ सीन संकुचित करें](/3d/java/3d-scenes-and-models/compress-3d-scenes/)
- [vector3 रंग सेट करें java: Diffuse Color बदलें और Aspose.3D का उपयोग करके Java सीन में 3D प्रॉपर्टीज़ प्रबंधित करें](/3d/java/3d-scenes-and-models/managing-3d-properties-scenes/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}