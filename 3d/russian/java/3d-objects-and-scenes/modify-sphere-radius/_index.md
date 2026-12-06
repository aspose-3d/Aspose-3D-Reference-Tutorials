---
date: 2026-12-06
description: Узнайте, как создать 3D‑сферу и экспортировать файл OBJ с помощью Aspose.3D,
  ведущей Java‑библиотеки 3D для конвертации 3D‑моделей.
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
linktitle: 'Создать 3D‑сферу: экспорт OBJ с Aspose.3D'
og_description: Создайте 3D‑сферу и экспортируйте её в OBJ с Aspose.3D. Это пошаговое
  руководство показывает, как добавить сферу, задать её радиус и сохранить модель
  в формате OBJ.
og_image_alt: 'Guide: create 3d sphere and export OBJ using Aspose.3D'
og_title: Как создать 3D‑сферу – экспорт OBJ с Aspose.3D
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
title: Как создать 3D‑сферу – экспорт OBJ с Aspose.3D
url: /ru/java/3d-objects-and-scenes/modify-sphere-radius/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Создать 3D-сферу и экспортировать в OBJ

## Введение

В этом руководстве вы узнаете, как **создать 3D-сферу**, изменить её радиус и затем **сохранить 3D как OBJ** с помощью библиотеки Aspose.3D Java. Мы пройдём по каждой строке кода, объясним, почему каждый шаг важен, и дадим практические советы, чтобы вы могли уверенно внедрять этот процесс в игры, САПР‑инструменты или научные визуализации.

## Быстрые ответы
- **Какова главная цель этого руководства?** Продемонстрировать, как создать 3D-сферу, изменить её размер и экспортировать модель в OBJ с помощью Java.
- **Какая библиотека предоставляет 3D‑функциональность?** Aspose.3D, полнофункциональный **java 3d library tutorial**.
- **Как изменить размер сферы?** Вызовите `sphere.setRadius(double)` у экземпляра `Sphere`.
- **Можно ли записать файл OBJ напрямую из Java?** Да — используйте `scene.save("file.obj", FileFormat.WAVEFRONTOBJ)`.
- **Нужна ли лицензия для продакшна?** Бесплатная пробная версия подходит для разработки; для коммерческого использования требуется постоянная лицензия.

## Что такое Aspose.3D для Java?

Aspose.3D for Java — это комплексная **java 3d library**, позволяющая разработчикам создавать, редактировать и конвертировать 3D‑файлы без внешних зависимостей. Она поддерживает более **50 форматов ввода и вывода** — включая OBJ, FBX, STL и GLTF — обеспечивая бесшовную интеграцию в любой 3‑D‑конвейер.

## Почему конвертировать 3D в OBJ?

Экспорт в OBJ предоставляет универсальное, текстовое представление геометрии, которое может быть прочитано любым 3D‑инструментом, что делает его идеальным для быстрого прототипирования, кроссплатформенного обмена ресурсами и простого отладки данных вершин. Поскольку файлы OBJ лёгкие и читаемые человеком, их можно просматривать или изменять с помощью простого текстового редактора при необходимости.

## Требования

- Базовые знания программирования на Java.  
- Библиотека Aspose.3D установлена — скачайте её из [Aspose.3D for Java documentation](https://reference.aspose.com/3d/java/).  
- Установлен JDK 8 или более поздняя версия на вашей машине разработки.

## Импорт пакетов

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Sphere;

import java.io.IOException;
```

## Как изменить радиус сферы в Java?

Вы изменяете радиус, вызывая метод `setRadius` у экземпляра `Sphere`, затем повторно сохраняете сцену; это обновляет геометрию перед экспортом. Операция занимает всего несколько строк кода и работает с любым значением двойной точности, которое вы передаёте.  
`Sphere` — геометрический примитив, представляющий сферу в Aspose.3D.  
Загрузите объект `Sphere`, вызовите `setRadius` с нужным значением, а затем сохраните сцену как OBJ — весь процесс можно выполнить в пяти коротких шагах. Этот подход работает с любым числовым радиусом и гарантирует, что экспортированный OBJ будет точно соответствовать указанному размеру.

### Шаг 1: Инициализация сцены

```java
// ExStart:WorkingWithSphereRadius

// initialize a scene
Scene scene = new Scene();
```

**Definition anchor:** Класс `Scene` — это верхнеуровневый контейнер Aspose.3D, содержащий геометрию, источники света и камеры для 3D‑модели. Создание `Scene` предоставляет рабочее пространство, где вы можете добавлять и манипулировать объектами.  
Это место, где мы позже **добавим сферу в сцену**.

### Шаг 2: Инициализация сферы

```java
// initialize a Sphere
Sphere sphere = new Sphere();
```

**Definition anchor:** Класс `Sphere` представляет геометрический примитив сферы с настраиваемым радиусом, центром и материалом. По умолчанию он имеет радиус 1.0.  
Объект `Sphere` начинается с радиуса 1.0 по умолчанию. Считайте его пустым холстом для формы, которую вы хотите экспортировать.

### Шаг 3: Установить требуемый радиус

**Definition anchor:** Метод `setRadius(double)` задаёт радиус сферы в тех же единицах, что и сцена.  

```java
// set radius
sphere.setRadius(10);
```

Здесь мы пишем код в стиле **write obj file java**, который задаёт точный радиус. Замените `10` любым значением `double`, соответствующим вашим требованиям к дизайну.

### Шаг 4: Добавить сферу в сцену

```java
// add sphere to the scene
scene.getRootNode().createChildNode(sphere);
```

Эта строка **adds sphere to scene** создаёт дочерний узел под корневым узлом. Это момент, когда геометрия становится частью графа сцены.

### Шаг 5: Экспортировать модель в OBJ

```java
// save scene
scene.save("sphere.obj", FileFormat.WAVEFRONTOBJ);
```

**Definition anchor:** Метод `save(String, FileFormat)` записывает всю сцену в файл в указанном формате.  
Метод `save(String, FileFormat)` записывает всю сцену в указанный файл, используя выбранный формат, например OBJ. Вызов `scene.save` **exports obj file java**‑style, фактически **save scene as obj**. Сгенерированный `sphere.obj` можно открыть в любом стандартном 3D‑просмотрщике.

## Распространённые проблемы и решения

| Issue | Solution |
|-------|----------|
| **Сфера выглядит слишком маленькой в просмотрщике** | Убедитесь, что значение радиуса установлено правильно; помните, что единицы измерения произвольны, если только вы не применяете масштабирующее преобразование. |
| **Экспортированный OBJ не имеет материала** | Aspose.3D записывает только геометрию; добавьте материал к сфере, если нужны текстуры (`sphere.setMaterial(...)`). |
| **Исключение лицензии во время выполнения** | Убедитесь, что файл временной или постоянной лицензии загружен до создания `Scene`. |

## Часто задаваемые вопросы

**Q: Где я могу найти документацию по Aspose.3D для Java?**  
A: Вы можете обратиться к [Aspose.3D for Java documentation](https://reference.aspose.com/3d/java/) для всесторонних рекомендаций.

**Q: Как я могу скачать Aspose.3D для Java?**  
A: Скачайте библиотеку со страницы релизов: [Download Aspose.3D for Java](https://releases.aspose.com/3d/java/).

**Q: Есть ли бесплатная пробная версия Aspose.3D для Java?**  
A: Да, исследуйте возможности с бесплатной пробной версией, посетив [Aspose.3D Free Trial](https://releases.aspose.com/).

**Q: Где я могу получить поддержку по Aspose.3D для Java?**  
A: Присоединяйтесь к сообществу Aspose на [Aspose.3D Support Forum](https://forum.aspose.com/c/3d/18) для помощи и обсуждений.

**Q: Как получить временную лицензию для Aspose.3D?**  
A: Получите временную лицензию, посетив [Temporary License](https://purchase.aspose.com/temporary-license/).

**Q: Могу ли я использовать этот код с другими 3D‑форматами, например STL?**  
A: Абсолютно — просто измените перечисление `FileFormat` при вызове `scene.save`, например, `FileFormat.STL`.

---

**Последнее обновление:** 2026-12-06  
**Тестировано с:** Aspose.3D for Java 24.11  
**Автор:** Aspose

## Связанные руководства

- [Как установить нормали на 3D-объектах в Java с использованием Aspose.3D Java API](/3d/java/geometry/set-up-normals-on-3d-objects/)
- [Как внедрить текстуру в FBX с Java — применить материалы к 3D-объектам с использованием Aspose.3D](/3d/java/geometry/apply-materials-to-3d-objects/)
- [Как изменить ориентацию плоскости и экспортировать OBJ в Java](/3d/java/3d-scenes-and-models/change-plane-orientation/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}