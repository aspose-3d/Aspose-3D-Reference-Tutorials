---
date: 2026-12-23
description: Apprenez à utiliser une licence temporaire Aspose pour générer des cylindres
  3D décalés en Java, ajouter des nœuds enfants et exporter le modèle au format OBJ.
images:
- /java/cylinders/creating-cylinders-with-offset-top/og-image.png
keywords:
- aspose temporary license
- aspose 3d java
- offset cylinder java
- export obj java
- 3d scene generation
lastmod: 2026-12-23
linktitle: Créer des cylindres décalés en Java avec une licence temporaire Aspose
og_description: Découvrez comment une licence temporaire Aspose vous permet de créer
  des cylindres à sommet décalé en Java avec Aspose.3D, d’attacher des nœuds enfants
  et d’exporter la scène au format OBJ pour l’évaluation.
og_image_alt: 'Developer guide: Java code to create a cylinder with offset top and
  export OBJ using Aspose.3D'
og_title: Créer des cylindres décalés en Java avec une licence temporaire Aspose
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
title: Créer des cylindres décalés en Java avec une licence temporaire Aspose
url: /fr/java/cylinders/creating-cylinders-with-offset-top/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Créer des cylindres décalés en Java avec une licence temporaire Aspose

## Introduction

Si vous cherchez à **créer un cylindre** avec un sommet décalé personnalisé dans une scène 3D basée sur Java, Aspose.3D rend le processus simple. Dans ce tutoriel, nous parcourrons chaque étape — de la configuration de la scène à l'exportation du modèle final au format OBJ — afin que vous puissiez intégrer des cylindres à sommet décalé dans vos applications en toute confiance. À la fin du guide, vous comprendrez également comment une **licence temporaire Aspose** vous permet d'évaluer ces fonctionnalités sans achat complet.

## Réponses rapides

- **Quelle bibliothèque est utilisée ?** Aspose.3D for Java  
- **Puis-je décaler le sommet d'un cylindre ?** Oui, via `setOffsetTop`  
- **Comment ajouter un nœud enfant en Java ?** Appelez `createChildNode` sur le nœud racine  
- **Quel format puis-je exporter ?** Wavefront OBJ (`export obj file`)  
- **Ai-je besoin d'une licence pour les tests ?** Une **licence temporaire Aspose** est disponible pour l'évaluation  

## Qu'est-ce qu'une licence temporaire Aspose ?

Une licence temporaire Aspose est une clé d'évaluation gratuite qui débloque l'ensemble complet des fonctionnalités d'Aspose.3D pour Java pendant une période limitée, généralement 30 jours, et supprime tous les filigranes d'évaluation. Elle peut être utilisée sur tout environnement compatible JVM, vous permettant de générer des fichiers 3D prêts pour la production pendant le développement et les tests sans acheter de licence complète.

## Pourquoi utiliser Aspose.3D pour Java ?

Aspose.3D pour Java fournit une API de haut niveau qui élimine le besoin de manipuler les données de maillage bas niveau, prend en charge **plus de 30** formats d'exportation, et fonctionne sur toute JVM, rendant la génération 3D multiplateforme rapide et fiable. La bibliothèque offre également des hiérarchies de graphe de scène intégrées, vous permettant de vous concentrer sur la géométrie plutôt que sur l'infrastructure.

## Prérequis

- **Java Development Kit (JDK)** – une version compatible installée.  
- **Bibliothèque Aspose.3D pour Java** – téléchargez le dernier JAR depuis le site officiel **[page de téléchargement Aspose.3D pour Java](https://releases.aspose.com/3d/java/)**.  
- Un IDE de votre choix (Eclipse, IntelliJ IDEA, NetBeans, etc.).  

## Importer les packages

Les importations suivantes apportent les classes essentielles d'Aspose.3D nécessaires pour créer et exporter un cylindre.  
```java
import com.aspose.threed.Cylinder;
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Vector3;


import java.io.IOException;
```

## Guide étape par étape

### Étape 1 : Créer une scène 3D Java

`Scene` est le conteneur de niveau supérieur qui contient tous les nœuds, maillages, lumières et caméras dans un environnement 3D.

`Scene` représente le conteneur racine qui contient tous les nœuds, maillages, lumières et caméras dans un environnement 3D.  
```java
// ExStart:1
// Create a scene
Scene scene = new Scene();
// ExEnd:1
```

### Étape 2 : Initialiser le cylindre avec un sommet décalé

`Cylinder` représente un maillage cylindrique et fournit des propriétés telles que le rayon, la hauteur et le décalage.

`Cylinder` définit un maillage cylindrique avec des propriétés pour le rayon, la hauteur et un décalage supérieur optionnel.  
```java
// ExStart:2
// Initialize cylinder
Cylinder cylinder1 = new Cylinder(2, 2, 10, 20, 1, false);
// Set OffsetTop
cylinder1.setOffsetTop(new Vector3(5, 3, 0));
// ExEnd:2
```

### Étape 3 : Ajouter un nœud enfant Java – attacher le premier cylindre

`Node` est un élément du graphe de scène qui peut contenir de la géométrie et des transformations.

`Node` est un élément du graphe de scène qui peut contenir de la géométrie et appliquer des transformations telles que la translation, la rotation ou le redimensionnement.  
```java
// ExStart:3
// Create ChildNode
scene.getRootNode().createChildNode(cylinder1).getTransform().setTranslation(10, 0, 0);
// ExEnd:3
```

### Étape 4 : Initialiser un second cylindre (sans décalage)

`Cylinder` peut également être instancié sans décalage pour créer une forme standard à parois droites.  
```java
// ExStart:4
// Initialize second cylinder without customized OffsetTop
Cylinder cylinder2 = new Cylinder(2, 2, 10, 20, 1, false);
// ExEnd:4
```

### Étape 5 : Ajouter un nœud enfant Java – attacher le second cylindre

`Node` permet à nouveau le regroupement de géométrie, facilitant la construction hiérarchique de la scène.  
```java
// ExStart:5
// Create ChildNode
scene.getRootNode().createChildNode(cylinder2);
// ExEnd:5
```

### Étape 6 : Exporter en OBJ Java – enregistrer la scène au format OBJ

`FileFormat` énumère les formats d'exportation pris en charge tels que OBJ, STL et FBX.

`FileFormat` énumère les formats d'exportation pris en charge tels que OBJ, STL et FBX pour l'enregistrement des scènes.  
```java
// ExStart:6
// Save
scene.save("Your Document Directory" + "CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ);
// ExEnd:6
```

## Comment générer un modèle 3D et exporter en OBJ en Java

Après avoir construit la scène, appelez `scene.save("path/CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ)`. Cette commande écrit un fichier Wavefront OBJ complet qui inclut toutes les géométries, définitions de matériaux et données de transformation. Comme une licence temporaire Aspose valide est appliquée, le fichier exporté ne contient aucun filigrane d'évaluation et peut être utilisé directement dans les applications en aval ou pour un traitement ultérieur.

## Cas d'utilisation réels

- **Visualisation architecturale :** Les cylindres à sommet décalé modélisent des colonnes qui s'effilent vers le plafond.  
- **Pièces mécaniques :** Créez des pistons ou des carters d'engrenages où la surface supérieure est intentionnellement décalée.  
- **Actifs de jeu :** Produisez des formes de piliers variées à la volée, réduisant le besoin de maillages fabriqués à la main.

## Problèmes courants et solutions

| Problème | Raison | Solution |
|----------|--------|----------|
| **Le fichier OBJ est vide** | Scène non enregistrée correctement ou chemin incorrect. | Vérifiez que le répertoire de sortie existe et que vous avez les permissions d'écriture. |
| **Le décalage n'est pas appliqué** | Utilisation d'une version plus ancienne d'Aspose.3D. | Mettez à jour vers la dernière bibliothèque où `setOffsetTop` est pris en charge. |
| **Le nœud enfant n'est pas visible** | Transformation non appliquée. | Assurez-vous d'appeler `getTransform().setTranslation` après la création du nœud enfant. |

## Questions fréquemment posées

**Q : Aspose.3D est‑il compatible avec différents IDE Java ?**  
R : Oui, il fonctionne parfaitement avec Eclipse, IntelliJ IDEA, NetBeans et d'autres IDE.

**Q : Puis‑je appliquer des textures aux objets 3D créés ?**  
R : Absolument ! Utilisez la classe `Material` pour assigner des textures et des propriétés de surface.

**Q : Existe‑t‑il des options de licence pour Aspose.3D ?**  
R : Divers modèles de licence sont disponibles ; vous pouvez les explorer sur la **[page d'achat Aspose](https://purchase.aspose.com/buy)**.

**Q : Comment puis‑je obtenir de l'aide ou partager des expériences ?**  
R : Rejoignez le **[forum communautaire Aspose.3D](https://forum.aspose.com/c/3d/18)** pour le support et les discussions.

**Q : Une licence temporaire est‑elle disponible pour les tests ?**  
R : Oui, une **licence temporaire Aspose** peut être obtenue pour l'évaluation sur la **[page de demande de licence temporaire](https://purchase.aspose.com/temporary-license/)**.

---

**Dernière mise à jour :** 2026-12-23  
**Testé avec :** Aspose.3D for Java 24.12 (latest)  
**Auteur :** Aspose

---

## Tutoriels associés

- [Comment créer des modèles de cylindre avec Aspose.3D pour Java](/3d/java/cylinders/)
- [Comment créer une forme d'éventail de cylindre avec Aspose.3D pour Java](/3d/java/cylinders/creating-fan-cylinders/)
- [Créer des nœuds enfants et exporter en FBX en Java avec Aspose.3D](/3d/java/geometry/build-node-hierarchies/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}