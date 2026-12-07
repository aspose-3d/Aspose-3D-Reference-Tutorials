---
date: 2026-12-06
description: Узнайте, как задать единицы измерения и экспортировать сцену в FBX на
  Java с помощью Aspose.3D. Это пошаговое руководство показывает, как установить имя
  приложения, единицы измерения и получить информацию о 3D‑сцене.
images:
- /java/3d-scenes-and-models/get-scene-information/og-image.png
keywords:
- how to define units
- add custom metadata
- export scene to fbx
- how to export fbx
- export ascii fbx
lastmod: 2026-12-06
linktitle: Как сохранить FBX и получить информацию о 3D‑сцене в Java
og_description: Узнайте, как задать единицы измерения и экспортировать сцену в FBX
  на Java с Aspose.3D. Руководство охватывает установку имени приложения, единицы
  измерения и получение информации о 3D‑сцене за несколько шагов.
og_image_alt: Guide showing how to define units and export a 3D scene to FBX using
  Aspose.3D Java
og_title: Как задать единицы измерения и экспортировать сцену в FBX на Java
schemas:
- author: Aspose
  dateModified: '2026-12-06'
  description: Learn how to define units and export a scene to FBX in Java using Aspose.3D.
    This step‑by‑step guide shows setting the application name, measurement units,
    and retrieving 3D scene information.
  headline: How to define units and export scene to FBX in Java
  type: TechArticle
- description: Learn how to define units and export a scene to FBX in Java using Aspose.3D.
    This step‑by‑step guide shows setting the application name, measurement units,
    and retrieving 3D scene information.
  name: How to define units and export scene to FBX in Java
  steps:
  - name: initialize a 3D scene
    text: The `Scene` class is Aspose.3D's top‑level container that represents an
      entire 3D scene, including geometry, lights, cameras, and metadata. First, create
      an empty `Scene` object. This will be the container for all geometry, lights,
      cameras, and asset metadata.
  - name: define measurement units
    text: The unit system determines the real‑world scale of the scene; Aspose.3D
      lets you specify a unit name and a scale factor relative to meters. In this
      example we use an ancient Egyptian unit called “pole” with a custom scale factor.
      > **Tip:** Adjust `unitScaleFactor` to match the real‑world size of yo
  - name: export scene to FBX
    text: Now that the asset information is attached, we save the scene as an FBX
      file. The `FileFormat.FBX7500ASCII` option produces a human‑readable ASCII FBX,
      which is handy for debugging. > **Remember:** Replace `"Your Document Directory"`
      with an absolute path or a path relative to your project's working
  type: HowTo
- description: Frequently asked questions about defining units and exporting FBX with
    Aspose.3D for Java.
  name: Frequently asked questions
  questions:
  - answer: Replace `FileFormat.FBX7500ASCII` with `FileFormat.FBX7500` when calling
      `scene.save(...)`.
    question: How do I change the output format to binary FBX?
  - answer: Yes, use `scene.getUserData().add("Key", "Value")` to embed additional
      key‑value pairs.
    question: Can I add custom user‑defined metadata beyond the built‑in asset fields?
  - answer: It does. Simply change the `FileFormat` enum to `OBJ` or `GLTF2` as needed.
    question: Does Aspose.3D support other export formats like OBJ or GLTF?
  - answer: Aspose.3D for Java supports Java 8 and later.
    question: What version of Java is required?
  - answer: Absolutely. Load the file with `new Scene("input.fbx")`, modify `scene.getAssetInfo()`,
      then save.
    question: Is it possible to load an existing FBX, modify its asset info, and resave?
  type: FAQPage
second_title: Aspose.3D Java API
tags:
- export scene to fbx
- Aspose.3D
- Java 3D
- define units
- 3D asset metadata
title: Как задать единицы измерения и экспортировать сцену в FBX на Java
url: /ru/java/3d-scenes-and-models/get-scene-information/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как определить единицы измерения и экспортировать сцену в FBX на Java

## Введение

Если вы ищете понятное, практическое руководство по **как определить единицы измерения** и **экспортировать сцену в FBX**, одновременно извлекая полезные метаданные из ваших 3D‑сцен, вы попали по адресу. В этом руководстве мы пройдем каждый шаг, используя библиотеку **Aspose.3D for Java**: от создания сцены, **установки имени приложения**, **определения единиц измерения**, до окончательного **экспорта сцены в FBX**. К концу у вас будет готовый FBX‑файл, содержащий информацию об объекте, необходимую для последующих конвейеров.

## Быстрые ответы
- **Какова основная цель?** Экспортировать сцену в FBX, содержащую пользовательскую информацию об объекте.  
- **Какая библиотека используется?** Aspose.3D for Java.  
- **Нужна ли лицензия?** Бесплатная пробная версия подходит для разработки; коммерческая лицензия требуется для продакшн.  
- **Можно ли изменить единицы измерения?** Да — используйте `setUnitName` и `setUnitScaleFactor`.  
- **Где сохраняется вывод?** По пути, который вы указываете в `scene.save(...)`.  

## Предварительные требования

Прежде чем начать, убедитесь, что у вас есть:

- Твердое понимание базового синтаксиса Java.  
- **Aspose.3D for Java** скачан и добавлен в ваш проект (вы можете получить его на официальной [странице загрузки Aspose 3D](https://releases.aspose.com/3d/java/)).  
- Ваш любимый IDE для Java (IntelliJ IDEA, Eclipse, NetBeans и т.д.) правильно настроен.

## Импорт пакетов

В вашем Java‑файле исходного кода импортируйте классы Aspose.3D, предоставляющие поддержку работы со сценой и файловыми форматами.

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
```

> **Совет:** Сохраняйте список импортов минимальным, чтобы избежать лишних зависимостей и ускорить время компиляции.

## Как определить единицы измерения для 3D‑сцены?

`AssetInfo` — это объект, который хранит метаданные уровня сцены, такие как единицы измерения, имя приложения и пользовательские данные. Вы определяете единицы, вызывая `scene.getAssetInfo().setUnitName("yourUnit")` и `scene.getAssetInfo().setUnitScaleFactor(value)`. Это сообщает Aspose.3D реальный масштаб каждой вершины геометрии, обеспечивая корректную интерпретацию модели downstream‑приложениями.

Объект `AssetInfo` хранит название единицы и коэффициент масштабирования и является частью контейнера метаданных сцены.

## Каков процесс сохранения файла FBX?

Чтобы сохранить сцену в виде файла FBX, вы создаёте `Scene`, задаёте необходимые метаданные объекта, определяете единицу измерения и затем вызываете `scene.save(path, FileFormat.FBX7500ASCII)`. Эта последовательность записывает геометрию, материалы и метаданные в ASCII‑FBX, который можно просмотреть или импортировать downstream‑инструментами.

### Шаг 1: инициализировать 3D‑сцену

Класс `Scene` — это верхнеуровневый контейнер Aspose.3D, представляющий всю 3D‑сцену, включая геометрию, источники света, камеры и метаданные. Сначала создайте пустой объект `Scene`. Он будет контейнером для всей геометрии, света, камер и метаданных объекта.

```java
// ExStart:AddAssetInformationToScene
Scene scene = new Scene();
```

### Как задать имя приложения в Java

Объект `AssetInfo` хранит метаданные, такие как имя приложения, поставщик и версия сцены. Добавление пользовательских метаданных помогает downstream‑инструментам определить источник файла. Используйте объект `AssetInfo`, чтобы **установить имя приложения** (и поставщика) перед сохранением файла.

```java
scene.getAssetInfo().setApplicationName("Egypt");
scene.getAssetInfo().setApplicationVendor("Manualdesk");
```

> **Почему это важно:** Многие конвейеры фильтруют или помечают ресурсы в зависимости от исходного приложения, делая этот шаг необходимым для крупных проектов.

### Шаг 3: определить единицы измерения

Система единиц определяет реальный масштаб сцены; Aspose.3D позволяет указать название единицы и коэффициент масштабирования относительно метров. В этом примере мы используем древнеегипетскую единицу под названием «pole» с пользовательским коэффициентом масштабирования.

```java
scene.getAssetInfo().setUnitName("pole");
scene.getAssetInfo().setUnitScaleFactor(0.6);
```

> **Подсказка:** Настройте `unitScaleFactor` в соответствии с реальными размерами ваших моделей; 1.0 представляет соответствие 1‑к‑1 с выбранной единицей.

### Шаг 4: экспортировать сцену в FBX

Теперь, когда информация об объекте прикреплена, мы сохраняем сцену как файл FBX. Параметр `FileFormat.FBX7500ASCII` создает читаемый человеком ASCII‑FBX, удобный для отладки.

```java
String MyDir = "Your Document Directory";
MyDir = MyDir + "InformationToScene.fbx";
scene.save(MyDir, FileFormat.FBX7500ASCII);
System.out.println("\nAsset information added successfully to Scene.\nFile saved at " + MyDir);
// ExEnd:AddAssetInformationToScene
```

> **Помните:** Замените `"Your Document Directory"` на абсолютный путь или путь, относительный к рабочему каталогу вашего проекта.

## Почему экспортировать сцену в FBX с помощью Aspose.3D?

Aspose.3D поддерживает **более 50 форматов ввода и вывода** и может обрабатывать сцены из сотен страниц без загрузки всего файла в память, предоставляя полный контроль над экспортируемым файлом — метаданными, единицами и геометрией — без необходимости использования тяжёлого 3D‑редактора. Это делает автоматическую генерацию ресурсов, пакетную обработку и серверные конвертации быстрыми и надёжными.

## Распространённые сценарии использования

- **Конвейеры игровых ресурсов** – встраивание информации о создателе непосредственно в файлы FBX для отслеживания версий.  
- **Визуализация архитектуры** – хранение специфических для проекта единиц, чтобы избежать ошибок масштабирования при импорте в движки рендеринга.  
- **Автоматизированные отчёты** – генерация FBX‑файлов «на лету» с метаданными, которые могут читать downstream‑аналитические инструменты.  
- **Облачные 3D‑сервисы** – программное создание и экспорт сцен без GUI, идеально для SaaS‑платформ.

## Устранение неполадок и советы

| Проблема | Решение |
|----------|---------|
| **Файл не найден после сохранения** | Убедитесь, что `MyDir` указывает на существующую папку и что ваше приложение имеет права на запись. |
| **Единицы выглядят некорректно во внешнем просмотрщике** | Проверьте `unitScaleFactor`; некоторые просмотрщики ожидают метры в качестве базовой единицы. |
| **Метаданные ресурса отсутствуют** | Убедитесь, что вы вызываете `scene.getAssetInfo()` **до** сохранения; изменения, сделанные после `save()`, не сохранятся. |
| **Узкое место производительности на больших сценах** | Используйте `scene.optimize()` перед сохранением, чтобы уменьшить использование памяти. |
| **ASCII FBX слишком большой** | Переключитесь на бинарный FBX, используя `FileFormat.FBX7500` (см. FAQ). |

## Часто задаваемые вопросы

**Q: Как изменить формат вывода на бинарный FBX?**  
A: Замените `FileFormat.FBX7500ASCII` на `FileFormat.FBX7500` при вызове `scene.save(...)`.

**Q: Могу ли я добавить пользовательские метаданные, определяемые пользователем, помимо встроенных полей ресурса?**  
A: Да, используйте `scene.getUserData().add("Key", "Value")` для встраивания дополнительных пар ключ‑значение.

**Q: Поддерживает ли Aspose.3D другие форматы экспорта, такие как OBJ или GLTF?**  
A: Да. Просто измените перечисление `FileFormat` на `OBJ` или `GLTF2` по необходимости.

**Q: Какая версия Java требуется?**  
A: Aspose.3D for Java поддерживает Java 8 и более новые версии.

**Q: Можно ли загрузить существующий FBX, изменить его информацию о ресурсе и сохранить заново?**  
A: Абсолютно. Загрузите файл с помощью `new Scene("input.fbx")`, измените `scene.getAssetInfo()`, затем сохраните.

---

**Последнее обновление:** 2026-12-06  
**Тестировано с:** Aspose.3D for Java 24.11  
**Автор:** Aspose

## Связанные руководства

- [Уменьшить размер 3D‑файла – Сжать сцены с помощью Aspose.3D for Java](/3d/java/3d-scenes-and-models/compress-3d-scenes/)
- [Как установить цвет vector3 в Java: изменить диффузный цвет и управлять 3D‑свойствами в Java‑сценах с использованием Aspose.3D](/3d/java/3d-scenes-and-models/managing-3d-properties-scenes/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}