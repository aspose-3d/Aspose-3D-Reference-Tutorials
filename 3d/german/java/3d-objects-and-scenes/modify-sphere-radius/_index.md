---
date: 2026-12-06
description: Erfahren Sie, wie Sie eine 3D‑Kugel erstellen und eine OBJ‑Datei mit
  Aspose.3D exportieren, der führenden Java‑3D‑Bibliothek zum Konvertieren von 3D‑Modellen.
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
linktitle: '3D‑Kugel erstellen: OBJ exportieren mit Aspose.3D'
og_description: Erstellen Sie eine 3D‑Kugel und exportieren Sie sie als OBJ mit Aspose.3D.
  Diese Schritt‑für‑Schritt‑Anleitung zeigt, wie man eine Kugel hinzufügt, ihren Radius
  festlegt und das Modell im OBJ‑Format speichert.
og_image_alt: 'Guide: create 3d sphere and export OBJ using Aspose.3D'
og_title: Wie man eine 3D‑Kugel erstellt – OBJ exportieren mit Aspose.3D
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
title: Wie man eine 3D‑Kugel erstellt – OBJ exportieren mit Aspose.3D
url: /de/java/3d-objects-and-scenes/modify-sphere-radius/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Erstelle 3d Kugel und exportiere sie als OBJ

## Einleitung

In diesem Tutorial lernen Sie, wie man **3d sphere** erstellt, ihren Radius anpasst und dann **3d as obj** mit der Aspose.3D Java library speichert. Wir gehen jede Codezeile durch, erklären, warum jeder Schritt wichtig ist, und geben Ihnen praktische Tipps, damit Sie diesen Workflow mit Vertrauen in Spiele, CAD‑Tools oder wissenschaftliche Visualisierungen einbinden können.

## Schnelle Antworten
- **What is the main goal of this tutorial?** To demonstrate how to create 3d sphere, modify its size, and export the model as OBJ using Java.
- **Which library provides the 3D functionality?** Aspose.3D, a full‑featured **java 3d library tutorial**.
- **How do I change the sphere size?** Call `sphere.setRadius(double)` on the `Sphere` instance.
- **Can I write the OBJ file directly from Java?** Yes—use `scene.save("file.obj", FileFormat.WAVEFRONTOBJ)`.
- **Do I need a license for production?** A free trial is fine for development; a permanent license is required for commercial use.

## Was ist Aspose.3D für Java?

Aspose.3D für Java ist eine umfassende **java 3d library**, die Entwicklern ermöglicht, 3D‑Dateien zu erstellen, zu bearbeiten und zu konvertieren, ohne externe Abhängigkeiten. Sie unterstützt mehr als **50 input and output formats**—including OBJ, FBX, STL, and GLTF—allowing seamless integration into any 3‑D pipeline.

## Warum 3D in OBJ konvertieren?

Der Export nach OBJ liefert eine universell unterstützte, reine Textdarstellung der Geometrie, die von jedem 3D‑Tool gelesen werden kann, und ist ideal für schnelles Prototyping, plattformübergreifenden Asset‑Austausch und einfaches Debuggen von Vertex‑Daten. Da OBJ‑Dateien leichtgewichtig und menschenlesbar sind, können Sie sie bei Bedarf mit einem einfachen Texteditor inspizieren oder ändern.

## Voraussetzungen

- Grundlegende Java‑Programmierkenntnisse.  
- Aspose.3D library installed – download it from the [Aspose.3D for Java documentation](https://reference.aspose.com/3d/java/).  
- JDK 8 oder später auf Ihrem Entwicklungsrechner installiert.

## Pakete importieren

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Sphere;

import java.io.IOException;
```

## Wie ändert man den Kugelradius in Java?

Sie modifizieren den Radius, indem Sie die Methode `setRadius` an einer `Sphere`‑Instanz aufrufen und anschließend die Szene erneut speichern; dadurch wird die Geometrie vor dem Export aktualisiert. Der Vorgang erfordert nur wenige Codezeilen und funktioniert für jeden von Ihnen angegebenen double‑Präzisionswert.

`Sphere` ist ein geometrisches Primitive, das eine Kugel in Aspose.3D darstellt.

Laden Sie das `Sphere`‑Objekt, rufen Sie `setRadius` mit dem gewünschten Wert auf und speichern Sie dann die Szene als OBJ — dieser gesamte Workflow kann in fünf knappen Schritten durchgeführt werden. Der Ansatz funktioniert für jeden numerischen Radius und stellt sicher, dass das exportierte OBJ exakt die von Ihnen angegebene Größe widerspiegelt.

### Schritt 1: Szene initialisieren

```java
// ExStart:WorkingWithSphereRadius

// initialize a scene
Scene scene = new Scene();
```

**Definition anchor:** Die Klasse `Scene` ist Aspose.3D's top‑level container that holds geometry, lights, and cameras for a 3D model. Creating a `Scene` gives you a workspace where you can add and manipulate objects.

Das Erstellen einer `Scene` liefert Ihnen einen Container für alle Geometrien, Lichter und Kameras. Dies ist der Ort, an dem wir später **Kugel zur Szene hinzufügen**.

### Schritt 2: Kugel initialisieren

```java
// initialize a Sphere
Sphere sphere = new Sphere();
```

**Definition anchor:** Die Klasse `Sphere` represents a geometric sphere primitive with a configurable radius, center, and material. By default it starts with a radius of 1.0.

Ein `Sphere`‑Objekt beginnt mit einem Standardradius von 1,0. Betrachten Sie es als leere Leinwand für die Form, die Sie exportieren möchten.

### Schritt 3: Gewünschten Radius festlegen

**Definition anchor:** Die Methode `setRadius(double)` sets the sphere’s radius in the same units used by the scene.  

```java
// set radius
sphere.setRadius(10);
```

Hier schreiben wir **write obj file java**‑stiligen Code, der den genauen Radius festlegt. Ersetzen Sie `10` durch einen beliebigen `double`‑Wert, der Ihren Designanforderungen entspricht.

### Schritt 4: Kugel zur Szene hinzufügen

```java
// add sphere to the scene
scene.getRootNode().createChildNode(sphere);
```

Diese Zeile **adds sphere to scene** erstellt einen Kindknoten unter dem Wurzelknoten. Es ist der Moment, in dem die Geometrie Teil des Szenengraphen wird.

### Schritt 5: Modell als OBJ exportieren

```java
// save scene
scene.save("sphere.obj", FileFormat.WAVEFRONTOBJ);
```

**Definition anchor:** Die Methode `save(String, FileFormat)` writes the entire scene to a file in the specified format.  

Die Methode `save(String, FileFormat)` schreibt die gesamte Szene in die angegebene Datei unter Verwendung des gewählten Formats, z. B. OBJ. Der Aufruf von `scene.save` **exports obj file java**‑stil, effektiv **save scene as obj**. Die erzeugte `sphere.obj` kann in jedem gängigen 3D‑Viewer geöffnet werden.

## Häufige Probleme und Lösungen

| Problem | Lösung |
|-------|----------|
| **Kugel erscheint im Viewer zu klein** | Stellen Sie sicher, dass der Radiuswert korrekt gesetzt ist; beachten Sie, dass die Einheiten willkürlich sind, sofern Sie keine Skalierungstransformation anwenden. |
| **Exportiertes OBJ hat kein Material** | Aspose.3D writes geometry only; add a material to the sphere if you need textures (`sphere.setMaterial(...)`). |
| **Lizenzausnahme zur Laufzeit** | Stellen Sie sicher, dass Sie vor dem Erstellen der `Scene` entweder eine temporäre oder permanente Lizenzdatei geladen haben. |

## Häufig gestellte Fragen

**Q: Wo finde ich die Dokumentation für Aspose.3D für Java?**  
A: Sie können die [Aspose.3D for Java documentation](https://reference.aspose.com/3d/java/) für umfassende Anleitungen konsultieren.

**Q: Wie lade ich Aspose.3D für Java herunter?**  
A: Laden Sie die Bibliothek von der Releases‑Seite herunter: [Download Aspose.3D for Java](https://releases.aspose.com/3d/java/).

**Q: Gibt es eine kostenlose Testversion für Aspose.3D für Java?**  
A: Ja, erkunden Sie die Funktionen mit einer kostenlosen Testversion unter [Aspose.3D Free Trial](https://releases.aspose.com/).

**Q: Wo kann ich Unterstützung für Aspose.3D für Java erhalten?**  
A: Treten Sie der Aspose‑Community bei im [Aspose.3D Support Forum](https://forum.aspose.com/c/3d/18) für Hilfe und Diskussionen.

**Q: Wie kann ich eine temporäre Lizenz für Aspose.3D erhalten?**  
A: Erhalten Sie eine temporäre Lizenz, indem Sie [Temporary License](https://purchase.aspose.com/temporary-license/) besuchen.

**Q: Kann ich diesen Code mit anderen 3D‑Formaten wie STL verwenden?**  
A: Absolut – ändern Sie einfach das `FileFormat`‑Enum beim Aufruf von `scene.save`, z. B. `FileFormat.STL`.

---

**Last Updated:** 2026-12-06  
**Tested With:** Aspose.3D for Java 24.11  
**Author:** Aspose

## Verwandte Tutorials

- [Wie man Normalen auf 3D‑Objekten in Java mit Aspose.3D Java API festlegt](/3d/java/geometry/set-up-normals-on-3d-objects/)
- [Wie man Textur in FBX mit Java einbettet – Materialien auf 3D‑Objekte mit Aspose.3D anwenden](/3d/java/geometry/apply-materials-to-3d-objects/)
- [Wie man die Ebenenorientierung ändert und OBJ in Java exportiert](/3d/java/3d-scenes-and-models/change-plane-orientation/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}