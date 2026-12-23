---
date: 2026-12-23
description: 了解如何使用 Aspose temporary license 在 Java 中生成 3D offset cylinders，添加 child
  nodes，并将模型导出为 OBJ。
images:
- /java/cylinders/creating-cylinders-with-offset-top/og-image.png
keywords:
- aspose temporary license
- aspose 3d java
- offset cylinder java
- export obj java
- 3d scene generation
lastmod: 2026-12-23
linktitle: 使用 Aspose temporary license 在 Java 中创建 offset cylinders
og_description: 了解 Aspose temporary license 如何在 Java 中使用 Aspose.3D 创建 offset‑top cylinders，附加
  child nodes，并将场景导出为 OBJ 格式以进行评估。
og_image_alt: 'Developer guide: Java code to create a cylinder with offset top and
  export OBJ using Aspose.3D'
og_title: 使用 Aspose temporary license 在 Java 中创建 offset cylinders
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
title: 使用 Aspose temporary license 在 Java 中创建 offset cylinders
url: /zh/java/cylinders/creating-cylinders-with-offset-top/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在 Java 中使用 Aspose 临时许可证创建偏移圆柱体

## 介绍

如果您希望在基于 Java 的 3D 场景中 **create cylinder** 对象并使用自定义的顶部偏移，Aspose.3D 能让此过程变得简洁。在本教程中，我们将逐步演示从设置场景到将最终模型导出为 OBJ 文件的全部步骤，帮助您自信地在应用程序中集成偏移顶部的圆柱体。阅读完本指南后，您还将了解 **aspose temporary license** 如何让您在无需完整购买的情况下评估这些功能。

## 快速答案
- **使用的库是什么？** Aspose.3D for Java  
- **我可以偏移圆柱体的顶部吗？** 是的，通过 `setOffsetTop`  
- **如何在 Java 中添加子节点？** 在根节点上调用 `createChildNode`  
- **可以导出为哪种格式？** Wavefront OBJ（`export obj file`）  
- **测试是否需要许可证？** 可以使用 **aspose temporary license** 进行评估  

## 什么是 Aspose 临时许可证？

Aspose 临时许可证是一种免费评估密钥，可在有限时间内（通常为 30 天）解锁 Aspose.3D for Java 的全部功能，并移除所有评估水印。它可在任何兼容 JVM 的环境中使用，使您在开发和测试期间生成可投入生产的 3D 文件，而无需购买完整许可证。

## 为什么使用 Aspose.3D for Java？

Aspose.3D for Java 提供了高级 API，免去操作低层网格数据的需求，支持 **30+** 导出格式，并可在任何 JVM 上运行，使跨平台 3D 生成快速且可靠。该库还内置场景图层次结构，让您专注于几何而非底层实现。

## 先决条件

- **Java Development Kit (JDK)** – 已安装兼容版本。  
- **Aspose.3D for Java library** – 从官方站点 **[Aspose.3D for Java download page](https://releases.aspose.com/3d/java/)** 下载最新的 JAR。  
- 您选择的任意 IDE（Eclipse、IntelliJ IDEA、NetBeans 等）。

## 导入包

以下导入语句引入了创建和导出圆柱体所需的关键 Aspose.3D 类。

导入诸如 `Scene`、`Cylinder`、`Node` 和 `FileFormat` 等关键 Aspose.3D 类，以便处理 3‑D 对象。  
```java
import com.aspose.threed.Cylinder;
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Vector3;


import java.io.IOException;
```

## 分步指南

### 步骤 1：创建 Java 3D 场景

`Scene` 是顶层容器，保存 3‑D 环境中的所有节点、网格、灯光和相机。

`Scene` 代表根容器，保存 3‑D 环境中的所有节点、网格、灯光和相机。  
```java
// ExStart:1
// Create a scene
Scene scene = new Scene();
// ExEnd:1
```

### 步骤 2：使用顶部偏移初始化圆柱体

`Cylinder` 表示圆柱形网格，并提供半径、高度和偏移等属性。

`Cylinder` 定义了具有半径、高度以及可选顶部偏移属性的圆柱形网格。  
```java
// ExStart:2
// Initialize cylinder
Cylinder cylinder1 = new Cylinder(2, 2, 10, 20, 1, false);
// Set OffsetTop
cylinder1.setOffsetTop(new Vector3(5, 3, 0));
// ExEnd:2
```

### 步骤 3：在 Java 中添加子节点 – 附加第一个圆柱体

`Node` 是场景图中的元素，可容纳几何体和变换。

`Node` 是场景图中的元素，可包含几何体并应用平移、旋转或缩放等变换。  
```java
// ExStart:3
// Create ChildNode
scene.getRootNode().createChildNode(cylinder1).getTransform().setTranslation(10, 0, 0);
// ExEnd:3
```

### 步骤 4：初始化第二个圆柱体（无偏移）

`Cylinder` 也可以在不设置偏移的情况下实例化，以创建标准的直侧形状。  
```java
// ExStart:4
// Initialize second cylinder without customized OffsetTop
Cylinder cylinder2 = new Cylinder(2, 2, 10, 20, 1, false);
// ExEnd:4
```

### 步骤 5：在 Java 中添加子节点 – 附加第二个圆柱体

`Node` 再次用于对几何体进行分组，实现层次化的场景构建。  
```java
// ExStart:5
// Create ChildNode
scene.getRootNode().createChildNode(cylinder2);
// ExEnd:5
```

### 步骤 6：Java 导出 OBJ – 将场景保存为 OBJ

`FileFormat` 列举了支持的导出格式，如 OBJ、STL 和 FBX。

`FileFormat` 列举了用于保存场景的支持导出格式，如 OBJ、STL 和 FBX。  
```java
// ExStart:6
// Save
scene.save("Your Document Directory" + "CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ);
// ExEnd:6
```

## 如何在 Java 中生成 3D 模型并导出 OBJ

构建完场景后，调用 `scene.save("path/CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ)`。此命令会生成完整的 Wavefront OBJ 文件，包含所有几何体、材质定义和变换数据。由于已应用有效的 Aspose 临时许可证，导出的文件不含评估水印，可直接在下游应用或进一步处理时使用。

## 实际使用案例

- **建筑可视化：** 偏移顶部的圆柱体用于建模向天花板收敛的柱子。  
- **机械零件：** 创建顶部表面有意偏移的活塞或齿轮壳体。  
- **游戏资产：** 实时生成多样的柱形，减少手工网格的需求。

## 常见问题及解决方案

| 问题 | 原因 | 解决方案 |
|-------|--------|-----|
| **OBJ 文件为空** | 场景未正确保存或路径错误。 | 确认输出目录存在且具有写入权限。 |
| **未应用偏移** | 使用了较旧的 Aspose.3D 版本。 | 升级到支持 `setOffsetTop` 的最新库。 |
| **子节点不可见** | 未应用变换。 | 确保在创建子节点后调用 `getTransform().setTranslation`。 |

## 常见问题

**Q: Aspose.3D 是否兼容不同的 Java IDE？**  
A: 是的，它可无缝工作于 Eclipse、IntelliJ IDEA、NetBeans 等 IDE。

**Q: 我可以为创建的 3D 对象应用纹理吗？**  
A: 当然！使用 `Material` 类来分配纹理和表面属性。

**Q: Aspose.3D 有哪些授权选项？**  
A: 有多种授权模式可供选择，您可以查看 **[Aspose purchase page](https://purchase.aspose.com/buy)**。

**Q: 我如何获取帮助或分享经验？**  
A: 加入 **[Aspose.3D community forum](https://forum.aspose.com/c/3d/18)** 获取支持和讨论。

**Q: 是否提供用于测试的临时许可证？**  
A: 是的，可通过 **aspose temporary license** 在 **[temporary license request page](https://purchase.aspose.com/temporary-license/)** 获取评估许可证。

---

**最后更新：** 2026-12-23  
**测试环境：** Aspose.3D for Java 24.12 (latest)  
**作者：** Aspose

---

## 相关教程

- [如何使用 Aspose.3D for Java 创建圆柱模型](/3d/java/cylinders/)
- [如何使用 Aspose.3D for Java 创建圆柱风扇形状](/3d/java/cylinders/creating-fan-cylinders/)
- [在 Java 中使用 Aspose.3D 创建子节点并导出 FBX](/3d/java/geometry/build-node-hierarchies/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}