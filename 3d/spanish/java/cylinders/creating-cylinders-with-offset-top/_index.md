---
date: 2026-12-23
description: Aprenda cómo usar una licencia temporal de Aspose para generar cilindros
  offset 3D en Java, agregar nodos hijos y exportar el modelo como OBJ.
images:
- /java/cylinders/creating-cylinders-with-offset-top/og-image.png
keywords:
- aspose temporary license
- aspose 3d java
- offset cylinder java
- export obj java
- 3d scene generation
lastmod: 2026-12-23
linktitle: Crear cilindros offset en Java con una licencia temporal de Aspose
og_description: Descubra cómo una licencia temporal de Aspose le permite crear cilindros
  offset‑top en Java con Aspose.3D, adjuntar nodos hijos y exportar la escena al formato
  OBJ para evaluación.
og_image_alt: 'Developer guide: Java code to create a cylinder with offset top and
  export OBJ using Aspose.3D'
og_title: Crear cilindros offset en Java con una licencia temporal de Aspose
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
title: Crear cilindros offset en Java con una licencia temporal de Aspose
url: /es/java/cylinders/creating-cylinders-with-offset-top/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Crear cilindros con desplazamiento en Java con una licencia temporal de Aspose

## Introducción

Si buscas **crear cilindro** objetos con una parte superior desplazada personalizada en una escena 3D basada en Java, Aspose.3D hace que el proceso sea sencillo. En este tutorial recorreremos cada paso—desde la configuración de la escena hasta la exportación del modelo final como archivo OBJ—para que puedas integrar cilindros con parte superior desplazada en tus aplicaciones con confianza. Al final de la guía también comprenderás cómo una **aspose temporary license** te permite evaluar estas funciones sin una compra completa.

## Respuestas rápidas

- **¿Qué biblioteca se usa?** Aspose.3D for Java  
- **¿Puedo desplazar la parte superior de un cilindro?** Yes, via `setOffsetTop`  
- **¿Cómo añado un nodo hijo en Java?** Call `createChildNode` on the root node  
- **¿A qué formato puedo exportar?** Wavefront OBJ (`export obj file`)  
- **¿Necesito una licencia para pruebas?** An **aspose temporary license** is available for evaluation  

## ¿Qué es la licencia temporal de Aspose?

Una licencia temporal de Aspose es una clave de evaluación gratuita que desbloquea el conjunto completo de funciones de Aspose.3D for Java por un período limitado, típicamente 30 días, y elimina todas las marcas de agua de evaluación. Puede usarse en cualquier entorno compatible con JVM, lo que permite generar archivos 3D listos para producción durante el desarrollo y pruebas sin comprar una licencia completa.

## ¿Por qué usar Aspose.3D para Java?

Aspose.3D for Java ofrece una API de alto nivel que elimina la necesidad de manipular datos de malla de bajo nivel, soporta **30+** formatos de exportación y se ejecuta en cualquier JVM, haciendo que la generación 3D multiplataforma sea rápida y confiable. La biblioteca también ofrece jerarquías de grafo de escena integradas, de modo que puedes centrarte en la geometría en lugar de la infraestructura.

## Requisitos previos

Antes de profundizar, asegúrate de tener:

- **Java Development Kit (JDK)** – una versión compatible instalada.  
- **Aspose.3D for Java library** – descarga el último JAR desde el sitio oficial **[Aspose.3D for Java download page](https://releases.aspose.com/3d/java/)**.  
- Un IDE de tu elección (Eclipse, IntelliJ IDEA, NetBeans, etc.).  

## Importar paquetes

Las siguientes importaciones traen las clases esenciales de Aspose.3D necesarias para crear y exportar un cilindro.

Importa las clases esenciales de Aspose.3D como `Scene`, `Cylinder`, `Node` y `FileFormat` para trabajar con objetos 3‑D.  
```java
import com.aspose.threed.Cylinder;
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Vector3;


import java.io.IOException;
```

## Guía paso a paso

### Paso 1: Crear una escena 3D en Java

`Scene` es el contenedor de nivel superior que contiene todos los nodos, mallas, luces y cámaras en un entorno 3‑D.

`Scene` representa el contenedor raíz que contiene todos los nodos, mallas, luces y cámaras en un entorno 3‑D.  
```java
// ExStart:1
// Create a scene
Scene scene = new Scene();
// ExEnd:1
```

### Paso 2: Inicializar cilindro con desplazamiento superior

`Cylinder` representa una malla cilíndrica y proporciona propiedades como radio, altura y desplazamiento.

`Cylinder` define una malla cilíndrica con propiedades para radio, altura y desplazamiento superior opcional.  
```java
// ExStart:2
// Initialize cylinder
Cylinder cylinder1 = new Cylinder(2, 2, 10, 20, 1, false);
// Set OffsetTop
cylinder1.setOffsetTop(new Vector3(5, 3, 0));
// ExEnd:2
```

### Paso 3: Añadir nodo hijo Java – adjuntar el primer cilindro

`Node` es un elemento del grafo de escena que puede contener geometría y transformaciones.

`Node` es un elemento del grafo de escena que puede contener geometría y aplicar transformaciones como traslación, rotación o escalado.  
```java
// ExStart:3
// Create ChildNode
scene.getRootNode().createChildNode(cylinder1).getTransform().setTranslation(10, 0, 0);
// ExEnd:3
```

### Paso 4: Inicializar un segundo cilindro (sin desplazamiento)

`Cylinder` también puede instanciarse sin desplazamiento para crear una forma estándar de lados rectos.

`Cylinder` también puede instanciarse sin desplazamiento para crear una forma estándar de lados rectos.  
```java
// ExStart:4
// Initialize second cylinder without customized OffsetTop
Cylinder cylinder2 = new Cylinder(2, 2, 10, 20, 1, false);
// ExEnd:4
```

### Paso 5: Añadir nodo hijo Java – adjuntar el segundo cilindro

`Node` nuevamente permite agrupar geometría, habilitando la construcción jerárquica de la escena.

`Node` nuevamente permite agrupar geometría, habilitando la construcción jerárquica de la escena.  
```java
// ExStart:5
// Create ChildNode
scene.getRootNode().createChildNode(cylinder2);
// ExEnd:5
```

### Paso 6: Exportar OBJ en Java – guardar la escena como OBJ

`FileFormat` enumera los formatos de exportación compatibles como OBJ, STL y FBX.

`FileFormat` enumera los formatos de exportación compatibles como OBJ, STL y FBX para guardar escenas.  
```java
// ExStart:6
// Save
scene.save("Your Document Directory" + "CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ);
// ExEnd:6
```

## Cómo generar un modelo 3D y exportar OBJ en Java

Después de construir la escena, invoca `scene.save("path/CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ)`. Este comando escribe un archivo Wavefront OBJ completo que incluye toda la geometría, definiciones de materiales y datos de transformación. Debido a que se aplica una licencia temporal válida de Aspose, el archivo exportado no contiene marcas de agua de evaluación y puede usarse directamente en aplicaciones posteriores o para procesamiento adicional.

## Casos de uso reales

- **Visualización arquitectónica:** Los cilindros con parte superior desplazada modelan columnas que se estrechan hacia el techo.  
- **Componentes mecánicos:** Crear pistones o carcasas de engranajes donde la superficie superior se desplaza intencionalmente.  
- **Recursos de juego:** Producir formas de pilares variadas al vuelo, reduciendo la necesidad de mallas hechas a mano.

## Problemas comunes y soluciones

| Problema | Razón | Solución |
|----------|-------|----------|
| **OBJ file is empty** | Escena no guardada correctamente o ruta incorrecta. | Verifique que el directorio de salida exista y que tenga permisos de escritura. |
| **Offset not applied** | Uso de una versión anterior de Aspose.3D. | Actualice a la última biblioteca donde `setOffsetTop` es compatible. |
| **Child node not visible** | Transformación no aplicada. | Asegúrese de llamar a `getTransform().setTranslation` después de crear el nodo hijo. |

## Preguntas frecuentes

**P: ¿Es Aspose.3D compatible con diferentes IDEs de Java?**  
**R:** Sí, funciona sin problemas con Eclipse, IntelliJ IDEA, NetBeans y otros IDEs.

**P: ¿Puedo aplicar texturas a los objetos 3D creados?**  
**R:** ¡Absolutamente! Use la clase `Material` para asignar texturas y propiedades de superficie.

**P: ¿Existen opciones de licencia para Aspose.3D?**  
**R:** Hay varios modelos de licencia disponibles; puedes explorarlos en **[Aspose purchase page](https://purchase.aspose.com/buy)**.

**P: ¿Cómo puedo obtener ayuda o compartir experiencias?**  
**R:** Únete al **[Aspose.3D community forum](https://forum.aspose.com/c/3d/18)** para soporte y discusión.

**P: ¿Está disponible una licencia temporal para pruebas?**  
**R:** Sí, se puede obtener una **aspose temporary license** para evaluación en la **[temporary license request page](https://purchase.aspose.com/temporary-license/)**.

**Última actualización:** 2026-12-23  
**Probado con:** Aspose.3D for Java 24.12 (latest)  
**Autor:** Aspose

## Tutoriales relacionados

- [Cómo crear modelos de cilindro con Aspose.3D para Java](/3d/java/cylinders/)
- [Cómo crear forma de ventilador de cilindro usando Aspose.3D para Java](/3d/java/cylinders/creating-fan-cylinders/)
- [Crear nodos hijos y exportar FBX en Java con Aspose.3D](/3d/java/geometry/build-node-hierarchies/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}