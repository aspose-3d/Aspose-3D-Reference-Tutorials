---
date: 2026-12-23
description: Leer hoe u een Aspose temporary license kunt gebruiken om 3D offsetcilinders
  in Java te genereren, kindknooppunten toe te voegen en het model te exporteren als
  OBJ.
images:
- /java/cylinders/creating-cylinders-with-offset-top/og-image.png
keywords:
- aspose temporary license
- aspose 3d java
- offset cylinder java
- export obj java
- 3d scene generation
lastmod: 2026-12-23
linktitle: Maak offsetcilinders in Java met een Aspose temporary license
og_description: Ontdek hoe een Aspose temporary license u in staat stelt offset‑top
  cilinders te maken in Java met Aspose.3D, kindknooppunten toe te voegen en de scène
  te exporteren naar OBJ-formaat voor evaluatie.
og_image_alt: 'Developer guide: Java code to create a cylinder with offset top and
  export OBJ using Aspose.3D'
og_title: Maak offsetcilinders in Java met een Aspose temporary license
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
title: Maak offsetcilinders in Java met een Aspose temporary license
url: /nl/java/cylinders/creating-cylinders-with-offset-top/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Maak offsetcilinders in Java met een Aspose tijdelijke licentie

## Inleiding

Als je **cylinder maken** objecten wilt met een aangepaste offset bovenkant in een Java‑gebaseerde 3D‑scene, maakt Aspose.3D het proces eenvoudig. In deze tutorial lopen we elke stap door—van het opzetten van de scene tot het exporteren van het uiteindelijke model als een OBJ‑bestand—zodat je offset‑top cilinders kunt integreren in je toepassingen met vertrouwen. Aan het einde van de gids begrijp je ook hoe een **aspose tijdelijke licentie** je in staat stelt deze functies te evalueren zonder een volledige aankoop.

## Snelle antwoorden
- **Welke bibliotheek wordt gebruikt?** Aspose.3D for Java  
- **Kan ik de bovenkant van een cylinder offsetten?** Ja, via `setOffsetTop`  
- **Hoe voeg ik een child node toe in Java?** Roep `createChildNode` aan op de root‑node  
- **Naar welk formaat kan ik exporteren?** Wavefront OBJ (`export obj file`)  
- **Heb ik een licentie nodig voor testen?** Een **aspose tijdelijke licentie** is beschikbaar voor evaluatie  

## Wat is een Aspose tijdelijke licentie?

Een Aspose tijdelijke licentie is een gratis evaluatiesleutel die de volledige functionaliteit van Aspose.3D for Java ontgrendelt voor een beperkte periode, meestal 30 dagen, en alle evaluatiewatermerken verwijdert. Deze kan worden gebruikt in elke JVM‑compatibele omgeving, waardoor je productie‑klare 3D‑bestanden kunt genereren tijdens ontwikkeling en testen zonder een volledige licentie aan te schaffen.

## Waarom Aspose.3D voor Java gebruiken?

Aspose.3D for Java biedt een high‑level API die de noodzaak om low‑level mesh‑data te manipuleren elimineert, ondersteunt **30+** exportformaten, en draait op elke JVM, waardoor cross‑platform 3D‑generatie snel en betrouwbaar is. De bibliotheek biedt ook ingebouwde scene‑graph‑hiërarchieën, zodat je je kunt concentreren op geometrie in plaats van op de onderliggende infrastructuur.

## Vereisten

- **Java Development Kit (JDK)** – een compatibele versie geïnstalleerd.  
- **Aspose.3D for Java library** – download de nieuwste JAR van de officiële site **[Aspose.3D for Java download page](https://releases.aspose.com/3d/java/)**.  
- Een IDE naar keuze (Eclipse, IntelliJ IDEA, NetBeans, enz.).  

## Importeer pakketten

De volgende imports brengen de essentiële Aspose.3D‑klassen binnen die nodig zijn om een cylinder te maken en te exporteren.

Importeer de essentiële Aspose.3D‑klassen zoals `Scene`, `Cylinder`, `Node` en `FileFormat` om met 3‑D‑objecten te werken.  
```java
import com.aspose.threed.Cylinder;
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Vector3;


import java.io.IOException;
```

## Stapsgewijze handleiding

### Stap 1: Maak een Java 3D‑scene

`Scene` is de top‑level container die alle nodes, meshes, lichten en camera's bevat in een 3‑D‑omgeving.

`Scene` vertegenwoordigt de root‑container die alle nodes, meshes, lichten en camera's bevat in een 3‑D‑omgeving.  
```java
// ExStart:1
// Create a scene
Scene scene = new Scene();
// ExEnd:1
```

### Stap 2: Initialiseert cylinder met offset bovenkant

`Cylinder` vertegenwoordigt een cilindrisch mesh en biedt eigenschappen zoals radius, hoogte en offset.

`Cylinder` definieert een cilindrisch mesh met eigenschappen voor radius, hoogte en optionele bovenste offset.  
```java
// ExStart:2
// Initialize cylinder
Cylinder cylinder1 = new Cylinder(2, 2, 10, 20, 1, false);
// Set OffsetTop
cylinder1.setOffsetTop(new Vector3(5, 3, 0));
// ExEnd:2
```

### Stap 3: Voeg child node toe in Java – koppel de eerste cylinder

`Node` is een element in de scene‑graph dat geometrie en transformaties kan bevatten.

`Node` is een element in de scene‑graph dat geometrie kan bevatten en transformaties kan toepassen zoals translatie, rotatie of schaalvergroting.  
```java
// ExStart:3
// Create ChildNode
scene.getRootNode().createChildNode(cylinder1).getTransform().setTranslation(10, 0, 0);
// ExEnd:3
```

### Stap 4: Initialiseert een tweede cylinder (geen offset)

`Cylinder` kan ook worden geïnstantieerd zonder een offset om een standaard rechthoekige vorm te creëren.  
```java
// ExStart:4
// Initialize second cylinder without customized OffsetTop
Cylinder cylinder2 = new Cylinder(2, 2, 10, 20, 1, false);
// ExEnd:4
```

### Stap 5: Voeg child node toe in Java – koppel de tweede cylinder

`Node` maakt opnieuw groepering van geometrie mogelijk, waardoor hiërarchische scene‑constructie mogelijk is.  
```java
// ExStart:5
// Create ChildNode
scene.getRootNode().createChildNode(cylinder2);
// ExEnd:5
```

### Stap 6: Java export OBJ – sla de scene op als OBJ

`FileFormat` somt de ondersteunde exportformaten op, zoals OBJ, STL en FBX.

`FileFormat` somt ondersteunde exportformaten op, zoals OBJ, STL en FBX voor het opslaan van scenes.  
```java
// ExStart:6
// Save
scene.save("Your Document Directory" + "CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ);
// ExEnd:6
```

## Hoe een 3d‑model te genereren en OBJ te exporteren in Java

Na het bouwen van de scene, roep je `scene.save("path/CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ)` aan. Deze opdracht schrijft een volledig Wavefront OBJ‑bestand dat alle geometrie, materiaaldefinities en transformatiedata bevat. Omdat er een geldige Aspose tijdelijke licentie is toegepast, bevat het geëxporteerde bestand geen evaluatiewatermerken en kan het direct worden gebruikt in downstream‑applicaties of verdere verwerking.

## Praktijkvoorbeelden

- **Architecturale visualisatie:** Offset‑top cilinders modelleren kolommen die naar het plafond toe taps toelopen.  
- **Mechanische onderdelen:** Maak zuigers of tandwielbehuizingen waarbij het bovenoppervlak opzettelijk verschoven is.  
- **Game‑assets:** Produceer gevarieerde zuilvormen on‑the‑fly, waardoor de behoefte aan handgemaakte meshes vermindert.

## Veelvoorkomende problemen en oplossingen

| Probleem | Reden | Oplossing |
|-------|--------|-----|
| **OBJ‑bestand is leeg** | Scene niet correct opgeslagen of verkeerd pad. | Controleer of de uitvoermap bestaat en je schrijfrechten hebt. |
| **Offset niet toegepast** | Een oudere Aspose.3D‑versie wordt gebruikt. | Update naar de nieuwste bibliotheek waarin `setOffsetTop` wordt ondersteund. |
| **Child node niet zichtbaar** | Transformatie niet toegepast. | Zorg ervoor dat je `getTransform().setTranslation` aanroept na het maken van de child node. |

## Veelgestelde vragen

**Q: Is Aspose.3D compatibel met verschillende Java‑IDE's?**  
A: Ja, het werkt naadloos met Eclipse, IntelliJ IDEA, NetBeans en andere IDE's.

**Q: Kan ik texturen toepassen op de gemaakte 3D‑objecten?**  
A: Absoluut! Gebruik de `Material`‑klasse om texturen en oppervlakte‑eigenschappen toe te wijzen.

**Q: Zijn er licentieopties voor Aspose.3D?**  
A: Er zijn verschillende licentiemodellen beschikbaar; je kunt ze verkennen op de **[Aspose purchase page](https://purchase.aspose.com/buy)**.

**Q: Hoe kan ik hulp krijgen of ervaringen delen?**  
A: Word lid van het **[Aspose.3D community forum](https://forum.aspose.com/c/3d/18)** voor ondersteuning en discussie.

**Q: Is een tijdelijke licentie beschikbaar voor testen?**  
A: Ja, een **aspose tijdelijke licentie** kan worden verkregen voor evaluatie via de **[temporary license request page](https://purchase.aspose.com/temporary-license/)**.

---

**Laatst bijgewerkt:** 2026-12-23  
**Getest met:** Aspose.3D for Java 24.12 (latest)  
**Auteur:** Aspose

---

## Gerelateerde tutorials

- [Hoe cylinder‑modellen te maken met Aspose.3D voor Java](/3d/java/cylinders/)
- [Hoe een cylinder‑ventilatorvorm te maken met Aspose.3D voor Java](/3d/java/cylinders/creating-fan-cylinders/)
- [Child nodes maken en FBX exporteren in Java met Aspose.3D](/3d/java/geometry/build-node-hierarchies/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}