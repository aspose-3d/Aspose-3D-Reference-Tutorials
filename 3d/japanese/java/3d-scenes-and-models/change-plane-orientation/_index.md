---
date: 2026-12-29
description: Aspose.3D を使用して、Javaで傾斜した平面を作成し、OBJ ファイルをエクスポートする方法を学びます。このガイドでは、平面の向きを調整し、3D
  モデルを効率的にエクスポートする手順を説明します。
images:
- /java/3d-scenes-and-models/change-plane-orientation/og-image.png
keywords:
- create sloped plane java
- export 3d model obj
- export obj from java
- adjust plane orientation
- Aspose.3D Java
lastmod: 2026-12-29
linktitle: Javaで傾斜した平面を作成し、OBJファイルをエクスポートする方法
og_description: Aspose.3D を使用して、Javaで傾斜した平面を作成し、OBJ をエクスポートする方法を学びます。ステップバイステップのガイドに従って、平面の向きを調整し、3D
  モデルを保存してください。
og_image_alt: 'Tutorial: export OBJ and adjust plane orientation in Java with Aspose.3D'
og_title: Javaで傾斜した平面を作成し、OBJファイルをエクスポートする方法
schemas:
- author: Aspose
  dateModified: '2026-12-29'
  description: Learn how to create a sloped plane in Java and export an OBJ file using
    Aspose.3D. This step‑by‑step guide shows adjusting plane orientation and exporting
    a 3D model OBJ.
  headline: How to create sloped plane in Java and export OBJ file
  type: TechArticle
- description: Learn how to create a sloped plane in Java and export an OBJ file using
    Aspose.3D. This step‑by‑step guide shows adjusting plane orientation and exporting
    a 3D model OBJ.
  name: How to create sloped plane in Java and export OBJ file
  steps:
  - name: set document directory path
    text: Define where the exported OBJ file will be saved. ` Replace `"Your Document
      Directory"` with the absolute path on your machine (e.g., `C:/3DOutputs/`).
  - name: initialize the scene – create 3D scene
    text: Create a fresh `Scene` object that will hold all geometry. `
  - name: initialize the plane – how to modify plane
    text: Instantiate a `Plane` object that we will later orient. `
  - name: set vector – how to set plane up
    text: Define a custom up‑vector for the plane. This is the core of **change plane
      orientation**. The vector `(1, 1, 3)` tilts the plane away from the default
      XY‑plane, giving you a sloped surface you can later **export OBJ**.
  - name: complete the plane orientation and export
    text: After this call, you’ll find `ChangePlaneOrientation.obj` in the directory
      you specified, ready for any **Aspose.3D export OBJ** workflow. Aspose.3D supports
      over 30 output formats—including OBJ, FBX, STL, and more—so you can switch formats
      with a single enum change.
  type: HowTo
- questions:
  - answer: Yes, Aspose.3D provides APIs for Java, .NET, and other platforms, each
      offering the same feature set.
    question: Can I use Aspose.3D for Java with other programming languages?
  - answer: Certainly! You can explore the features of Aspose.3D by accessing the
      free trial [free trial page](https://releases.aspose.com/).
    question: Is a free trial available for Aspose.3D?
  - answer: For any queries or assistance, visit our [support forum](https://forum.aspose.com/c/3d/18).
    question: Where can I find support for Aspose.3D?
  - answer: To purchase Aspose.3D, visit our [buy page](https://purchase.aspose.com/buy).
    question: How can I purchase Aspose.3D?
  - answer: Yes, if you need a temporary license, you can obtain one [temporary license
      page](https://purchase.aspose.com/temporary-license/).
    question: Is there a temporary license option?
  type: FAQPage
second_title: Aspose.3D Java API
tags:
- export obj
- Aspose.3D
- Java 3D
- plane orientation
- 3D modeling
title: Javaで傾斜した平面を作成し、OBJファイルをエクスポートする方法
url: /ja/java/3d-scenes-and-models/change-plane-orientation/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Javaで傾斜面を作成しOBJファイルをエクスポートする方法

## はじめに

このチュートリアルでは、Aspose.3D API を使用して **OBJ のエクスポート方法** と **Java で傾斜面を作成する方法** を学びます。平面の up‑ベクトルを調整することで、**3D シーンの作成** ワークフロー内でオブジェクト配置を細かく制御でき、ゲーム、シミュレーション、建築ビジュアライゼーションなど、正確な位置決めが重要なシーンに最適です。Aspose.3D Java API は Aspose のメインダウンロードページ [Aspose ダウンロードページ](https://releases.aspose.com/) から入手できます。

## クイック回答
- **「OBJ をエクスポートする」とは何ですか？** 3D シーンを Wavefront OBJ 形式に変換することを意味します。OBJ は汎用的にサポートされているメッシュファイル形式です。  
- **なぜ平面の向きを調整するのですか？** 平面の up‑ベクトルを変更すると、シーン内でジオメトリを正確に配置できるようになります。  
- **コード実行にライセンスは必要ですか？** 開発目的なら無料トライアルで動作します。商用利用には商用ライセンスが必要です。  
- **サポートされている Java バージョンは？** Aspose.3D は Java 8 以降で動作します。  
- **他の形式にもエクスポートできますか？** はい、API は FBX、STL など多数の形式もサポートしています。

## 「平面の向き変更」とは？

平面の向き変更とは、平面の up‑ベクトルを調整してデフォルトの XY 平面から傾け、ランプや屋根、カスタムリファレンス平面などの傾斜面を作成できるようにすることです。この操作は **OBJ のエクスポート** 前にジオメトリの配置に直接影響します。

## なぜ平面の向きを変更するのか？

平面の向きを変更すると、カスタム軸に合わせてオブジェクトを配置でき、傾斜面をシミュレートでき、エクスポートされた OBJ メッシュが設計意図どおりになるようにできます。カスタム up‑ベクトルを使用することで配置精度が向上し、開発者のポストエクスポート編集時間を大幅に削減できます。

## 前提条件

開始する前に以下を用意してください：

- Java プログラミングの基本的な理解。  
- Aspose.3D for Java がインストール済み – こちらからダウンロード [Aspose.3D for Java のダウンロード](https://releases.aspose.com/3d/java/)。  
- コーディング用の Java IDE またはビルドツール（例：IntelliJ IDEA、Maven、Gradle）。

## パッケージのインポート

以下のインポートで Aspose.3D のコアクラスにアクセスできます。

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Plane;
import com.aspose.threed.Scene;
import com.aspose.threed.Vector3;

import java.io.IOException;
```

`Plane` クラスは 3D 空間内で位置と向きを設定できる幾何平面を表します。  
`Vector3` クラスは方向や位置に使用される 3 次元ベクトルを定義します。  
`Scene` クラスはモデル内のすべての 3D オブジェクト、ライト、カメラを保持するコンテナです。  
`FileFormat` 列挙型はシーン保存時の出力ファイル形式を指定します。

## 手順ガイド

### 手順 1: ドキュメントディレクトリパスの設定  
エクスポートされた OBJ ファイルの保存先を定義します。

```java
String MyDir = "Your Document Directory";
```

`"Your Document Directory"` をマシン上の絶対パスに置き換えてください（例：`C:/3DOutputs/`）。

### 手順 2: シーンの初期化 – 3D シーンの作成  
すべてのジオメトリを保持する新しい `Scene` オブジェクトを作成します。

```java
Scene scene = new Scene();
```

### 手順 3: 平面の初期化 – 平面をどのように変更するか  
後で向きを設定する `Plane` オブジェクトをインスタンス化します。

```java
Plane plane = new Plane();
```

### 手順 4: ベクトルの設定 – 平面の up ベクトルを設定  
平面用のカスタム up‑ベクトルを定義します。これが **平面の向き変更** の核心です。  
ベクトル `(1, 1, 3)` はデフォルトの XY 平面から平面を傾け、後で **OBJ をエクスポート** できる傾斜面を作ります。

### 手順 5: 平面の向きを完了しエクスポート  

```java
// ExStart:ChangePlaneOrientation
try {
    plane.setUp(new Vector3(1, 1, 3));
    
    scene.getRootNode().createChildNode(plane);
    
    scene.save(MyDir + "ChangePlaneOrientation.obj", FileFormat.WAVEFRONTOBJ);
} catch (IOException e) {
    e.printStackTrace();
}
// ExEnd:ChangePlaneOrientation
```

この呼び出しの後、指定したディレクトリに `ChangePlaneOrientation.obj` が生成され、任意の **Aspose.3D OBJ エクスポート** ワークフローで使用可能になります。Aspose.3D は 30 以上の出力形式（OBJ、FBX、STL など）をサポートしており、列挙型を変更するだけでフォーマットを切り替えられます。

## よくある問題と解決策

| 問題 | 発生理由 | 対策 |
|------|----------|------|
| **ファイルが見つからない** エラーが出る | `MyDir` が存在しない、または書き込み権限がない | 事前にフォルダーを作成するか、適切な権限を持つ絶対パスを使用してください。 |
| ビューアで平面が平坦に見える | ベクトルがデフォルトの up‑ベクトルと同一直線上にある | 非平行なベクトル（例：`(1, 0, 1)`）を選択して傾斜を可視化してください。 |
| OBJ ファイルのテクスチャが欠落している | テクスチャがシーンに追加されていない | エクスポート前にジオメトリにマテリアル/テクスチャを付与してください。 |

## FAQ

**Q: Aspose.3D for Java を他のプログラミング言語でも使用できますか？**  
A: はい、Aspose.3D は Java、.NET、その他のプラットフォーム向けに同等の機能セットを提供しています。

**Q: 無料トライアルは利用可能ですか？**  
A: もちろんです！無料トライアルは [無料トライアルページ](https://releases.aspose.com/) から利用できます。

**Q: Aspose.3D のサポートはどこで受けられますか？**  
A: ご質問や支援が必要な場合は、[サポートフォーラム](https://forum.aspose.com/c/3d/18)をご利用ください。

**Q: Aspose.3D の購入方法は？**  
A: 購入は [購入ページ](https://purchase.aspose.com/buy) から行えます。

**Q: 一時ライセンスはありますか？**  
A: はい、一時ライセンスは [一時ライセンスページ](https://purchase.aspose.com/temporary-license/) から取得可能です。

**Q: OBJ 以外の形式にもエクスポートできますか？**  
A: もちろんです。`Scene.save` メソッドは FBX、STL など複数の形式をサポートしており、`FileFormat` 列挙型を変更するだけで切り替えられます。

## 結論

カスタム up‑ベクトルを設定することで、**Java で傾斜面を作成**し、数行のコードで OBJ ファイルとしてエクスポートできます。この手法により 3D モデルの傾斜が正確に保持され、ゲームエンジン、CAD ツール、Web ビジュアライザーなどの下流パイプラインにすぐに利用できます。

---

**最終更新日:** 2026-12-29  
**テスト環境:** Aspose.3D for Java 24.11  
**作者:** Aspose

## 関連チュートリアル

- [Java で Aspose.3D を使用したクォータニオンによる FBX エクスポート](/3d/java/geometry/transform-3d-nodes-with-quaternions/)
- [Java で Aspose.3D を使用した PLY ファイルのエクスポート方法](/3d/java/point-clouds/ply-export-point-clouds-java/)
- [Java で Aspose.3D を使用した 3D シーンの保存 – 効率的な 3D ファイル変換](/3d/java/load-and-save/save-3d-scenes/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}