---
date: 2026-12-23
description: Zjistěte, jak použít dočasnou licenci Aspose k vytvoření 3D offsetových
  válců v Javě, přidat podřízené uzly a exportovat model do formátu OBJ.
images:
- /java/cylinders/creating-cylinders-with-offset-top/og-image.png
keywords:
- aspose temporary license
- aspose 3d java
- offset cylinder java
- export obj java
- 3d scene generation
lastmod: 2026-12-23
linktitle: Vytvořte offsetové válce v Javě s dočasnou licencí Aspose
og_description: Objevte, jak dočasná licence Aspose umožňuje vytvářet offset‑top válce
  v Javě s Aspose.3D, připojit podřízené uzly a exportovat scénu do formátu OBJ pro
  hodnocení.
og_image_alt: 'Developer guide: Java code to create a cylinder with offset top and
  export OBJ using Aspose.3D'
og_title: Vytvořte offsetové válce v Javě s dočasnou licencí Aspose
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
title: Vytvořte offsetové válce v Javě s dočasnou licencí Aspose
url: /cs/java/cylinders/creating-cylinders-with-offset-top/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Vytvoření offsetových válců v Javě s dočasnou licencí Aspose

## Úvod

Pokud chcete **create cylinder** objekty s vlastním offsetovým vrcholem v 3D scéně založené na Javě, Aspose.3D proces zjednodušuje. V tomto tutoriálu projdeme každý krok – od nastavení scény po export finálního modelu jako souboru OBJ – abyste mohli s jistotou integrovat válce s offsetovým vrcholem do svých aplikací. Na konci průvodce také pochopíte, jak **aspose temporary license** umožňuje vyhodnotit tyto funkce bez úplného zakoupení.

## Rychlé odpovědi
- **Jaká knihovna se používá?** Aspose.3D for Java  
- **Mohu offsetovat vrchol válce?** Ano, pomocí `setOffsetTop`  
- **Jak přidám podřízený uzel v Javě?** Zavolejte `createChildNode` na kořenovém uzlu  
- **Do jakého formátu mohu exportovat?** Wavefront OBJ (`export obj file`)  
- **Potřebuji licenci pro testování?** **aspose temporary license** je k dispozici pro vyhodnocení  

## Co je dočasná licence Aspose?

Dočasná licence Aspose je bezplatný evaluační klíč, který odemkne kompletní sadu funkcí Aspose.3D pro Java na omezenou dobu, typicky 30 dní, a odstraní všechny evaluační vodoznaky. Lze ji použít v jakémkoli prostředí kompatibilním s JVM, což vám umožní během vývoje a testování generovat produkční 3D soubory bez zakoupení plné licence.

## Proč používat Aspose.3D pro Java?

Aspose.3D pro Java poskytuje vysoceúrovňové API, které eliminuje potřebu manipulovat s nízkoúrovňovými daty mesh, podporuje **30+** exportních formátů a běží na jakémkoli JVM, což umožňuje rychlé a spolehlivé generování 3D napříč platformami. Knihovna také nabízí vestavěné hierarchie grafu scény, takže se můžete soustředit na geometrii místo na infrastrukturu.

## Předpoklady

- **Java Development Kit (JDK)** – nainstalovaná kompatibilní verze.  
- **Aspose.3D for Java library** – stáhněte nejnovější JAR z oficiální stránky **[Aspose.3D for Java download page](https://releases.aspose.com/3d/java/)**.  
- IDE dle vašeho výběru (Eclipse, IntelliJ IDEA, NetBeans, atd.).

## Import balíčků

Následující importy přinášejí nezbytné třídy Aspose.3D potřebné k vytvoření a exportu válce.

Importujte nezbytné třídy Aspose.3D jako `Scene`, `Cylinder`, `Node` a `FileFormat` pro práci s 3‑D objekty.  
```java
import com.aspose.threed.Cylinder;
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Vector3;


import java.io.IOException;
```

## Průvodce krok za krokem

### Krok 1: Vytvoření Java 3D scény

`Scene` je kontejner nejvyšší úrovně, který v 3‑D prostředí obsahuje všechny uzly, meshe, světla a kamery.  
`Scene` představuje kořenový kontejner, který obsahuje všechny uzly, meshe, světla a kamery v 3‑D prostředí.  
```java
// ExStart:1
// Create a scene
Scene scene = new Scene();
// ExEnd:1
```

### Krok 2: Inicializace válce s offsetovým vrcholem

`Cylinder` představuje válcový mesh a poskytuje vlastnosti jako poloměr, výška a offset.  
`Cylinder` definuje válcový mesh s vlastnostmi pro poloměr, výšku a volitelný offset vrcholu.  
```java
// ExStart:2
// Initialize cylinder
Cylinder cylinder1 = new Cylinder(2, 2, 10, 20, 1, false);
// Set OffsetTop
cylinder1.setOffsetTop(new Vector3(5, 3, 0));
// ExEnd:2
```

### Krok 3: Přidání podřízeného uzlu v Javě – připojení prvního válce

`Node` je prvek v grafu scény, který může obsahovat geometrii a transformace.  
`Node` je prvek v grafu scény, který může obsahovat geometrii a aplikovat transformace jako translaci, rotaci nebo škálování.  
```java
// ExStart:3
// Create ChildNode
scene.getRootNode().createChildNode(cylinder1).getTransform().setTranslation(10, 0, 0);
// ExEnd:3
```

### Krok 4: Inicializace druhého válce (bez offsetu)

`Cylinder` může být také vytvořen bez offsetu pro vytvoření standardního rovného tvaru.  
```java
// ExStart:4
// Initialize second cylinder without customized OffsetTop
Cylinder cylinder2 = new Cylinder(2, 2, 10, 20, 1, false);
// ExEnd:4
```

### Krok 5: Přidání podřízeného uzlu v Javě – připojení druhého válce

`Node` opět umožňuje seskupování geometrie, což umožňuje hierarchickou konstrukci scény.  
```java
// ExStart:5
// Create ChildNode
scene.getRootNode().createChildNode(cylinder2);
// ExEnd:5
```

### Krok 6: Java export OBJ – uložení scény jako OBJ

`FileFormat` vyjmenovává podporované exportní formáty jako OBJ, STL a FBX.  
`FileFormat` vyjmenovává podporované exportní formáty jako OBJ, STL a FBX pro ukládání scén.  
```java
// ExStart:6
// Save
scene.save("Your Document Directory" + "CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ);
// ExEnd:6
```

## Jak vygenerovat 3D model a exportovat OBJ v Javě

Po vytvoření scény zavolejte `scene.save("path/CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ)`. Tento příkaz zapíše kompletní soubor Wavefront OBJ, který obsahuje veškerou geometrii, definice materiálů a transformační data. Protože je použita platná dočasná licence Aspose, exportovaný soubor neobsahuje evaluační vodoznaky a může být přímo použit v následných aplikacích nebo dalším zpracování.

## Reálné příklady použití

- **Architektonická vizualizace:** Válce s offsetovým vrcholem modelují sloupy, které se zužují směrem ke stropu.  
- **Mechanické součásti:** Vytvořte písty nebo pouzdra ozubených kol, kde je horní povrch úmyslně posunut.  
- **Herní assety:** Produkujte různorodé tvary sloupů za běhu, čímž snížíte potřebu ručně vytvářených meshů.

## Časté problémy a řešení

| Problém | Důvod | Řešení |
|-------|--------|-----|
| **OBJ file is empty** | Scéna nebyla správně uložena nebo špatná cesta. | Ověřte, že výstupní adresář existuje a máte oprávnění k zápisu. |
| **Offset not applied** | Používáte starší verzi Aspose.3D. | Aktualizujte na nejnovější knihovnu, kde je podporováno `setOffsetTop`. |
| **Child node not visible** | Transformace nebyla aplikována. | Ujistěte se, že po vytvoření podřízeného uzlu zavoláte `getTransform().setTranslation`. |

## Často kladené otázky

**Q: Je Aspose.3D kompatibilní s různými Java IDE?**  
A: Ano, funguje bez problémů s Eclipse, IntelliJ IDEA, NetBeans a dalšími IDE.

**Q: Mohu aplikovat textury na vytvořené 3D objekty?**  
A: Rozhodně! Použijte třídu `Material` k přiřazení textur a povrchových vlastností.

**Q: Existují licenční možnosti pro Aspose.3D?**  
A: K dispozici jsou různé licenční modely; můžete je prozkoumat na **[Aspose purchase page](https://purchase.aspose.com/buy)**.

**Q: Jak mohu získat pomoc nebo sdílet zkušenosti?**  
A: Připojte se k **[Aspose.3D community forum](https://forum.aspose.com/c/3d/18)** pro podporu a diskuzi.

**Q: Je dočasná licence k dispozici pro testování?**  
A: Ano, **aspose temporary license** lze získat pro vyhodnocení na **[temporary license request page](https://purchase.aspose.com/temporary-license/)**.

---

**Poslední aktualizace:** 2026-12-23  
**Testováno s:** Aspose.3D for Java 24.12 (latest)  
**Autor:** Aspose

---

## Související tutoriály

- [Jak vytvořit modely válců s Aspose.3D pro Java](/3d/java/cylinders/)
- [Jak vytvořit tvar větrného válce pomocí Aspose.3D pro Java](/3d/java/cylinders/creating-fan-cylinders/)
- [Vytvoření podřízených uzlů a export FBX v Javě s Aspose.3D](/3d/java/geometry/build-node-hierarchies/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}