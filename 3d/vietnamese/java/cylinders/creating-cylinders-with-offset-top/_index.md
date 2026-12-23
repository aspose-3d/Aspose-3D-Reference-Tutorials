---
date: 2026-12-23
description: Tìm hiểu cách sử dụng giấy phép tạm thời của Aspose để tạo các hình trụ
  offset 3D trong Java, thêm các nút con và xuất mô hình dưới dạng OBJ.
images:
- /java/cylinders/creating-cylinders-with-offset-top/og-image.png
keywords:
- aspose temporary license
- aspose 3d java
- offset cylinder java
- export obj java
- 3d scene generation
lastmod: 2026-12-23
linktitle: Tạo các hình trụ offset trong Java với giấy phép tạm thời của Aspose
og_description: Khám phá cách giấy phép tạm thời của Aspose cho phép bạn tạo các hình
  trụ offset‑top trong Java với Aspose.3D, gắn các nút con và xuất scene sang định
  dạng OBJ để đánh giá.
og_image_alt: 'Developer guide: Java code to create a cylinder with offset top and
  export OBJ using Aspose.3D'
og_title: Tạo các hình trụ offset trong Java với giấy phép tạm thời của Aspose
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
title: Tạo các hình trụ offset trong Java với giấy phép tạm thời của Aspose
url: /vi/java/cylinders/creating-cylinders-with-offset-top/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Tạo các hình trụ offset trong Java với giấy phép tạm thời của Aspose

## Giới thiệu

Nếu bạn muốn **tạo hình trụ** với phần trên được offset tùy chỉnh trong một cảnh 3D dựa trên Java, Aspose.3D làm cho quá trình này trở nên đơn giản. Trong hướng dẫn này, chúng tôi sẽ đi qua từng bước—từ việc thiết lập cảnh cho đến xuất mô hình cuối cùng dưới dạng tệp OBJ—để bạn có thể tích hợp các hình trụ có phần trên offset vào ứng dụng của mình một cách tự tin. Khi kết thúc, bạn cũng sẽ hiểu cách **giấy phép tạm thời của Aspose** cho phép bạn đánh giá các tính năng này mà không cần mua bản đầy đủ.

## Câu trả lời nhanh
- **Thư viện nào được sử dụng?** Aspose.3D cho Java  
- **Tôi có thể offset phần trên của hình trụ không?** Có, bằng `setOffsetTop`  
- **Làm thế nào để thêm nút con trong Java?** Gọi `createChildNode` trên nút gốc  
- **Tôi có thể xuất sang định dạng nào?** Wavefront OBJ (`export obj file`)  
- **Tôi có cần giấy phép để thử nghiệm không?** Một **giấy phép tạm thời của Aspose** có sẵn để đánh giá  

## Giấy phép tạm thời của Aspose là gì?

Giấy phép tạm thời của Aspose là một khóa đánh giá miễn phí cho phép mở khóa toàn bộ tính năng của Aspose.3D cho Java trong một thời gian giới hạn, thường là 30 ngày, và loại bỏ mọi dấu watermark đánh giá. Nó có thể được sử dụng trên bất kỳ môi trường tương thích JVM nào, cho phép bạn tạo các tệp 3D sẵn sàng sản xuất trong quá trình phát triển và thử nghiệm mà không cần mua giấy phép đầy đủ.

## Tại sao nên sử dụng Aspose.3D cho Java?

Aspose.3D cho Java cung cấp một API cấp cao giúp loại bỏ nhu cầu thao tác dữ liệu lưới cấp thấp, hỗ trợ **hơn 30** định dạng xuất, và chạy trên bất kỳ JVM nào, làm cho việc tạo 3D đa nền tảng trở nên nhanh chóng và đáng tin cậy. Thư viện còn cung cấp các cấu trúc đồ thị cảnh tích hợp sẵn, cho phép bạn tập trung vào hình học thay vì các chi tiết kỹ thuật.

## Yêu cầu trước

- **Bộ công cụ phát triển Java (JDK)** – một phiên bản tương thích đã được cài đặt.  
- **Thư viện Aspose.3D cho Java** – tải JAR mới nhất từ trang chính thức **[Aspose.3D for Java download page](https://releases.aspose.com/3d/java/)**.  
- Một IDE mà bạn lựa chọn (Eclipse, IntelliJ IDEA, NetBeans, v.v.).  

## Nhập gói

Các lệnh import sau đây đưa vào các lớp Aspose.3D cần thiết để tạo và xuất một hình trụ.

Nhập các lớp Aspose.3D thiết yếu như `Scene`, `Cylinder`, `Node`, và `FileFormat` để làm việc với các đối tượng 3‑D.  
```java
import com.aspose.threed.Cylinder;
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Vector3;


import java.io.IOException;
```

## Hướng dẫn từng bước

### Bước 1: Tạo một cảnh 3D Java

`Scene` là container cấp cao nhất chứa tất cả các nút, lưới, đèn và máy ảnh trong môi trường 3‑D.

`Scene` đại diện cho container gốc chứa tất cả các nút, lưới, đèn và máy ảnh trong môi trường 3‑D.  
```java
// ExStart:1
// Create a scene
Scene scene = new Scene();
// ExEnd:1
```

### Bước 2: Khởi tạo hình trụ với offset trên

`Cylinder` đại diện cho một lưới hình trụ và cung cấp các thuộc tính như bán kính, chiều cao và offset.

`Cylinder` định nghĩa một lưới hình trụ với các thuộc tính cho bán kính, chiều cao và offset trên tùy chọn.  
```java
// ExStart:2
// Initialize cylinder
Cylinder cylinder1 = new Cylinder(2, 2, 10, 20, 1, false);
// Set OffsetTop
cylinder1.setOffsetTop(new Vector3(5, 3, 0));
// ExEnd:2
```

### Bước 3: Thêm nút con Java – gắn hình trụ đầu tiên

`Node` là một phần tử trong đồ thị cảnh có thể chứa hình học và các biến đổi.

`Node` là một phần tử trong đồ thị cảnh có thể chứa hình học và áp dụng các biến đổi như dịch chuyển, quay hoặc co giãn.  
```java
// ExStart:3
// Create ChildNode
scene.getRootNode().createChildNode(cylinder1).getTransform().setTranslation(10, 0, 0);
// ExEnd:3
```

### Bước 4: Khởi tạo hình trụ thứ hai (không offset)

`Cylinder` cũng có thể được khởi tạo mà không có offset để tạo một hình dạng tiêu chuẩn có các mặt thẳng.  
```java
// ExStart:4
// Initialize second cylinder without customized OffsetTop
Cylinder cylinder2 = new Cylinder(2, 2, 10, 20, 1, false);
// ExEnd:4
```

### Bước 5: Thêm nút con Java – gắn hình trụ thứ hai

`Node` một lần nữa cho phép nhóm các hình học, cho phép xây dựng cảnh theo cấu trúc phân cấp.  
```java
// ExStart:5
// Create ChildNode
scene.getRootNode().createChildNode(cylinder2);
// ExEnd:5
```

### Bước 6: Xuất OBJ trong Java – lưu cảnh dưới dạng OBJ

`FileFormat` liệt kê các định dạng xuất được hỗ trợ như OBJ, STL và FBX.

`FileFormat` liệt kê các định dạng xuất được hỗ trợ như OBJ, STL và FBX để lưu các cảnh.  
```java
// ExStart:6
// Save
scene.save("Your Document Directory" + "CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ);
// ExEnd:6
```

## Cách tạo mô hình 3D và xuất OBJ trong Java

Sau khi xây dựng cảnh, gọi `scene.save("path/CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ)`. Lệnh này sẽ ghi một tệp Wavefront OBJ hoàn chỉnh bao gồm tất cả hình học, định nghĩa vật liệu và dữ liệu biến đổi. Vì đã áp dụng một giấy phép tạm thời Aspose hợp lệ, tệp xuất ra không chứa watermark đánh giá và có thể được sử dụng trực tiếp trong các ứng dụng downstream hoặc xử lý tiếp theo.

## Các trường hợp sử dụng thực tế

- **Trực quan kiến trúc:** Các hình trụ offset‑top mô phỏng cột có độ thu hẹp lên phía trần.  
- **Bộ phận cơ khí:** Tạo piston hoặc vỏ bánh răng nơi bề mặt trên được dịch chuyển có chủ đích.  
- **Tài sản trò chơi:** Tạo các hình dạng cột đa dạng nhanh chóng, giảm nhu cầu tạo lưới thủ công.

## Các vấn đề thường gặp và giải pháp

| Vấn đề | Nguyên nhân | Giải pháp |
|-------|------------|----------|
| **Tệp OBJ rỗng** | Cảnh không được lưu đúng cách hoặc đường dẫn sai. | Kiểm tra thư mục đầu ra tồn tại và bạn có quyền ghi. |
| **Offset không được áp dụng** | Sử dụng phiên bản Aspose.3D cũ. | Cập nhật lên thư viện mới nhất có hỗ trợ `setOffsetTop`. |
| **Nút con không hiển thị** | Biến đổi không được áp dụng. | Đảm bảo bạn gọi `getTransform().setTranslation` sau khi tạo nút con. |

## Câu hỏi thường gặp

**Q: Aspose.3D có tương thích với các IDE Java khác nhau không?**  
A: Có, nó hoạt động liền mạch với Eclipse, IntelliJ IDEA, NetBeans và các IDE khác.

**Q: Tôi có thể áp dụng texture cho các đối tượng 3D đã tạo không?**  
A: Chắc chắn! Sử dụng lớp `Material` để gán texture và các thuộc tính bề mặt.

**Q: Có các tùy chọn giấy phép cho Aspose.3D không?**  
A: Có nhiều mô hình giấy phép khác nhau; bạn có thể khám phá chúng tại **[Aspose purchase page](https://purchase.aspose.com/buy)**.

**Q: Làm thế nào để tôi nhận được trợ giúp hoặc chia sẻ kinh nghiệm?**  
A: Tham gia **[Aspose.3D community forum](https://forum.aspose.com/c/3d/18)** để được hỗ trợ và thảo luận.

**Q: Có giấy phép tạm thời để thử nghiệm không?**  
A: Có, một **giấy phép tạm thời của Aspose** có thể được lấy để đánh giá tại **[temporary license request page](https://purchase.aspose.com/temporary-license/)**.

---

**Cập nhật lần cuối:** 2026-12-23  
**Kiểm tra với:** Aspose.3D cho Java 24.12 (latest)  
**Tác giả:** Aspose

---



## Các hướng dẫn liên quan

- [Cách tạo mô hình hình trụ với Aspose.3D cho Java](/3d/java/cylinders/)
- [Cách tạo hình dạng quạt hình trụ bằng Aspose.3D cho Java](/3d/java/cylinders/creating-fan-cylinders/)
- [Tạo nút con và xuất FBX trong Java với Aspose.3D](/3d/java/geometry/build-node-hierarchies/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}