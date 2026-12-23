---
date: 2026-12-23
description: Scopri come utilizzare una licenza temporanea Aspose per generare cilindri
  offset 3D in Java, aggiungere nodi figlio e esportare il modello in formato OBJ.
images:
- /java/cylinders/creating-cylinders-with-offset-top/og-image.png
keywords:
- aspose temporary license
- aspose 3d java
- offset cylinder java
- export obj java
- 3d scene generation
lastmod: 2026-12-23
linktitle: Crea cilindri offset in Java con una licenza temporanea Aspose
og_description: Scopri come una licenza temporanea Aspose ti consente di creare cilindri
  offset‑top in Java con Aspose.3D, collegare nodi figlio e esportare la scena in
  formato OBJ per la valutazione.
og_image_alt: 'Developer guide: Java code to create a cylinder with offset top and
  export OBJ using Aspose.3D'
og_title: Crea cilindri offset in Java con una licenza temporanea Aspose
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
title: Crea cilindri offset in Java con una licenza temporanea Aspose
url: /it/java/cylinders/creating-cylinders-with-offset-top/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Crea cilindri offset in Java con una licenza temporanea Aspose

## Introduzione

Se stai cercando di **creare cilindri** con una parte superiore offset personalizzata in una scena 3D basata su Java, Aspose.3D rende il processo semplice. In questo tutorial ti guideremo passo passo—dalla configurazione della scena all'esportazione del modello finale come file OBJ—così potrai integrare cilindri con parte superiore offset nelle tue applicazioni con fiducia. Alla fine della guida comprenderai anche come una **aspose temporary license** ti consente di valutare queste funzionalità senza un acquisto completo.

## Risposte rapide
- **Quale libreria viene utilizzata?** Aspose.3D for Java  
- **Posso offsettare la parte superiore di un cilindro?** Yes, via `setOffsetTop`  
- **Come aggiungo un nodo figlio in Java?** Call `createChildNode` on the root node  
- **In quale formato posso esportare?** Wavefront OBJ (`export obj file`)  
- **Ho bisogno di una licenza per i test?** An **aspose temporary license** is available for evaluation  

## Cos'è la licenza temporanea Aspose?

Una licenza temporanea Aspose è una chiave di valutazione gratuita che sblocca l'intero set di funzionalità di Aspose.3D per Java per un periodo limitato, tipicamente 30 giorni, e rimuove tutti i watermark di valutazione. Può essere utilizzata in qualsiasi ambiente compatibile con JVM, consentendo di generare file 3D pronti per la produzione durante lo sviluppo e i test senza acquistare una licenza completa.

## Perché usare Aspose.3D per Java?

Aspose.3D per Java fornisce un'API di alto livello che elimina la necessità di manipolare dati mesh a basso livello, supporta **30+** formati di esportazione e gira su qualsiasi JVM, rendendo la generazione 3D cross‑platform veloce e affidabile. La libreria offre anche gerarchie di scene‑graph integrate, così puoi concentrarti sulla geometria anziché sulla logica di collegamento.

## Prerequisiti

- **Java Development Kit (JDK)** – una versione compatibile installata.  
- **Aspose.3D for Java library** – scarica l'ultimo JAR dal sito ufficiale **[Aspose.3D for Java download page](https://releases.aspose.com/3d/java/)**.  
- Un IDE a tua scelta (Eclipse, IntelliJ IDEA, NetBeans, ecc.).  

## Importa pacchetti

Le seguenti importazioni includono le classi essenziali di Aspose.3D necessarie per creare ed esportare un cilindro.  
```java
import com.aspose.threed.Cylinder;
import com.aspose.threed.FileFormat;
import com.aspose.threed.Scene;
import com.aspose.threed.Vector3;


import java.io.IOException;
```

## Guida passo‑passo

### Passo 1: Crea una scena 3D Java

`Scene` è il contenitore di livello superiore che contiene tutti i nodi, le mesh, le luci e le telecamere in un ambiente 3‑D.  
`Scene` rappresenta il contenitore radice che contiene tutti i nodi, le mesh, le luci e le telecamere in un ambiente 3‑D.  
```java
// ExStart:1
// Create a scene
Scene scene = new Scene();
// ExEnd:1
```

### Passo 2: Inizializza il cilindro con offset superiore

`Cylinder` rappresenta una mesh cilindrica e fornisce proprietà come raggio, altezza e offset.  
`Cylinder` definisce una mesh cilindrica con proprietà per raggio, altezza e offset superiore opzionale.  
```java
// ExStart:2
// Initialize cylinder
Cylinder cylinder1 = new Cylinder(2, 2, 10, 20, 1, false);
// Set OffsetTop
cylinder1.setOffsetTop(new Vector3(5, 3, 0));
// ExEnd:2
```

### Passo 3: Aggiungi nodo figlio Java – collega il primo cilindro

`Node` è un elemento nel grafo della scena che può contenere geometria e trasformazioni.  
`Node` è un elemento nel grafo della scena che può contenere geometria e applicare trasformazioni come traslazione, rotazione o scala.  
```java
// ExStart:3
// Create ChildNode
scene.getRootNode().createChildNode(cylinder1).getTransform().setTranslation(10, 0, 0);
// ExEnd:3
```

### Passo 4: Inizializza un secondo cilindro (senza offset)

`Cylinder` può anche essere istanziato senza offset per creare una forma standard a pareti dritte.  
```java
// ExStart:4
// Initialize second cylinder without customized OffsetTop
Cylinder cylinder2 = new Cylinder(2, 2, 10, 20, 1, false);
// ExEnd:4
```

### Passo 5: Aggiungi nodo figlio Java – collega il secondo cilindro

`Node` di nuovo consente il raggruppamento della geometria, permettendo la costruzione gerarchica della scena.  
```java
// ExStart:5
// Create ChildNode
scene.getRootNode().createChildNode(cylinder2);
// ExEnd:5
```

### Passo 6: Esporta OBJ in Java – salva la scena come OBJ

`FileFormat` elenca i formati di esportazione supportati come OBJ, STL e FBX.  
`FileFormat` elenca i formati di esportazione supportati come OBJ, STL e FBX per il salvataggio delle scene.  
```java
// ExStart:6
// Save
scene.save("Your Document Directory" + "CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ);
// ExEnd:6
```

## Come generare un modello 3d ed esportare OBJ in Java

Dopo aver costruito la scena, invoca `scene.save("path/CustomizedOffsetTopCylinder.obj", FileFormat.WAVEFRONTOBJ)`. Questo comando scrive un file Wavefront OBJ completo che include tutta la geometria, le definizioni dei materiali e i dati di trasformazione. Poiché è stata applicata una licenza temporanea Aspose valida, il file esportato non contiene watermark di valutazione e può essere usato direttamente nelle applicazioni successive o in ulteriori elaborazioni.

## Casi d'uso reali

- **Visualizzazione architettonica:** I cilindri con offset superiore modellano colonne che si restringono verso il soffitto.  
- **Componenti meccanici:** Crea pistoni o alloggiamenti per ingranaggi dove la superficie superiore è intenzionalmente spostata.  
- **Asset per giochi:** Genera forme di pilastri variabili al volo, riducendo la necessità di mesh create manualmente.  

## Problemi comuni e soluzioni

| Problema | Motivo | Soluzione |
|----------|--------|-----------|
| **Il file OBJ è vuoto** | Scena non salvata correttamente o percorso errato. | Verifica che la directory di output esista e che tu abbia i permessi di scrittura. |
| **Offset non applicato** | Uso di una versione più vecchia di Aspose.3D. | Aggiorna alla libreria più recente dove `setOffsetTop` è supportato. |
| **Nodo figlio non visibile** | Trasformazione non applicata. | Assicurati di chiamare `getTransform().setTranslation` dopo aver creato il nodo figlio. |

## Domande frequenti

**Q: È Aspose.3D compatibile con diversi IDE Java?**  
A: Sì, funziona senza problemi con Eclipse, IntelliJ IDEA, NetBeans e altri IDE.

**Q: Posso applicare texture agli oggetti 3D creati?**  
A: Assolutamente! Usa la classe `Material` per assegnare texture e proprietà di superficie.

**Q: Ci sono opzioni di licenza per Aspose.3D?**  
A: Sono disponibili vari modelli di licenza; puoi esplorarli **[Aspose purchase page](https://purchase.aspose.com/buy)**.

**Q: Come posso ottenere aiuto o condividere esperienze?**  
A: Unisciti al **[Aspose.3D community forum](https://forum.aspose.com/c/3d/18)** per supporto e discussioni.

**Q: È disponibile una licenza temporanea per i test?**  
A: Sì, una **aspose temporary license** può essere ottenuta per la valutazione **[temporary license request page](https://purchase.aspose.com/temporary-license/)**.

---

**Ultimo aggiornamento:** 2026-12-23  
**Testato con:** Aspose.3D for Java 24.12 (latest)  
**Autore:** Aspose

---

## Tutorial correlati

- [Come creare modelli di cilindri con Aspose.3D per Java](/3d/java/cylinders/)
- [Come creare una forma a ventaglio di cilindri usando Aspose.3D per Java](/3d/java/cylinders/creating-fan-cylinders/)
- [Crea nodi figlio ed esporta FBX in Java con Aspose.3D](/3d/java/geometry/build-node-hierarchies/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}