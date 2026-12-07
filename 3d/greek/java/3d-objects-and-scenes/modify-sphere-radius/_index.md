---
date: 2026-12-06
description: Μάθετε πώς να δημιουργήσετε σφαίρα 3δ και να εξάγετε αρχείο OBJ χρησιμοποιώντας
  το Aspose.3D, τη κορυφαία βιβλιοθήκη Java 3D για μετατροπή 3D μοντέλων.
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
linktitle: 'Δημιουργήστε σφαίρα 3δ: Εξαγωγή OBJ με Aspose.3D'
og_description: Δημιουργήστε σφαίρα 3δ και εξάγετε την ως OBJ με Aspose.3D. Αυτός
  ο οδηγός βήμα‑βήμα δείχνει πώς να προσθέσετε μια σφαίρα, να ορίσετε την ακτίνα της
  και να αποθηκεύσετε το μοντέλο σε μορφή OBJ.
og_image_alt: 'Guide: create 3d sphere and export OBJ using Aspose.3D'
og_title: Πώς να δημιουργήσετε σφαίρα 3δ – Εξαγωγή OBJ με Aspose.3D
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
title: Πώς να δημιουργήσετε σφαίρα 3δ – Εξαγωγή OBJ με Aspose.3D
url: /el/java/3d-objects-and-scenes/modify-sphere-radius/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Δημιουργία 3d σφαίρας και εξαγωγή σε OBJ

## Εισαγωγή

Σε αυτό το σεμινάριο θα μάθετε πώς να **create 3d sphere**, να προσαρμόσετε την ακτίνα του και στη συνέχεια να **save 3d as obj** χρησιμοποιώντας τη βιβλιοθήκη Aspose.3D Java. Θα περάσουμε από κάθε γραμμή κώδικα, θα εξηγήσουμε γιατί κάθε βήμα είναι σημαντικό και θα σας δώσουμε πρακτικές συμβουλές ώστε να ενσωματώσετε αυτή τη ροή εργασίας σε παιχνίδια, εργαλεία CAD ή επιστημονικές απεικονίσεις με σιγουριά.

## Γρήγορες Απαντήσεις
- **Ποιος είναι ο κύριος στόχος αυτού του σεμιναρίου;** Για να δείξει πώς να δημιουργήσετε 3d sphere, να τροποποιήσετε το μέγεθός του και να εξάγετε το μοντέλο ως OBJ χρησιμοποιώντας Java.  
- **Ποια βιβλιοθήκη παρέχει τη λειτουργικότητα 3D;** Aspose.3D, a full‑featured **java 3d library tutorial**.  
- **Πώς αλλάζω το μέγεθος της σφαίρας;** Call `sphere.setRadius(double)` on the `Sphere` instance.  
- **Μπορώ να γράψω το αρχείο OBJ απευθείας από τη Java;** Yes—use `scene.save("file.obj", FileFormat.WAVEFRONTOBJ)`.  
- **Χρειάζομαι άδεια για παραγωγή;** Μια δωρεάν δοκιμή είναι επαρκής για ανάπτυξη· απαιτείται μόνιμη άδεια για εμπορική χρήση.

## Τι είναι το Aspose.3D για Java;

Το Aspose.3D for Java είναι μια ολοκληρωμένη **java 3d library** που επιτρέπει στους προγραμματιστές να δημιουργούν, να επεξεργάζονται και να μετατρέπουν αρχεία 3D χωρίς εξωτερικές εξαρτήσεις. Υποστηρίζει περισσότερα από **50 input and output formats**—συμπεριλαμβανομένων των OBJ, FBX, STL και GLTF—επιτρέποντας αδιάλειπτη ενσωμάτωση σε οποιοδήποτε pipeline 3‑D.

## Γιατί να μετατρέψετε το 3D σε OBJ;

Η εξαγωγή σε OBJ σας παρέχει μια καθολικά υποστηριζόμενη, κειμενική αναπαράσταση της γεωμετρίας που μπορεί να διαβαστεί από οποιοδήποτε εργαλείο 3D, καθιστώντας την ιδανική για γρήγορη πρωτοτυποποίηση, ανταλλαγή πόρων μεταξύ πλατφορμών και εύκολη αποσφαλμάτωση δεδομένων κορυφών. Επειδή τα αρχεία OBJ είναι ελαφριά και αναγνώσιμα από άνθρωπο, μπορείτε να τα ελέγξετε ή να τα τροποποιήσετε με έναν απλό επεξεργαστή κειμένου όταν χρειάζεται.

## Προαπαιτούμενα

- Βασικές γνώσεις προγραμματισμού Java.  
- Εγκατεστημένη βιβλιοθήκη Aspose.3D – κατεβάστε την από την [Aspose.3D for Java documentation](https://reference.aspose.com/3d/java/).  
- JDK 8 ή νεότερο εγκατεστημένο στο μηχάνημά σας.

## Εισαγωγή πακέτων

```java
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Sphere;

import java.io.IOException;
```

## Πώς να τροποποιήσετε την ακτίνα της σφαίρας σε Java;

Τροποποιείτε την ακτίνα καλώντας τη μέθοδο `setRadius` σε ένα αντικείμενο `Sphere`, στη συνέχεια αποθηκεύετε ξανά τη σκηνή· αυτό ενημερώνει τη γεωμετρία πριν την εξαγωγή. Η λειτουργία απαιτεί μόνο λίγες γραμμές κώδικα και λειτουργεί για οποιαδήποτε τιμή διπλής ακρίβειας παρέχετε.

`Sphere` είναι ένα γεωμετρικό πρωτότυπο που αντιπροσωπεύει μια σφαίρα στο Aspose.3D.

Φορτώστε το αντικείμενο `Sphere`, καλέστε `setRadius` με την επιθυμητή τιμή και στη συνέχεια αποθηκεύστε τη σκηνή ως OBJ—όλη αυτή η ροή εργασίας μπορεί να εκτελεστεί σε πέντε σύντομα βήματα. Η προσέγγιση λειτουργεί για οποιαδήποτε αριθμητική ακτίνα και εγγυάται ότι το εξαγόμενο OBJ αντικατοπτρίζει το ακριβές μέγεθος που καθορίζετε.

### Βήμα 1: Αρχικοποίηση σκηνής

```java
// ExStart:WorkingWithSphereRadius

// initialize a scene
Scene scene = new Scene();
```

**Definition anchor:** Η κλάση `Scene` είναι το κορυφαίο κοντέινερ του Aspose.3D που περιέχει γεωμετρία, φωτισμούς και κάμερες για ένα μοντέλο 3D. Η δημιουργία ενός `Scene` σας παρέχει έναν χώρο εργασίας όπου μπορείτε να προσθέτετε και να χειρίζεστε αντικείμενα.

Η δημιουργία ενός `Scene` σας παρέχει ένα κοντέινερ για όλη τη γεωμετρία, τα φώτα και τις κάμερες. Εδώ θα **add sphere to scene** αργότερα.

### Βήμα 2: Αρχικοποίηση σφαίρας

```java
// initialize a Sphere
Sphere sphere = new Sphere();
```

**Definition anchor:** Η κλάση `Sphere` αντιπροσωπεύει ένα γεωμετρικό πρωτότυπο σφαίρας με ρυθμιζόμενη ακτίνα, κέντρο και υλικό. Από προεπιλογή ξεκινά με ακτίνα 1.0.

Ένα αντικείμενο `Sphere` ξεκινά με προεπιλεγμένη ακτίνα 1.0. Σκεφτείτε το ως ένα κενό καμβά για το σχήμα που θέλετε να εξάγετε.

### Βήμα 3: Ορισμός επιθυμητής ακτίνας

**Definition anchor:** Η μέθοδος `setRadius(double)` ορίζει την ακτίνα της σφαίρας στις ίδιες μονάδες που χρησιμοποιούνται στη σκηνή.  

```java
// set radius
sphere.setRadius(10);
```

Εδώ γράφουμε κώδικα **write obj file java**‑style που ορίζει την ακριβή ακτίνα. Αντικαταστήστε το `10` με οποιαδήποτε τιμή `double` που ταιριάζει στις απαιτήσεις του σχεδίου σας.

### Βήμα 4: Προσθήκη σφαίρας στη σκηνή

```java
// add sphere to the scene
scene.getRootNode().createChildNode(sphere);
```

Αυτή η γραμμή **adds sphere to scene** δημιουργώντας έναν παιδικό κόμβο κάτω από τον ριζικό κόμβο. Είναι η στιγμή που η γεωμετρία γίνεται μέρος του γραφήματος σκηνής.

### Βήμα 5: Εξαγωγή του μοντέλου ως OBJ

```java
// save scene
scene.save("sphere.obj", FileFormat.WAVEFRONTOBJ);
```

**Definition anchor:** Η μέθοδος `save(String, FileFormat)` γράφει ολόκληρη τη σκηνή σε ένα αρχείο στην καθορισμένη μορφή.  

Η μέθοδος `save(String, FileFormat)` γράφει ολόκληρη τη σκηνή στο καθορισμένο αρχείο χρησιμοποιώντας την επιλεγμένη μορφή, όπως OBJ. Καλώντας το `scene.save` **exports obj file java**‑style, ουσιαστικά **save scene as obj**. Το παραγόμενο `sphere.obj` μπορεί να ανοίξει σε οποιονδήποτε τυπικό προβολέα 3D.

## Συχνά προβλήματα και λύσεις

| Πρόβλημα | Λύση |
|----------|------|
| **Η σφαίρα εμφανίζεται πολύ μικρή στον προβολέα** | Επαληθεύστε ότι η τιμή της ακτίνας έχει οριστεί σωστά· θυμηθείτε ότι οι μονάδες είναι αυθαίρετες εκτός εάν εφαρμόσετε μετασχηματισμό κλίμακας. |
| **Το εξαγόμενο OBJ δεν έχει υλικό** | Το Aspose.3D γράφει μόνο τη γεωμετρία· προσθέστε υλικό στη σφαίρα αν χρειάζεστε υφές (`sphere.setMaterial(...)`). |
| **Απόκλιση άδειας κατά την εκτέλεση** | Βεβαιωθείτε ότι έχετε φορτώσει είτε προσωρινό είτε μόνιμο αρχείο άδειας πριν δημιουργήσετε το `Scene`. |

## Συχνές ερωτήσεις

**Q: Πού μπορώ να βρω την τεκμηρίωση για το Aspose.3D for Java;**  
A: Μπορείτε να ανατρέξετε στην [Aspose.3D for Java documentation](https://reference.aspose.com/3d/java/) για ολοκληρωμένη καθοδήγηση.

**Q: Πώς μπορώ να κατεβάσω το Aspose.3D for Java;**  
A: Κατεβάστε τη βιβλιοθήκη από τη σελίδα εκδόσεων: [Download Aspose.3D for Java](https://releases.aspose.com/3d/java/).

**Q: Υπάρχει δωρεάν δοκιμή διαθέσιμη για το Aspose.3D for Java;**  
A: Ναι, εξερευνήστε τις δυνατότητες με μια δωρεάν δοκιμή επισκεπτόμενοι το [Aspose.3D Free Trial](https://releases.aspose.com/).

**Q: Πού μπορώ να λάβω υποστήριξη για το Aspose.3D for Java;**  
A: Ενταχθείτε στην κοινότητα Aspose στο [Aspose.3D Support Forum](https://forum.aspose.com/c/3d/18) για βοήθεια και συζητήσεις.

**Q: Πώς μπορώ να αποκτήσω προσωρινή άδεια για το Aspose.3D;**  
A: Αποκτήστε μια προσωρινή άδεια επισκεπτόμενοι το [Temporary License](https://purchase.aspose.com/temporary-license/).

**Q: Μπορώ να χρησιμοποιήσω αυτόν τον κώδικα με άλλες μορφές 3D όπως το STL;**  
A: Απόλυτα – απλώς αλλάξτε το enum `FileFormat` όταν καλείτε το `scene.save`, π.χ., `FileFormat.STL`.

---

**Τελευταία ενημέρωση:** 2026-12-06  
**Δοκιμάστηκε με:** Aspose.3D for Java 24.11  
**Συγγραφέας:** Aspose

## Σχετικά σεμινάρια

- [Πώς να ορίσετε Normals σε 3D αντικείμενα σε Java χρησιμοποιώντας το Aspose.3D Java API](/3d/java/geometry/set-up-normals-on-3d-objects/)
- [Πώς να ενσωματώσετε υφή σε FBX με Java – Εφαρμογή υλικών σε 3D αντικείμενα χρησιμοποιώντας το Aspose.3D](/3d/java/geometry/apply-materials-to-3d-objects/)
- [Πώς να αλλάξετε τον προσανατολισμό του επιπέδου και να εξάγετε OBJ σε Java](/3d/java/3d-scenes-and-models/change-plane-orientation/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}