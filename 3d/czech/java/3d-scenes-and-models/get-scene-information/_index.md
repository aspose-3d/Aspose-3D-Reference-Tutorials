---
date: 2026-12-06
description: Naučte se, jak definovat jednotky a exportovat scénu do FBX v Javě pomocí
  Aspose.3D. Tento krok‑za‑krokem průvodce ukazuje nastavení názvu aplikace, měrných
  jednotek a získávání informací o 3D scéně.
images:
- /java/3d-scenes-and-models/get-scene-information/og-image.png
keywords:
- how to define units
- add custom metadata
- export scene to fbx
- how to export fbx
- export ascii fbx
lastmod: 2026-12-06
linktitle: Jak uložit FBX a získat informace o 3D scéně v Javě
og_description: Naučte se, jak definovat jednotky a exportovat scénu do FBX v Javě
  s Aspose.3D. Průvodce zahrnuje nastavení názvu aplikace, měrných jednotek a získávání
  informací o 3D scéně během několika kroků.
og_image_alt: Guide showing how to define units and export a 3D scene to FBX using
  Aspose.3D Java
og_title: Jak definovat jednotky a exportovat scénu do FBX v Javě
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
title: Jak definovat jednotky a exportovat scénu do FBX v Javě
url: /cs/java/3d-scenes-and-models/get-scene-information/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak definovat jednotky a exportovat scénu do FBX v Javě

## Úvod

Pokud hledáte jasný, praktický návod, **jak definovat jednotky** a **exportovat scénu do FBX** a zároveň získat užitečná metadata z vašich 3D scén, jste na správném místě. V tomto tutoriálu projdeme každý krok pomocí knihovny **Aspose.3D for Java**: od vytvoření scény, **nastavení názvu aplikace**, **definování měrných jednotek**, až po **export scény do FBX**. Na konci budete mít připravený soubor FBX, který nese potřebné informace o assetech pro další pipeline.

## Rychlé odpovědi
- **Jaký je hlavní cíl?** Exportovat scénu do FBX, která obsahuje vlastní informace o assetech.  
- **Která knihovna se používá?** Aspose.3D for Java.  
- **Potřebuji licenci?** Pro vývoj stačí bezplatná zkušební verze; pro produkci je vyžadována komerční licence.  
- **Mohu změnit měrné jednotky?** Ano – použijte `setUnitName` a `setUnitScaleFactor`.  
- **Kam se ukládá výstup?** Na cestu, kterou zadáte v `scene.save(...)`.  

## Předpoklady

Než začneme, ujistěte se, že máte:

- Pevné základy syntaxe Java.  
- **Aspose.3D for Java** stažený a přidaný do projektu (můžete jej získat na oficiální [Aspose 3D download page](https://releases.aspose.com/3d/java/)).  
- Oblíbené Java IDE (IntelliJ IDEA, Eclipse, NetBeans atd.) řádně nastavené.

## Import balíčků

Ve vašem Java souboru importujte třídy Aspose.3D, které poskytují manipulaci se scénou a podporu formátů souborů.

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
```

> **Tip:** Udržujte seznam importů co nejmenší, abyste se vyhnuli zbytečným závislostem a zrychlili kompilaci.

## Jak definovat jednotky pro 3D scénu?

`AssetInfo` je objekt, který uchovává metadata na úrovni scény, jako jsou jednotky, název aplikace a vlastní uživatelská data. Jednotky definujete voláním `scene.getAssetInfo().setUnitName("yourUnit")` a `scene.getAssetInfo().setUnitScaleFactor(value)`. Tím říkáte Aspose.3D skutečnou měřítkovou velikost každého vrcholu geometrie, což zajišťuje, že downstream aplikace model interpretují správně.

Objekt `AssetInfo` ukládá název jednotky a měřítkový faktor a je součástí kontejneru metadat scény.

## Jaký je postup pro uložení souboru FBX?

Pro uložení scény jako souboru FBX vytvoříte `Scene`, nastavíte požadovaná metadata assetu, definujete měrnou jednotku a poté zavoláte `scene.save(path, FileFormat.FBX7500ASCII)`. Tento sled zapíše geometrii, materiály i metadata do ASCII FBX, který lze prohlížet nebo importovat do downstream nástrojů.

### Krok 1: inicializace 3D scény

Třída `Scene` je vrcholovým kontejnerem Aspose.3D, který představuje celou 3D scénu, včetně geometrie, světel, kamer a metadat. Nejprve vytvořte prázdný objekt `Scene`. Ten bude sloužit jako kontejner pro veškerou geometrii, světla, kamery a metadata assetu.

```java
// ExStart:AddAssetInformationToScene
Scene scene = new Scene();
```

### Jak nastavit název aplikace v Javě

Objekt `AssetInfo` ukládá metadata jako název aplikace, dodavatele a verzi scény. Přidání vlastních metadat pomáhá downstream nástrojům identifikovat zdroj souboru. Použijte objekt `AssetInfo` k **nastavení názvu aplikace** (a dodavatele) před uložením souboru.

```java
scene.getAssetInfo().setApplicationName("Egypt");
scene.getAssetInfo().setApplicationVendor("Manualdesk");
```

> **Proč je to důležité:** Mnoho pipeline filtruje nebo označuje assety podle původní aplikace, což činí tento krok nezbytným pro velké projekty.

### Krok 3: definování měrných jednotek

Systém jednotek určuje reálné měřítko scény; Aspose.3D vám umožňuje specifikovat název jednotky a měřítkový faktor relativně k metrům. V tomto příkladu používáme starověkou egyptskou jednotku zvanou „pole“ s vlastním měřítkovým faktorem.

```java
scene.getAssetInfo().setUnitName("pole");
scene.getAssetInfo().setUnitScaleFactor(0.6);
```

> **Tip:** Upravit `unitScaleFactor` tak, aby odpovídal skutečné velikosti vašich modelů; 1.0 představuje 1‑k‑1 mapování s vybranou jednotkou.

### Krok 4: export scény do FBX

Jakmile jsou informace o assetu připojeny, uložíme scénu jako soubor FBX. Volba `FileFormat.FBX7500ASCII` vytváří čitelný ASCII FBX, což je užitečné pro ladění.

```java
String MyDir = "Your Document Directory";
MyDir = MyDir + "InformationToScene.fbx";
scene.save(MyDir, FileFormat.FBX7500ASCII);
System.out.println("\nAsset information added successfully to Scene.\nFile saved at " + MyDir);
// ExEnd:AddAssetInformationToScene
```

> **Pamatujte:** Nahraďte `"Your Document Directory"` absolutní cestou nebo cestou relativní k pracovním adresářům vašeho projektu.

## Proč exportovat scénu do FBX s Aspose.3D?

Aspose.3D podporuje **více než 50 vstupních a výstupních formátů** a dokáže zpracovat scény o stovkách stránek, aniž by načítal celý soubor do paměti, což vám dává plnou kontrolu nad exportovaným souborem — metadata, jednotky i geometrií — bez nutnosti těžké 3D autorizační aplikace. To umožňuje automatizovanou tvorbu assetů, dávkové zpracování a konverze na serveru rychle a spolehlivě.

## Běžné případy použití

- **Pipeline herních assetů** — vložit informace o tvůrci přímo do FBX souborů pro sledování verzí.  
- **Architektonická vizualizace** — uložit projekt‑specifické jednotky, aby se předešlo chybám měřítka při importu do renderovacích enginů.  
- **Automatizované reportování** — generovat FBX soubory za běhu s metadaty, která mohou downstream analytické nástroje číst.  
- **Cloudové 3D služby** — programově vytvářet a exportovat scény bez GUI, ideální pro SaaS platformy.

## Řešení problémů a tipy

| Problém | Řešení |
|-------|----------|
| **Soubor nenalezen po uložení** | Ověřte, že `MyDir` ukazuje na existující složku a že má aplikace oprávnění k zápisu. |
| **Jednotky se zobrazují nesprávně v externím prohlížeči** | Zkontrolujte `unitScaleFactor`; některé prohlížeče očekávají metry jako základní jednotku. |
| **Metadata assetu chybí** | Ujistěte se, že voláte `scene.getAssetInfo()` **před** uložením; změny provedené po `save()` nebudou zachovány. |
| **Úzké hrdlo výkonu u velkých scén** | Použijte `scene.optimize()` před uložením pro snížení využití paměti. |
| **ASCII FBX je příliš velký** | Přepněte na binární FBX pomocí `FileFormat.FBX7500` (viz FAQ). |

## Často kladené otázky

**Q: Jak změnit výstupní formát na binární FBX?**  
A: Nahraďte `FileFormat.FBX7500ASCII` za `FileFormat.FBX7500` při volání `scene.save(...)`.

**Q: Mohu přidat vlastní uživatelem definovaná metadata nad rámec vestavěných polí assetu?**  
A: Ano, použijte `scene.getUserData().add("Key", "Value")` pro vložení dalších párů klíč‑hodnota.

**Q: Podporuje Aspose.3D i jiné exportní formáty jako OBJ nebo GLTF?**  
A: Ano. Stačí změnit výčet `FileFormat` na `OBJ` nebo `GLTF2` podle potřeby.

**Q: Jaká verze Javy je vyžadována?**  
A: Aspose.3D for Java podporuje Java 8 a novější.

**Q: Je možné načíst existující FBX, upravit jeho asset info a znovu uložit?**  
A: Rozhodně. Načtěte soubor pomocí `new Scene("input.fbx")`, upravte `scene.getAssetInfo()` a poté uložte.

---

**Poslední aktualizace:** 2026-12-06  
**Testováno s:** Aspose.3D for Java 24.11  
**Autor:** Aspose

## Související tutoriály

- [Reduce 3D File Size – Compress Scenes with Aspose.3D for Java](/3d/java/3d-scenes-and-models/compress-3d-scenes/)
- [How to set vector3 color java: Change Diffuse Color and Manage 3D Properties in Java Scenes using Aspose.3D](/3d/java/3d-scenes-and-models/managing-3d-properties-scenes/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}