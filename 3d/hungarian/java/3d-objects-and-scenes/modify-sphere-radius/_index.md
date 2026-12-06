---
date: 2026-12-06
description: Ismerje meg, hogyan hozhat létre 3D gömböt, és exportálhat OBJ fájlt
  az Aspose.3D segítségével, a vezető Java 3D könyvtárat a 3D modellek konvertálásához.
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
linktitle: 'Készítsen 3D gömböt: OBJ exportálás az Aspose.3D-vel'
og_description: Készítsen 3D gömböt, és exportálja OBJ formátumba az Aspose.3D használatával.
  Ez a lépésről‑lépésre útmutató bemutatja a gömb hozzáadását, a sugár beállítását,
  és a modell OBJ formátumban történő mentését.
og_image_alt: 'Guide: create 3d sphere and export OBJ using Aspose.3D'
og_title: Hogyan készítsünk 3D gömböt – OBJ exportálás az Aspose.3D-vel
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
title: Hogyan készítsünk 3D gömböt – OBJ exportálás az Aspose.3D-vel
url: /hu/java/3d-objects-and-scenes/modify-sphere-radius/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 3D gömb létrehozása és exportálása OBJ

## Bevezetés

Ebben az útmutatóban megtanulja, hogyan **hozzon létre 3D gömböt**, állítsa be a sugarát, és ezután **mentse a 3D-t OBJ formátumba** az Aspose.3D Java könyvtár segítségével. Lépésről lépésre végigvezetjük a kódsorokon, elmagyarázzuk, miért fontos minden lépés, és gyakorlati tippeket adunk, hogy magabiztosan beépíthesse ezt a munkafolyamatot játékokba, CAD-eszközökbe vagy tudományos vizualizációkba.

## Gyors válaszok
- **Mi a fő célja ennek az útmutatónak?** A bemutatáshoz, hogyan hozhatunk létre 3D gömböt, módosíthatjuk méretét, és exportálhatjuk a modellt OBJ formátumba Java használatával.
- **Melyik könyvtár biztosítja a 3D funkcionalitást?** Aspose.3D, egy teljes körű **java 3d library tutorial**.
- **Hogyan változtathatom meg a gömb méretét?** Hívja a `sphere.setRadius(double)` metódust a `Sphere` példányon.
- **Írhatok OBJ fájlt közvetlenül Java-ból?** Igen—használja a `scene.save("file.obj", FileFormat.WAVEFRONTOBJ)` metódust.
- **Szükségem van licencre a termeléshez?** A fejlesztéshez elegendő egy ingyenes próba; kereskedelmi felhasználáshoz állandó licenc szükséges.

## Mi az Aspose.3D for Java?

Az Aspose.3D for Java egy átfogó **java 3d library**, amely lehetővé teszi a fejlesztők számára, hogy külső függőségek nélkül hozzanak létre, szerkesszenek és konvertáljanak 3D fájlokat. Több mint **50 bemeneti és kimeneti formátumot** támogat—köztük OBJ, FBX, STL és GLTF—lehetővé téve a zökkenőmentes integrációt bármely 3‑D folyamatba.

## Miért konvertáljuk a 3D-t OBJ formátumba?

Az OBJ-be exportálás egy univerzálisan támogatott, egyszerű szöveges reprezentációt biztosít a geometriáról, amelyet bármely 3D eszköz be tud olvasni, így ideális gyors prototípuskészítéshez, platformok közötti eszközcseréhez és a csúcspont adatok könnyű hibakereséséhez. Mivel az OBJ fájlok könnyűek és ember által olvashatóak, szükség esetén egyszerű szövegszerkesztővel is megtekinthetők vagy módosíthatók.

## Előfeltételek

- Alapvető Java programozási ismeretek.  
- Aspose.3D könyvtár telepítve – töltse le a [Aspose.3D for Java documentation](https://reference.aspose.com/3d/java/) oldalról.  
- JDK 8 vagy újabb telepítve a fejlesztői gépen.

## Csomagok importálása

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Sphere;

import java.io.IOException;
```

## Hogyan módosítsuk a gömb sugarát Java-ban?

A sugarat a `setRadius` metódus hívásával módosíthatja egy `Sphere` példányon, majd újra menti a jelenetet; ez frissíti a geometriát az exportálás előtt. A művelet csak néhány kódsort igényel, és bármilyen dupla pontosságú értékkel működik.  
`Sphere` egy geometriai primitív, amely egy gömböt reprezentál az Aspose.3D-ben.  
Töltse be a `Sphere` objektumot, hívja a `setRadius` metódust a kívánt értékkel, majd mentse a jelenetet OBJ formátumba—ez a teljes munkafolyamat öt tömör lépésben elvégezhető. A megközelítés bármilyen numerikus sugárral működik, és garantálja, hogy az exportált OBJ pontosan a megadott méretet tükrözi.

### 1. lépés: Jelenet inicializálása

```java
// ExStart:WorkingWithSphereRadius

// initialize a scene
Scene scene = new Scene();
```

**Definition anchor:** A `Scene` osztály az Aspose.3D felső szintű konténere, amely geometriát, fényeket és kamerákat tartalmaz egy 3D modellhez. A `Scene` létrehozása egy munkaterületet biztosít, ahol objektumokat adhat hozzá és manipulálhat.  
A `Scene` létrehozása egy tárolót biztosít minden geometria, fény és kamera számára. Itt fogjuk később **gömb hozzáadása a jelenethez**.

### 2. lépés: Gömb inicializálása

```java
// initialize a Sphere
Sphere sphere = new Sphere();
```

**Definition anchor:** A `Sphere` osztály egy geometriai gömb primitívet reprezentál, amelynek sugara, középpontja és anyaga konfigurálható. Alapértelmezés szerint 1,0 sugárral indul.  
A `Sphere` objektum alapértelmezett 1,0 sugárral indul. Tekintse egy üres vászonnak a kívánt alak exportálásához.

### 3. lépés: A kívánt sugár beállítása

**Definition anchor:** A `setRadius(double)` metódus beállítja a gömb sugarát ugyanabban az egységben, amelyet a jelenet használ.  

```java
// set radius
sphere.setRadius(10);
```

Itt **write obj file java**‑stílusú kódot írunk, amely beállítja a pontos sugarat. Cserélje a `10`‑et bármely `double` értékre, amely megfelel a tervezési követelményeinek.

### 4. lépés: Gömb hozzáadása a jelenethez

```java
// add sphere to the scene
scene.getRootNode().createChildNode(sphere);
```

Ez a sor **gömb hozzáadása a jelenethez** egy gyermekcsomópont létrehozásával a gyökércsomópont alatt. Ez az a pillanat, amikor a geometria a jelenet gráfjának részévé válik.

### 5. lépés: Modell exportálása OBJ formátumba

```java
// save scene
scene.save("sphere.obj", FileFormat.WAVEFRONTOBJ);
```

**Definition anchor:** A `save(String, FileFormat)` metódus a teljes jelenetet a megadott formátumban egy fájlba írja.  
A `save(String, FileFormat)` metódus a teljes jelenetet a megadott fájlba írja a választott formátummal, például OBJ. A `scene.save` hívása **exports obj file java**‑stílusban, hatékonyan **save scene as obj**. A generált `sphere.obj` bármely szabványos 3D nézőben megnyitható.

## Gyakori problémák és megoldások

| Probléma | Megoldás |
|----------|----------|
| **A gömb túl kicsinek tűnik a nézőben** | Ellenőrizze, hogy a sugár értéke helyesen van beállítva; ne feledje, hogy az egységek tetszőlegesek, hacsak nem alkalmaz skálázási transzformációt. |
| **Az exportált OBJ-nek nincs anyaga** | Az Aspose.3D csak geometriát ír; ha textúrára van szüksége, adjon anyagot a gömbhöz (`sphere.setMaterial(...)`). |
| **Licenckivétel futásidőben** | Győződjön meg róla, hogy a `Scene` létrehozása előtt betöltött egy ideiglenes vagy állandó licencfájlt. |

## Gyakran feltett kérdések

**Q: Hol találom az Aspose.3D for Java dokumentációját?**  
A: A [Aspose.3D for Java documentation](https://reference.aspose.com/3d/java/) részletes útmutatót nyújt.

**Q: Hogyan tölthetem le az Aspose.3D for Java-t?**  
A: Töltse le a könyvtárat a kiadási oldalról: [Download Aspose.3D for Java](https://releases.aspose.com/3d/java/).

**Q: Elérhető ingyenes próba az Aspose.3D for Java-hoz?**  
A: Igen, a funkciókat ingyenes próba verzióval fedezheti fel a [Aspose.3D Free Trial](https://releases.aspose.com/) oldalon.

**Q: Hol kaphatok támogatást az Aspose.3D for Java-hoz?**  
A: Csatlakozzon az Aspose közösséghez a [Aspose.3D Support Forum](https://forum.aspose.com/c/3d/18) oldalon segítségért és megbeszélésekért.

**Q: Hogyan szerezhetek ideiglenes licencet az Aspose.3D-hez?**  
A: Ideiglenes licencet a [Temporary License](https://purchase.aspose.com/temporary-license/) oldalon szerezhet.

**Q: Használhatom ezt a kódot más 3D formátumokkal, például STL-lel?**  
A: Természetesen – csak cserélje a `FileFormat` enumot a `scene.save` hívásakor, például `FileFormat.STL`.

---

**Utolsó frissítés:** 2026-12-06  
**Tesztelve a következővel:** Aspose.3D for Java 24.11  
**Szerző:** Aspose

## Kapcsolódó útmutatók

- [Hogyan állítsuk be a normálvektorokat 3D objektumokon Java-ban az Aspose.3D Java API használatával](/3d/java/geometry/set-up-normals-on-3d-objects/)
- [Hogyan ágyazzunk be textúrát FBX-be Java-val – Anyagok alkalmazása 3D objektumokra az Aspose.3D segítségével](/3d/java/geometry/apply-materials-to-3d-objects/)
- [Hogyan változtassuk meg a sík orientációját és exportáljunk OBJ-t Java-ban](/3d/java/3d-scenes-and-models/change-plane-orientation/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}