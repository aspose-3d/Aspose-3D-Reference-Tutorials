---
date: 2026-12-23
description: Узнайте, как использовать Aspose temporary license для создания 3D смещённых
  цилиндров в Java, добавлять дочерние узлы и экспортировать модель в формате OBJ.
images:
- /java/cylinders/creating-cylinders-with-offset-top/og-image.png
keywords:
- aspose temporary license
- aspose 3d java
- offset cylinder java
- export obj java
- 3d scene generation
lastmod: 2026-12-23
linktitle: Создание смещённых цилиндров в Java с временной лицензией Aspose
og_description: Узнайте, как Aspose temporary license позволяет создавать смещённые
  цилиндры в Java с помощью Aspose.3D, прикреплять дочерние узлы и экспортировать
  сцену в формат OBJ для оценки.
og_image_alt: 'Developer guide: Java code to create a cylinder with offset top and
  export OBJ using Aspose.3D'
og_title: Создание смещённых цилиндров в Java с временной лицензией Aspose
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
title: Создание смещённых цилиндров в Java с временной лицензией Aspose
url: /ru/java/cylinders/creating-cylinders-with-offset-top/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Создание цилиндров со смещением в Java с временной лицензией Aspose

## Введение

Если вы хотите **создать цилиндр** с пользовательским смещённым верхом в 3D‑сцене на Java, Aspose.3D делает процесс простым. В этом руководстве мы пройдём каждый шаг — от настройки сцены до экспорта готовой модели в файл OBJ — чтобы вы могли уверенно интегрировать цилиндры со смещённым верхом в свои приложения. К концу руководства вы также поймёте, как **aspose temporary license** позволяет оценить эти возможности без полной покупки.

## Быстрые ответы
- **Какая библиотека используется?** Aspose.3D for Java  
- **Можно ли сместить верх цилиндра?** Да, через `setOffsetTop`  
- **Как добавить дочерний узел в Java?** Вызовите `createChildNode` у корневого узла  
- **В какой формат можно экспортировать?** Wavefront OBJ (`export obj file`)  
- **Нужна ли лицензия для тестирования?** **aspose temporary license** доступна для оценки  

## Что такое временная лицензия Aspose?

Временная лицензия Aspose — это бесплатный ключ оценки, который разблокирует полный набор функций Aspose.3D for Java на ограниченный период, обычно 30 дней, и удаляет все водяные знаки оценки. Её можно использовать в любой среде, совместимой с JVM, позволяя генерировать готовые к производству 3D‑файлы во время разработки и тестирования без покупки полной лицензии.

## Почему использовать Aspose.3D для Java?

Aspose.3D for Java предоставляет высокоуровневый API, который избавляет от необходимости манипулировать низкоуровневыми данными сетки, поддерживает **30+** форматов экспорта и работает на любой JVM, делая кроссплатформенную генерацию 3D быстрой и надёжной. Библиотека также предлагает встроенные иерархии графа сцены, позволяя сосредоточиться на геометрии, а не на «трубопроводе».

## Требования

Прежде чем приступить, убедитесь, что у вас есть:

- **Java Development Kit (JDK)** — установлена совместимая версия.  
- **Aspose.3D for Java library** — скачайте последнюю JAR‑файл с официального сайта **[страница загрузки Aspose.3D for Java](https://releases.aspose.com/3d/java/)**.  
- Любая IDE по вашему выбору (Eclipse, IntelliJ IDEA, NetBeans и т.д.).  

## Импорт пакетов

Следующие импорты подключают необходимые классы Aspose.3D для создания и экспорта цилиндра.

Import the essential Aspose.3D classes such as `Scene`, `Cylinder`, `Node`, and `FileFormat` to work with 3‑D objects.  
```java
import com.aspose.threed.Cylinder;
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Vector3;


import java.io.IOException;
```

## Пошаговое руководство

### Шаг 1: Создание 3D‑сцены в Java

`Scene` — контейнер верхнего уровня, который хранит все узлы, сетки, источники света и камеры в 3‑D‑окружении.

`Scene` represents the root container that holds all nodes, meshes, lights, and cameras in a 3‑D environment.  
```java
// ExStart:1
// Create a scene
Scene scene = new Scene();
// ExEnd:1
```

### Шаг 2: Инициализация цилиндра со смещённым верхом

`Cylinder` — циллиндрическая сетка, предоставляющая свойства радиуса, высоты и смещения верха.

`Cylinder` defines a cylindrical mesh with properties for radius, height, and optional top offset.  
```java
// ExStart:2
// Initialize cylinder
Cylinder cylinder1 = new Cylinder(2, 2, 10, 20, 1, false);
// Set OffsetTop
cylinder1.setOffsetTop(new Vector3(5, 3, 0));
// ExEnd:2
```

### Шаг 3: Добавление дочернего узла в Java – присоединение первого цилиндра

`Node` — элемент графа сцены, который может хранить геометрию и трансформации.

`Node` is an element in the scene graph that can contain geometry and apply transformations such as translation, rotation, or scaling.  
```java
// ExStart:3
// Create ChildNode
scene.getRootNode().createChildNode(cylinder1).getTransform().setTranslation(10, 0, 0);
// ExEnd:3
```

### Шаг 4: Инициализация второго цилиндра (без смещения)

`Cylinder` can also be instantiated without an offset to create a standard straight‑sided shape.

`Cylinder` can also be instantiated without an offset to create a standard straight‑sided shape.  
```java
// ExStart:4
// Initialize second cylinder without customized OffsetTop
Cylinder cylinder2 = new Cylinder(2, 2, 10, 20, 1, false);
// ExEnd:4
```

### Шаг 5: Добавление дочернего узла в Java – присоединение второго цилиндра

`Node` again allows grouping of geometry, enabling hierarchical scene construction.

`Node` again allows grouping of geometry, enabling hierarchical scene construction.  
```java
// ExStart:5
// Create ChildNode
scene.getRootNode().createChildNode(cylinder2);
// ExEnd:5
```

### Шаг 6: Экспорт OBJ в Java – сохранение сцены как OBJ

`FileFormat` enumerates the supported export formats such as OBJ, STL, and FBX.

`FileFormat` enumerates supported export formats such as OBJ, STL, and FBX for saving scenes.  
```java
// ExStart:6
// Save
scene.save("Your Document Directory" + "CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ);
// ExEnd:6
```

## Как создать 3D‑модель и экспортировать OBJ в Java

После построения сцены вызовите `scene.save("path/CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ)`. Эта команда записывает полный файл Wavefront OBJ, включающий всю геометрию, определения материалов и данные трансформаций. Поскольку применена действительная временная лицензия Aspose, экспортированный файл не содержит водяных знаков оценки и может быть использован напрямую в downstream‑приложениях или дальнейшей обработке.

## Примеры из реального мира

- **Архитектурная визуализация:** Цилиндры со смещённым верхом моделируют колонны, сужающиеся к потолку.  
- **Механические детали:** Создание поршней или корпусов шестерён, где верхняя поверхность намеренно смещена.  
- **Игровые ассеты:** Генерация разнообразных форм столбов «на лету», уменьшая необходимость ручного моделирования сеток.

## Распространённые проблемы и решения

| Проблема | Причина | Решение |
|----------|---------|---------|
| **OBJ‑файл пустой** | Сцена не сохранена корректно или указан неверный путь. | Проверьте, что выходной каталог существует и у вас есть права записи. |
| **Смещение не применилось** | Используется более старая версия Aspose.3D. | Обновите до последней библиотеки, где поддерживается `setOffsetTop`. |
| **Дочерний узел не виден** | Трансформация не применена. | Убедитесь, что вызываете `getTransform().setTranslation` после создания дочернего узла. |

## Часто задаваемые вопросы

**В: Совместим ли Aspose.3D с различными IDE для Java?**  
**О:** Да, он без проблем работает с Eclipse, IntelliJ IDEA, NetBeans и другими IDE.

**В: Могу ли я применять текстуры к созданным 3D‑объектам?**  
**О:** Абсолютно! Используйте класс `Material` для назначения текстур и свойств поверхности.

**В: Есть ли варианты лицензирования Aspose.3D?**  
**О:** Доступны различные модели лицензирования; вы можете изучить их **[страница покупки Aspose](https://purchase.aspose.com/buy)**.

**В: Как я могу получить помощь или поделиться опытом?**  
**О:** Присоединяйтесь к **[сообществу Aspose.3D](https://forum.aspose.com/c/3d/18)** для поддержки и обсуждения.

**В: Доступна ли временная лицензия для тестирования?**  
**О:** Да, **aspose temporary license** можно получить для оценки **[страница запроса временной лицензии](https://purchase.aspose.com/temporary-license/)**.

**Последнее обновление:** 2026-12-23  
**Тестировано с:** Aspose.3D for Java 24.12 (latest)  
**Автор:** Aspose

---

## Связанные руководства

- [Как создать модели цилиндров с Aspose.3D для Java](/3d/java/cylinders/)
- [Как создать форму вентиля цилиндра с использованием Aspose.3D для Java](/3d/java/cylinders/creating-fan-cylinders/)
- [Создание дочерних узлов и экспорт FBX в Java с Aspose.3D](/3d/java/geometry/build-node-hierarchies/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}