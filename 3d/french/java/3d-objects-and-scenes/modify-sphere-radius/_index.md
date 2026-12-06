---
date: 2026-12-06
description: Apprenez à créer une sphère 3D et à exporter un fichier OBJ à l'aide
  d'Aspose.3D, la principale bibliothèque Java 3D pour la conversion de modèles 3D.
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
linktitle: 'Créer une sphère 3D : Exporter OBJ avec Aspose.3D'
og_description: Créez une sphère 3D et exportez‑la au format OBJ avec Aspose.3D. Ce
  guide étape par étape montre comment ajouter une sphère, définir son rayon et enregistrer
  le modèle au format OBJ.
og_image_alt: 'Guide: create 3d sphere and export OBJ using Aspose.3D'
og_title: Comment créer une sphère 3D – Exporter OBJ avec Aspose.3D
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
title: Comment créer une sphère 3D – Exporter OBJ avec Aspose.3D
url: /fr/java/3d-objects-and-scenes/modify-sphere-radius/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Créer une sphère 3D et l'exporter au format OBJ

## Introduction

Dans ce tutoriel, vous apprendrez comment **créer une sphère 3D**, ajuster son rayon, puis **enregistrer le 3D au format OBJ** en utilisant la bibliothèque Java Aspose.3D. Nous passerons en revue chaque ligne de code, expliquerons pourquoi chaque étape est importante et vous donnerons des conseils pratiques afin que vous puissiez intégrer ce flux de travail dans des jeux, des outils CAO ou des visualisations scientifiques en toute confiance.

## Réponses rapides
- **Quel est l'objectif principal de ce tutoriel ?** Pour démontrer comment créer une sphère 3D, modifier sa taille et exporter le modèle au format OBJ en Java.  
- **Quelle bibliothèque fournit la fonctionnalité 3D ?** Aspose.3D, un **tutoriel complet de bibliothèque Java 3D**.  
- **Comment changer la taille de la sphère ?** Appelez `sphere.setRadius(double)` sur l'instance `Sphere`.  
- **Puis-je écrire le fichier OBJ directement depuis Java ?** Oui—utilisez `scene.save("file.obj", FileFormat.WAVEFRONTOBJ)`.  
- **Ai-je besoin d'une licence pour la production ?** Un essai gratuit suffit pour le développement ; une licence permanente est requise pour une utilisation commerciale.

## Qu'est-ce qu'Aspose.3D pour Java ?

Aspose.3D pour Java est une **bibliothèque Java 3D** complète qui permet aux développeurs de créer, modifier et convertir des fichiers 3D sans dépendances externes. Elle prend en charge plus de **50 formats d'entrée et de sortie**—y compris OBJ, FBX, STL et GLTF—permettant une intégration fluide dans n'importe quel pipeline 3‑D.

## Pourquoi convertir le 3D en OBJ ?

Exporter au format OBJ vous fournit une représentation en texte brut, universellement prise en charge, de la géométrie qui peut être lue par n'importe quel outil 3D, ce qui le rend idéal pour le prototypage rapide, l'échange d'actifs multiplateforme et le débogage facile des données de sommets. Comme les fichiers OBJ sont légers et lisibles par l'homme, vous pouvez les inspecter ou les modifier avec un simple éditeur de texte si besoin.

## Prérequis

- Connaissances de base en programmation Java.  
- Bibliothèque Aspose.3D installée – téléchargez‑la depuis la [documentation Aspose.3D pour Java](https://reference.aspose.com/3d/java/).  
- JDK 8 ou version ultérieure installé sur votre machine de développement.

## Importer les packages

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Sphere;

import java.io.IOException;
```

## Comment modifier le rayon de la sphère en Java ?

Vous modifiez le rayon en appelant la méthode `setRadius` sur une instance `Sphere`, puis en réenregistrant la scène ; cela met à jour la géométrie avant l'exportation. L'opération ne nécessite que quelques lignes de code et fonctionne pour toute valeur en double précision que vous fournissez.

`Sphere` est une primitive géométrique représentant une sphère dans Aspose.3D.

Chargez l'objet `Sphere`, appelez `setRadius` avec la valeur souhaitée, puis enregistrez la scène au format OBJ — ce flux de travail complet peut être réalisé en cinq étapes concises. L'approche fonctionne pour tout rayon numérique et garantit que l'OBJ exporté reflète exactement la taille que vous spécifiez.

### Étape 1 : Initialiser une scène

```java
// ExStart:WorkingWithSphereRadius

// initialize a scene
Scene scene = new Scene();
```

**Ancre de définition :** La classe `Scene` est le conteneur de niveau supérieur d'Aspose.3D qui contient la géométrie, les lumières et les caméras d'un modèle 3D. Créer une `Scene` vous fournit un espace de travail où vous pouvez ajouter et manipuler des objets.

Créer une `Scene` vous donne un conteneur pour toute la géométrie, les lumières et les caméras. C'est ici que nous **ajouterons la sphère à la scène** plus tard.

### Étape 2 : Initialiser une sphère

```java
// initialize a Sphere
Sphere sphere = new Sphere();
```

**Ancre de définition :** La classe `Sphere` représente une primitive géométrique sphérique avec un rayon, un centre et un matériau configurables. Par défaut, elle commence avec un rayon de 1,0.

Un objet `Sphere` commence avec un rayon par défaut de 1,0. Considérez-le comme une toile vierge pour la forme que vous souhaitez exporter.

### Étape 3 : Définir le rayon souhaité

**Ancre de définition :** La méthode `setRadius(double)` définit le rayon de la sphère dans les mêmes unités que celles utilisées par la scène.  

```java
// set radius
sphere.setRadius(10);
```

Ici, nous **écrivons du code Java** pour le fichier OBJ qui définit le rayon exact. Remplacez `10` par n'importe quelle valeur `double` correspondant à vos exigences de conception.

### Étape 4 : Ajouter la sphère à la scène

```java
// add sphere to the scene
scene.getRootNode().createChildNode(sphere);
```

Cette ligne **ajoute la sphère à la scène** en créant un nœud enfant sous le nœud racine. C’est le moment où la géométrie devient partie du graphe de la scène.

### Étape 5 : Exporter le modèle au format OBJ

```java
// save scene
scene.save("sphere.obj", FileFormat.WAVEFRONTOBJ);
```

**Ancre de définition :** La méthode `save(String, FileFormat)` écrit la scène entière dans un fichier au format spécifié.  

La méthode `save(String, FileFormat)` écrit la scène entière dans le fichier spécifié en utilisant le format choisi, tel que OBJ. Appeler `scene.save` **exporte le fichier OBJ en style Java**, effectuant ainsi **l'enregistrement de la scène au format OBJ**. Le `sphere.obj` généré peut être ouvert dans n'importe quel visualiseur 3D standard.

## Problèmes courants et solutions

| Problème | Solution |
|----------|----------|
| **La sphère apparaît trop petite dans le visualiseur** | Vérifiez que la valeur du rayon est correctement définie ; rappelez‑vous que les unités sont arbitraires sauf si vous appliquez une transformation d'échelle. |
| **L'OBJ exporté n'a aucun matériau** | Aspose.3D n'écrit que la géométrie ; ajoutez un matériau à la sphère si vous avez besoin de textures (`sphere.setMaterial(...)`). |
| **Exception de licence à l'exécution** | Assurez‑vous d'avoir chargé un fichier de licence temporaire ou permanent avant de créer la `Scene`. |

## Questions fréquemment posées

**Q : Où puis‑je trouver la documentation d'Aspose.3D pour Java ?**  
R : Vous pouvez consulter la [documentation Aspose.3D pour Java](https://reference.aspose.com/3d/java/) pour des instructions complètes.

**Q : Comment télécharger Aspose.3D pour Java ?**  
R : Téléchargez la bibliothèque depuis la page des versions : [Download Aspose.3D for Java](https://releases.aspose.com/3d/java/).

**Q : Existe‑t‑il un essai gratuit disponible pour Aspose.3D pour Java ?**  
R : Oui, explorez les fonctionnalités avec un essai gratuit en visitant [Aspose.3D Free Trial](https://releases.aspose.com/).

**Q : Où puis‑je obtenir du support pour Aspose.3D pour Java ?**  
R : Rejoignez la communauté Aspose sur le [Forum de support Aspose.3D](https://forum.aspose.com/c/3d/18) pour obtenir de l'aide et des discussions.

**Q : Comment obtenir une licence temporaire pour Aspose.3D ?**  
R : Obtenez une licence temporaire en visitant [Temporary License](https://purchase.aspose.com/temporary-license/).

**Q : Puis‑je utiliser ce code avec d'autres formats 3D comme STL ?**  
R : Absolument – il suffit de changer l'énumération `FileFormat` lors de l'appel à `scene.save`, par ex., `FileFormat.STL`.

---

**Dernière mise à jour :** 2026-12-06  
**Testé avec :** Aspose.3D pour Java 24.11  
**Auteur :** Aspose

## Tutoriels associés

- [Comment définir les normales sur les objets 3D en Java avec l'API Aspose.3D Java](/3d/java/geometry/set-up-normals-on-3d-objects/)
- [Comment intégrer une texture dans FBX avec Java – Appliquer des matériaux aux objets 3D avec Aspose.3D](/3d/java/geometry/apply-materials-to-3d-objects/)
- [Comment changer l'orientation du plan et exporter OBJ en Java](/3d/java/3d-scenes-and-models/change-plane-orientation/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}