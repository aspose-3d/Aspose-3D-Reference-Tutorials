---
date: 2026-12-23
description: Aspose の一時ライセンスを使用して Java で 3D オフセットシリンダーを生成し、子ノードを追加し、モデルを OBJ としてエクスポートする方法を学びます。
images:
- /java/cylinders/creating-cylinders-with-offset-top/og-image.png
keywords:
- aspose temporary license
- aspose 3d java
- offset cylinder java
- export obj java
- 3d scene generation
lastmod: 2026-12-23
linktitle: Aspose の一時ライセンスを使用して Java でオフセットシリンダーを作成する
og_description: Aspose の一時ライセンスを使用すると、Aspose.3D で Java のオフセットトップシリンダーを作成し、子ノードを添付し、シーンを
  OBJ 形式でエクスポートして評価できます。
og_image_alt: 'Developer guide: Java code to create a cylinder with offset top and
  export OBJ using Aspose.3D'
og_title: Aspose の一時ライセンスを使用して Java でオフセットシリンダーを作成する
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
title: Aspose の一時ライセンスを使用して Java でオフセットシリンダーを作成する
url: /ja/java/cylinders/creating-cylinders-with-offset-top/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# JavaでAspose一時ライセンスを使用してオフセットシリンダーを作成する

## はじめに

Javaベースの3Dシーンでカスタムオフセットトップを持つ **create cylinder** オブジェクトを作成したい場合、Aspose.3D はプロセスをシンプルにします。このチュートリアルでは、シーンの設定から最終モデルをOBJファイルとしてエクスポートするまでのすべての手順を順に解説し、オフセットトップシリンダーを自信を持ってアプリケーションに組み込めるようにします。ガイドの最後までに、**aspose temporary license** を使用すれば、フル購入なしでこれらの機能を評価できることも理解できるでしょう。

## クイック回答
- **使用されているライブラリは？** Aspose.3D for Java  
- **シリンダーのトップをオフセットできますか？** はい、`setOffsetTop` を使用します  
- **Javaで子ノードを追加するには？** ルートノードで `createChildNode` を呼び出します  
- **どのフォーマットにエクスポートできますか？** Wavefront OBJ（`export obj file`）  
- **テストにライセンスは必要ですか？** 評価用に **aspose temporary license** が利用可能です  

## Aspose一時ライセンスとは？

Aspose一時ライセンスは、Aspose.3D for Java の全機能を一定期間（通常は30日）解放し、評価用の透かしをすべて除去する無料の評価キーです。JVM互換環境であればどこでも使用でき、フルライセンスを購入せずに開発・テスト中に本番品質の3Dファイルを生成できます。

## なぜ Aspose.3D for Java を使用するのか？

Aspose.3D for Java は、低レベルのメッシュデータ操作を不要にするハイレベルAPIを提供し、**30+** のエクスポートフォーマットをサポートし、任意のJVM上で動作するため、クロスプラットフォームの3D生成が高速かつ信頼性があります。また、組み込みのシーングラフ階層を備えているため、配管処理ではなくジオメトリに集中できます。

## 前提条件

- **Java Development Kit (JDK)** – 互換バージョンがインストールされていること。  
- **Aspose.3D for Java library** – 公式サイトの **[Aspose.3D for Java ダウンロードページ](https://releases.aspose.com/3d/java/)** から最新の JAR をダウンロードしてください。  
- お好みのIDE（Eclipse、IntelliJ IDEA、NetBeansなど）。  

## パッケージのインポート

以下のインポートは、シリンダーの作成とエクスポートに必要な Aspose.3D の基本クラスを取り込みます。

`Scene`、`Cylinder`、`Node`、`FileFormat` など、3Dオブジェクトを扱うための必須 Aspose.3D クラスをインポートします。  
```java
import com.aspose.threed.Cylinder;
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Vector3;


import java.io.IOException;
```

## ステップバイステップガイド

### ステップ 1: Java 3D シーンの作成

`Scene` は、3D環境内のすべてのノード、メッシュ、ライト、カメラを保持するトップレベルのコンテナです。

`Scene` は、すべてのノード、メッシュ、ライト、カメラを保持するルートコンテナを表します。  
```java
// ExStart:1
// Create a scene
Scene scene = new Scene();
// ExEnd:1
```

### ステップ 2: オフセットトップ付きシリンダーの初期化

`Cylinder` は円柱メッシュを表し、半径、高さ、オフセットなどのプロパティを提供します。

`Cylinder` は、半径、高さ、オプションのトップオフセットを持つ円柱メッシュを定義します。  
```java
// ExStart:2
// Initialize cylinder
Cylinder cylinder1 = new Cylinder(2, 2, 10, 20, 1, false);
// Set OffsetTop
cylinder1.setOffsetTop(new Vector3(5, 3, 0));
// ExEnd:2
```

### ステップ 3: 子ノードの追加（Java） – 最初のシリンダーをアタッチ

`Node` はジオメトリと変換を保持できるシーングラフの要素です。

`Node` はジオメトリを含み、平行移動、回転、スケーリングなどの変換を適用できるシーングラフの要素です。  
```java
// ExStart:3
// Create ChildNode
scene.getRootNode().createChildNode(cylinder1).getTransform().setTranslation(10, 0, 0);
// ExEnd:3
```

### ステップ 4: 2番目のシリンダーの初期化（オフセットなし）

`Cylinder` はオフセットなしでもインスタンス化でき、標準的な直線側形状を作成します。  
```java
// ExStart:4
// Initialize second cylinder without customized OffsetTop
Cylinder cylinder2 = new Cylinder(2, 2, 10, 20, 1, false);
// ExEnd:4
```

### ステップ 5: 子ノードの追加（Java） – 2番目のシリンダーをアタッチ

`Node` は再びジオメトリのグルーピングを可能にし、階層的なシーン構築を実現します。  
```java
// ExStart:5
// Create ChildNode
scene.getRootNode().createChildNode(cylinder2);
// ExEnd:5
```

### ステップ 6: JavaでOBJをエクスポート – シーンをOBJとして保存

`FileFormat` は、OBJ、STL、FBX などのサポートされているエクスポートフォーマットを列挙します。  
```java
// ExStart:6
// Save
scene.save("Your Document Directory" + "CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ);
// ExEnd:6
```

## Javaで3Dモデルを生成しOBJにエクスポートする方法

シーンを構築したら、`scene.save("path/CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ)` を呼び出します。このコマンドは、すべてのジオメトリ、マテリアル定義、変換データを含む完全なWavefront OBJファイルを書き出します。有効な Aspose 一時ライセンスが適用されているため、エクスポートされたファイルには評価用の透かしがなく、下流のアプリケーションやさらなる処理で直接使用できます。

## 実際のユースケース

- **建築ビジュアライゼーション:** オフセットトップシリンダーは、天井に向かって細くなる柱をモデル化します。  
- **機械部品:** トップ面が意図的にシフトされたピストンやギアハウジングを作成します。  
- **ゲームアセット:** その場で多様な柱形状を生成し、手作りメッシュの必要性を減らします。  

## よくある問題と解決策

| 問題 | 原因 | 対策 |
|-------|--------|-----|
| **OBJ ファイルが空です** | シーンが正しく保存されていない、またはパスが間違っています。 | 出力ディレクトリが存在し、書き込み権限があることを確認してください。 |
| **オフセットが適用されていません** | 古い Aspose.3D バージョンを使用しています。 | `setOffsetTop` がサポートされている最新のライブラリに更新してください。 |
| **子ノードが表示されません** | 変換が適用されていません。 | 子ノード作成後に `getTransform().setTranslation` を呼び出すことを確認してください。 |

## よくある質問

**Q: Aspose.3D はさまざまな Java IDE と互換性がありますか？**  
A: はい、Eclipse、IntelliJ IDEA、NetBeans などの IDE でもシームレスに動作します。

**Q: 作成した 3D オブジェクトにテクスチャを適用できますか？**  
A: もちろんです！`Material` クラスを使用してテクスチャや表面プロパティを割り当てます。

**Q: Aspose.3D のライセンス形態はありますか？**  
A: さまざまなライセンスモデルが用意されており、**[Aspose 購入ページ](https://purchase.aspose.com/buy)** で確認できます。

**Q: サポートや情報共有はどこでできますか？**  
A: **[Aspose.3D コミュニティフォーラム](https://forum.aspose.com/c/3d/18)** に参加して支援や議論が行えます。

**Q: テスト用の一時ライセンスは入手できますか？**  
A: はい、評価用に **aspose temporary license** を取得でき、**[一時ライセンス申請ページ](https://purchase.aspose.com/temporary-license/)** から申し込めます。

---

**最終更新日:** 2026-12-23  
**テスト環境:** Aspose.3D for Java 24.12 (latest)  
**作者:** Aspose

---

## 関連チュートリアル

- [Aspose.3D for Java でシリンダーモデルを作成する方法](/3d/java/cylinders/)
- [Aspose.3D for Java を使用してシリンダーファン形状を作成する方法](/3d/java/cylinders/creating-fan-cylinders/)
- [Aspose.3D で子ノードを作成し Java で FBX をエクスポートする方法](/3d/java/geometry/build-node-hierarchies/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}