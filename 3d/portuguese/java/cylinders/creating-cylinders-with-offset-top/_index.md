---
date: 2026-12-23
description: Aprenda a usar uma licença temporária da Aspose para gerar cilindros
  3D offset em Java, adicionar nós filhos e exportar o modelo como OBJ.
images:
- /java/cylinders/creating-cylinders-with-offset-top/og-image.png
keywords:
- aspose temporary license
- aspose 3d java
- offset cylinder java
- export obj java
- 3d scene generation
lastmod: 2026-12-23
linktitle: Criar cilindros offset em Java com uma licença temporária da Aspose
og_description: Descubra como uma licença temporária da Aspose permite criar cilindros
  offset‑top em Java com Aspose.3D, anexar nós filhos e exportar a cena para o formato
  OBJ para avaliação.
og_image_alt: 'Developer guide: Java code to create a cylinder with offset top and
  export OBJ using Aspose.3D'
og_title: Criar cilindros offset em Java com uma licença temporária da Aspose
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
title: Criar cilindros offset em Java com uma licença temporária da Aspose
url: /pt/java/cylinders/creating-cylinders-with-offset-top/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Criar cilindros com deslocamento em Java com uma licença temporária Aspose

## Introdução

Se você está procurando **criar cilindro** objetos com um topo deslocado personalizado em uma cena 3D baseada em Java, o Aspose.3D torna o processo simples. Neste tutorial, percorreremos cada passo — desde a configuração da cena até a exportação do modelo final como um arquivo OBJ — para que você possa integrar cilindros com topo deslocado em suas aplicações com confiança. Ao final do guia, você também entenderá como uma **aspose temporary license** permite avaliar esses recursos sem a necessidade de compra completa.

## Respostas rápidas
- **Qual biblioteca é usada?** Aspose.3D for Java  
- **Posso deslocar o topo de um cilindro?** Sim, via `setOffsetTop`  
- **Como adiciono um nó filho em Java?** Chame `createChildNode` no nó raiz  
- **Para qual formato posso exportar?** Wavefront OBJ (`export obj file`)  
- **Preciso de uma licença para testes?** Uma **aspose temporary license** está disponível para avaliação  

## O que é a licença temporária Aspose?

Uma licença temporária Aspose é uma chave de avaliação gratuita que desbloqueia o conjunto completo de recursos do Aspose.3D for Java por um período limitado, tipicamente 30 dias, e remove todas as marcas d'água de avaliação. Ela pode ser usada em qualquer ambiente compatível com JVM, permitindo gerar arquivos 3D prontos para produção durante o desenvolvimento e testes sem a necessidade de adquirir uma licença completa.

## Por que usar Aspose.3D para Java?

O Aspose.3D for Java oferece uma API de alto nível que elimina a necessidade de manipular dados de malha de baixo nível, suporta **30+** formatos de exportação e roda em qualquer JVM, tornando a geração 3D multiplataforma rápida e confiável. A biblioteca também fornece hierarquias de grafo de cena incorporadas, permitindo que você se concentre na geometria em vez da infraestrutura.

## Pré-requisitos

- **Java Development Kit (JDK)** – uma versão compatível instalada.  
- **Aspose.3D for Java library** – faça o download do JAR mais recente no site oficial **[Página de download do Aspose.3D para Java](https://releases.aspose.com/3d/java/)**.  
- Uma IDE de sua escolha (Eclipse, IntelliJ IDEA, NetBeans, etc.).  

## Importar pacotes

As importações a seguir trazem as classes essenciais do Aspose.3D necessárias para criar e exportar um cilindro.

Importe as classes essenciais do Aspose.3D, como `Scene`, `Cylinder`, `Node` e `FileFormat`, para trabalhar com objetos 3‑D.  
```java
import com.aspose.threed.Cylinder;
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Vector3;


import java.io.IOException;
```

## Guia passo a passo

### Etapa 1: Criar uma cena 3D Java

`Scene` é o contêiner de nível superior que contém todos os nós, malhas, luzes e câmeras em um ambiente 3‑D.

`Scene` representa o contêiner raiz que contém todos os nós, malhas, luzes e câmeras em um ambiente 3‑D.  
```java
// ExStart:1
// Create a scene
Scene scene = new Scene();
// ExEnd:1
```

### Etapa 2: Inicializar cilindro com topo deslocado

`Cylinder` representa uma malha cilíndrica e fornece propriedades como raio, altura e deslocamento.

`Cylinder` define uma malha cilíndrica com propriedades para raio, altura e deslocamento opcional do topo.  
```java
// ExStart:2
// Initialize cylinder
Cylinder cylinder1 = new Cylinder(2, 2, 10, 20, 1, false);
// Set OffsetTop
cylinder1.setOffsetTop(new Vector3(5, 3, 0));
// ExEnd:2
```

### Etapa 3: Adicionar nó filho Java – anexar o primeiro cilindro

`Node` é um elemento no grafo da cena que pode conter geometria e transformações.

`Node` é um elemento no grafo da cena que pode conter geometria e aplicar transformações como translação, rotação ou escala.  
```java
// ExStart:3
// Create ChildNode
scene.getRootNode().createChildNode(cylinder1).getTransform().setTranslation(10, 0, 0);
// ExEnd:3
```

### Etapa 4: Inicializar um segundo cilindro (sem deslocamento)

`Cylinder` também pode ser instanciado sem deslocamento para criar uma forma padrão de lados retos.

`Cylinder` também pode ser instanciado sem deslocamento para criar uma forma padrão de lados retos.  
```java
// ExStart:4
// Initialize second cylinder without customized OffsetTop
Cylinder cylinder2 = new Cylinder(2, 2, 10, 20, 1, false);
// ExEnd:4
```

### Etapa 5: Adicionar nó filho Java – anexar o segundo cilindro

`Node` novamente permite agrupar geometria, possibilitando a construção hierárquica da cena.

`Node` novamente permite agrupar geometria, possibilitando a construção hierárquica da cena.  
```java
// ExStart:5
// Create ChildNode
scene.getRootNode().createChildNode(cylinder2);
// ExEnd:5
```

### Etapa 6: Exportar OBJ em Java – salvar a cena como OBJ

`FileFormat` enumera os formatos de exportação suportados, como OBJ, STL e FBX.

`FileFormat` enumera os formatos de exportação suportados, como OBJ, STL e FBX para salvar cenas.  
```java
// ExStart:6
// Save
scene.save("Your Document Directory" + "CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ);
// ExEnd:6
```

## Como gerar modelo 3d e exportar OBJ em Java

Após construir a cena, invoque `scene.save("path/CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ)`. Este comando grava um arquivo Wavefront OBJ completo que inclui toda a geometria, definições de material e dados de transformação. Como uma licença temporária Aspose válida está aplicada, o arquivo exportado não contém marcas d'água de avaliação e pode ser usado diretamente em aplicações subsequentes ou em processamento adicional.

## Casos de uso no mundo real

- **Visualização arquitetônica:** Cilindros com topo deslocado modelam colunas que afinam em direção ao teto.  
- **Peças mecânicas:** Crie pistões ou carcaças de engrenagens onde a superfície superior é intencionalmente deslocada.  
- **Recursos de jogos:** Produza formas variadas de pilares em tempo real, reduzindo a necessidade de malhas feitas à mão.  

## Problemas comuns e soluções

| Problema | Motivo | Correção |
|----------|--------|----------|
| **Arquivo OBJ está vazio** | Cena não salva corretamente ou caminho errado. | Verifique se o diretório de saída existe e se você tem permissões de escrita. |
| **Deslocamento não aplicado** | Uso de uma versão mais antiga do Aspose.3D. | Atualize para a biblioteca mais recente onde `setOffsetTop` é suportado. |
| **Nó filho não visível** | Transformação não aplicada. | Certifique-se de chamar `getTransform().setTranslation` após criar o nó filho. |

## Perguntas frequentes

**Q: O Aspose.3D é compatível com diferentes IDEs Java?**  
A: Sim, funciona perfeitamente com Eclipse, IntelliJ IDEA, NetBeans e outras IDEs.

**Q: Posso aplicar texturas aos objetos 3D criados?**  
A: Absolutamente! Use a classe `Material` para atribuir texturas e propriedades de superfície.

**Q: Existem opções de licenciamento para o Aspose.3D?**  
A: Vários modelos de licenciamento estão disponíveis; você pode explorá-los **[página de compra da Aspose](https://purchase.aspose.com/buy)**.

**Q: Como posso obter ajuda ou compartilhar experiências?**  
A: Participe do **[fórum da comunidade Aspose.3D](https://forum.aspose.com/c/3d/18)** para suporte e discussão.

**Q: Uma licença temporária está disponível para testes?**  
A: Sim, uma **aspose temporary license** pode ser obtida para avaliação **[página de solicitação de licença temporária](https://purchase.aspose.com/temporary-license/)**.

---

**Última atualização:** 2026-12-23  
**Testado com:** Aspose.3D for Java 24.12 (latest)  
**Autor:** Aspose

---

## Tutoriais relacionados

- [Como criar modelos de cilindro com Aspose.3D para Java](/3d/java/cylinders/)
- [Como criar forma de ventilador cilíndrico usando Aspose.3D para Java](/3d/java/cylinders/creating-fan-cylinders/)
- [Criar nós filhos e exportar FBX em Java com Aspose.3D](/3d/java/geometry/build-node-hierarchies/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}