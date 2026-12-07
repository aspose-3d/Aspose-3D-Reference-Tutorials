---
date: 2026-12-06
description: Leer hoe je een 3D-sfeer maakt en een OBJ‑bestand exporteert met Aspose.3D,
  de toonaangevende Java‑3D‑bibliotheek voor het converteren van 3D‑modellen.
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
linktitle: 'Maak 3D-sfeer: Export OBJ met Aspose.3D'
og_description: Maak een 3D-sfeer en exporteer deze als OBJ met Aspose.3D. Deze stapsgewijze
  gids laat zien hoe je een sfeer toevoegt, de straal instelt en het model opslaat
  in OBJ‑formaat.
og_image_alt: 'Guide: create 3d sphere and export OBJ using Aspose.3D'
og_title: Hoe maak je een 3D-sfeer – Export OBJ met Aspose.3D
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
title: Hoe maak je een 3D-sfeer – Export OBJ met Aspose.3D
url: /nl/java/3d-objects-and-scenes/modify-sphere-radius/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Maak 3d-sfeer en exporteer naar OBJ

## Inleiding

In deze tutorial leer je hoe je een **3d-sfeer maakt**, de straal aanpast, en vervolgens **opslaat als OBJ** met behulp van de Aspose.3D Java‑bibliotheek. We lopen elke regel code door, leggen uit waarom elke stap belangrijk is, en geven praktische tips zodat je deze workflow met vertrouwen kunt integreren in games, CAD‑tools of wetenschappelijke visualisaties.

## Snelle antwoorden
- **Wat is het hoofddoel van deze tutorial?** Om te demonstreren hoe je een 3d-sfeer maakt, de grootte wijzigt en het model exporteert als OBJ met Java.
- **Welke bibliotheek levert de 3D‑functionaliteit?** Aspose.3D, een volledige **java 3d library tutorial**.
- **Hoe wijzig ik de grootte van de sfeer?** Roep `sphere.setRadius(double)` aan op de `Sphere`‑instantie.
- **Kan ik het OBJ‑bestand direct vanuit Java schrijven?** Ja—gebruik `scene.save("file.obj", FileFormat.WAVEFRONTOBJ)`.
- **Heb ik een licentie nodig voor productie?** Een gratis proefversie is voldoende voor ontwikkeling; een permanente licentie is vereist voor commercieel gebruik.

## Wat is Aspose.3D voor Java?

Aspose.3D voor Java is een uitgebreide **java 3d library** die ontwikkelaars in staat stelt 3D‑bestanden te maken, bewerken en converteren zonder externe afhankelijkheden. Het ondersteunt meer dan **50 invoer‑ en uitvoerformaten**—inclusief OBJ, FBX, STL en GLTF—waardoor naadloze integratie in elke 3‑D‑pipeline mogelijk is.

## Waarom 3D naar OBJ converteren?

Exporteren naar OBJ levert een universeel ondersteunde, platte‑tekstrepresentatie van geometrie op die door elk 3D‑tool kan worden gelezen, waardoor het ideaal is voor snelle prototyping, cross‑platform asset‑uitwisseling en eenvoudige debugging van vertex‑data. Omdat OBJ‑bestanden lichtgewicht en mens‑leesbaar zijn, kun je ze indien nodig inspecteren of aanpassen met een eenvoudige teksteditor.

## Voorvereisten

- Basiskennis van Java‑programmeren.  
- Aspose.3D‑bibliotheek geïnstalleerd – download deze via de [Aspose.3D for Java documentation](https://reference.aspose.com/3d/java/).  
- JDK 8 of hoger geïnstalleerd op je ontwikkelmachine.

## Pakketten importeren

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Sphere;

import java.io.IOException;
```

## Hoe de straal van de sfeer in Java wijzigen?

Je wijzigt de straal door de `setRadius`‑methode aan te roepen op een `Sphere`‑instantie, waarna je de scène opnieuw opslaat; dit werkt de geometrie bij vóór export. De bewerking vereist slechts een paar regels code en werkt voor elke double‑precisie‑waarde die je opgeeft.

`Sphere` is een geometrisch primitief dat een sfeer in Aspose.3D vertegenwoordigt.

Laad het `Sphere`‑object, roep `setRadius` aan met de gewenste waarde, en sla vervolgens de scène op als OBJ—deze volledige workflow kan in vijf beknopte stappen worden uitgevoerd. De aanpak werkt voor elke numerieke straal en garandeert dat de geëxporteerde OBJ exact de opgegeven grootte weergeeft.

### Stap 1: Initialiseert een scène

```java
// ExStart:WorkingWithSphereRadius

// initialize a scene
Scene scene = new Scene();
```

**Definitie‑anker:** De `Scene`‑klasse is de top‑level container van Aspose.3D die geometrie, lichten en camera's voor een 3D‑model bevat. Het maken van een `Scene` geeft je een werkruimte waarin je objecten kunt toevoegen en manipuleren.

Een `Scene` creëert een container voor alle geometrie, lichten en camera's. Hier zullen we later **sfeer aan scène toevoegen**.

### Stap 2: Initialiseert een sfeer

```java
// initialize a Sphere
Sphere sphere = new Sphere();
```

**Definitie‑anker:** De `Sphere`‑klasse vertegenwoordigt een geometrisch sferisch primitief met een configureerbare straal, centrum en materiaal. Standaard start hij met een straal van 1,0.

Een `Sphere`‑object begint met een standaardstraal van 1,0. Beschouw het als een leeg canvas voor de vorm die je wilt exporteren.

### Stap 3: Stel de gewenste straal in

**Definitie‑anker:** De `setRadius(double)`‑methode stelt de straal van de sfeer in dezelfde eenheden als de scène.  

```java
// set radius
sphere.setRadius(10);
```

Hier schrijven we **obj‑bestand java**‑stijl code die de exacte straal instelt. Vervang `10` door elke `double`‑waarde die past bij je ontwerpvereisten.

### Stap 4: Voeg de sfeer toe aan de scène

```java
// add sphere to the scene
scene.getRootNode().createChildNode(sphere);
```

Deze regel **voegt sfeer toe aan scène** door een kind‑node onder de root‑node te creëren. Het is het moment waarop de geometrie deel wordt van de scène‑grafiek.

### Stap 5: Exporteer het model als OBJ

```java
// save scene
scene.save("sphere.obj", FileFormat.WAVEFRONTOBJ);
```

**Definitie‑anker:** De `save(String, FileFormat)`‑methode schrijft de volledige scène naar een bestand in het opgegeven formaat.  

De `save(String, FileFormat)`‑methode schrijft de volledige scène naar het opgegeven bestand met het gekozen formaat, zoals OBJ. Het aanroepen van `scene.save` **exporteert obj‑bestand java**‑stijl, effectief **slaat scène op als obj**. Het gegenereerde `sphere.obj` kan worden geopend in elke standaard 3D‑viewer.

## Veelvoorkomende problemen en oplossingen

| Probleem | Oplossing |
|----------|-----------|
| **Sfeer verschijnt te klein in de viewer** | Controleer of de straalwaarde correct is ingesteld; onthoud dat eenheden willekeurig zijn tenzij je een schaaltransformatie toepast. |
| **Geëxporteerde OBJ heeft geen materiaal** | Aspose.3D schrijft alleen geometrie; voeg een materiaal toe aan de sfeer als je texturen nodig hebt (`sphere.setMaterial(...)`). |
| **Licentie‑exception tijdens runtime** | Zorg ervoor dat je een tijdelijke of permanente licentiebestand hebt geladen voordat je de `Scene` maakt. |

## Veelgestelde vragen

**V: Waar kan ik de documentatie voor Aspose.3D voor Java vinden?**  
A: Raadpleeg de [Aspose.3D for Java documentation](https://reference.aspose.com/3d/java/) voor uitgebreide begeleiding.

**V: Hoe download ik Aspose.3D voor Java?**  
A: Download de bibliotheek vanaf de releases‑pagina: [Download Aspose.3D for Java](https://releases.aspose.com/3d/java/).

**V: Is er een gratis proefversie beschikbaar voor Aspose.3D voor Java?**  
A: Ja, verken de functies met een gratis proefversie via [Aspose.3D Free Trial](https://releases.aspose.com/).

**V: Waar kan ik ondersteuning krijgen voor Aspose.3D voor Java?**  
A: Word lid van de Aspose‑community op het [Aspose.3D Support Forum](https://forum.aspose.com/c/3d/18) voor hulp en discussies.

**V: Hoe kan ik een tijdelijke licentie voor Aspose.3D verkrijgen?**  
A: Verkrijg een tijdelijke licentie via [Temporary License](https://purchase.aspose.com/temporary-license/).

**V: Kan ik deze code gebruiken met andere 3D‑formaten zoals STL?**  
A: Absoluut – wijzig simpelweg de `FileFormat`‑enum bij het aanroepen van `scene.save`, bijv. `FileFormat.STL`.

---

**Laatst bijgewerkt:** 2026-12-06  
**Getest met:** Aspose.3D for Java 24.11  
**Auteur:** Aspose

## Gerelateerde tutorials

- [How to Set Normals on 3D Objects in Java Using Aspose.3D Java API](/3d/java/geometry/set-up-normals-on-3d-objects/)
- [How to Embed Texture in FBX with Java – Apply Materials to 3D Objects using Aspose.3D](/3d/java/geometry/apply-materials-to-3d-objects/)
- [How to Change Plane Orientation and Export OBJ in Java](/3d/java/3d-scenes-and-models/change-plane-orientation/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}