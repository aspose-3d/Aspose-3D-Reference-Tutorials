---
date: 2026-12-06
description: 主要なJava 3DライブラリであるAspose.3Dを使用して、3D球体を作成し、OBJファイルにエクスポートする方法を学びます。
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
linktitle: '3D球体を作成: Aspose.3DでOBJをエクスポート'
og_description: Aspose.3Dを使用して3D球体を作成し、OBJとしてエクスポートします。このステップバイステップガイドでは、球体の追加、半径の設定、OBJ形式でのモデル保存方法を示します。
og_image_alt: 'Guide: create 3d sphere and export OBJ using Aspose.3D'
og_title: 3D球体の作成方法 – Aspose.3DでOBJをエクスポート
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
title: 3D球体の作成方法 – Aspose.3DでOBJをエクスポート
url: /ja/java/3d-objects-and-scenes/modify-sphere-radius/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 3D 球体を作成し OBJ にエクスポートする

## はじめに

このチュートリアルでは、Aspose.3D Java ライブラリを使用して **3D 球体を作成**し、半径を調整し、**3D を OBJ として保存**する方法を学びます。コードの各行を順に解説し、各ステップの重要性を説明し、実践的なヒントを提供しますので、このワークフローをゲーム、CAD ツール、または科学的可視化に自信を持って組み込むことができます。

## クイック回答
- **このチュートリアルの主な目的は何ですか？** Java を使用して 3D 球体を作成し、サイズを変更し、モデルを OBJ としてエクスポートする方法を示すことです。  
- **どのライブラリが 3D 機能を提供しますか？** Aspose.3D、フル機能の **java 3d ライブラリチュートリアル** です。  
- **球体のサイズはどうやって変更しますか？** `Sphere` インスタンスで `sphere.setRadius(double)` を呼び出します。  
- **Java から直接 OBJ ファイルを書き出すことはできますか？** はい—`scene.save("file.obj", FileFormat.WAVEFRONTOBJ)` を使用します。  
- **本番環境でライセンスが必要ですか？** 開発には無料トライアルで問題ありませんが、商用利用には永続ライセンスが必要です。

## Aspose.3D for Java とは？

Aspose.3D for Java は、開発者が外部依存関係なしに 3D ファイルを作成、編集、変換できる包括的な **java 3d ライブラリ** です。OBJ、FBX、STL、GLTF などを含む **50 以上の入力および出力フォーマット** をサポートし、あらゆる 3D パイプラインへのシームレスな統合を可能にします。

## なぜ 3D を OBJ に変換するのか？

OBJ にエクスポートすると、あらゆる 3D ツールで読み取れる汎用的なプレーンテキスト形式のジオメトリ表現が得られ、迅速なプロトタイピング、クロスプラットフォームのアセット交換、頂点データのデバッグが容易になります。OBJ ファイルは軽量で人間が読めるため、必要に応じてシンプルなテキストエディタで内容を確認・修正できます。

## 前提条件

- 基本的な Java プログラミングの知識。  
- Aspose.3D ライブラリがインストール済み – [Aspose.3D for Java ドキュメント](https://reference.aspose.com/3d/java/) からダウンロードしてください。  
- 開発マシンに JDK 8 以降がインストールされていること。

## パッケージのインポート

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Sphere;

import java.io.IOException;
```

## 球体の半径を Java で変更する方法？

`Sphere` インスタンスで `setRadius` メソッドを呼び出し、シーンを再保存することで半径を変更します。これによりエクスポート前にジオメトリが更新されます。この操作は数行のコードで済み、任意の倍精度の値に対応します。  

`Sphere` は Aspose.3D における球体を表すジオメトリプリミティブです。  

`Sphere` オブジェクトをロードし、目的の値で `setRadius` を呼び出し、シーンを OBJ として保存します—この一連の作業は 5 つの簡潔なステップで実行できます。この方法は任意の数値半径に対応し、エクスポートされた OBJ が指定した正確なサイズを反映することを保証します。

### ステップ 1: シーンの初期化

```java
// ExStart:WorkingWithSphereRadius

// initialize a scene
Scene scene = new Scene();
```

**Definition anchor:** `Scene` クラスは Aspose.3D のトップレベルコンテナで、3D モデルのジオメトリ、ライト、カメラを保持します。`Scene` を作成すると、オブジェクトを追加・操作できる作業領域が得られます。  

`Scene` を作成すると、すべてのジオメトリ、ライト、カメラのコンテナが得られます。ここに後で **球体をシーンに追加** します。

### ステップ 2: 球体の初期化

```java
// initialize a Sphere
Sphere sphere = new Sphere();
```

**Definition anchor:** `Sphere` クラスは、半径、中心、マテリアルを設定可能なジオメトリ球体プリミティブを表します。デフォルトでは半径 1.0 で開始します。  

`Sphere` オブジェクトはデフォルトで半径 1.0 から始まります。エクスポートしたい形状の空白のキャンバスと考えてください。

### ステップ 3: 目的の半径を設定

**Definition anchor:** `setRadius(double)` メソッドは、シーンで使用されている単位と同じ単位で球体の半径を設定します。  

```java
// set radius
sphere.setRadius(10);
```

ここでは、正確な半径を設定する **obj ファイル Java スタイル** のコードを書きます。`10` を、設計要件に合う任意の `double` 値に置き換えてください。

### ステップ 4: 球体をシーンに追加

```java
// add sphere to the scene
scene.getRootNode().createChildNode(sphere);
```

この行は、ルートノードの下に子ノードを作成して **球体をシーンに追加** します。ジオメトリがシーングラフの一部になる瞬間です。

### ステップ 5: モデルを OBJ としてエクスポート

```java
// save scene
scene.save("sphere.obj", FileFormat.WAVEFRONTOBJ);
```

**Definition anchor:** `save(String, FileFormat)` メソッドは、シーン全体を指定された形式のファイルに書き込みます。  

`save(String, FileFormat)` メソッドは、選択した形式（例: OBJ）でシーン全体を指定されたファイルに書き込みます。`scene.save` を呼び出すことで **obj ファイル Java スタイル** がエクスポートされ、実質的に **シーンを obj として保存** します。生成された `sphere.obj` は任意の標準 3D ビューアで開くことができます。

## 一般的な問題と解決策

| 問題 | 解決策 |
|------|--------|
| ビューアで球体が小さく表示される | 半径の値が正しく設定されているか確認してください。スケーリング変換を適用しない限り、単位は任意であることを忘れないでください。 |
| エクスポートされた OBJ にマテリアルがない | Aspose.3D はジオメトリのみを書き出します。テクスチャが必要な場合は球体にマテリアルを追加してください（`sphere.setMaterial(...)`）。 |
| 実行時にライセンス例外が発生 | `Scene` を作成する前に、一時ライセンスまたは永続ライセンスファイルがロードされていることを確認してください。 |

## よくある質問

**Q: Aspose.3D for Java のドキュメントはどこで見つけられますか？**  
A: 包括的なガイダンスは [Aspose.3D for Java ドキュメント](https://reference.aspose.com/3d/java/) を参照してください。

**Q: Aspose.3D for Java をダウンロードする方法は？**  
A: リリースページからライブラリをダウンロードしてください: [Download Aspose.3D for Java](https://releases.aspose.com/3d/java/)。

**Q: Aspose.3D for Java の無料トライアルはありますか？**  
A: はい、[Aspose.3D Free Trial](https://releases.aspose.com/) にアクセスして無料トライアルで機能を試せます。

**Q: Aspose.3D for Java のサポートはどこで受けられますか？**  
A: サポートや議論は [Aspose.3D Support Forum](https://forum.aspose.com/c/3d/18) の Aspose コミュニティに参加してください。

**Q: Aspose.3D の一時ライセンスはどう取得できますか？**  
A: [Temporary License](https://purchase.aspose.com/temporary-license/) にアクセスして一時ライセンスを取得してください。

**Q: このコードを STL など他の 3D フォーマットで使用できますか？**  
A: もちろんです。`scene.save` 呼び出し時に `FileFormat` 列挙型を変更すれば、例えば `FileFormat.STL` のように他のフォーマットでも使用できます。

**最終更新日:** 2026-12-06  
**テスト環境:** Aspose.3D for Java 24.11  
**作者:** Aspose

## 関連チュートリアル

- [Java で Aspose.3D Java API を使用して 3D オブジェクトに法線を設定する方法](/3d/java/geometry/set-up-normals-on-3d-objects/)
- [Java で FBX にテクスチャを埋め込む方法 – Aspose.3D を使用して 3D オブジェクトにマテリアルを適用する](/3d/java/geometry/apply-materials-to-3d-objects/)
- [Java で平面の向きを変更し OBJ にエクスポートする方法](/3d/java/3d-scenes-and-models/change-plane-orientation/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}