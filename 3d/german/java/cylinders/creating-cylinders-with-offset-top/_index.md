---
date: 2026-12-23
description: Erfahren Sie, wie Sie eine Aspose temporary license verwenden, um 3D‑Offset‑Zylinder
  in Java zu erzeugen, Kindknoten hinzuzufügen und das Modell als OBJ zu exportieren.
images:
- /java/cylinders/creating-cylinders-with-offset-top/og-image.png
keywords:
- aspose temporary license
- aspose 3d java
- offset cylinder java
- export obj java
- 3d scene generation
lastmod: 2026-12-23
linktitle: Erstellen Sie Offset‑Zylinder in Java mit einer Aspose temporary license
og_description: Entdecken Sie, wie eine Aspose temporary license Ihnen ermöglicht,
  Offset‑Top‑Zylinder in Java mit Aspose.3D zu erstellen, Kindknoten anzuhängen und
  die Szene im OBJ‑Format zur Evaluierung zu exportieren.
og_image_alt: 'Developer guide: Java code to create a cylinder with offset top and
  export OBJ using Aspose.3D'
og_title: Erstellen Sie Offset‑Zylinder in Java mit einer Aspose temporary license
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
title: Erstellen Sie Offset‑Zylinder in Java mit einer Aspose temporary license
url: /de/java/cylinders/creating-cylinders-with-offset-top/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Erstellen von versetzten Zylindern in Java mit einer Aspose temporary license

## Einführung

Wenn Sie **Zylinder erstellen** möchten, bei denen die Oberseite einen benutzerdefinierten Versatz hat, macht Aspose.3D den Prozess unkompliziert. In diesem Tutorial führen wir Sie durch jeden Schritt – vom Einrichten der Szene bis zum Export des finalen Modells als OBJ‑Datei – sodass Sie versetzte Zylinder‑Oberseiten sicher in Ihre Anwendungen integrieren können. Am Ende des Leitfadens verstehen Sie außerdem, wie eine **aspose temporary license** Ihnen ermöglicht, diese Funktionen ohne vollständigen Kauf zu evaluieren.

## Schnelle Antworten
- **Welche Bibliothek wird verwendet?** Aspose.3D for Java  
- **Kann ich die Oberseite eines Zylinders versetzen?** Ja, über `setOffsetTop`  
- **Wie füge ich in Java einen Kindknoten hinzu?** Rufen Sie `createChildNode` am Wurzelknoten auf  
- **In welches Format kann ich exportieren?** Wavefront OBJ (`export obj file`)  
- **Benötige ich eine Lizenz für Tests?** Eine **aspose temporary license** ist für die Evaluation verfügbar  

## Was ist Aspose temporary license?

Eine Aspose temporary license ist ein kostenloser Evaluierungsschlüssel, der den vollen Funktionsumfang von Aspose.3D for Java für einen begrenzten Zeitraum, typischerweise 30 Tage, freischaltet und alle Evaluierungs‑Wasserzeichen entfernt. Sie kann in jeder JVM‑kompatiblen Umgebung verwendet werden, sodass Sie während Entwicklung und Testproduktion 3D‑Dateien erzeugen können, ohne eine vollständige Lizenz zu erwerben.

## Warum Aspose.3D für Java verwenden?

Aspose.3D for Java bietet eine High‑Level‑API, die die Manipulation von Low‑Level‑Mesh‑Daten überflüssig macht, unterstützt **30+** Exportformate und läuft auf jeder JVM, wodurch plattformübergreifende 3D‑Generierung schnell und zuverlässig wird. Die Bibliothek stellt außerdem integrierte Szenengraph‑Hierarchien bereit, sodass Sie sich auf Geometrie statt auf Infrastruktur konzentrieren können.

## Voraussetzungen

Bevor wir beginnen, stellen Sie sicher, dass Sie Folgendes haben:

- **Java Development Kit (JDK)** – eine kompatible Version installiert.  
- **Aspose.3D for Java library** – laden Sie das neueste JAR von der offiziellen Seite **[Aspose.3D for Java download page](https://releases.aspose.com/3d/java/)** herunter.  
- Eine IDE Ihrer Wahl (Eclipse, IntelliJ IDEA, NetBeans usw.).  

## Pakete importieren

Die folgenden Importe bringen die wesentlichen Aspose.3D‑Klassen ein, die zum Erstellen und Exportieren eines Zylinders benötigt werden.

Importieren Sie die wesentlichen Aspose.3D‑Klassen wie `Scene`, `Cylinder`, `Node` und `FileFormat`, um mit 3‑D‑Objekten zu arbeiten.  
```java
import com.aspose.threed.Cylinder;
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Vector3;


import java.io.IOException;
```

## Schritt‑für‑Schritt‑Anleitung

### Schritt 1: Erstellen einer Java‑3D‑Szene

`Scene` ist der oberste Container, der alle Knoten, Meshes, Lichter und Kameras in einer 3‑D‑Umgebung hält.

`Scene` repräsentiert den Wurzelcontainer, der alle Knoten, Meshes, Lichter und Kameras in einer 3‑D‑Umgebung hält.  
```java
// ExStart:1
// Create a scene
Scene scene = new Scene();
// ExEnd:1
```

### Schritt 2: Zylinder mit versetzter Oberseite initialisieren

`Cylinder` repräsentiert ein zylindrisches Mesh und bietet Eigenschaften wie Radius, Höhe und Versatz.

`Cylinder` definiert ein zylindrisches Mesh mit Eigenschaften für Radius, Höhe und optionalen Oberflächenversatz.  
```java
// ExStart:2
// Initialize cylinder
Cylinder cylinder1 = new Cylinder(2, 2, 10, 20, 1, false);
// Set OffsetTop
cylinder1.setOffsetTop(new Vector3(5, 3, 0));
// ExEnd:2
```

### Schritt 3: Kindknoten in Java hinzufügen – ersten Zylinder anhängen

`Node` ist ein Element im Szenengraph, das Geometrie und Transformationen halten kann.

`Node` ist ein Element im Szenengraph, das Geometrie enthalten und Transformationen wie Translation, Rotation oder Skalierung anwenden kann.  
```java
// ExStart:3
// Create ChildNode
scene.getRootNode().createChildNode(cylinder1).getTransform().setTranslation(10, 0, 0);
// ExEnd:3
```

### Schritt 4: Zweiten Zylinder initialisieren (ohne Versatz)

`Cylinder` kann auch ohne Versatz instanziiert werden, um eine standardmäßige, geradeseitige Form zu erzeugen.

`Cylinder` kann auch ohne Versatz instanziiert werden, um eine standardmäßige, geradeseitige Form zu erzeugen.  
```java
// ExStart:4
// Initialize second cylinder without customized OffsetTop
Cylinder cylinder2 = new Cylinder(2, 2, 10, 20, 1, false);
// ExEnd:4
```

### Schritt 5: Kindknoten in Java hinzufügen – zweiten Zylinder anhängen

`Node` ermöglicht erneut die Gruppierung von Geometrie und damit den hierarchischen Aufbau der Szene.

`Node` ermöglicht erneut die Gruppierung von Geometrie, wodurch hierarchische Szenenkonstruktion ermöglicht wird.  
```java
// ExStart:5
// Create ChildNode
scene.getRootNode().createChildNode(cylinder2);
// ExEnd:5
```

### Schritt 6: Java‑Export OBJ – Szene als OBJ speichern

`FileFormat` enumeriert die unterstützten Exportformate wie OBJ, STL und FBX.

`FileFormat` enumeriert unterstützte Exportformate wie OBJ, STL und FBX zum Speichern von Szenen.  
```java
// ExStart:6
// Save
scene.save("Your Document Directory" + "CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ);
// ExEnd:6
```

## Wie man ein 3D‑Modell erzeugt und in Java als OBJ exportiert

Nach dem Aufbau der Szene rufen Sie `scene.save("path/CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ)` auf. Dieser Befehl schreibt eine vollständige Wavefront‑OBJ‑Datei, die alle Geometrien, Materialdefinitionen und Transformationsdaten enthält. Da eine gültige Aspose temporary license angewendet wurde, enthält die exportierte Datei keine Evaluierungs‑Wasserzeichen und kann direkt in nachgelagerten Anwendungen oder für weitere Verarbeitung verwendet werden.

## Praxisbeispiele

- **Architektonische Visualisierung:** Versetzte Oberseiten‑Zylinder modellieren Säulen, die zur Decke hin zulaufen.  
- **Mechanische Teile:** Erstellen Sie Kolben oder Getriebegehäuse, bei denen die Oberseite bewusst verschoben ist.  
- **Spiele‑Assets:** Erzeugen Sie variierende Pfeilerformen on‑the‑fly, wodurch der Bedarf an handgefertigten Meshes reduziert wird.

## Häufige Probleme und Lösungen

| Problem | Grund | Lösung |
|---------|-------|--------|
| **OBJ‑Datei ist leer** | Szene wurde nicht korrekt gespeichert oder falscher Pfad. | Vergewissern Sie sich, dass das Ausgabeverzeichnis existiert und Sie Schreibrechte haben. |
| **Versatz nicht angewendet** | Verwendung einer älteren Aspose.3D‑Version. | Aktualisieren Sie auf die neueste Bibliothek, in der `setOffsetTop` unterstützt wird. |
| **Kindknoten nicht sichtbar** | Transformation nicht angewendet. | Stellen Sie sicher, dass Sie `getTransform().setTranslation` nach dem Erstellen des Kindknotens aufrufen. |

## Häufig gestellte Fragen

**F: Ist Aspose.3D mit verschiedenen Java‑IDEs kompatibel?**  
A: Ja, es funktioniert nahtlos mit Eclipse, IntelliJ IDEA, NetBeans und anderen IDEs.

**F: Kann ich Texturen auf die erstellten 3D‑Objekte anwenden?**  
A: Absolut! Verwenden Sie die `Material`‑Klasse, um Texturen und Oberflächeneigenschaften zuzuweisen.

**F: Gibt es Lizenzoptionen für Aspose.3D?**  
A: Verschiedene Lizenzmodelle stehen zur Verfügung; Sie können sie auf der **[Aspose purchase page](https://purchase.aspose.com/buy)** erkunden.

**F: Wie kann ich Hilfe erhalten oder Erfahrungen teilen?**  
A: Treten Sie dem **[Aspose.3D community forum](https://forum.aspose.com/c/3d/18)** bei für Support und Diskussion.

**F: Ist eine temporäre Lizenz für Tests verfügbar?**  
A: Ja, eine **aspose temporary license** kann für die Evaluation auf der **[temporary license request page](https://purchase.aspose.com/temporary-license/)** angefordert werden.

---

**Zuletzt aktualisiert:** 2026-12-23  
**Getestet mit:** Aspose.3D for Java 24.12 (neueste)  
**Autor:** Aspose

---



## Verwandte Tutorials

- [Wie man Zylinder‑Modelle mit Aspose.3D für Java erstellt](/3d/java/cylinders/)
- [Wie man Zylinder‑Fächerform mit Aspose.3D für Java erstellt](/3d/java/cylinders/creating-fan-cylinders/)
- [Kindknoten erstellen und FBX in Java mit Aspose.3D exportieren](/3d/java/geometry/build-node-hierarchies/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}