---
date: 2026-12-23
description: Lär dig hur du använder en Aspose temporary license för att generera
  3D offsetcylindrar i Java, lägga till barnnoder och exportera modellen som OBJ.
images:
- /java/cylinders/creating-cylinders-with-offset-top/og-image.png
keywords:
- aspose temporary license
- aspose 3d java
- offset cylinder java
- export obj java
- 3d scene generation
lastmod: 2026-12-23
linktitle: Skapa offsetcylindrar i Java med en Aspose temporary license
og_description: Upptäck hur en Aspose temporary license låter dig skapa offset‑topcylindrar
  i Java med Aspose.3D, fästa barnnoder och exportera scenen till OBJ-format för utvärdering.
og_image_alt: 'Developer guide: Java code to create a cylinder with offset top and
  export OBJ using Aspose.3D'
og_title: Skapa offsetcylindrar i Java med en Aspose temporary license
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
title: Skapa offsetcylindrar i Java med en Aspose temporary license
url: /sv/java/cylinders/creating-cylinders-with-offset-top/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Skapa förskjutna cylindrar i Java med en Aspose tillfällig licens

## Introduktion

Om du vill **skapa cylinder** objekt med ett anpassat förskjutet topp i en Java‑baserad 3D-scen, gör Aspose.3D processen enkel. I den här handledningen går vi igenom varje steg—från att sätta upp scenen till att exportera den färdiga modellen som en OBJ‑fil—så att du kan integrera cylindrar med förskjuten topp i dina applikationer med förtroende. I slutet av guiden kommer du också att förstå hur en **aspose temporary license** låter dig utvärdera dessa funktioner utan ett fullständigt köp.

## Snabba svar
- **Vilket bibliotek används?** Aspose.3D for Java  
- **Kan jag förskjuta toppen på en cylinder?** Yes, via `setOffsetTop`  
- **Hur lägger jag till en barnnod i Java?** Call `createChildNode` on the root node  
- **Vilket format kan jag exportera till?** Wavefront OBJ (`export obj file`)  
- **Behöver jag en licens för testning?** An **aspose temporary license** is available for evaluation  

## Vad är Aspose tillfällig licens?
En Aspose tillfällig licens är en gratis utvärderingsnyckel som låser upp hela funktionsuppsättningen av Aspose.3D för Java under en begränsad period, vanligtvis 30 dagar, och tar bort alla utvärderingsvattenmärken. Den kan användas i vilken JVM‑kompatibel miljö som helst, vilket gör att du kan generera produktionsklara 3D‑filer under utveckling och testning utan att köpa en full licens.

## Varför använda Aspose.3D för Java?
Aspose.3D för Java erbjuder ett hög‑nivå API som eliminerar behovet av att manipulera låg‑nivå mesh‑data, stödjer **30+** exportformat, och körs på vilken JVM som helst, vilket gör kors‑plattform 3D‑generering snabb och pålitlig. Biblioteket erbjuder också inbyggda scen‑grafhierarkier, så att du kan fokusera på geometri snarare än infrastruktur.

## Förutsättningar

- **Java Development Kit (JDK)** – en kompatibel version installerad.  
- **Aspose.3D for Java library** – ladda ner den senaste JAR‑filen från den officiella sidan **[Aspose.3D for Java download page](https://releases.aspose.com/3d/java/)**.  
- En IDE efter eget val (Eclipse, IntelliJ IDEA, NetBeans, etc.).  

## Importera paket

Följande importeringar tar in de väsentliga Aspose.3D‑klasserna som behövs för att skapa och exportera en cylinder.

Importera de väsentliga Aspose.3D‑klasserna såsom `Scene`, `Cylinder`, `Node` och `FileFormat` för att arbeta med 3‑D‑objekt.  
```java
import com.aspose.threed.Cylinder;
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Vector3;


import java.io.IOException;
```

## Steg‑för‑steg guide

### Steg 1: Skapa en Java 3D-scen

`Scene` är den översta behållaren som håller alla noder, mesh‑objekt, ljus och kameror i en 3‑D‑miljö.

`Scene` representerar rotbehållaren som håller alla noder, mesh‑objekt, ljus och kameror i en 3‑D‑miljö.  
```java
// ExStart:1
// Create a scene
Scene scene = new Scene();
// ExEnd:1
```

### Steg 2: Initiera cylinder med förskjuten topp

`Cylinder` representerar ett cylindriskt mesh och tillhandahåller egenskaper som radie, höjd och förskjutning.

`Cylinder` definierar ett cylindriskt mesh med egenskaper för radie, höjd och valfri toppförskjutning.  
```java
// ExStart:2
// Initialize cylinder
Cylinder cylinder1 = new Cylinder(2, 2, 10, 20, 1, false);
// Set OffsetTop
cylinder1.setOffsetTop(new Vector3(5, 3, 0));
// ExEnd:2
```

### Steg 3: Lägg till barnnod Java – fäst den första cylindern

`Node` är ett element i scen‑grafen som kan hålla geometri och transformationer.

`Node` är ett element i scen‑grafen som kan innehålla geometri och tillämpa transformationer såsom translation, rotation eller skalning.  
```java
// ExStart:3
// Create ChildNode
scene.getRootNode().createChildNode(cylinder1).getTransform().setTranslation(10, 0, 0);
// ExEnd:3
```

### Steg 4: Initiera en andra cylinder (utan förskjutning)

`Cylinder` kan också instansieras utan en förskjutning för att skapa en standard rak‑sidig form.  
```java
// ExStart:4
// Initialize second cylinder without customized OffsetTop
Cylinder cylinder2 = new Cylinder(2, 2, 10, 20, 1, false);
// ExEnd:4
```

### Steg 5: Lägg till barnnod Java – fäst den andra cylindern

`Node` möjliggör återigen gruppering av geometri, vilket möjliggör hierarkisk scenkonstruktion.  
```java
// ExStart:5
// Create ChildNode
scene.getRootNode().createChildNode(cylinder2);
// ExEnd:5
```

### Steg 6: Java export OBJ – spara scenen som OBJ

`FileFormat` listar de stödjade exportformaten såsom OBJ, STL och FBX.

`FileFormat` listar stödjade exportformat som OBJ, STL och FBX för att spara scener.  
```java
// ExStart:6
// Save
scene.save("Your Document Directory" + "CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ);
// ExEnd:6
```

## Hur man genererar 3d-modell och exporterar OBJ i Java

Efter att scenen har konstruerats, anropa `scene.save("path/CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ)`. Detta kommando skriver en komplett Wavefront OBJ‑fil som inkluderar all geometri, materialdefinitioner och transformationsdata. Eftersom en giltig Aspose tillfällig licens har tillämpats, innehåller den exporterade filen inga utvärderingsvattenmärken och kan användas direkt i efterföljande applikationer eller vidare bearbetning.

## Verkliga användningsfall

- **Architectural visualisation:** Förskjutna topp‑cylindrar modellerar pelare som smalnar av mot taket.  
- **Mechanical parts:** Skapa kolvar eller kugghus där den övre ytan är avsiktligt förskjuten.  
- **Game assets:** Producera varierade pelarformer i farten, vilket minskar behovet av handgjorda mesh‑objekt.  

## Vanliga problem och lösningar

| Problem | Orsak | Lösning |
|-------|--------|-----|
| **OBJ-fil är tom** | Scenen sparades inte korrekt eller fel sökväg. | Verifiera att målkatalogen finns och att du har skrivbehörighet. |
| **Förskjutning ej tillämpad** | Använder en äldre version av Aspose.3D. | Uppdatera till den senaste biblioteket där `setOffsetTop` stöds. |
| **Barnnod syns inte** | Transformationen har inte tillämpats. | Se till att du anropar `getTransform().setTranslation` efter att ha skapat barnnoden. |

## Vanliga frågor

**Q: Är Aspose.3D kompatibel med olika Java‑IDE:n?**  
A: Ja, det fungerar sömlöst med Eclipse, IntelliJ IDEA, NetBeans och andra IDE:n.

**Q: Kan jag applicera texturer på de skapade 3D‑objekten?**  
A: Absolut! Använd `Material`‑klassen för att tilldela texturer och ytegenskaper.

**Q: Finns det licensalternativ för Aspose.3D?**  
A: Olika licensmodeller finns tillgängliga; du kan utforska dem **[Aspose purchase page](https://purchase.aspose.com/buy)**.

**Q: Hur kan jag få hjälp eller dela erfarenheter?**  
A: Gå med i **[Aspose.3D community forum](https://forum.aspose.com/c/3d/18)** för support och diskussion.

**Q: Finns en tillfällig licens tillgänglig för testning?**  
A: Ja, en **aspose temporary license** kan erhållas för utvärdering **[temporary license request page](https://purchase.aspose.com/temporary-license/)**.

---

**Senast uppdaterad:** 2026-12-23  
**Testad med:** Aspose.3D for Java 24.12 (latest)  
**Författare:** Aspose

---

## Relaterade handledningar

- [Hur man skapar cylinder-modeller med Aspose.3D för Java](/3d/java/cylinders/)
- [Hur man skapar cylinderfläktform med Aspose.3D för Java](/3d/java/cylinders/creating-fan-cylinders/)
- [Skapa barnnoder och exportera FBX i Java med Aspose.3D](/3d/java/geometry/build-node-hierarchies/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}