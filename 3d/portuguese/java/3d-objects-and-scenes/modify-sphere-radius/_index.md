---
date: 2026-12-06
description: Aprenda como criar uma esfera 3d e exportar o arquivo OBJ usando Aspose.3D,
  a principal biblioteca Java 3D para conversão de modelos 3D.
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
linktitle: 'Criar esfera 3d: Exportar OBJ com Aspose.3D'
og_description: Crie uma esfera 3d e exporte-a como OBJ com Aspose.3D. Este guia passo
  a passo mostra como adicionar uma esfera, definir seu raio e salvar o modelo no
  formato OBJ.
og_image_alt: 'Guide: create 3d sphere and export OBJ using Aspose.3D'
og_title: Como criar esfera 3d – Exportar OBJ com Aspose.3D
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
title: Como criar esfera 3d – Exportar OBJ com Aspose.3D
url: /pt/java/3d-objects-and-scenes/modify-sphere-radius/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Criar esfera 3d e exportar para OBJ

## Introdução

Neste tutorial você aprenderá a **criar esfera 3d**, ajustar seu raio e então **salvar 3d como obj** usando a biblioteca Aspose.3D Java. Vamos percorrer cada linha de código, explicar por que cada passo é importante e oferecer dicas práticas para que você possa incorporar esse fluxo de trabalho em jogos, ferramentas CAD ou visualizações científicas com confiança.

## Respostas rápidas
- **Qual é o objetivo principal deste tutorial?** Demonstrar como criar uma esfera 3d, modificar seu tamanho e exportar o modelo como OBJ usando Java.
- **Qual biblioteca fornece a funcionalidade 3D?** Aspose.3D, um tutorial completo de **java 3d library**.
- **Como altero o tamanho da esfera?** Chame `sphere.setRadius(double)` na instância `Sphere`.
- **Posso escrever o arquivo OBJ diretamente a partir do Java?** Sim—use `scene.save("file.obj", FileFormat.WAVEFRONTOBJ)`.
- **Preciso de licença para produção?** Um teste gratuito basta para desenvolvimento; uma licença permanente é necessária para uso comercial.

## O que é Aspose.3D para Java?

Aspose.3D para Java é uma **java 3d library** abrangente que permite aos desenvolvedores criar, editar e converter arquivos 3D sem dependências externas. Suporta mais de **50 formatos de entrada e saída**—incluindo OBJ, FBX, STL e GLTF—permitindo integração perfeita em qualquer pipeline 3‑D.

## Por que converter 3D para OBJ?

Exportar para OBJ fornece uma representação de texto simples e universalmente suportada da geometria, que pode ser lida por qualquer ferramenta 3D, tornando-a ideal para prototipagem rápida, troca de ativos entre plataformas e depuração fácil de dados de vértices. Como os arquivos OBJ são leves e legíveis por humanos, você pode inspecioná‑los ou modificá‑los com um editor de texto simples quando necessário.

## Pré-requisitos

- Conhecimento básico de programação Java.  
- Biblioteca Aspose.3D instalada – faça o download a partir da [documentação Aspose.3D for Java](https://reference.aspose.com/3d/java/).  
- JDK 8 ou superior instalado na sua máquina de desenvolvimento.

## Importar pacotes

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Sphere;

import java.io.IOException;
```

## Como modificar o raio da esfera em Java?

Você modifica o raio chamando o método `setRadius` em uma instância `Sphere`, então salva novamente a cena; isso atualiza a geometria antes da exportação. A operação requer apenas algumas linhas de código e funciona para qualquer valor de precisão dupla que você fornecer.

`Sphere` é um primitivo geométrico que representa uma esfera no Aspose.3D.

Carregue o objeto `Sphere`, chame `setRadius` com o valor desejado e, em seguida, salve a cena como OBJ—todo esse fluxo de trabalho pode ser realizado em cinco etapas concisas. A abordagem funciona para qualquer raio numérico e garante que o OBJ exportado reflita exatamente o tamanho especificado.

### Etapa 1: Inicializar uma cena

```java
// ExStart:WorkingWithSphereRadius

// initialize a scene
Scene scene = new Scene();
```

**Âncora de definição:** A classe `Scene` é o contêiner de nível superior do Aspose.3D que contém geometria, luzes e câmeras para um modelo 3D. Criar uma `Scene` fornece um espaço de trabalho onde você pode adicionar e manipular objetos.

Criar uma `Scene` fornece um contêiner para toda a geometria, luzes e câmeras. É aqui que **adicionaremos a esfera à cena** mais tarde.

### Etapa 2: Inicializar uma esfera

```java
// initialize a Sphere
Sphere sphere = new Sphere();
```

**Âncora de definição:** A classe `Sphere` representa um primitivo geométrico esférico com raio, centro e material configuráveis. Por padrão, inicia com um raio de 1.0.

Um objeto `Sphere` começa com um raio padrão de 1.0. Pense nele como uma tela em branco para a forma que você deseja exportar.

### Etapa 3: Definir o raio desejado

**Âncora de definição:** O método `setRadius(double)` define o raio da esfera nas mesmas unidades usadas pela cena.  

```java
// set radius
sphere.setRadius(10);
```

Aqui escrevemos código no estilo **java** que define o raio exato. Substitua `10` por qualquer valor `double` que corresponda aos requisitos do seu design.

### Etapa 4: Adicionar esfera à cena

```java
// add sphere to the scene
scene.getRootNode().createChildNode(sphere);
```

Esta linha **adiciona a esfera à cena** criando um nó filho sob o nó raiz. É o momento em que a geometria se torna parte do grafo da cena.

### Etapa 5: Exportar o modelo como OBJ

```java
// save scene
scene.save("sphere.obj", FileFormat.WAVEFRONTOBJ);
```

**Âncora de definição:** O método `save(String, FileFormat)` grava toda a cena em um arquivo no formato especificado.  

O método `save(String, FileFormat)` grava toda a cena no arquivo especificado usando o formato escolhido, como OBJ. Chamar `scene.save` **exporta o arquivo obj no estilo java**, efetivamente **salva a cena como obj**. O `sphere.obj` gerado pode ser aberto em qualquer visualizador 3D padrão.

## Problemas comuns e soluções

| Problema | Solução |
|----------|---------|
| **A esfera aparece muito pequena no visualizador** | Verifique se o valor do raio está definido corretamente; lembre‑se de que as unidades são arbitrárias a menos que você aplique uma transformação de escala. |
| **OBJ exportado não contém material** | Aspose.3D grava apenas a geometria; adicione um material à esfera se precisar de texturas (`sphere.setMaterial(...)`). |
| **Exceção de licença em tempo de execução** | Certifique‑se de que você tenha um arquivo de licença temporário ou permanente carregado antes de criar a `Scene`. |

## Perguntas frequentes

**Q:** Onde posso encontrar a documentação do Aspose.3D para Java?  
**A:** Consulte a [documentação Aspose.3D for Java](https://reference.aspose.com/3d/java/) para orientações completas.

**Q:** Como faço o download do Aspose.3D para Java?  
**A:** Baixe a biblioteca na página de lançamentos: [Download Aspose.3D for Java](https://releases.aspose.com/3d/java/).

**Q:** Existe uma versão de teste gratuita disponível para o Aspose.3D para Java?  
**A:** Sim, explore os recursos com um teste gratuito visitando [Aspose.3D Free Trial](https://releases.aspose.com/).

**Q:** Onde posso obter suporte para o Aspose.3D para Java?  
**A:** Participe da comunidade Aspose em [Aspose.3D Support Forum](https://forum.aspose.com/c/3d/18) para assistência e discussões.

**Q:** Como posso obter uma licença temporária para o Aspose.3D?  
**A:** Obtenha uma licença temporária visitando [Temporary License](https://purchase.aspose.com/temporary-license/).

**Q:** Posso usar este código com outros formatos 3D como STL?  
**A:** Absolutamente – basta mudar o enum `FileFormat` ao chamar `scene.save`, por exemplo, `FileFormat.STL`.

---

**Última atualização:** 2026-12-06  
**Testado com:** Aspose.3D for Java 24.11  
**Autor:** Aspose

## Tutoriais relacionados

- [Como definir normais em objetos 3D em Java usando Aspose.3D Java API](/3d/java/geometry/set-up-normals-on-3d-objects/)
- [Como incorporar textura em FBX com Java – Aplicar materiais a objetos 3D usando Aspose.3D](/3d/java/geometry/apply-materials-to-3d-objects/)
- [Como mudar a orientação do plano e exportar OBJ em Java](/3d/java/3d-scenes-and-models/change-plane-orientation/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}