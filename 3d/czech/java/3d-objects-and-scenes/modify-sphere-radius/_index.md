---
date: 2026-12-06
description: Naučte se, jak vytvořit 3D kouli a exportovat soubor OBJ pomocí Aspose.3D,
  přední Java 3D knihovny pro převod 3D modelů.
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
linktitle: 'Vytvořte 3D kouli: Export OBJ pomocí Aspose.3D'
og_description: Vytvořte 3D kouli a exportujte ji jako OBJ pomocí Aspose.3D. Tento
  podrobný návod ukazuje, jak přidat kouli, nastavit její poloměr a uložit model ve
  formátu OBJ.
og_image_alt: 'Guide: create 3d sphere and export OBJ using Aspose.3D'
og_title: Jak vytvořit 3D kouli – Export OBJ pomocí Aspose.3D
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
title: Jak vytvořit 3D kouli – Export OBJ pomocí Aspose.3D
url: /cs/java/3d-objects-and-scenes/modify-sphere-radius/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Vytvořte 3D kouli a exportujte do OBJ

## Úvod

V tomto tutoriálu se naučíte, jak **create 3d sphere**, upravit její poloměr a poté **save 3d as obj** pomocí knihovny Aspose.3D Java. Provedeme vás každým řádkem kódu, vysvětlíme, proč je každý krok důležitý, a poskytneme praktické tipy, abyste mohli tento postup s jistotou začlenit do her, CAD nástrojů nebo vědeckých vizualizací.

## Rychlé odpovědi
- **What is the main goal of this tutorial?** Ukázat, jak vytvořit 3d sphere, upravit její velikost a exportovat model jako OBJ pomocí Javy.  
- **Which library provides the 3D functionality?** Aspose.3D, kompletní **java 3d library tutorial**.  
- **How do I change the sphere size?** Zavolejte `sphere.setRadius(double)` na instanci `Sphere`.  
- **Can I write the OBJ file directly from Java?** Ano—použijte `scene.save("file.obj", FileFormat.WAVEFRONTOBJ)`.  
- **Do I need a license for production?** Bezplatná zkušební verze stačí pro vývoj; pro komerční použití je vyžadována trvalá licence.

## Co je Aspose.3D pro Javu?

Aspose.3D pro Javu je komplexní **java 3d library**, která umožňuje vývojářům vytvářet, upravovat a konvertovat 3D soubory bez externích závislostí. Podporuje více než **50 input and output formats**—včetně OBJ, FBX, STL a GLTF—což umožňuje bezproblémovou integraci do jakéhokoli 3‑D pipeline.

## Proč převádět 3D do OBJ?

Export do OBJ poskytuje univerzálně podporovanou, textovou reprezentaci geometrie, kterou lze číst v jakémkoli 3D nástroji, což je ideální pro rychlé prototypování, výměnu aktiv napříč platformami a snadné ladění dat vrcholů. Protože soubory OBJ jsou lehké a čitelné pro člověka, můžete je v případě potřeby prohlížet nebo upravovat jednoduchým textovým editorem.

## Prerequisites

- Základní znalost programování v Javě.  
- Aspose.3D knihovna nainstalována – stáhněte ji z [Aspose.3D for Java documentation](https://reference.aspose.com/3d/java/).  
- JDK 8 nebo novější nainstalováno na vašem vývojovém počítači.

## Importovat balíčky

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Sphere;

import java.io.IOException;
```

## Jak upravit poloměr koule v Javě?

Poloměr upravíte voláním metody `setRadius` na instanci `Sphere` a následným opětovným uložením scény; tím se geometrie aktualizuje před exportem. Operace vyžaduje jen několik řádků kódu a funguje pro jakoukoli hodnotu s dvojitou přesností, kterou zadáte.

`Sphere` je geometrický primitiv představující kouli v Aspose.3D.

Načtěte objekt `Sphere`, zavolejte `setRadius` s požadovanou hodnotou a poté uložte scénu jako OBJ — tento celý workflow lze provést v pěti stručných krocích. Přístup funguje pro jakýkoli číselný poloměr a zaručuje, že exportovaný OBJ bude přesně odpovídat zadané velikosti.

### Krok 1: Inicializovat scénu

```java
// ExStart:WorkingWithSphereRadius

// initialize a scene
Scene scene = new Scene();
```

**Definition anchor:** Třída `Scene` je nejvyšší kontejner Aspose.3D, který obsahuje geometrii, světla a kamery pro 3D model. Vytvořením `Scene` získáte pracovní prostor, kde můžete přidávat a manipulovat s objekty.

Vytvořením `Scene` získáte kontejner pro veškerou geometrii, světla a kamery. Zde později **add sphere to scene**.

### Krok 2: Inicializovat kouli

```java
// initialize a Sphere
Sphere sphere = new Sphere();
```

**Definition anchor:** Třída `Sphere` představuje geometrický primitiv koule s konfigurovatelným poloměrem, středem a materiálem. Ve výchozím nastavení má poloměr 1.0.

Objekt `Sphere` začíná s výchozím poloměrem 1.0. Považujte ho za prázdné plátno pro tvar, který chcete exportovat.

### Krok 3: Nastavit požadovaný poloměr

**Definition anchor:** Metoda `setRadius(double)` nastavuje poloměr koule ve stejných jednotkách, které používá scéna.  

```java
// set radius
sphere.setRadius(10);
```

Zde **write obj file java**‑style kód, který nastaví přesný poloměr. Nahraďte `10` libovolnou `double` hodnotou, která odpovídá vašim návrhovým požadavkům.

### Krok 4: Přidat kouli do scény

```java
// add sphere to the scene
scene.getRootNode().createChildNode(sphere);
```

Tento řádek **adds sphere to scene** vytvořením podřízeného uzlu pod kořenovým uzlem. Je to okamžik, kdy se geometrie stane součástí grafu scény.

### Krok 5: Exportovat model jako OBJ

```java
// save scene
scene.save("sphere.obj", FileFormat.WAVEFRONTOBJ);
```

**Definition anchor:** Metoda `save(String, FileFormat)` zapisuje celou scénu do souboru ve specifikovaném formátu.  

Metoda `save(String, FileFormat)` zapisuje celou scénu do určeného souboru pomocí zvoleného formátu, například OBJ. Voláním `scene.save` **exports obj file java**‑style efektivně **save scene as obj**. Vygenerovaný `sphere.obj` lze otevřít v libovolném standardním 3D prohlížeči.

## Časté problémy a řešení

| Issue | Solution |
|-------|----------|
| **Sphere appears too small in the viewer** | Ověřte, že je hodnota poloměru nastavena správně; pamatujte, že jednotky jsou libovolné, pokud nepoužijete transformační škálování. |
| **Exported OBJ has no material** | Aspose.3D zapisuje pouze geometrii; přidejte materiál ke kouli, pokud potřebujete textury (`sphere.setMaterial(...)`). |
| **License exception at runtime** | Ujistěte se, že máte načtený buď dočasný, nebo trvalý licenční soubor před vytvořením `Scene`. |

## Často kladené otázky

**Q: Where can I find the documentation for Aspose.3D for Java?**  
A: Můžete se podívat na [Aspose.3D for Java documentation](https://reference.aspose.com/3d/java/) pro komplexní návod.

**Q: How do I download Aspose.3D for Java?**  
A: Stáhněte knihovnu ze stránky vydání: [Download Aspose.3D for Java](https://releases.aspose.com/3d/java/).

**Q: Is there a free trial available for Aspose.3D for Java?**  
A: Ano, vyzkoušejte funkce pomocí bezplatné zkušební verze na [Aspose.3D Free Trial](https://releases.aspose.com/).

**Q: Where can I get support for Aspose.3D for Java?**  
A: Připojte se ke komunitě Aspose na [Aspose.3D Support Forum](https://forum.aspose.com/c/3d/18) pro pomoc a diskuze.

**Q: How can I obtain a temporary license for Aspose.3D?**  
A: Získejte dočasnou licenci na [Temporary License](https://purchase.aspose.com/temporary-license/).

**Q: Can I use this code with other 3D formats like STL?**  
A: Rozhodně — stačí změnit výčtový typ `FileFormat` při volání `scene.save`, např. `FileFormat.STL`.

---

**Last Updated:** 2026-12-06  
**Tested With:** Aspose.3D for Java 24.11  
**Author:** Aspose

## Související tutoriály

- [Jak nastavit normály na 3D objektech v Javě pomocí Aspose.3D Java API](/3d/java/geometry/set-up-normals-on-3d-objects/)
- [Jak vložit texturu do FBX s Javou – Použít materiály na 3D objekty pomocí Aspose.3D](/3d/java/geometry/apply-materials-to-3d-objects/)
- [Jak změnit orientaci roviny a exportovat OBJ v Javě](/3d/java/3d-scenes-and-models/change-plane-orientation/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}