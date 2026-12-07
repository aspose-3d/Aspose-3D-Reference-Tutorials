---
date: 2026-12-06
description: Aspose.3D를 사용하여 Java에서 단위를 정의하고 FBX로 씬을 내보내는 방법을 배웁니다. 이 단계별 가이드에서는 애플리케이션
  이름 설정, 측정 단위 지정, 3D 씬 정보 가져오기를 보여줍니다.
images:
- /java/3d-scenes-and-models/get-scene-information/og-image.png
keywords:
- how to define units
- add custom metadata
- export scene to fbx
- how to export fbx
- export ascii fbx
lastmod: 2026-12-06
linktitle: Java에서 FBX 저장 및 3D 씬 정보 가져오는 방법
og_description: Aspose.3D와 함께 Java에서 단위를 정의하고 FBX로 씬을 내보내는 방법을 배웁니다. 이 가이드는 애플리케이션
  이름 설정, 측정 단위 지정, 그리고 몇 단계만에 3D 씬 정보를 가져오는 방법을 다룹니다.
og_image_alt: Guide showing how to define units and export a 3D scene to FBX using
  Aspose.3D Java
og_title: Java에서 단위를 정의하고 FBX로 씬을 내보내는 방법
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
title: Java에서 단위를 정의하고 FBX로 씬을 내보내는 방법
url: /ko/java/3d-scenes-and-models/get-scene-information/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java에서 단위 정의 및 장면을 FBX로 내보내는 방법

## 소개

3D 장면에서 유용한 메타데이터를 추출하면서 **단위 정의 방법**과 **FBX로 장면 내보내기**에 대한 명확하고 실전적인 가이드를 찾고 계시다면, 바로 여기가 맞습니다. 이 튜토리얼에서는 **Aspose.3D for Java** 라이브러리를 사용해 장면 생성, **응용 프로그램 이름 설정**, **측정 단위 정의**, 그리고 최종적으로 **장면을 FBX로 내보내기**까지 모든 단계를 단계별로 안내합니다. 끝까지 따라오시면 다운스트림 파이프라인에 필요한 자산 정보를 담은 사용 가능한 FBX 파일을 얻을 수 있습니다.

## 빠른 답변
- **주요 목표는 무엇인가요?** 사용자 정의 자산 정보를 포함한 장면을 FBX로 내보내는 것입니다.  
- **사용된 라이브러리는?** Aspose.3D for Java.  
- **라이선스가 필요한가요?** 개발에는 무료 체험판으로 충분하지만, 프로덕션에서는 상업용 라이선스가 필요합니다.  
- **측정 단위를 변경할 수 있나요?** 예 – `setUnitName` 및 `setUnitScaleFactor`를 사용합니다.  
- **출력은 어디에 저장되나요?** `scene.save(...)`에 지정한 경로에 저장됩니다.  

## 사전 요구 사항

시작하기 전에 다음을 준비하세요:

- 핵심 Java 문법에 대한 탄탄한 이해.  
- **Aspose.3D for Java**를 다운로드하여 프로젝트에 추가 (공식 [Aspose 3D 다운로드 페이지](https://releases.aspose.com/3d/java/)에서 받을 수 있습니다).  
- 선호하는 Java IDE(IntelliJ IDEA, Eclipse, NetBeans 등)를 올바르게 설정.

## 패키지 가져오기

Java 소스 파일에서 장면 처리 및 파일 형식 지원을 제공하는 Aspose.3D 클래스를 가져옵니다.

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
```

> **Pro tip:** 불필요한 종속성을 피하고 컴파일 시간을 개선하기 위해 import 목록을 최소화하세요.

## 3D 장면의 단위를 정의하는 방법은?

`AssetInfo`는 단위, 응용 프로그램 이름, 사용자 정의 데이터와 같은 장면 수준 메타데이터를 보관하는 객체입니다. `scene.getAssetInfo().setUnitName("yourUnit")`와 `scene.getAssetInfo().setUnitScaleFactor(value)`를 호출하여 단위를 정의합니다. 이는 Aspose.3D에 모든 기하학 정점의 실제 스케일을 알려주어 다운스트림 애플리케이션이 모델을 올바르게 해석하도록 합니다.

`AssetInfo` 객체는 단위 이름과 스케일 팩터를 저장하며, 장면 메타데이터 컨테이너의 일부입니다.

## FBX 파일을 저장하는 과정은?

장면을 FBX 파일로 저장하려면 `Scene`을 생성하고 원하는 자산 메타데이터를 설정한 뒤 측정 단위를 정의하고 `scene.save(path, FileFormat.FBX7500ASCII)`를 호출합니다. 이 과정은 기하학, 재질 및 메타데이터를 ASCII FBX에 기록하여 다운스트림 도구가 검사하거나 가져올 수 있게 합니다.

### 단계 1: 3D 장면 초기화

`Scene` 클래스는 기하학, 조명, 카메라 및 메타데이터를 포함한 전체 3D 장면을 나타내는 Aspose.3D의 최상위 컨테이너입니다. 먼저 빈 `Scene` 객체를 생성합니다. 이것이 모든 기하학, 조명, 카메라 및 자산 메타데이터의 컨테이너가 됩니다.

```java
// ExStart:AddAssetInformationToScene
Scene scene = new Scene();
```

### Java에서 응용 프로그램 이름 설정 방법

`AssetInfo` 객체는 장면에 대한 응용 프로그램 이름, 공급업체 및 버전과 같은 메타데이터를 저장합니다. 사용자 정의 메타데이터를 추가하면 다운스트림 도구가 파일 출처를 식별하는 데 도움이 됩니다. 파일을 저장하기 전에 `AssetInfo` 객체를 사용해 **응용 프로그램 이름**(및 공급업체)을 설정하세요.

```java
scene.getAssetInfo().setApplicationName("Egypt");
scene.getAssetInfo().setApplicationVendor("Manualdesk");
```

> **Why this matters:** 많은 파이프라인이 원본 응용 프로그램을 기준으로 자산을 필터링하거나 태그를 붙이므로, 이 단계는 대규모 프로젝트에서 필수적입니다.

### 단계 3: 측정 단위 정의

단위 시스템은 장면의 실제 스케일을 결정합니다; Aspose.3D는 미터를 기준으로 단위 이름과 스케일 팩터를 지정할 수 있게 합니다. 이 예시에서는 고대 이집트 단위인 “pole”(폴)과 사용자 정의 스케일 팩터를 사용합니다.

```java
scene.getAssetInfo().setUnitName("pole");
scene.getAssetInfo().setUnitScaleFactor(0.6);
```

> **Tip:** `unitScaleFactor`를 모델의 실제 크기에 맞게 조정하세요; 1.0은 선택한 단위와 1:1 매핑을 의미합니다.

### 단계 4: 장면을 FBX로 내보내기

이제 자산 정보가 첨부되었으므로, 장면을 FBX 파일로 **내보냅니다**. `FileFormat.FBX7500ASCII` 옵션은 사람이 읽을 수 있는 ASCII FBX를 생성하여 디버깅에 유용합니다.

```java
String MyDir = "Your Document Directory";
MyDir = MyDir + "InformationToScene.fbx";
scene.save(MyDir, FileFormat.FBX7500ASCII);
System.out.println("\nAsset information added successfully to Scene.\nFile saved at " + MyDir);
// ExEnd:AddAssetInformationToScene
```

> **Remember:** `"Your Document Directory"`를 절대 경로나 프로젝트 작업 디렉터리에 대한 상대 경로로 교체하세요.

## Aspose.3D로 장면을 FBX로 내보내는 이유는?

Aspose.3D는 **50개 이상의 입력 및 출력 포맷**을 지원하며 전체 파일을 메모리에 로드하지 않고도 수백 페이지에 달하는 장면을 처리할 수 있어, 무거운 3D 저작 애플리케이션 없이도 내보낸 파일(메타데이터, 단위, 기하학)을 완전히 제어할 수 있습니다. 이를 통해 자동 자산 생성, 배치 처리 및 서버‑사이드 변환이 빠르고 신뢰성 있게 이루어집니다.

## 일반적인 사용 사례

- **게임 자산 파이프라인** – 버전 추적을 위해 제작자 정보를 FBX 파일에 직접 삽입합니다.  
- **건축 시각화** – 렌더링 엔진으로 가져올 때 스케일 오류를 방지하기 위해 프로젝트별 단위를 저장합니다.  
- **자동 보고** – 다운스트림 분석 도구가 읽을 수 있는 메타데이터와 함께 실시간으로 FBX 파일을 생성합니다.  
- **클라우드 기반 3D 서비스** – GUI 없이 프로그래밍 방식으로 장면을 생성하고 내보내며, SaaS 플랫폼에 최적입니다.

## 문제 해결 및 팁

| Issue | Solution |
|-------|----------|
| **저장 후 파일을 찾을 수 없음** | `MyDir`이 존재하는 폴더를 가리키고 애플리케이션에 쓰기 권한이 있는지 확인하세요. |
| **외부 뷰어에서 단위가 잘못 표시됨** | `unitScaleFactor`를 다시 확인하세요; 일부 뷰어는 기본 단위로 미터를 기대합니다. |
| **자산 메타데이터 누락** | 저장하기 **전**에 `scene.getAssetInfo()`를 호출했는지 확인하세요; `save()` 후에 변경한 내용은 저장되지 않습니다. |
| **대형 장면에서 성능 병목** | 메모리 사용량을 줄이려면 저장 전에 `scene.optimize()`를 사용하세요. |
| **ASCII FBX 파일이 너무 큼** | `FileFormat.FBX7500`을 사용해 바이너리 FBX로 전환하세요(FAQ 참고). |

## 자주 묻는 질문

**Q: 출력 포맷을 바이너리 FBX로 변경하려면 어떻게 하나요?**  
A: `scene.save(...)` 호출 시 `FileFormat.FBX7500ASCII`를 `FileFormat.FBX7500`으로 교체합니다.

**Q: 기본 자산 필드 외에 사용자 정의 메타데이터를 추가할 수 있나요?**  
A: 예, `scene.getUserData().add("Key", "Value")`를 사용해 추가 키‑값 쌍을 삽입합니다.

**Q: Aspose.3D가 OBJ나 GLTF와 같은 다른 내보내기 포맷을 지원하나요?**  
A: 지원합니다. 필요에 따라 `FileFormat` 열거형을 `OBJ` 또는 `GLTF2`로 변경하면 됩니다.

**Q: 필요한 Java 버전은?**  
A: Aspose.3D for Java는 Java 8 이상을 지원합니다.

**Q: 기존 FBX를 로드하고 자산 정보를 수정한 뒤 다시 저장할 수 있나요?**  
A: 물론 가능합니다. `new Scene("input.fbx")`로 파일을 로드하고 `scene.getAssetInfo()`를 수정한 뒤 저장하면 됩니다.

---

**마지막 업데이트:** 2026-12-06  
**테스트 환경:** Aspose.3D for Java 24.11  
**작성자:** Aspose

## 관련 튜토리얼

- [Reduce 3D File Size – Compress Scenes with Aspose.3D for Java](/3d/java/3d-scenes-and-models/compress-3d-scenes/)
- [How to set vector3 color java: Change Diffuse Color and Manage 3D Properties in Java Scenes using Aspose.3D](/3d/java/3d-scenes-and-models/managing-3d-properties-scenes/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}