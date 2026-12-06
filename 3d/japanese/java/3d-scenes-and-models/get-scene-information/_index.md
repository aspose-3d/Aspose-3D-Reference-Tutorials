---
date: 2026-12-06
description: Aspose.3D を使用して、Javaで単位を定義し、シーンをFBXにエクスポートする方法を学びます。このステップバイステップガイドでは、application
  name の設定、measurement units の設定、そして 3D scene information の取得方法を示します。
images:
- /java/3d-scenes-and-models/get-scene-information/og-image.png
keywords:
- how to define units
- add custom metadata
- export scene to fbx
- how to export fbx
- export ascii fbx
lastmod: 2026-12-06
linktitle: JavaでFBXを保存し、3D Scene Info を取得する方法
og_description: Aspose.3D を使用して、Javaで単位を定義し、シーンをFBXにエクスポートする方法を学びます。このガイドでは、application
  name の設定、measurement units の設定、そして数ステップで 3D scene info の取得方法をカバーしています。
og_image_alt: Guide showing how to define units and export a 3D scene to FBX using
  Aspose.3D Java
og_title: Javaで単位を定義し、シーンをFBXにエクスポートする方法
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
title: Javaで単位を定義し、シーンをFBXにエクスポートする方法
url: /ja/java/3d-scenes-and-models/get-scene-information/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Javaでユニットを定義しシーンをFBXにエクスポートする方法

## はじめに

明確で実践的な **ユニットの定義方法** と **シーンをFBXにエクスポートする方法** を学び、3Dシーンから有用なメタデータを抽出したい方へ、最適なガイドです。このチュートリアルでは **Aspose.3D for Java** ライブラリを使用して、シーンの作成、**アプリケーション名の設定**、**測定単位の定義**、そして最終的に **シーンをFBXにエクスポート** するまでの手順をすべて解説します。最後には、下流パイプラインで必要となる資産情報を保持した、すぐに使用できるFBXファイルが手に入ります。

## クイック回答

- **主な目的は何ですか？** カスタム資産情報を含むシーンをFBXにエクスポートすることです。  
- **使用されているライブラリはどれですか？** Aspose.3D for Java。  
- **ライセンスは必要ですか？** 開発には無料トライアルで動作しますが、本番環境では商用ライセンスが必要です。  
- **測定単位を変更できますか？** はい – `setUnitName` と `setUnitScaleFactor` を使用します。  
- **出力はどこに保存されますか？** `scene.save(...)` で指定したパスに保存されます。  

## 前提条件

開始する前に、以下を用意してください。

- Javaの基本構文に関する確固たる理解。  
- **Aspose.3D for Java** をダウンロードしプロジェクトに追加（公式の [Aspose 3D ダウンロードページ](https://releases.aspose.com/3d/java/) から取得可能）。  
- 好みのJava IDE（IntelliJ IDEA、Eclipse、NetBeans など）を適切に設定。  

## パッケージのインポート

Java ソースファイルで、シーン処理とファイル形式サポートを提供する Aspose.3D クラスをインポートします。

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
```

> **Pro tip:** 不要な依存関係を避け、コンパイル時間を短縮するためにインポートリストは最小限に保ちましょう。

## 3Dシーンのユニットを定義する方法

`AssetInfo` はシーンレベルのメタデータ（ユニット、アプリケーション名、カスタムユーザーデータなど）を保持するオブジェクトです。`scene.getAssetInfo().setUnitName("yourUnit")` と `scene.getAssetInfo().setUnitScaleFactor(value)` を呼び出すことでユニットを定義します。これにより Aspose.3D は各ジオメトリ頂点の実世界スケールを認識し、下流アプリケーションがモデルを正しく解釈できるようになります。

`AssetInfo` オブジェクトはユニット名とスケールファクターを格納し、シーンのメタデータコンテナの一部となります。

## FBXファイルを保存する手順は何ですか？

シーンを FBX ファイルとして保存するには、`Scene` を作成し、必要な資産メタデータを設定、測定単位を定義した後、`scene.save(path, FileFormat.FBX7500ASCII)` を呼び出します。この手順によりジオメトリ、マテリアル、メタデータが ASCII FBX に書き込まれ、下流ツールで検査またはインポート可能になります。

### 手順 1: 3Dシーンの初期化

`Scene` クラスは Aspose.3D のトップレベルコンテナで、ジオメトリ、ライト、カメラ、メタデータを含む全体シーンを表します。まず空の `Scene` オブジェクトを作成します。これがすべてのジオメトリ、ライト、カメラ、資産メタデータのコンテナになります。

```java
// ExStart:AddAssetInformationToScene
Scene scene = new Scene();
```

### Javaでアプリケーション名を設定する方法

`AssetInfo` オブジェクトはシーンのアプリケーション名、ベンダー、バージョンなどのメタデータを保持します。カスタムメタデータを追加することで、下流ツールがファイルの出所を特定しやすくなります。ファイルを保存する前に、`AssetInfo` オブジェクトを使用して **アプリケーション名**（およびベンダー）を **設定** してください。

```java
scene.getAssetInfo().setApplicationName("Egypt");
scene.getAssetInfo().setApplicationVendor("Manualdesk");
```

> **Why this matters:** 多くのパイプラインは元となるアプリケーションに基づいて資産をフィルタリングまたはタグ付けするため、このステップは大規模プロジェクトで不可欠です。

### 手順 3: 測定単位を定義する

単位系はシーンの実世界スケールを決定します。Aspose.3D では単位名とメートルに対するスケールファクターを指定できます。この例では古代エジプトの単位「pole」をカスタムスケールファクターと共に使用しています。

```java
scene.getAssetInfo().setUnitName("pole");
scene.getAssetInfo().setUnitScaleFactor(0.6);
```

> **Tip:** `unitScaleFactor` を調整してモデルの実世界サイズに合わせてください。1.0 は選択した単位との 1 対 1 のマッピングを表します。

### 手順 4: シーンをFBXにエクスポートする

資産情報が添付されたら、シーンを FBX ファイルとして保存します。`FileFormat.FBX7500ASCII` オプションは人間が読める ASCII FBX を生成し、デバッグに便利です。

```java
String MyDir = "Your Document Directory";
MyDir = MyDir + "InformationToScene.fbx";
scene.save(MyDir, FileFormat.FBX7500ASCII);
System.out.println("\nAsset information added successfully to Scene.\nFile saved at " + MyDir);
// ExEnd:AddAssetInformationToScene
```

> **Remember:** `"Your Document Directory"` を絶対パスまたはプロジェクトの作業ディレクトリに対する相対パスに置き換えてください。

## なぜAspose.3DでシーンをFBXにエクスポートするのか？

Aspose.3D は **50 以上の入力・出力フォーマット** をサポートし、ファイル全体をメモリに読み込むことなく数百ページ規模のシーンを処理できます。これにより、メタデータ、単位、ジオメトリを完全に制御しながら、重厚な 3D オーサリングアプリケーションを必要とせずにエクスポートが可能です。自動資産生成、バッチ処理、サーバーサイド変換が高速かつ信頼性の高いものになります。

## 一般的な使用例

- **ゲーム資産パイプライン** – バージョン管理のために作成者情報をFBXファイルに直接埋め込む。  
- **建築ビジュアライゼーション** – プロジェクト固有の単位を保存し、レンダリングエンジンへのインポート時のスケーリングエラーを防止。  
- **自動レポート** – メタデータを含むFBXファイルをリアルタイムで生成し、下流の分析ツールが読み取れるようにする。  
- **クラウドベースの3Dサービス** – GUIなしでプログラム的にシーンを作成・エクスポートでき、SaaSプラットフォームに最適。  

## トラブルシューティングとヒント

| Issue | Solution |
|-------|----------|
| **File not found after save** | `MyDir` が既存のフォルダーを指しているか、アプリケーションに書き込み権限があるかを確認してください。 |
| **Units appear incorrect in external viewer** | `unitScaleFactor` を再確認してください。一部のビューアはメートルを基準単位として期待します。 |
| **Asset metadata missing** | `scene.save(...)` の **前に** `scene.getAssetInfo()` を呼び出していることを確認してください。`save()` 後の変更は永続化されません。 |
| **Performance bottleneck on large scenes** | 保存前に `scene.optimize()` を使用してメモリ使用量を削減してください。 |
| **ASCII FBX is too large** | `FileFormat.FBX7500` を使用してバイナリ FBX に切り替えてください（FAQ 参照）。 |

## よくある質問

**Q: 出力形式をバイナリ FBX に変更するにはどうすればよいですか？**  
A: `scene.save(...)` を呼び出す際に `FileFormat.FBX7500ASCII` を `FileFormat.FBX7500` に置き換えてください。

**Q: 組み込みの資産フィールド以外にカスタムユーザー定義メタデータを追加できますか？**  
A: はい、`scene.getUserData().add("Key", "Value")` を使用して追加のキー‑バリュー ペアを埋め込めます。

**Q: Aspose.3D は OBJ や GLTF など他のエクスポート形式もサポートしていますか？**  
A: サポートしています。必要に応じて `FileFormat` 列挙体を `OBJ` または `GLTF2` に変更してください。

**Q: 必要な Java のバージョンは何ですか？**  
A: Aspose.3D for Java は Java 8 以降をサポートしています。

**Q: 既存の FBX をロードし、資産情報を変更して再保存することは可能ですか？**  
A: 可能です。`new Scene("input.fbx")` でファイルをロードし、`scene.getAssetInfo()` を変更してから保存してください。

---

**Last Updated:** 2026-12-06  
**Tested With:** Aspose.3D for Java 24.11  
**Author:** Aspose

## 関連チュートリアル

- [3Dファイルサイズの削減 – Aspose.3D for Javaでシーンを圧縮](/3d/java/3d-scenes-and-models/compress-3d-scenes/)
- [vector3カラー設定 Java: Diffuseカラーの変更とAspose.3Dを使用したJavaシーンの3Dプロパティ管理](/3d/java/3d-scenes-and-models/managing-3d-properties-scenes/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}