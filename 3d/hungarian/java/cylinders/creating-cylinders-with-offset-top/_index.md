---
date: 2026-12-23
description: Ismerje meg, hogyan használhatja az Aspose temporary license-t 3D offset
  hengerek generálásához Java-ban, gyermekcsomópontok hozzáadásához, és a modell OBJ
  formátumba exportálásához.
images:
- /java/cylinders/creating-cylinders-with-offset-top/og-image.png
keywords:
- aspose temporary license
- aspose 3d java
- offset cylinder java
- export obj java
- 3d scene generation
lastmod: 2026-12-23
linktitle: Offset hengereket létrehozni Java-ban egy Aspose temporary license használatával
og_description: Fedezze fel, hogyan teszi lehetővé az Aspose temporary license, hogy
  offset‑top hengereket hozzon létre Java-ban az Aspose.3D segítségével, gyermekcsomópontokat
  csatoljon, és a jelenetet OBJ formátumba exportálja értékelés céljából.
og_image_alt: 'Developer guide: Java code to create a cylinder with offset top and
  export OBJ using Aspose.3D'
og_title: Offset hengereket létrehozni Java-ban egy Aspose temporary license használatával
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
title: Offset hengereket létrehozni Java-ban egy Aspose temporary license használatával
url: /hu/java/cylinders/creating-cylinders-with-offset-top/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Offset hengerek létrehozása Java-ban egy Aspose ideiglenes licenccel

## Bevezetés

Ha **create cylinder** objektumokat szeretne létrehozni egy egyedi eltolású tetejű Java‑alapú 3D jelenetben, az Aspose.3D egyszerűvé teszi a folyamatot. Ebben az útmutatóban minden lépést végigvezetünk – a jelenet beállításától a végső modell OBJ fájlként történő exportálásáig – hogy magabiztosan integrálhassa az offset‑top hengereket alkalmazásaiba. A végére megérti, hogyan teszi lehetővé egy **aspose temporary license** ezeket a funkciókat teljes vásárlás nélkül.

## Gyors válaszok
- **Melyik könyvtár van használatban?** Aspose.3D for Java  
- **Eltolhatom-e a henger tetejét?** Yes, via `setOffsetTop`  
- **Hogyan adhatok hozzá egy gyermek csomópontot Java-ban?** Call `createChildNode` on the root node  
- **Melyik formátumba exportálhatok?** Wavefront OBJ (`export obj file`)  
- **Szükségem van licencre a teszteléshez?** An **aspose temporary license** is available for evaluation  

## Mi az Aspose temporary license?

Az Aspose temporary license egy ingyenes kiértékelő kulcs, amely feloldja az Aspose.3D for Java teljes funkciókészletét korlátozott időre, általában 30 napra, és eltávolítja az összes kiértékelési vízjelet. Bármely JVM‑kompatibilis környezetben használható, lehetővé téve, hogy fejlesztés és tesztelés során termelésre kész 3D fájlokat generáljon anélkül, hogy teljes licencet vásárolna.

## Miért használjuk az Aspose.3D for Java-t?

Az Aspose.3D for Java egy magas szintű API-t biztosít, amely megszünteti az alacsony szintű háló adat manipulálásának szükségességét, **30+** export formátumot támogat, és bármely JVM-en fut, így a keresztplatformos 3D generálás gyors és megbízható. A könyvtár beépített jelenet‑graf hierarchiákat is kínál, így a geometriai részletekre koncentrálhat ahelyett, hogy a csővezetékekkel foglalkozna.

## Előfeltételek

- **Java Development Kit (JDK)** – egy kompatibilis verzió telepítve.  
- **Aspose.3D for Java library** – töltse le a legújabb JAR-t a hivatalos oldalról **[Aspose.3D for Java download page](https://releases.aspose.com/3d/java/)**.  
- A választott IDE (Eclipse, IntelliJ IDEA, NetBeans, stb.).

## Csomagok importálása

Az alábbi importok hozzák be a szükséges Aspose.3D osztályokat a henger létrehozásához és exportálásához.

Importálja a szükséges Aspose.3D osztályokat, mint a `Scene`, `Cylinder`, `Node` és `FileFormat`, a 3‑D objektumokkal való munkához.  
```java
import com.aspose.threed.Cylinder;
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Vector3;


import java.io.IOException;
```

## Lépésről‑lépésre útmutató

### 1. lépés: Java 3D jelenet létrehozása

`Scene` a felső szintű tároló, amely minden csomópontot, hálót, fényt és kamerát tartalmaz egy 3‑D környezetben.

`Scene` a gyökér tároló, amely minden csomópontot, hálót, fényt és kamerát tartalmaz egy 3‑D környezetben.  
```java
// ExStart:1
// Create a scene
Scene scene = new Scene();
// ExEnd:1
```

### 2. lépés: Henger inicializálása eltolásos tetejével

`Cylinder` egy hengeres hálót képvisel, és olyan tulajdonságokat biztosít, mint a sugár, magasság és eltolás.

`Cylinder` egy hengeres hálót definiál sugár, magasság és opcionális felső eltolás tulajdonságokkal.  
```java
// ExStart:2
// Initialize cylinder
Cylinder cylinder1 = new Cylinder(2, 2, 10, 20, 1, false);
// Set OffsetTop
cylinder1.setOffsetTop(new Vector3(5, 3, 0));
// ExEnd:2
```

### 3. lépés: Gyermek csomópont hozzáadása Java – az első henger csatolása

`Node` egy elem a jelenet gráfjában, amely geometriát és transzformációkat tarthat.

`Node` egy elem a jelenet gráfjában, amely geometriát tartalmazhat és transzformációkat alkalmazhat, például eltolást, forgatást vagy méretezést.  
```java
// ExStart:3
// Create ChildNode
scene.getRootNode().createChildNode(cylinder1).getTransform().setTranslation(10, 0, 0);
// ExEnd:3
```

### 4. lépés: Második henger inicializálása (eltolás nélkül)

`Cylinder` eltolás nélkül is példányosítható, hogy egy szabványos, egyenes oldalú alakzatot hozzon létre.

`Cylinder` eltolás nélkül is példányosítható, hogy egy szabványos, egyenes oldalú alakzatot hozzon létre.  
```java
// ExStart:4
// Initialize second cylinder without customized OffsetTop
Cylinder cylinder2 = new Cylinder(2, 2, 10, 20, 1, false);
// ExEnd:4
```

### 5. lépés: Gyermek csomópont hozzáadása Java – a második henger csatolása

`Node` újra lehetővé teszi a geometria csoportosítását, támogatva a hierarchikus jelenet felépítését.

`Node` újra lehetővé teszi a geometria csoportosítását, támogatva a hierarchikus jelenet felépítését.  
```java
// ExStart:5
// Create ChildNode
scene.getRootNode().createChildNode(cylinder2);
// ExEnd:5
```

### 6. lépés: Java export OBJ – a jelenet mentése OBJ-ként

`FileFormat` felsorolja a támogatott export formátumokat, mint az OBJ, STL és FBX.

`FileFormat` felsorolja a támogatott export formátumokat, például OBJ, STL és FBX, a jelenetek mentéséhez.  
```java
// ExStart:6
// Save
scene.save("Your Document Directory" + "CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ);
// ExEnd:6
```

## Hogyan generáljunk 3d modellt és exportáljunk OBJ-t Java-ban

Miután felépítette a jelenetet, hívja meg a `scene.save("path/CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ)` parancsot. Ez a parancs egy teljes Wavefront OBJ fájlt ír, amely tartalmazza az összes geometriát, anyagleírást és transzformációs adatot. Mivel egy érvényes Aspose temporary license van alkalmazva, az exportált fájl nem tartalmaz kiértékelési vízjelet, és közvetlenül felhasználható a downstream alkalmazásokban vagy további feldolgozásban.

## Valós példák

- **Architectural visualisation:** Offset‑top hengerek oszlopokat modelleznek, amelyek a mennyezet felé fokozatosan keskenyülnek.  
- **Mechanical parts:** Pistonneket vagy fogaskerék házakat hoz létre, ahol a felső felület szándékosan el van tolva.  
- **Game assets:** Változatos oszlop alakzatokat állít elő valós időben, csökkentve a kézzel készített hálók szükségességét.

## Gyakori problémák és megoldások

| Probléma | Ok | Megoldás |
|----------|----|----------|
| **OBJ fájl üres** | A jelenet nincs megfelelően mentve vagy rossz az útvonal. | Ellenőrizze, hogy a kimeneti könyvtár létezik, és van írási jogosultsága. |
| **Az eltolás nem került alkalmazásra** | Régebbi Aspose.3D verzió használata. | Frissítsen a legújabb könyvtárra, ahol a `setOffsetTop` támogatott. |
| **A gyermek csomópont nem látható** | A transzformáció nem lett alkalmazva. | Győződjön meg róla, hogy a gyermek csomópont létrehozása után meghívja a `getTransform().setTranslation`-t. |

## Gyakran feltett kérdések

**Q: Az Aspose.3D kompatibilis különböző Java IDE-kkel?**  
A: Igen, zökkenőmentesen működik az Eclipse, IntelliJ IDEA, NetBeans és más IDE-k esetén.

**Q: Alkalmazhatok textúrákat a létrehozott 3D objektumokra?**  
A: Természetesen! Használja a `Material` osztályt a textúrák és felületi tulajdonságok hozzárendeléséhez.

**Q: Vannak licencelési lehetőségek az Aspose.3D-hez?**  
A: Különböző licencmodellek érhetők el; megtekintheti őket a **[Aspose purchase page](https://purchase.aspose.com/buy)** oldalon.

**Q: Hogyan kaphatok segítséget vagy oszthatok meg tapasztalatokat?**  
A: Csatlakozzon a **[Aspose.3D community forum](https://forum.aspose.com/c/3d/18)**-hoz támogatás és beszélgetés céljából.

**Q: Elérhető-e ideiglenes licenc teszteléshez?**  
A: Igen, egy **aspose temporary license** kérhető kiértékeléshez a **[temporary license request page](https://purchase.aspose.com/temporary-license/)** oldalon.

---

**Utolsó frissítés:** 2026-12-23  
**Tesztelve ezzel:** Aspose.3D for Java 24.12 (latest)  
**Szerző:** Aspose

---



## Kapcsolódó útmutatók

- [Hogyan hozzunk létre henger modelleket az Aspose.3D for Java-val](/3d/java/cylinders/)
- [Hogyan hozzunk létre henger ventilátor alakzatot az Aspose.3D for Java-val](/3d/java/cylinders/creating-fan-cylinders/)
- [Gyermek csomópontok létrehozása és FBX exportálása Java-ban az Aspose.3D-val](/3d/java/geometry/build-node-hierarchies/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}