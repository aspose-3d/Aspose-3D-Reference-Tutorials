---
date: 2026-12-23
description: Pelajari cara menggunakan Aspose temporary license untuk menghasilkan
  silinder offset 3D di Java, menambahkan node anak, dan mengekspor model sebagai
  OBJ.
images:
- /java/cylinders/creating-cylinders-with-offset-top/og-image.png
keywords:
- aspose temporary license
- aspose 3d java
- offset cylinder java
- export obj java
- 3d scene generation
lastmod: 2026-12-23
linktitle: Buat silinder offset di Java dengan Aspose temporary license
og_description: Temukan bagaimana Aspose temporary license memungkinkan Anda membuat
  silinder offset‑top di Java dengan Aspose.3D, melampirkan node anak, dan mengekspor
  adegan ke format OBJ untuk evaluasi.
og_image_alt: 'Developer guide: Java code to create a cylinder with offset top and
  export OBJ using Aspose.3D'
og_title: Buat silinder offset di Java dengan Aspose temporary license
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
title: Buat silinder offset di Java dengan Aspose temporary license
url: /id/java/cylinders/creating-cylinders-with-offset-top/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Buat silinder offset di Java dengan lisensi sementara Aspose

## Pendahuluan

Jika Anda ingin **create cylinder** objek dengan offset atas khusus dalam adegan 3D berbasis Java, Aspose.3D membuat prosesnya sederhana. Dalam tutorial ini kami akan membahas setiap langkah—dari menyiapkan adegan hingga mengekspor model akhir sebagai file OBJ—sehingga Anda dapat mengintegrasikan silinder dengan offset‑atas ke dalam aplikasi Anda dengan percaya diri. Pada akhir panduan Anda juga akan memahami bagaimana **aspose temporary license** memungkinkan Anda mengevaluasi fitur-fitur ini tanpa harus membeli lisensi penuh.

## Jawaban Cepat
- **Apa perpustakaan yang digunakan?** Aspose.3D for Java  
- **Apakah saya dapat mengoffset atas silinder?** Ya, melalui `setOffsetTop`  
- **Bagaimana cara menambahkan node anak di Java?** Panggil `createChildNode` pada node akar  
- **Format apa yang dapat saya ekspor?** Wavefront OBJ (`export obj file`)  
- **Apakah saya memerlukan lisensi untuk pengujian?** **aspose temporary license** tersedia untuk evaluasi  

## Apa itu lisensi sementara Aspose?

Lisensi sementara Aspose adalah kunci evaluasi gratis yang membuka seluruh set fitur Aspose.3D for Java untuk periode terbatas, biasanya 30 hari, dan menghapus semua watermark evaluasi. Lisensi ini dapat digunakan pada lingkungan yang kompatibel dengan JVM, memungkinkan Anda menghasilkan file 3D siap produksi selama pengembangan dan pengujian tanpa membeli lisensi penuh.

## Mengapa menggunakan Aspose.3D untuk Java?

Aspose.3D untuk Java menyediakan API tingkat tinggi yang menghilangkan kebutuhan memanipulasi data mesh tingkat rendah, mendukung **30+** format ekspor, dan berjalan pada JVM apa pun, menjadikan pembuatan 3D lintas‑platform cepat dan andal. Perpustakaan ini juga menawarkan hierarki scene‑graph bawaan, sehingga Anda dapat fokus pada geometri daripada detail teknis.

## Prasyarat

Sebelum kita mulai, pastikan Anda memiliki:

- **Java Development Kit (JDK)** – versi yang kompatibel terpasang.  
- **Aspose.3D for Java library** – unduh JAR terbaru dari situs resmi **[halaman unduhan Aspose.3D untuk Java](https://releases.aspose.com/3d/java/)**.  
- IDE pilihan Anda (Eclipse, IntelliJ IDEA, NetBeans, dll.).  

## Impor paket

Impor kelas Aspose.3D penting seperti `Scene`, `Cylinder`, `Node`, dan `FileFormat` untuk bekerja dengan objek 3‑D.  
```java
import com.aspose.threed.Cylinder;
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Vector3;


import java.io.IOException;
```

## Panduan langkah demi langkah

### Langkah 1: Buat adegan 3D Java

`Scene` adalah kontainer tingkat atas yang menampung semua node, mesh, cahaya, dan kamera dalam lingkungan 3‑D.

`Scene` mewakili kontainer akar yang menampung semua node, mesh, cahaya, dan kamera dalam lingkungan 3‑D.  
```java
// ExStart:1
// Create a scene
Scene scene = new Scene();
// ExEnd:1
```

### Langkah 2: Inisialisasi silinder dengan offset atas

`Cylinder` mewakili mesh silindris dan menyediakan properti seperti radius, tinggi, dan offset.

`Cylinder` mendefinisikan mesh silindris dengan properti untuk radius, tinggi, dan offset atas opsional.  
```java
// ExStart:2
// Initialize cylinder
Cylinder cylinder1 = new Cylinder(2, 2, 10, 20, 1, false);
// Set OffsetTop
cylinder1.setOffsetTop(new Vector3(5, 3, 0));
// ExEnd:2
```

### Langkah 3: Tambahkan node anak Java – lampirkan silinder pertama

`Node` adalah elemen dalam scene graph yang dapat menampung geometri dan transformasi.

`Node` adalah elemen dalam scene graph yang dapat berisi geometri dan menerapkan transformasi seperti translasi, rotasi, atau skala.  
```java
// ExStart:3
// Create ChildNode
scene.getRootNode().createChildNode(cylinder1).getTransform().setTranslation(10, 0, 0);
// ExEnd:3
```

### Langkah 4: Inisialisasi silinder kedua (tanpa offset)

`Cylinder` juga dapat diinstansiasi tanpa offset untuk membuat bentuk lurus standar.

`Cylinder` juga dapat diinstansiasi tanpa offset untuk membuat bentuk lurus standar.  
```java
// ExStart:4
// Initialize second cylinder without customized OffsetTop
Cylinder cylinder2 = new Cylinder(2, 2, 10, 20, 1, false);
// ExEnd:4
```

### Langkah 5: Tambahkan node anak Java – lampirkan silinder kedua

`Node` kembali memungkinkan pengelompokan geometri, memungkinkan konstruksi adegan hierarkis.

`Node` kembali memungkinkan pengelompokan geometri, memungkinkan konstruksi adegan hierarkis.  
```java
// ExStart:5
// Create ChildNode
scene.getRootNode().createChildNode(cylinder2);
// ExEnd:5
```

### Langkah 6: Ekspor OBJ di Java – simpan adegan sebagai OBJ

`FileFormat` mencantumkan format ekspor yang didukung seperti OBJ, STL, dan FBX.

`FileFormat` mencantumkan format ekspor yang didukung seperti OBJ, STL, dan FBX untuk menyimpan adegan.  
```java
// ExStart:6
// Save
scene.save("Your Document Directory" + "CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ);
// ExEnd:6
```

## Cara menghasilkan model 3d dan mengekspor OBJ di Java

Setelah membangun adegan, panggil `scene.save("path/CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ)`. Perintah ini menulis file Wavefront OBJ lengkap yang mencakup semua geometri, definisi material, dan data transformasi. Karena lisensi sementara Aspose yang valid telah diterapkan, file yang diekspor tidak mengandung watermark evaluasi dan dapat langsung digunakan dalam aplikasi downstream atau pemrosesan lebih lanjut.

## Kasus penggunaan dunia nyata

- **Visualisasi arsitektur:** Silinder dengan offset‑atas memodelkan kolom yang mengecil menuju langit-langit.  
- **Komponen mekanik:** Buat piston atau rumah roda gigi di mana permukaan atas sengaja digeser.  
- **Aset game:** Hasilkan bentuk pilar beragam secara dinamis, mengurangi kebutuhan mesh buatan tangan.

## Masalah umum dan solusi

| Masalah | Alasan | Solusi |
|-------|--------|-----|
| **File OBJ kosong** | Adegan tidak disimpan dengan benar atau path salah. | Pastikan direktori output ada dan Anda memiliki izin menulis. |
| **Offset tidak diterapkan** | Menggunakan versi Aspose.3D yang lebih lama. | Perbarui ke perpustakaan terbaru yang mendukung `setOffsetTop`. |
| **Node anak tidak terlihat** | Transformasi tidak diterapkan. | Pastikan Anda memanggil `getTransform().setTranslation` setelah membuat node anak. |

## Pertanyaan yang sering diajukan

**Q: Apakah Aspose.3D kompatibel dengan berbagai IDE Java?**  
A: Ya, ia bekerja mulus dengan Eclipse, IntelliJ IDEA, NetBeans, dan IDE lainnya.

**Q: Bisakah saya menerapkan tekstur pada objek 3D yang dibuat?**  
A: Tentu saja! Gunakan kelas `Material` untuk menetapkan tekstur dan properti permukaan.

**Q: Apakah ada opsi lisensi untuk Aspose.3D?**  
A: Berbagai model lisensi tersedia; Anda dapat menjelajahinya di **[halaman pembelian Aspose](https://purchase.aspose.com/buy)**.

**Q: Bagaimana cara mendapatkan bantuan atau berbagi pengalaman?**  
A: Bergabunglah dengan **[forum komunitas Aspose.3D](https://forum.aspose.com/c/3d/18)** untuk dukungan dan diskusi.

**Q: Apakah lisensi sementara tersedia untuk pengujian?**  
A: Ya, **aspose temporary license** dapat diperoleh untuk evaluasi di **[halaman permintaan lisensi sementara](https://purchase.aspose.com/temporary-license/)**.

**Terakhir diperbarui:** 2026-12-23  
**Diuji dengan:** Aspose.3D for Java 24.12 (terbaru)  
**Penulis:** Aspose

## Tutorial terkait

- [Cara Membuat Model Silinder dengan Aspose.3D untuk Java](/3d/java/cylinders/)
- [Cara membuat bentuk kipas silinder menggunakan Aspose.3D untuk Java](/3d/java/cylinders/creating-fan-cylinders/)
- [Buat Node Anak dan Ekspor FBX di Java dengan Aspose.3D](/3d/java/geometry/build-node-hierarchies/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}