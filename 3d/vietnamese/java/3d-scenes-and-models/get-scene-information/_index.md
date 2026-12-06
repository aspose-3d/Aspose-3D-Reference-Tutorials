---
date: 2026-12-06
description: Tìm hiểu cách xác định đơn vị và xuất một cảnh sang FBX trong Java bằng
  Aspose.3D. Hướng dẫn từng bước này chỉ cách thiết lập tên ứng dụng, đơn vị đo lường
  và truy xuất thông tin cảnh 3D.
images:
- /java/3d-scenes-and-models/get-scene-information/og-image.png
keywords:
- how to define units
- add custom metadata
- export scene to fbx
- how to export fbx
- export ascii fbx
lastmod: 2026-12-06
linktitle: Cách lưu FBX và truy xuất thông tin cảnh 3D trong Java
og_description: Tìm hiểu cách xác định đơn vị và xuất một cảnh sang FBX trong Java
  với Aspose.3D. Hướng dẫn bao gồm việc thiết lập tên ứng dụng, đơn vị đo lường và
  truy xuất thông tin cảnh 3D trong một vài bước.
og_image_alt: Guide showing how to define units and export a 3D scene to FBX using
  Aspose.3D Java
og_title: Cách xác định đơn vị và xuất cảnh sang FBX trong Java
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
title: Cách xác định đơn vị và xuất cảnh sang FBX trong Java
url: /vi/java/3d-scenes-and-models/get-scene-information/
weight: 12
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách định nghĩa đơn vị và xuất cảnh sang FBX trong Java

## Giới thiệu

Nếu bạn đang tìm kiếm một hướng dẫn thực tế, rõ ràng về **cách định nghĩa đơn vị** và **xuất một cảnh sang FBX** đồng thời trích xuất siêu dữ liệu hữu ích từ các cảnh 3D của mình, bạn đã đến đúng nơi. Trong tutorial này, chúng ta sẽ đi qua từng bước sử dụng thư viện **Aspose.3D for Java**: từ việc tạo một cảnh, **đặt tên ứng dụng**, **định nghĩa đơn vị đo**, cho đến cuối cùng **xuất cảnh sang FBX**. Khi hoàn thành, bạn sẽ có một tệp FBX sẵn sàng sử dụng, chứa thông tin tài sản cần thiết cho các pipeline downstream.

## Câu trả lời nhanh
- **Mục tiêu chính là gì?** Xuất một cảnh sang FBX chứa thông tin tài sản tùy chỉnh.  
- **Thư viện nào được sử dụng?** Aspose.3D for Java.  
- **Tôi có cần giấy phép không?** Bản dùng thử miễn phí đủ cho phát triển; giấy phép thương mại cần thiết cho môi trường sản xuất.  
- **Tôi có thể thay đổi đơn vị đo không?** Có – sử dụng `setUnitName` và `setUnitScaleFactor`.  
- **Đầu ra được lưu ở đâu?** Vào đường dẫn bạn chỉ định trong `scene.save(...)`.  

## Yêu cầu trước

Trước khi bắt đầu, hãy chắc chắn rằng bạn có:

- Hiểu vững các cú pháp cơ bản của Java.  
- **Aspose.3D for Java** đã tải về và được thêm vào dự án của bạn (bạn có thể lấy từ trang [Aspose 3D download page](https://releases.aspose.com/3d/java/)).  
- IDE Java yêu thích của bạn (IntelliJ IDEA, Eclipse, NetBeans, v.v.) được cấu hình đúng.

## Nhập gói

Trong file nguồn Java của bạn, nhập các lớp Aspose.3D cung cấp khả năng xử lý cảnh và hỗ trợ định dạng tệp.

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
```

> **Mẹo chuyên nghiệp:** Giữ danh sách import tối thiểu để tránh các phụ thuộc không cần thiết và cải thiện thời gian biên dịch.

## Cách định nghĩa đơn vị cho một cảnh 3D?

`AssetInfo` là đối tượng lưu trữ siêu dữ liệu cấp cảnh như đơn vị, tên ứng dụng và dữ liệu người dùng tùy chỉnh. Bạn định nghĩa đơn vị bằng cách gọi `scene.getAssetInfo().setUnitName("yourUnit")` và `scene.getAssetInfo().setUnitScaleFactor(value)`. Điều này cho Aspose.3D biết tỉ lệ thực tế của mỗi đỉnh hình học, đảm bảo các ứng dụng downstream diễn giải mô hình một cách chính xác.

Đối tượng `AssetInfo` lưu tên đơn vị và hệ số tỉ lệ, và nó là một phần của container siêu dữ liệu của cảnh.

## Quá trình lưu tệp FBX là gì?

Để lưu một cảnh dưới dạng tệp FBX, bạn tạo một `Scene`, đặt bất kỳ siêu dữ liệu tài sản nào mong muốn, định nghĩa đơn vị đo, và sau đó gọi `scene.save(path, FileFormat.FBX7500ASCII)`. Trình tự này ghi geometry, materials và siêu dữ liệu vào một tệp ASCII FBX có thể được kiểm tra hoặc nhập bởi các công cụ downstream.

### Bước 1: khởi tạo một cảnh 3D

Lớp `Scene` là container cấp cao nhất của Aspose.3D, đại diện cho toàn bộ một cảnh 3D, bao gồm geometry, lights, cameras và metadata. Đầu tiên, tạo một đối tượng `Scene` trống. Đây sẽ là container cho tất cả geometry, lights, cameras và siêu dữ liệu tài sản.

```java
// ExStart:AddAssetInformationToScene
Scene scene = new Scene();
```

### Cách đặt tên ứng dụng trong Java

Đối tượng `AssetInfo` lưu siêu dữ liệu như tên ứng dụng, nhà cung cấp và phiên bản cho cảnh. Thêm siêu dữ liệu tùy chỉnh giúp các công cụ downstream xác định nguồn gốc của tệp. Sử dụng đối tượng `AssetInfo` để **đặt tên ứng dụng** (và nhà cung cấp) trước khi lưu tệp.

```java
scene.getAssetInfo().setApplicationName("Egypt");
scene.getAssetInfo().setApplicationVendor("Manualdesk");
```

> **Tại sao điều này quan trọng:** Nhiều pipeline lọc hoặc gắn thẻ tài sản dựa trên ứng dụng gốc, khiến bước này trở nên thiết yếu cho các dự án lớn.

### Bước 3: định nghĩa đơn vị đo

Hệ thống đơn vị xác định tỉ lệ thực tế của cảnh; Aspose.3D cho phép bạn chỉ định tên đơn vị và hệ số tỉ lệ so với mét. Trong ví dụ này, chúng ta sử dụng một đơn vị Ai Cập cổ gọi là “pole” với hệ số tỉ lệ tùy chỉnh.

```java
scene.getAssetInfo().setUnitName("pole");
scene.getAssetInfo().setUnitScaleFactor(0.6);
```

> **Mẹo:** Điều chỉnh `unitScaleFactor` để phù hợp với kích thước thực tế của mô hình; 1.0 đại diện cho tỉ lệ 1‑đối‑1 với đơn vị đã chọn.

### Bước 4: xuất cảnh sang FBX

Bây giờ thông tin tài sản đã được đính kèm, chúng ta lưu cảnh dưới dạng tệp FBX. Tùy chọn `FileFormat.FBX7500ASCII` tạo ra một tệp ASCII FBX có thể đọc được bởi con người, rất hữu ích cho việc gỡ lỗi.

```java
String MyDir = "Your Document Directory";
MyDir = MyDir + "InformationToScene.fbx";
scene.save(MyDir, FileFormat.FBX7500ASCII);
System.out.println("\nAsset information added successfully to Scene.\nFile saved at " + MyDir);
// ExEnd:AddAssetInformationToScene
```

> **Nhớ:** Thay thế `"Your Document Directory"` bằng một đường dẫn tuyệt đối hoặc một đường dẫn tương đối so với thư mục làm việc của dự án.

## Tại sao xuất cảnh sang FBX với Aspose.3D?

Aspose.3D hỗ trợ **hơn 50 định dạng nhập và xuất** và có thể xử lý các cảnh hàng trăm trang mà không cần tải toàn bộ tệp vào bộ nhớ, cho bạn kiểm soát hoàn toàn đối với tệp xuất—siêu dữ liệu, đơn vị và geometry—mà không cần một ứng dụng tạo 3D nặng. Điều này làm cho việc tạo tài sản tự động, xử lý hàng loạt và chuyển đổi phía server nhanh chóng và đáng tin cậy.

## Các trường hợp sử dụng phổ biến

- **Đường ống tài sản trò chơi** – nhúng thông tin người tạo trực tiếp trong tệp FBX để theo dõi phiên bản.  
- **Trực quan kiến trúc** – lưu trữ đơn vị riêng của dự án để tránh lỗi tỷ lệ khi nhập vào engine render.  
- **Báo cáo tự động** – tạo tệp FBX ngay lập tức với siêu dữ liệu mà các công cụ phân tích downstream có thể đọc.  
- **Dịch vụ 3D dựa trên đám mây** – tạo và xuất cảnh một cách lập trình mà không cần giao diện GUI, phù hợp cho nền tảng SaaS.

## Khắc phục sự cố & mẹo

| Vấn đề | Giải pháp |
|-------|----------|
| **Tệp không tìm thấy sau khi lưu** | Xác minh rằng `MyDir` trỏ tới một thư mục tồn tại và ứng dụng của bạn có quyền ghi. |
| **Đơn vị hiển thị không đúng trong trình xem bên ngoài** | Kiểm tra lại `unitScaleFactor`; một số trình xem mong đợi mét làm đơn vị cơ bản. |
| **Siêu dữ liệu tài sản thiếu** | Đảm bảo bạn gọi `scene.getAssetInfo()` **trước** khi lưu; các thay đổi sau `save()` sẽ không được lưu. |
| **Nút thắt hiệu năng trên cảnh lớn** | Sử dụng `scene.optimize()` trước khi lưu để giảm sử dụng bộ nhớ. |
| **ASCII FBX quá lớn** | Chuyển sang FBX nhị phân bằng cách dùng `FileFormat.FBX7500` (xem FAQ). |

## Câu hỏi thường gặp

**Q: Làm thế nào để thay đổi định dạng đầu ra thành FBX nhị phân?**  
A: Thay thế `FileFormat.FBX7500ASCII` bằng `FileFormat.FBX7500` khi gọi `scene.save(...)`.

**Q: Tôi có thể thêm siêu dữ liệu người dùng tùy chỉnh ngoài các trường tài sản tích hợp không?**  
A: Có, sử dụng `scene.getUserData().add("Key", "Value")` để nhúng các cặp key‑value bổ sung.

**Q: Aspose.3D có hỗ trợ các định dạng xuất khác như OBJ hoặc GLTF không?**  
A: Có. Chỉ cần thay đổi enum `FileFormat` thành `OBJ` hoặc `GLTF2` tùy nhu cầu.

**Q: Yêu cầu phiên bản Java nào?**  
A: Aspose.3D for Java hỗ trợ Java 8 trở lên.

**Q: Có thể tải một FBX hiện có, chỉnh sửa thông tin tài sản và lưu lại không?**  
A: Hoàn toàn có thể. Tải tệp bằng `new Scene("input.fbx")`, chỉnh sửa `scene.getAssetInfo()`, sau đó lưu.

---

**Last Updated:** 2026-12-06  
**Tested With:** Aspose.3D for Java 24.11  
**Author:** Aspose

## Các hướng dẫn liên quan

- [Reduce 3D File Size – Compress Scenes with Aspose.3D for Java](/3d/java/3d-scenes-and-models/compress-3d-scenes/)
- [How to set vector3 color java: Change Diffuse Color and Manage 3D Properties in Java Scenes using Aspose.3D](/3d/java/3d-scenes-and-models/managing-3d-properties-scenes/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}