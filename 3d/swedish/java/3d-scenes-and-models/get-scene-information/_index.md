---
date: 2026-12-06
description: Lär dig hur du definierar enheter och exporterar en scen till FBX i Java
  med Aspose.3D. Denna steg‑för‑steg‑guide visar hur du ställer in applikationsnamnet,
  mätenheter och hämtar information om 3D‑scenen.
images:
- /java/3d-scenes-and-models/get-scene-information/og-image.png
keywords:
- how to define units
- add custom metadata
- export scene to fbx
- how to export fbx
- export ascii fbx
lastmod: 2026-12-06
linktitle: Hur man sparar FBX och hämtar 3D‑sceninformation i Java
og_description: Lär dig hur du definierar enheter och exporterar en scen till FBX
  i Java med Aspose.3D. Denna steg‑för‑steg‑guide visar hur du ställer in applikationsnamnet,
  mätenheter och hämtar information om 3D‑scenen.
og_image_alt: Guide showing how to define units and export a 3D scene to FBX using
  Aspose.3D Java
og_title: Hur man definierar enheter och exporterar scen till FBX i Java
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
title: Hur man definierar enheter och exporterar scen till FBX i Java
url: /sv/java/3d-scenes-and-models/get-scene-information/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Så definierar du enheter och exporterar scen till FBX i Java

## Introduktion

Om du letar efter en tydlig, praktisk guide om **hur man definierar enheter** och **exporterar en scen till FBX** samtidigt som du extraherar användbar metadata från dina 3D‑scener, har du kommit till rätt ställe. I den här handledningen går vi igenom varje steg med **Aspose.3D for Java**‑biblioteket: från att skapa en scen, **ange applikationsnamn**, **definiera mätenheter**, till slut att **exportera scenen till FBX**. När du är klar har du en färdig FBX‑fil som bär den tillgångsinformation du behöver för efterföljande pipelines.

## Snabba svar
- **Vad är huvudmålet?** Exportera en scen till FBX som innehåller anpassad tillgångsinformation.  
- **Vilket bibliotek används?** Aspose.3D for Java.  
- **Behöver jag en licens?** En gratis provversion fungerar för utveckling; en kommersiell licens krävs för produktion.  
- **Kan jag ändra mätenheterna?** Ja – använd `setUnitName` och `setUnitScaleFactor`.  
- **Var sparas utdata?** Till den sökväg du anger i `scene.save(...)`.  

## Förutsättningar

Innan vi börjar, se till att du har:

- En solid förståelse för grundläggande Java‑syntax.  
- **Aspose.3D for Java** hämtad och tillagd i ditt projekt (du kan hämta den från den officiella [Aspose 3D download page](https://releases.aspose.com/3d/java/)).  
- Din favorit‑Java‑IDE (IntelliJ IDEA, Eclipse, NetBeans, etc.) korrekt konfigurerad.

## Importera paket

I din Java‑källfil importerar du Aspose.3D‑klasserna som hanterar scen och filformat.

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
```

> **Proffstips:** Håll importlistan minimal för att undvika onödiga beroenden och förbättra kompileringstider.

## Hur man definierar enheter för en 3D‑scen?

`AssetInfo` är objektet som håller metadata på scen‑nivå såsom enheter, applikationsnamn och anpassad användardata. Du definierar enheter genom att anropa `scene.getAssetInfo().setUnitName("yourUnit")` och `scene.getAssetInfo().setUnitScaleFactor(value)`. Detta talar om för Aspose.3D den verkliga skalan för varje geometrivertex, vilket säkerställer att efterföljande applikationer tolkar modellen korrekt.

`AssetInfo`‑objektet lagrar enhetsnamnet och skalningsfaktorn, och är en del av scenens metadata‑behållare.

## Vad är processen för att spara en FBX‑fil?

För att spara en scen som en FBX‑fil skapar du ett `Scene`, anger önskad tillgångsmetadata, definierar mätenheten och anropar sedan `scene.save(path, FileFormat.FBX7500ASCII)`. Denna sekvens skriver geometrin, material och metadata till en ASCII‑FBX som kan inspekteras eller importeras av efterföljande verktyg.

### Steg 1: initiera en 3D‑scen

`Scene`‑klassen är Aspose.3D:s övergripande behållare som representerar en hel 3D‑scen, inklusive geometri, ljus, kameror och metadata. Först skapar du ett tomt `Scene`‑objekt. Detta blir behållaren för all geometri, ljus, kameror och tillgångsmetadata.

```java
// ExStart:AddAssetInformationToScene
Scene scene = new Scene();
```

### Hur man sätter applikationsnamn i Java

`AssetInfo`‑objektet lagrar metadata såsom applikationsnamn, leverantör och version för scenen. Att lägga till anpassad metadata hjälper efterföljande verktyg att identifiera filens källa. Använd `AssetInfo`‑objektet för att **ange applikationsnamn** (och leverantör) innan du sparar filen.

```java
scene.getAssetInfo().setApplicationName("Egypt");
scene.getAssetInfo().setApplicationVendor("Manualdesk");
```

> **Varför detta är viktigt:** Många pipelines filtrerar eller taggar tillgångar baserat på den ursprungliga applikationen, vilket gör detta steg avgörande för stora projekt.

### Steg 3: definiera mätenheter

Enhetssystemet bestämmer den verkliga skalan för scenen; Aspose.3D låter dig ange ett enhetsnamn och en skalningsfaktor relativt meter. I detta exempel använder vi en gammal egyptisk enhet kallad “pole” med en anpassad skalningsfaktor.

```java
scene.getAssetInfo().setUnitName("pole");
scene.getAssetInfo().setUnitScaleFactor(0.6);
```

> **Tips:** Justera `unitScaleFactor` för att matcha den verkliga storleken på dina modeller; 1,0 representerar en 1‑till‑1‑mappning med den valda enheten.

### Steg 4: exportera scen till FBX

Nu när tillgångsinformationen är bifogad sparar vi scenen som en FBX‑fil. Alternativet `FileFormat.FBX7500ASCII` producerar en mänskligt läsbar ASCII‑FBX, vilket är praktiskt för felsökning.

```java
String MyDir = "Your Document Directory";
MyDir = MyDir + "InformationToScene.fbx";
scene.save(MyDir, FileFormat.FBX7500ASCII);
System.out.println("\nAsset information added successfully to Scene.\nFile saved at " + MyDir);
// ExEnd:AddAssetInformationToScene
```

> **Kom ihåg:** Ersätt `"Your Document Directory"` med en absolut sökväg eller en sökväg relativ till ditt projekts arbetskatalog.

## Varför exportera scen till FBX med Aspose.3D?

Aspose.3D stödjer **50+ in‑ och utdataformat** och kan bearbeta scener med hundratals sidor utan att ladda hela filen i minnet, vilket ger dig full kontroll över den exporterade filen—metadata, enheter och geometri—utan att behöva ett tungt 3D‑författarprogram. Detta gör automatiserad tillgångsgenerering, batch‑bearbetning och server‑sidiga konverteringar snabba och pålitliga.

## Vanliga användningsområden

- **Spel‑tillgångspipelines** – bädda in skaparinformation direkt i FBX‑filer för versionsspårning.  
- **Arkitektonisk visualisering** – lagra projektspecifika enheter för att undvika skalningsfel vid import till renderingsmotorer.  
- **Automatiserad rapportering** – generera FBX‑filer i farten med metadata som downstream‑analysverktyg kan läsa.  
- **Molnbaserade 3D‑tjänster** – programatiskt skapa och exportera scener utan GUI, perfekt för SaaS‑plattformar.

## Felsökning & tips

| Problem | Lösning |
|---------|----------|
| **Fil ej hittad efter sparning** | Verifiera att `MyDir` pekar på en befintlig mapp och att din applikation har skrivbehörighet. |
| **Enheter visas felaktigt i extern visare** | Dubbelkolla `unitScaleFactor`; vissa visare förväntar sig meter som basenhet. |
| **Tillgångsmetadata saknas** | Se till att du anropar `scene.getAssetInfo()` **före** sparning; ändringar gjorda efter `save()` kommer inte att sparas. |
| **Prestandaflaskhals på stora scener** | Använd `scene.optimize()` före sparning för att minska minnesanvändning. |
| **ASCII FBX är för stor** | Byt till binär FBX genom att använda `FileFormat.FBX7500` (se FAQ). |

## Vanliga frågor

**Q: Hur ändrar jag utdataformatet till binär FBX?**  
A: Ersätt `FileFormat.FBX7500ASCII` med `FileFormat.FBX7500` när du anropar `scene.save(...)`.

**Q: Kan jag lägga till anpassad användardefinierad metadata utöver de inbyggda tillgångsfälten?**  
A: Ja, använd `scene.getUserData().add("Key", "Value")` för att bädda in ytterligare nyckel‑värde‑par.

**Q: Stöder Aspose.3D andra exportformat som OBJ eller GLTF?**  
A: Ja, det gör den. Ändra helt enkelt `FileFormat`‑enum till `OBJ` eller `GLTF2` efter behov.

**Q: Vilken version av Java krävs?**  
A: Aspose.3D for Java stödjer Java 8 och senare.

**Q: Är det möjligt att ladda en befintlig FBX, ändra dess tillgångsinformation och spara igen?**  
A: Absolut. Ladda filen med `new Scene("input.fbx")`, ändra `scene.getAssetInfo()`, och spara sedan.

---

**Last Updated:** 2026-12-06  
**Tested With:** Aspose.3D for Java 24.11  
**Author:** Aspose

## Relaterade handledningar

- [Minska 3D-filstorlek – Komprimera scener med Aspose.3D för Java](/3d/java/3d-scenes-and-models/compress-3d-scenes/)
- [Hur man sätter vector3-färg java: Ändra Diffusfärg och hantera 3D-egenskaper i Java-scener med Aspose.3D](/3d/java/3d-scenes-and-models/managing-3d-properties-scenes/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}