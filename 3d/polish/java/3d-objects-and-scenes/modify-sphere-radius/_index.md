---
date: 2026-12-06
description: Dowiedz się, jak stworzyć sferę 3D i wyeksportować plik OBJ przy użyciu
  Aspose.3D, wiodącej biblioteki Java 3D do konwertowania modeli 3D.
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
linktitle: 'Stwórz sferę 3D: Eksport OBJ z Aspose.3D'
og_description: Stwórz sferę 3D i wyeksportuj ją jako OBJ z Aspose.3D. Ten poradnik
  krok po kroku pokazuje, jak dodać sferę, ustawić jej promień oraz zapisać model
  w formacie OBJ.
og_image_alt: 'Guide: create 3d sphere and export OBJ using Aspose.3D'
og_title: Jak stworzyć sferę 3D – Eksport OBJ z Aspose.3D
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
title: Jak stworzyć sferę 3D – Eksport OBJ z Aspose.3D
url: /pl/java/3d-objects-and-scenes/modify-sphere-radius/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Utwórz sferę 3D i wyeksportuj do OBJ

## Wprowadzenie

W tym samouczku nauczysz się, jak **utworzyć sferę 3D**, dostosować jej promień i następnie **zapisać 3D jako OBJ** przy użyciu biblioteki Aspose.3D Java. Przejdziemy przez każdy wiersz kodu, wyjaśnimy, dlaczego każdy krok ma znaczenie, i podamy praktyczne wskazówki, abyś mógł włączyć ten przepływ pracy do gier, narzędzi CAD lub wizualizacji naukowych z pewnością.

## Szybkie odpowiedzi
- **Jaki jest główny cel tego samouczka?** Aby pokazać, jak utworzyć sferę 3D, zmodyfikować jej rozmiar i wyeksportować model jako OBJ przy użyciu Javy.
- **Która biblioteka zapewnia funkcjonalność 3D?** Aspose.3D, pełnoprawny **samouczek biblioteki java 3d**.
- **Jak zmienić rozmiar sfery?** Wywołaj `sphere.setRadius(double)` na instancji `Sphere`.
- **Czy mogę zapisać plik OBJ bezpośrednio z Javy?** Tak — użyj `scene.save("file.obj", FileFormat.WAVEFRONTOBJ)`.
- **Czy potrzebuję licencji do produkcji?** Darmowa wersja próbna wystarczy do rozwoju; stała licencja jest wymagana do użytku komercyjnego.

## Czym jest Aspose.3D dla Javy?

Aspose.3D dla Javy to kompleksowa **biblioteka java 3d**, która umożliwia programistom tworzenie, edytowanie i konwertowanie plików 3D bez zewnętrznych zależności. Obsługuje ponad **50 formatów wejściowych i wyjściowych** — w tym OBJ, FBX, STL i GLTF — co pozwala na płynną integrację w dowolnym łańcuchu przetwarzania 3‑D.

## Dlaczego konwertować 3D do OBJ?

Eksport do OBJ zapewnia uniwersalnie obsługiwaną, tekstową reprezentację geometrii, którą może odczytać dowolne narzędzie 3D, co czyni ją idealną do szybkiego prototypowania, wymiany zasobów między platformami oraz łatwego debugowania danych wierzchołków. Ponieważ pliki OBJ są lekkie i czytelne dla człowieka, możesz je przeglądać lub modyfikować prostym edytorem tekstu w razie potrzeby.

## Wymagania wstępne

- Podstawowa znajomość programowania w Javie.  
- Biblioteka Aspose.3D zainstalowana – pobierz ją z [dokumentacji Aspose.3D for Java](https://reference.aspose.com/3d/java/).  
- Zainstalowany JDK 8 lub nowszy na Twojej maszynie deweloperskiej.

## Importowanie pakietów

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Sphere;

import java.io.IOException;
```

## Jak zmodyfikować promień sfery w Javie?

Modyfikujesz promień, wywołując metodę `setRadius` na instancji `Sphere`, a następnie ponownie zapisując scenę; aktualizuje to geometrię przed eksportem. Operacja wymaga tylko kilku linii kodu i działa dla dowolnej wartości podwójnej precyzji, którą podasz.  
`Sphere` jest prymitywem geometrycznym reprezentującym sferę w Aspose.3D.  
Załaduj obiekt `Sphere`, wywołaj `setRadius` z żądaną wartością, a następnie zapisz scenę jako OBJ — cały ten przepływ pracy można wykonać w pięciu zwięzłych krokach. Podejście działa dla dowolnego promienia liczbowego i zapewnia, że wyeksportowany OBJ odzwierciedla dokładny rozmiar, który określisz.

### Krok 1: Inicjalizacja sceny

```java
// ExStart:WorkingWithSphereRadius

// initialize a scene
Scene scene = new Scene();
```

**Definition anchor:** Klasa `Scene` jest najwyższym kontenerem Aspose.3D, który przechowuje geometrię, światła i kamery dla modelu 3D. Tworzenie `Scene` zapewnia przestrzeń roboczą, w której możesz dodawać i manipulować obiektami.  
Tworzenie `Scene` daje Ci kontener dla całej geometrii, świateł i kamer. To miejsce, w którym później **dodamy sferę do sceny**.

### Krok 2: Inicjalizacja sfery

```java
// initialize a Sphere
Sphere sphere = new Sphere();
```

**Definition anchor:** Klasa `Sphere` reprezentuje prymityw geometrycznej sfery z konfigurowalnym promieniem, środkiem i materiałem. Domyślnie rozpoczyna się z promieniem 1.0.  
Obiekt `Sphere` zaczyna się z domyślnym promieniem 1.0. Traktuj go jako czyste płótno dla kształtu, który chcesz wyeksportować.

### Krok 3: Ustaw żądany promień

**Definition anchor:** Metoda `setRadius(double)` ustawia promień sfery w tych samych jednostkach, które są używane w scenie.  

```java
// set radius
sphere.setRadius(10);
```

Tutaj **piszemy kod w stylu Java** zapisujący plik OBJ, który ustawia dokładny promień. Zastąp `10` dowolną wartością `double`, która spełnia Twoje wymagania projektowe.

### Krok 4: Dodaj sferę do sceny

```java
// add sphere to the scene
scene.getRootNode().createChildNode(sphere);
```

Ta linia **dodaje sferę do sceny** poprzez utworzenie węzła potomnego pod węzłem głównym. To moment, w którym geometria staje się częścią grafu sceny.

### Krok 5: Eksportuj model jako OBJ

```java
// save scene
scene.save("sphere.obj", FileFormat.WAVEFRONTOBJ);
```

**Definition anchor:** Metoda `save(String, FileFormat)` zapisuje całą scenę do pliku w określonym formacie.  

Metoda `save(String, FileFormat)` zapisuje całą scenę do określonego pliku przy użyciu wybranego formatu, takiego jak OBJ. Wywołanie `scene.save` **eksportuje plik OBJ w stylu Java**, skutecznie **zapisując scenę jako OBJ**. Wygenerowany `sphere.obj` może być otwarty w dowolnym standardowym przeglądarce 3D.

## Typowe problemy i rozwiązania

| Problem | Rozwiązanie |
|-------|----------|
| **Sfera wydaje się za mała w przeglądarce** | Sprawdź, czy wartość promienia jest ustawiona poprawnie; pamiętaj, że jednostki są arbitralne, chyba że zastosujesz transformację skalowania. |
| **Wyeksportowany OBJ nie ma materiału** | Aspose.3D zapisuje tylko geometrię; dodaj materiał do sfery, jeśli potrzebujesz tekstur (`sphere.setMaterial(...)`). |
| **Wyjątek licencyjny w czasie wykonywania** | Upewnij się, że przed utworzeniem `Scene` załadowany jest plik licencji tymczasowej lub stałej. |

## Najczęściej zadawane pytania

**Q: Gdzie mogę znaleźć dokumentację Aspose.3D dla Javy?**  
A: Możesz odnieść się do [dokumentacji Aspose.3D for Java](https://reference.aspose.com/3d/java/) aby uzyskać kompleksowe wskazówki.

**Q: Jak pobrać Aspose.3D dla Javy?**  
A: Pobierz bibliotekę ze strony wydań: [Download Aspose.3D for Java](https://releases.aspose.com/3d/java/).

**Q: Czy dostępna jest darmowa wersja próbna Aspose.3D dla Javy?**  
A: Tak, wypróbuj funkcje w darmowej wersji próbnej, odwiedzając [Aspose.3D Free Trial](https://releases.aspose.com/).

**Q: Gdzie mogę uzyskać wsparcie dla Aspose.3D dla Javy?**  
A: Dołącz do społeczności Aspose na [Aspose.3D Support Forum](https://forum.aspose.com/c/3d/18) w celu uzyskania pomocy i dyskusji.

**Q: Jak uzyskać tymczasową licencję dla Aspose.3D?**  
A: Uzyskaj tymczasową licencję, odwiedzając [Temporary License](https://purchase.aspose.com/temporary-license/).

**Q: Czy mogę używać tego kodu z innymi formatami 3D, takimi jak STL?**  
A: Oczywiście — wystarczy zmienić enum `FileFormat` przy wywołaniu `scene.save`, np. `FileFormat.STL`.

---

**Ostatnia aktualizacja:** 2026-12-06  
**Testowano z:** Aspose.3D for Java 24.11  
**Autor:** Aspose

## Powiązane samouczki

- [Jak ustawić normalne na obiektach 3D w Javie przy użyciu Aspose.3D Java API](/3d/java/geometry/set-up-normals-on-3d-objects/)
- [Jak osadzić teksturę w FBX w Javie – zastosować materiały do obiektów 3D przy użyciu Aspose.3D](/3d/java/geometry/apply-materials-to-3d-objects/)
- [Jak zmienić orientację płaszczyzny i wyeksportować OBJ w Javie](/3d/java/3d-scenes-and-models/change-plane-orientation/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}