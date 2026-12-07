---
date: 2026-12-06
description: Pelajari cara membuat bola 3d dan mengekspor file OBJ menggunakan Aspose.3D,
  perpustakaan Java 3D terkemuka untuk mengonversi model 3D.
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
linktitle: 'Buat bola 3d: Ekspor OBJ dengan Aspose.3D'
og_description: Buat bola 3d dan ekspor sebagai OBJ dengan Aspose.3D. Panduan langkah‑demi‑langkah
  ini menunjukkan cara menambahkan bola, mengatur radiusnya, dan menyimpan model dalam
  format OBJ.
og_image_alt: 'Guide: create 3d sphere and export OBJ using Aspose.3D'
og_title: Cara membuat bola 3d – Ekspor OBJ dengan Aspose.3D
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
title: Cara membuat bola 3d – Ekspor OBJ dengan Aspose.3D
url: /id/java/3d-objects-and-scenes/modify-sphere-radius/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Buat bola 3d dan ekspor ke OBJ

## Pendahuluan

Pada tutorial ini Anda akan belajar cara **create 3d sphere**, menyesuaikan radiusnya, dan kemudian **save 3d as obj** menggunakan pustaka Aspose.3D Java. Kami akan menelusuri setiap baris kode, menjelaskan mengapa setiap langkah penting, dan memberi Anda tips praktis sehingga Anda dapat menyematkan alur kerja ini ke dalam game, alat CAD, atau visualisasi ilmiah dengan percaya diri.

## Jawaban Cepat
- **Apa tujuan utama tutorial ini?** Untuk mendemonstrasikan cara membuat 3d sphere, mengubah ukurannya, dan mengekspor model sebagai OBJ menggunakan Java.
- **Perpustakaan mana yang menyediakan fungsionalitas 3D?** Aspose.3D, tutorial **java 3d library tutorial**.
- **Bagaimana cara mengubah ukuran bola?** Panggil `sphere.setRadius(double)` pada instance `Sphere`.
- **Apakah saya dapat menulis file OBJ langsung dari Java?** Ya—gunakan `scene.save("file.obj", FileFormat.WAVEFRONTOBJ)`.
- **Apakah saya memerlukan lisensi untuk produksi?** Trial gratis cukup untuk pengembangan; lisensi permanen diperlukan untuk penggunaan komersial.

## Apa itu Aspose.3D untuk Java?

Aspose.3D untuk Java adalah **java 3d library** yang komprehensif yang memungkinkan pengembang untuk membuat, mengedit, dan mengonversi file 3D tanpa ketergantungan eksternal. Ini mendukung lebih dari **50 format input dan output**—termasuk OBJ, FBX, STL, dan GLTF—memungkinkan integrasi mulus ke dalam pipeline 3‑D apa pun.

## Mengapa mengonversi 3D ke OBJ?

Mengekspor ke OBJ memberi Anda representasi geometri berbasis teks polos yang didukung secara universal dan dapat dibaca oleh alat 3D apa pun, menjadikannya ideal untuk prototipe cepat, pertukaran aset lintas platform, dan debugging data vertex yang mudah. Karena file OBJ ringan dan dapat dibaca manusia, Anda dapat memeriksa atau memodifikasinya dengan editor teks sederhana bila diperlukan.

## Prasyarat

- Pengetahuan dasar pemrograman Java.  
- Pustaka Aspose.3D terinstal – unduh dari [Aspose.3D for Java documentation](https://reference.aspose.com/3d/java/).  
- JDK 8 atau yang lebih baru terinstal pada mesin pengembangan Anda.

## Impor paket

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Sphere;

import java.io.IOException;
```

## Cara mengubah radius bola di Java?

Anda mengubah radius dengan memanggil metode `setRadius` pada instance `Sphere`, kemudian menyimpan ulang scene; ini memperbarui geometri sebelum ekspor. Operasi ini hanya membutuhkan beberapa baris kode dan bekerja untuk nilai double‑precision apa pun yang Anda berikan.

`Sphere` adalah primitif geometrik yang mewakili sebuah bola dalam Aspose.3D.

Muat objek `Sphere`, panggil `setRadius` dengan nilai yang diinginkan, lalu simpan scene sebagai OBJ—seluruh alur kerja ini dapat dilakukan dalam lima langkah singkat. Pendekatan ini bekerja untuk radius numerik apa pun dan menjamin bahwa OBJ yang diekspor mencerminkan ukuran tepat yang Anda tentukan.

### Langkah 1: Inisialisasi scene

```java
// ExStart:WorkingWithSphereRadius

// initialize a scene
Scene scene = new Scene();
```

**Definition anchor:** Kelas `Scene` adalah kontainer tingkat atas Aspose.3D yang menyimpan geometri, cahaya, dan kamera untuk model 3D. Membuat `Scene` memberi Anda ruang kerja di mana Anda dapat menambahkan dan memanipulasi objek.

Membuat `Scene` memberi Anda kontainer untuk semua geometri, cahaya, dan kamera. Di sinilah kami akan **add sphere to scene** nanti.

### Langkah 2: Inisialisasi bola

```java
// initialize a Sphere
Sphere sphere = new Sphere();
```

**Definition anchor:** Kelas `Sphere` mewakili primitif bola geometrik dengan radius, pusat, dan material yang dapat dikonfigurasi. Secara default, ia dimulai dengan radius 1,0.

Objek `Sphere` dimulai dengan radius default 1,0. Anggaplah ini sebagai kanvas kosong untuk bentuk yang ingin Anda ekspor.

### Langkah 3: Atur radius yang diinginkan

**Definition anchor:** Metode `setRadius(double)` mengatur radius bola dalam satuan yang sama dengan yang digunakan oleh scene.  

```java
// set radius
sphere.setRadius(10);
```

Di sini kami menulis kode gaya **write obj file java** yang mengatur radius tepat. Ganti `10` dengan nilai `double` apa pun yang sesuai dengan kebutuhan desain Anda.

### Langkah 4: Tambahkan bola ke scene

```java
// add sphere to the scene
scene.getRootNode().createChildNode(sphere);
```

Baris ini **adds sphere to scene** dengan membuat node anak di bawah node root. Ini adalah saat geometri menjadi bagian dari grafik scene.

### Langkah 5: Ekspor model sebagai OBJ

```java
// save scene
scene.save("sphere.obj", FileFormat.WAVEFRONTOBJ);
```

**Definition anchor:** Metode `save(String, FileFormat)` menulis seluruh scene ke file dalam format yang ditentukan.  

Metode `save(String, FileFormat)` menulis seluruh scene ke file yang ditentukan menggunakan format yang dipilih, seperti OBJ. Memanggil `scene.save` **exports obj file java**‑style, secara efektif **save scene as obj**. `sphere.obj` yang dihasilkan dapat dibuka di viewer 3D standar mana pun.

## Masalah umum dan solusi

| Issue | Solution |
|-------|----------|
| **Bola muncul terlalu kecil di viewer** | Verifikasi bahwa nilai radius telah diatur dengan benar; ingat bahwa satuan bersifat arbitrer kecuali Anda menerapkan transformasi skala. |
| **OBJ yang diekspor tidak memiliki material** | Aspose.3D menulis hanya geometri; tambahkan material ke bola jika Anda memerlukan tekstur (`sphere.setMaterial(...)`). |
| **Pengecualian lisensi saat runtime** | Pastikan Anda telah memuat file lisensi sementara atau permanen sebelum membuat `Scene`. |

## Pertanyaan yang sering diajukan

**Q: Di mana saya dapat menemukan dokumentasi untuk Aspose.3D untuk Java?**  
A: Anda dapat merujuk ke [Aspose.3D for Java documentation](https://reference.aspose.com/3d/java/) untuk panduan komprehensif.

**Q: Bagaimana cara mengunduh Aspose.3D untuk Java?**  
A: Unduh pustaka dari halaman rilis: [Download Aspose.3D for Java](https://releases.aspose.com/3d/java/).

**Q: Apakah ada trial gratis untuk Aspose.3D untuk Java?**  
A: Ya, jelajahi fitur dengan trial gratis dengan mengunjungi [Aspose.3D Free Trial](https://releases.aspose.com/).

**Q: Di mana saya dapat mendapatkan dukungan untuk Aspose.3D untuk Java?**  
A: Bergabunglah dengan komunitas Aspose di [Aspose.3D Support Forum](https://forum.aspose.com/c/3d/18) untuk bantuan dan diskusi.

**Q: Bagaimana saya dapat memperoleh lisensi sementara untuk Aspose.3D?**  
A: Dapatkan lisensi sementara dengan mengunjungi [Temporary License](https://purchase.aspose.com/temporary-license/).

**Q: Bisakah saya menggunakan kode ini dengan format 3D lain seperti STL?**  
A: Tentu – cukup ubah enum `FileFormat` saat memanggil `scene.save`, misalnya, `FileFormat.STL`.

---

**Terakhir Diperbarui:** 2026-12-06  
**Diuji Dengan:** Aspose.3D for Java 24.11  
**Penulis:** Aspose

## Tutorial terkait

- [Cara Menetapkan Normal pada Objek 3D di Java Menggunakan Aspose.3D Java API](/3d/java/geometry/set-up-normals-on-3d-objects/)
- [Cara Menyematkan Tekstur dalam FBX dengan Java – Menerapkan Material pada Objek 3D menggunakan Aspose.3D](/3d/java/geometry/apply-materials-to-3d-objects/)
- [Cara Mengubah Orientasi Plane dan Mengekspor OBJ di Java](/3d/java/3d-scenes-and-models/change-plane-orientation/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}