---
date: 2026-12-23
description: Dowiedz się, jak używać tymczasowej licencji Aspose do generowania 3‑wymiarowych
  cylindrów z offsetem w Javie, dodawania węzłów potomnych i eksportowania modelu
  jako OBJ.
images:
- /java/cylinders/creating-cylinders-with-offset-top/og-image.png
keywords:
- aspose temporary license
- aspose 3d java
- offset cylinder java
- export obj java
- 3d scene generation
lastmod: 2026-12-23
linktitle: Tworzenie cylindrów z offsetem w Javie przy użyciu tymczasowej licencji
  Aspose
og_description: Odkryj, jak tymczasowa licencja Aspose umożliwia tworzenie cylindrów
  z offsetem‑górnym w Javie przy użyciu Aspose.3D, dołączanie węzłów potomnych i eksport
  sceny do formatu OBJ w celu oceny.
og_image_alt: 'Developer guide: Java code to create a cylinder with offset top and
  export OBJ using Aspose.3D'
og_title: Tworzenie cylindrów z offsetem w Javie przy użyciu tymczasowej licencji
  Aspose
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
title: Tworzenie cylindrów z offsetem w Javie przy użyciu tymczasowej licencji Aspose
url: /pl/java/cylinders/creating-cylinders-with-offset-top/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Utwórz cylindry z przesunięciem w Javie z tymczasową licencją Aspose

## Wprowadzenie

Jeśli chcesz **create cylinder** obiekty z niestandardowym przesunięciem górnej części w scenie 3D opartej na Javie, Aspose.3D upraszcza ten proces. W tym samouczku przeprowadzimy Cię przez każdy krok — od konfiguracji sceny po eksport finalnego modelu jako pliku OBJ — abyś mógł zintegrować cylindry z przesuniętą górą w swoich aplikacjach z pewnością. Po zakończeniu przewodnika zrozumiesz także, jak **aspose temporary license** pozwala ocenić te funkcje bez pełnego zakupu.

## Szybkie odpowiedzi
- **Jakiej biblioteki użyto?** Aspose.3D for Java  
- **Czy mogę przesunąć górę cylindra?** Yes, via `setOffsetTop`  
- **Jak dodać węzeł potomny w Javie?** Call `createChildNode` on the root node  
- **Do jakiego formatu mogę eksportować?** Wavefront OBJ (`export obj file`)  
- **Czy potrzebuję licencji do testowania?** An **aspose temporary license** is available for evaluation  

## Czym jest tymczasowa licencja Aspose?
Tymczasowa licencja Aspose to darmowy klucz ewaluacyjny, który odblokowuje pełny zestaw funkcji Aspose.3D dla Javy na ograniczony okres, zazwyczaj 30 dni, i usuwa wszystkie znaki wodne wersji próbnej. Może być używana w dowolnym środowisku zgodnym z JVM, umożliwiając generowanie gotowych do produkcji plików 3D podczas rozwoju i testów bez zakupu pełnej licencji.

## Dlaczego warto używać Aspose.3D dla Javy?
Aspose.3D dla Javy zapewnia wysokopoziomowe API, które eliminuje potrzebę manipulacji danymi siatki niskiego poziomu, obsługuje **30+** formatów eksportu i działa na dowolnej maszynie JVM, co sprawia, że generowanie 3D w środowisku wieloplatformowym jest szybkie i niezawodne. Biblioteka oferuje również wbudowane hierarchie grafu sceny, dzięki czemu możesz skupić się na geometrii, a nie na infrastrukturze.

## Wymagania wstępne
- **Java Development Kit (JDK)** – zainstalowana kompatybilna wersja.  
- **Aspose.3D for Java library** – pobierz najnowszy JAR ze strony oficjalnej **[Aspose.3D for Java download page](https://releases.aspose.com/3d/java/)**.  
- IDE według wyboru (Eclipse, IntelliJ IDEA, NetBeans, itp.).

## Importowanie pakietów
Poniższe importy wprowadzają niezbędne klasy Aspose.3D potrzebne do utworzenia i eksportu cylindra.  
Importuj niezbędne klasy Aspose.3D, takie jak `Scene`, `Cylinder`, `Node` i `FileFormat`, aby pracować z obiektami 3‑D.  
```java
import com.aspose.threed.Cylinder;
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Vector3;


import java.io.IOException;
```

## Przewodnik krok po kroku

### Krok 1: Utwórz scenę 3D w Javie
`Scene` jest kontenerem najwyższego poziomu, który przechowuje wszystkie węzły, siatki, światła i kamery w środowisku 3‑D.  
`Scene` reprezentuje kontener główny, który zawiera wszystkie węzły, siatki, światła i kamery w środowisku 3‑D.  
```java
// ExStart:1
// Create a scene
Scene scene = new Scene();
// ExEnd:1
```

### Krok 2: Zainicjuj cylinder z przesuniętą górą
`Cylinder` reprezentuje siatkę cylindryczną i udostępnia właściwości takie jak promień, wysokość i przesunięcie.  
`Cylinder` definiuje siatkę cylindryczną z właściwościami promienia, wysokości i opcjonalnego przesunięcia górnej części.  
```java
// ExStart:2
// Initialize cylinder
Cylinder cylinder1 = new Cylinder(2, 2, 10, 20, 1, false);
// Set OffsetTop
cylinder1.setOffsetTop(new Vector3(5, 3, 0));
// ExEnd:2
```

### Krok 3: Dodaj węzeł potomny w Javie – podłącz pierwszy cylinder
`Node` jest elementem w grafie sceny, który może przechowywać geometrię i transformacje.  
`Node` jest elementem w grafie sceny, który może zawierać geometrię i stosować transformacje takie jak translacja, rotacja lub skalowanie.  
```java
// ExStart:3
// Create ChildNode
scene.getRootNode().createChildNode(cylinder1).getTransform().setTranslation(10, 0, 0);
// ExEnd:3
```

### Krok 4: Zainicjuj drugi cylinder (bez przesunięcia)
`Cylinder` może być również utworzony bez przesunięcia, aby stworzyć standardowy kształt o prostych bokach.  
`Cylinder` może być również utworzony bez przesunięcia, aby stworzyć standardowy kształt o prostych bokach.  
```java
// ExStart:4
// Initialize second cylinder without customized OffsetTop
Cylinder cylinder2 = new Cylinder(2, 2, 10, 20, 1, false);
// ExEnd:4
```

### Krok 5: Dodaj węzeł potomny w Javie – podłącz drugi cylinder
`Node` ponownie umożliwia grupowanie geometrii, co pozwala na hierarchiczną konstrukcję sceny.  
`Node` ponownie umożliwia grupowanie geometrii, co pozwala na hierarchiczną konstrukcję sceny.  
```java
// ExStart:5
// Create ChildNode
scene.getRootNode().createChildNode(cylinder2);
// ExEnd:5
```

### Krok 6: Eksport OBJ w Javie – zapisz scenę jako OBJ
`FileFormat` wymienia obsługiwane formaty eksportu, takie jak OBJ, STL i FBX.  
`FileFormat` wymienia obsługiwane formaty eksportu, takie jak OBJ, STL i FBX, służące do zapisywania scen.  
```java
// ExStart:6
// Save
scene.save("Your Document Directory" + "CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ);
// ExEnd:6
```

## Jak wygenerować model 3D i wyeksportować OBJ w Javie
Po skonstruowaniu sceny wywołaj `scene.save("path/CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ)`. To polecenie zapisuje kompletny plik Wavefront OBJ, który zawiera całą geometrię, definicje materiałów i dane transformacji. Ponieważ zastosowano ważną tymczasową licencję Aspose, wyeksportowany plik nie zawiera znaków wodnych wersji próbnej i może być używany bezpośrednio w aplikacjach downstream lub dalszym przetwarzaniu.

## Praktyczne zastosowania
- **Architectural visualisation:** Cylindry z przesuniętą górą modelują kolumny zwężające się w kierunku sufitu.  
- **Mechanical parts:** Twórz tłoki lub obudowy przekładni, w których górna powierzchnia jest celowo przesunięta.  
- **Game assets:** Generuj różnorodne kształty słupów w locie, zmniejszając potrzebę ręcznie tworzonych siatek.

## Typowe problemy i rozwiązania

| Problem | Powód | Rozwiązanie |
|-------|--------|-----|
| **OBJ file is empty** | Scena nie została zapisana poprawnie lub ścieżka jest nieprawidłowa. | Sprawdź, czy katalog wyjściowy istnieje i masz uprawnienia do zapisu. |
| **Offset not applied** | Używana jest starsza wersja Aspose.3D. | Zaktualizuj do najnowszej biblioteki, w której obsługiwane jest `setOffsetTop`. |
| **Child node not visible** | Transformacja nie została zastosowana. | Upewnij się, że wywołujesz `getTransform().setTranslation` po utworzeniu węzła potomnego. |

## Najczęściej zadawane pytania

**Q: Czy Aspose.3D jest kompatybilny z różnymi IDE Java?**  
A: Tak, działa bezproblemowo z Eclipse, IntelliJ IDEA, NetBeans i innymi IDE.

**Q: Czy mogę zastosować tekstury do utworzonych obiektów 3D?**  
A: Oczywiście! Użyj klasy `Material`, aby przypisać tekstury i właściwości powierzchni.

**Q: Czy istnieją opcje licencjonowania Aspose.3D?**  
A: Dostępne są różne modele licencjonowania; możesz je przeglądać na **[Aspose purchase page](https://purchase.aspose.com/buy)**.

**Q: Jak mogę uzyskać pomoc lub podzielić się doświadczeniami?**  
A: Dołącz do **[Aspose.3D community forum](https://forum.aspose.com/c/3d/18)**, aby uzyskać wsparcie i dyskusję.

**Q: Czy tymczasowa licencja jest dostępna do testów?**  
A: Tak, **aspose temporary license** można uzyskać w celu oceny na **[temporary license request page](https://purchase.aspose.com/temporary-license/)**.

---

**Ostatnia aktualizacja:** 2026-12-23  
**Testowano z:** Aspose.3D for Java 24.12 (latest)  
**Autor:** Aspose

---

## Powiązane samouczki

- [Jak tworzyć modele cylindrów z Aspose.3D dla Javy](/3d/java/cylinders/)
- [Jak stworzyć kształt wachlarza cylindrów używając Aspose.3D dla Javy](/3d/java/cylinders/creating-fan-cylinders/)
- [Tworzenie węzłów potomnych i eksport FBX w Javie z Aspose.3D](/3d/java/geometry/build-node-hierarchies/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}