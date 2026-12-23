---
date: 2026-12-23
description: 了解如何使用 Aspose 臨時授權在 Java 中產生 3D 偏移圓柱體、加入子節點，並將模型匯出為 OBJ。
images:
- /java/cylinders/creating-cylinders-with-offset-top/og-image.png
keywords:
- aspose temporary license
- aspose 3d java
- offset cylinder java
- export obj java
- 3d scene generation
lastmod: 2026-12-23
linktitle: 使用 Aspose 臨時授權在 Java 中建立偏移圓柱體
og_description: 探索 Aspose 臨時授權如何讓您在 Java 中使用 Aspose.3D 建立偏移頂圓柱體、附加子節點，並將場景匯出為 OBJ
  格式以供評估。
og_image_alt: 'Developer guide: Java code to create a cylinder with offset top and
  export OBJ using Aspose.3D'
og_title: 使用 Aspose 臨時授權在 Java 中建立偏移圓柱體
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
title: 使用 Aspose 臨時授權在 Java 中建立偏移圓柱體
url: /zh-hant/java/cylinders/creating-cylinders-with-offset-top/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 使用 Aspose 臨時授權在 Java 中建立偏移圓柱

## 介紹

如果您想在基於 Java 的 3D 場景中 **建立圓柱** 物件，並為其頂部設定自訂偏移，Aspose.3D 能讓這個過程變得簡單。在本教學中，我們將逐步說明從設定場景到將最終模型匯出為 OBJ 檔案的每個步驟，讓您能自信地將偏移頂部的圓柱整合到應用程式中。完成本指南後，您也會了解 **aspose 臨時授權** 如何讓您在未購買完整授權的情況下評估這些功能。

## 快速回答
- **使用的函式庫是什麼？** Aspose.3D for Java  
- **我可以偏移圓柱的頂部嗎？** Yes, via `setOffsetTop`  
- **如何在 Java 中新增子節點？** Call `createChildNode` on the root node  
- **我可以匯出成哪種格式？** Wavefront OBJ (`export obj file`)  
- **測試是否需要授權？** An **aspose temporary license** is available for evaluation  

## 什麼是 Aspose 臨時授權？

Aspose 臨時授權是一種免費評估金鑰，可在有限的時間（通常為 30 天）內解鎖 Aspose.3D for Java 的完整功能，並移除所有評估水印。它可在任何相容 JVM 環境中使用，讓您在開發與測試階段即可產生可投入生產的 3D 檔案，而無需購買正式授權。

## 為何使用 Aspose.3D for Java？

Aspose.3D for Java 提供高階 API，免除操作低階網格資料的需求，支援 **30+** 種匯出格式，且可在任何 JVM 上執行，使跨平台 3D 產生快速且可靠。此函式庫亦內建場景圖層階層結構，讓您專注於幾何形狀而非底層實作。

## 前置條件

在開始之前，請確保您已具備：

- **Java Development Kit (JDK)** – 已安裝相容版本。  
- **Aspose.3D for Java library** – 從官方網站 **[Aspose.3D for Java 下載頁面](https://releases.aspose.com/3d/java/)** 下載最新 JAR。  
- 您慣用的 IDE（Eclipse、IntelliJ IDEA、NetBeans 等）。  

## 匯入套件

以下匯入語句會帶入建立與匯出圓柱所需的核心 Aspose.3D 類別。

Import the essential Aspose.3D classes such as `Scene`, `Cylinder`, `Node`, and `FileFormat` to work with 3‑D objects.  
```java
import com.aspose.threed.Cylinder;
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Vector3;


import java.io.IOException;
```

## 步驟指南

### 步驟 1：建立 Java 3D 場景

`Scene` 是頂層容器，負責保存所有節點、網格、光源與相機於 3‑D 環境中。

`Scene` represents the root container that holds all nodes, meshes, lights, and cameras in a 3‑D environment.  
```java
// ExStart:1
// Create a scene
Scene scene = new Scene();
// ExEnd:1
```

### 步驟 2：以偏移頂部初始化圓柱

`Cylinder` 代表圓柱形網格，提供半徑、高度與偏移等屬性。

`Cylinder` defines a cylindrical mesh with properties for radius, height, and optional top offset.  
```java
// ExStart:2
// Initialize cylinder
Cylinder cylinder1 = new Cylinder(2, 2, 10, 20, 1, false);
// Set OffsetTop
cylinder1.setOffsetTop(new Vector3(5, 3, 0));
// ExEnd:2
```

### 步驟 3：在 Java 中新增子節點 – 附加第一個圓柱

`Node` 是場景圖中的元素，可保存幾何體與變換資訊。

`Node` is an element in the scene graph that can contain geometry and apply transformations such as translation, rotation, or scaling.  
```java
// ExStart:3
// Create ChildNode
scene.getRootNode().createChildNode(cylinder1).getTransform().setTranslation(10, 0, 0);
// ExEnd:3
```

### 步驟 4：初始化第二個圓柱（無偏移）

`Cylinder` 也可以在不設定偏移的情況下實例化，產生標準的直立形狀。

`Cylinder` can also be instantiated without an offset to create a standard straight‑sided shape.  
```java
// ExStart:4
// Initialize second cylinder without customized OffsetTop
Cylinder cylinder2 = new Cylinder(2, 2, 10, 20, 1, false);
// ExEnd:4
```

### 步驟 5：在 Java 中新增子節點 – 附加第二個圓柱

`Node` 再次用於幾何體的分組，實現層級化的場景建構。

`Node` again allows grouping of geometry, enabling hierarchical scene construction.  
```java
// ExStart:5
// Create ChildNode
scene.getRootNode().createChildNode(cylinder2);
// ExEnd:5
```

### 步驟 6：Java 匯出 OBJ – 將場景儲存為 OBJ

`FileFormat` 列舉了支援的匯出格式，如 OBJ、STL 與 FBX。

`FileFormat` enumerates supported export formats such as OBJ, STL, and FBX for saving scenes.  
```java
// ExStart:6
// Save
scene.save("Your Document Directory" + "CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ);
// ExEnd:6
```

## 如何在 Java 中產生 3D 模型並匯出 OBJ

完成場景建構後，呼叫 `scene.save("path/CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ)`。此指令會寫入完整的 Wavefront OBJ 檔案，包含所有幾何、材質定義與變換資料。由於已套用有效的 Aspose 臨時授權，匯出檔案不會帶有評估水印，可直接在下游應用或後續處理中使用。

## 真實案例

- **建築視覺化：** 偏移頂部的圓柱可用於模擬向天花板收斂的柱子。  
- **機械零件：** 建立活塞或齒輪外殼，頂部表面需刻意偏移。  
- **遊戲資產：** 即時產生多樣化的柱形，減少手工製作網格的需求。

## 常見問題與解決方案

| 問題 | 原因 | 解決方案 |
|-------|--------|-----|
| **OBJ 檔案為空** | 場景未正確儲存或路徑錯誤。 | 確認輸出目錄存在且您具有寫入權限。 |
| **偏移未套用** | 使用了較舊的 Aspose.3D 版本。 | 更新至支援 `setOffsetTop` 的最新函式庫。 |
| **子節點未顯示** | 變換未正確套用。 | 在建立子節點後，確保呼叫 `getTransform().setTranslation`。 |

## 常見問答

**Q: Aspose.3D 是否相容於不同的 Java IDE？**  
A: 是的，它可無縫運作於 Eclipse、IntelliJ IDEA、NetBeans 以及其他 IDE。

**Q: 我可以為建立的 3D 物件套用材質貼圖嗎？**  
A: 當然可以！使用 `Material` 類別來指派貼圖與表面屬性。

**Q: Aspose.3D 有哪些授權選項？**  
A: 提供多種授權模式，您可前往 **[Aspose 購買頁面](https://purchase.aspose.com/buy)** 了解詳情。

**Q: 我該如何取得協助或分享使用經驗？**  
A: 加入 **[Aspose.3D 社群論壇](https://forum.aspose.com/c/3d/18)** 取得支援與討論。

**Q: 是否提供測試用的臨時授權？**  
A: 是的，您可於 **[臨時授權申請頁面](https://purchase.aspose.com/temporary-license/)** 取得 **aspose temporary license** 以供評估。

---

**最後更新：** 2026-12-23  
**測試環境：** Aspose.3D for Java 24.12 (latest)  
**作者：** Aspose

---



## 相關教學

- [如何使用 Aspose.3D for Java 建立圓柱模型](/3d/java/cylinders/)
- [如何使用 Aspose.3D for Java 建立圓柱風扇形狀](/3d/java/cylinders/creating-fan-cylinders/)
- [在 Java 中建立子節點並匯出 FBX 使用 Aspose.3D](/3d/java/geometry/build-node-hierarchies/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}