---
date: 2026-12-06
description: Leer hoe je units definieert en een scene exporteert naar FBX in Java
  met Aspose.3D. Deze stap‑voor‑stap gids toont het instellen van de application name,
  measurement units en het ophalen van 3D scene information.
images:
- /java/3d-scenes-and-models/get-scene-information/og-image.png
keywords:
- how to define units
- add custom metadata
- export scene to fbx
- how to export fbx
- export ascii fbx
lastmod: 2026-12-06
linktitle: Hoe FBX opslaan en 3D Scene Info ophalen in Java
og_description: Leer hoe je units definieert en een scene exporteert naar FBX in Java
  met Aspose.3D. De gids behandelt het instellen van de application name, measurement
  units en het ophalen van 3D scene info in enkele stappen.
og_image_alt: Guide showing how to define units and export a 3D scene to FBX using
  Aspose.3D Java
og_title: Hoe units definiëren en scene exporteren naar FBX in Java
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
title: Hoe units definiëren en scene exporteren naar FBX in Java
url: /nl/java/3d-scenes-and-models/get-scene-information/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe eenheden definiëren en scène exporteren naar FBX in Java

## Introductie

Als je op zoek bent naar een duidelijke, praktische gids over **hoe eenheden te definiëren** en **een scène te exporteren naar FBX** terwijl je bruikbare metadata uit je 3D‑scènes haalt, ben je hier aan het juiste adres. In deze tutorial lopen we elke stap door met behulp van de **Aspose.3D for Java**‑bibliotheek: van het maken van een scène, **het instellen van de applicatienaam**, **het definiëren van meeteenheden**, tot uiteindelijk **het exporteren van de scène naar FBX**. Aan het einde heb je een kant‑klaar FBX‑bestand dat de asset‑informatie bevat die je nodig hebt voor downstream‑pijplijnen.

## Snelle antwoorden
- **Wat is het primaire doel?** Exporteer een scène naar FBX die aangepaste asset‑informatie bevat.  
- **Welke bibliotheek wordt gebruikt?** Aspose.3D for Java.  
- **Heb ik een licentie nodig?** Een gratis proefversie werkt voor ontwikkeling; een commerciële licentie is vereist voor productie.  
- **Kan ik de meeteenheden wijzigen?** Ja – gebruik `setUnitName` en `setUnitScaleFactor`.  
- **Waar wordt de output opgeslagen?** Naar het pad dat je opgeeft in `scene.save(...)`.  

## Vereisten

Voordat we beginnen, zorg dat je het volgende hebt:

- Een degelijke kennis van de basis Java‑syntaxis.  
- **Aspose.3D for Java** gedownload en aan je project toegevoegd (je kunt het verkrijgen via de officiële [Aspose 3D downloadpagina](https://releases.aspose.com/3d/java/)).  
- Je favoriete Java‑IDE (IntelliJ IDEA, Eclipse, NetBeans, enz.) correct geconfigureerd.

## Pakketten importeren

In je Java‑bronbestand importeer je de Aspose.3D‑klassen die scenebehandeling en bestandsformaatondersteuning bieden.

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
```

> **Pro tip:** Houd de importlijst minimaal om onnodige afhankelijkheden te vermijden en de compile‑tijden te verbeteren.

## Hoe eenheden definiëren voor een 3D‑scène?

`AssetInfo` is het object dat metadata op scenenniveau bevat, zoals eenheden, applicatienaam en aangepaste gebruikersdata. Je definieert eenheden door `scene.getAssetInfo().setUnitName("yourUnit")` en `scene.getAssetInfo().setUnitScaleFactor(value)` aan te roepen. Dit vertelt Aspose.3D de schaal in de echte wereld van elk geometrie‑vertex, zodat downstream‑applicaties het model correct interpreteren.

Het `AssetInfo`‑object slaat de eenheidsnaam en schaalfactor op, en maakt deel uit van de metadata‑container van de scène.

## Wat is het proces voor het opslaan van een FBX‑bestand?

Om een scène op te slaan als een FBX‑bestand maak je een `Scene`, stel je eventuele gewenste asset‑metadata in, definieer je de meeteenheid, en roep je vervolgens `scene.save(path, FileFormat.FBX7500ASCII)` aan. Deze volgorde schrijft geometrie, materialen en metadata naar een ASCII‑FBX die kan worden geïnspecteerd of geïmporteerd door downstream‑tools.

### Stap 1: een 3D‑scène initialiseren

De `Scene`‑klasse is de top‑level container van Aspose.3D die een volledige 3D‑scène vertegenwoordigt, inclusief geometrie, lichten, camera's en metadata. Maak eerst een lege `Scene`‑object aan. Dit wordt de container voor alle geometrie, lichten, camera's en asset‑metadata.

```java
// ExStart:AddAssetInformationToScene
Scene scene = new Scene();
```

### Hoe de applicatienaam instellen in Java

Het `AssetInfo`‑object slaat metadata op zoals applicatienaam, leverancier en versie voor de scène. Het toevoegen van aangepaste metadata helpt downstream‑tools de bron van het bestand te identificeren. Gebruik het `AssetInfo`‑object om **de applicatienaam** (en leverancier) **in te stellen** voordat je het bestand opslaat.

```java
scene.getAssetInfo().setApplicationName("Egypt");
scene.getAssetInfo().setApplicationVendor("Manualdesk");
```

> **Waarom dit belangrijk is:** Veel pijplijnen filteren of taggen assets op basis van de oorspronkelijke applicatie, waardoor deze stap essentieel is voor grote projecten.

### Stap 3: meeteenheden definiëren

Het eenhedensysteem bepaalt de schaal in de echte wereld van de scène; Aspose.3D laat je een eenheidsnaam en een schaalfactor ten opzichte van meters opgeven. In dit voorbeeld gebruiken we een oud Egyptisch eenheid genaamd “pole” met een aangepaste schaalfactor.

```java
scene.getAssetInfo().setUnitName("pole");
scene.getAssetInfo().setUnitScaleFactor(0.6);
```

> **Tip:** Pas `unitScaleFactor` aan om overeen te komen met de werkelijke grootte van je modellen; 1.0 vertegenwoordigt een 1‑op‑1‑mapping met de gekozen eenheid.

### Stap 4: scène exporteren naar FBX

Nu de asset‑informatie is toegevoegd, slaan we de scène op als een FBX‑bestand. De optie `FileFormat.FBX7500ASCII` produceert een mens‑leesbare ASCII‑FBX, wat handig is voor debugging.

```java
String MyDir = "Your Document Directory";
MyDir = MyDir + "InformationToScene.fbx";
scene.save(MyDir, FileFormat.FBX7500ASCII);
System.out.println("\nAsset information added successfully to Scene.\nFile saved at " + MyDir);
// ExEnd:AddAssetInformationToScene
```

> **Onthoud:** Vervang `"Your Document Directory"` door een absoluut pad of een pad relatief ten opzichte van de werkmap van je project.

## Waarom een scène exporteren naar FBX met Aspose.3D?

Aspose.3D ondersteunt **50+ invoer‑ en uitvoerformaten** en kan scènes van honderden pagina's verwerken zonder het volledige bestand in het geheugen te laden, waardoor je volledige controle hebt over het geëxporteerde bestand—metadata, eenheden en geometrie—zonder een zware 3D‑authoring‑applicatie nodig te hebben. Dit maakt geautomatiseerde asset‑generatie, batchverwerking en server‑side conversies snel en betrouwbaar.

## Veelvoorkomende gebruikssituaties

- **Game‑asset‑pijplijnen** – embed makerinformatie direct in FBX‑bestanden voor versie‑tracking.  
- **Architecturale visualisatie** – sla projectspecifieke eenheden op om schaalfouten te voorkomen bij import in render‑engines.  
- **Geautomatiseerde rapportage** – genereer FBX‑bestanden on‑the‑fly met metadata die downstream‑analyse‑tools kunnen lezen.  
- **Cloud‑gebaseerde 3D‑services** – programmeerbaar scènes maken en exporteren zonder GUI, perfect voor SaaS‑platformen.

## Problemen oplossen & tips

| Probleem | Oplossing |
|----------|-----------|
| **Bestand niet gevonden na opslaan** | Controleer of `MyDir` naar een bestaande map wijst en dat je applicatie schrijfrechten heeft. |
| **Eenheden verschijnen onjuist in externe viewer** | Controleer `unitScaleFactor` nogmaals; sommige viewers verwachten meters als basiseenheid. |
| **Asset‑metadata ontbreekt** | Zorg ervoor dat je `scene.getAssetInfo()` **vóór** het opslaan aanroept; wijzigingen die na `save()` worden gemaakt, worden niet bewaard. |
| **Prestatieknelpunt bij grote scènes** | Gebruik `scene.optimize()` vóór het opslaan om het geheugenverbruik te verminderen. |
| **ASCII FBX is te groot** | Schakel over naar binaire FBX door `FileFormat.FBX7500` te gebruiken (zie FAQ). |

## Veelgestelde vragen

**V: Hoe verander ik het uitvoerformaat naar binaire FBX?**  
Vervang `FileFormat.FBX7500ASCII` door `FileFormat.FBX7500` bij het aanroepen van `scene.save(...)`.

**V: Kan ik aangepaste, door de gebruiker gedefinieerde metadata toevoegen naast de ingebouwde asset‑velden?**  
Ja, gebruik `scene.getUserData().add("Key", "Value")` om extra sleutel‑waardeparen in te sluiten.

**V: Ondersteunt Aspose.3D andere exportformaten zoals OBJ of GLTF?**  
Dat doet het. Verander eenvoudig de `FileFormat`‑enum naar `OBJ` of `GLTF2` indien nodig.

**V: Welke Java‑versie is vereist?**  
Aspose.3D for Java ondersteunt Java 8 en later.

**V: Is het mogelijk een bestaande FBX te laden, de asset‑info te wijzigen en opnieuw op te slaan?**  
Absoluut. Laad het bestand met `new Scene("input.fbx")`, wijzig `scene.getAssetInfo()`, en sla vervolgens op.

---

**Laatst bijgewerkt:** 2026-12-06  
**Getest met:** Aspose.3D for Java 24.11  
**Auteur:** Aspose

## Gerelateerde tutorials

- [3D-bestandsgrootte verkleinen – Scènes comprimeren met Aspose.3D voor Java](/3d/java/3d-scenes-and-models/compress-3d-scenes/)
- [Hoe vector3-kleur instellen in Java: Diffuse-kleur wijzigen en 3D-eigenschappen beheren in Java-scènes met Aspose.3D](/3d/java/3d-scenes-and-models/managing-3d-properties-scenes/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}