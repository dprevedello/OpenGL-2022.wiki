# 📂 Step 25 — Carichiamo una mesh da file

> **Commit:** `4973e61` &nbsp;|&nbsp; [← Step 24](24-Oggetti-solidi-e-wireframe) &nbsp;|&nbsp; [Step 26 →](26-Scriviamo-il-primo-shader)

---

## 🎯 Obiettivo dello step

Il cubo definito manualmente nel codice viene sostituito da una geometria caricata da un file esterno in formato **Wavefront OBJ**. Si introduce la classe `Mesh`, che incapsula il caricamento del file, l'estrazione di vertici e colori, e il loro invio alla GPU: da questo momento la scena è in grado di visualizzare qualsiasi modello 3D esportato da un programma di modellazione come Blender.

---

## 🔀 Cosa cambia rispetto allo step precedente

```diff
+from mesh import Mesh

 def _load_resouces(self):
-    self.buffers = carica_cubo()
+    self.mesh = Mesh('./mesh/box-C3F_V3F.obj')

 def draw(self):
     ...
     glPushMatrix()
-    cubo(self.buffers)
-    glPolygonMode(GL_FRONT_AND_BACK, GL_LINE)
-    glLineWidth(3.0)
-    cubo(self.buffers, [1, 1, 1])
-    if not self.wireframe:
-        glPolygonMode(GL_FRONT_AND_BACK, GL_FILL)
+    self.mesh.draw()
     glPopMatrix()

-def carica_cubo(): ...   # rimossa
-def cubo(buffers): ...   # rimossa
```

In `mesh.py` (nuovo file):

```diff
+class Mesh:
+    def __init__(self, file):
+        mesh = Wavefront(file)
+        data = numpy.array([])
+        for m_item in mesh.mesh_list:
+            for mat in m_item.materials:
+                data = numpy.append(data, mat.vertices)
+        self.length = len(data) // 6
+        data = data.reshape(self.length, 2, 3).astype(numpy.float32)
+        self.vertici = data[:, 1].reshape(-1)
+        self.colori  = data[:, 0].reshape(-1)
+        ...  # caricamento VBO identico agli step precedenti
+        self.type = GL_TRIANGLES
+
+    def draw(self): ...
```

---

## 📄 Codice — `Mesh.__init__` e `Mesh.draw`

```python
from OpenGL.GL import *
from pywavefront import Wavefront
import numpy


class Mesh:

    def __init__(self, file):
        # Carico la mesh dal file .obj tramite la libreria pywavefront
        mesh = Wavefront(file)

        # mat.vertices contiene un array piatto con il formato C3F_V3F:
        # ogni vertice occupa 6 float consecutivi → [r, g, b, x, y, z]
        data = numpy.array([])
        for m_item in mesh.mesh_list:
            for mat in m_item.materials:
                data = numpy.append(data, mat.vertices)

        # Ogni gruppo di 6 float è un vertice → numero totale di vertici
        self.length = len(data) // 6

        # reshape(N, 2, 3): trasforma il vettore piatto in una matrice 3D
        # dimensioni: (N vertici, 2 gruppi, 3 float per gruppo)
        # gruppo 0 → colore [r, g, b]
        # gruppo 1 → posizione [x, y, z]
        data = data.reshape(self.length, 2, 3).astype(numpy.float32)

        # data[:, 1] → tutte le righe, secondo gruppo = posizioni
        self.vertici = data[:, 1].reshape(-1)
        # data[:, 0] → tutte le righe, primo gruppo = colori
        self.colori  = data[:, 0].reshape(-1)

        # Caricamento in GPU: stessa procedura degli step precedenti
        self.vertex_bufferId = glGenBuffers(1)
        glBindBuffer(GL_ARRAY_BUFFER, self.vertex_bufferId)
        glBufferData(GL_ARRAY_BUFFER, 4 * len(self.vertici), self.vertici, GL_STATIC_DRAW)

        self.color_bufferId = glGenBuffers(1)
        glBindBuffer(GL_ARRAY_BUFFER, self.color_bufferId)
        glBufferData(GL_ARRAY_BUFFER, 4 * len(self.colori), self.colori, GL_STATIC_DRAW)

        glBindBuffer(GL_ARRAY_BUFFER, 0)

        # Il file OBJ usa triangoli (le facce quad vengono triangolate dal loader)
        self.type = GL_TRIANGLES

    def draw(self):
        # Agganciamo il buffer delle posizioni
        glBindBuffer(GL_ARRAY_BUFFER, self.vertex_bufferId)
        glVertexPointer(3, GL_FLOAT, 0, None)
        glEnableClientState(GL_VERTEX_ARRAY)

        # Agganciamo il buffer dei colori
        glBindBuffer(GL_ARRAY_BUFFER, self.color_bufferId)
        glColorPointer(3, GL_FLOAT, 0, None)
        glEnableClientState(GL_COLOR_ARRAY)

        glDrawArrays(self.type, 0, self.length)

        glDisableClientState(GL_VERTEX_ARRAY)
        glDisableClientState(GL_COLOR_ARRAY)
```

---

## 🧠 Concetti chiave

### 📄 Cos'è un file Wavefront OBJ?

Il formato **OBJ** (Wavefront Object) è uno dei formati di scambio per geometrie 3D più diffusi: è testo puro, leggibile con qualsiasi editor, e viene esportato da Blender, Maya, 3ds Max e molti altri programmi. Ogni riga del file descrive un elemento della mesh con un prefisso che ne indica il tipo.

Nel file `box-C3F_V3F.obj` il prefisso `v` introduce un vertice con coordinate spaziali **e** colore inline — una variante non standard supportata da pywavefront che segue la convenzione C3F_V3F (Color 3 Float, Vertex 3 Float):

```
v  1.000000 -1.000000 -1.000000  1.0 0.0 0.0
#  ←————————— posizione ——————→  ← colore →
```

Le righe `f` definiscono le facce come sequenze di indici che puntano alla lista `v`:

```
f 1 2 3 4    # quad con i vertici 1, 2, 3 e 4 (indici 1-based)
```

pywavefront si occupa di leggere tutto questo e di triangolare automaticamente le facce quad in coppie di triangoli, motivo per cui `self.type = GL_TRIANGLES` invece di `GL_QUADS`.

---

### 🔢 Perché il reshape `(N, 2, 3)` separa colori e vertici

`mat.vertices` restituisce un vettore piatto in formato **C3F_V3F**: i dati di ogni vertice sono sei float consecutivi, nell'ordine `[r, g, b, x, y, z]`. Per separare colori e posizioni occorre "dare forma" a questo vettore.

`numpy.reshape(self.length, 2, 3)` riorganizza gli `N × 6` float in una matrice tridimensionale con dimensioni `(N, 2, 3)`:

- l'asse 0 scorre sui vertici (N righe)
- l'asse 1 distingue i due gruppi: `0` = colore, `1` = posizione
- l'asse 2 scorre sui tre componenti di ciascun gruppo

Da lì, estrarre colori e vertici è una semplice selezione lungo l'asse 1:

```python
data = data.reshape(self.length, 2, 3)  # (N, 2, 3)

self.colori  = data[:, 0].reshape(-1)   # (N, 3) → vettore piatto N*3
self.vertici = data[:, 1].reshape(-1)   # (N, 3) → vettore piatto N*3
```

![Formato C3F_V3F e reshape numpy](images/c3f-v3f-reshape.svg)

---

### 🏛️ Perché spostare geometria e GPU in una classe `Mesh`?

Negli step precedenti le funzioni `carica_cubo()` e `cubo()` erano definite a livello di modulo in `main.py`. Questo funziona per un singolo oggetto hardcoded, ma non scala: per caricare un secondo oggetto bisognerebbe duplicare tutte le funzioni o passare argomenti sempre più complessi.

La classe `Mesh` risolve il problema con l'**incapsulamento**: ogni istanza porta con sé i propri buffer ID, il proprio conteggio di vertici e il proprio tipo di primitiva. Creare un secondo oggetto nella scena richiede solo una seconda istanza:

```python
# Prima: una sola geometria hardcoded, due funzioni globali
self.buffers = carica_cubo()
cubo(self.buffers)

# Adesso: quante mesh si vogliono, stessa interfaccia
self.mesh_a = Mesh('./mesh/box-C3F_V3F.obj')
self.mesh_b = Mesh('./mesh/altro-oggetto.obj')
self.mesh_a.draw()
self.mesh_b.draw()
```

Il contratto della classe è minimo ma uniforme: `__init__(file)` carica e manda in GPU, `draw()` disegna. Qualsiasi codice che usa una `Mesh` non deve sapere nulla del formato interno del file.

---

## ⌨️ Tutte le scorciatoie da tastiera

| Tasto | Azione |
|-------|--------|
| `q` / `Esc` | Esci |
| `+` / rotella ↑ | Zoom in |
| `-` / rotella ↓ | Zoom out |
| Drag sinistro | Ruota (trackball) |
| `a` | Attiva/disattiva animazione |
| `f` | Full screen |
| `i` | Mostra/nasconde interfaccia 2D |
| `c` | Attiva/disattiva backface culling |
| `w` | Attiva/disattiva wireframe |
| `d` | Attiva/disattiva depth-test |
| Click su ANIM | Attiva/disattiva animazione |
| Click su FULL | Full screen |
| Click su CULL | Attiva/disattiva backface culling |
| Click su WIRE | Attiva/disattiva wireframe |
| Click su DEPTH | Attiva/disattiva depth-test |
| Click su ◄ | Ripiega barra inferiore |

---

## ✅ Risultato

Al termine dello step la scena visualizza lo stesso cubo colorato degli step precedenti, ma la geometria viene ora letta da un file esterno invece di essere scritta nel codice. Sostituire il file `.obj` con un qualsiasi altro modello esportato in formato C3F_V3F è sufficiente per cambiare l'oggetto visualizzato senza toccare `main.py`.

---

## ➡️ Prossimo step

Nel prossimo step (**Scriviamo il primo shader**) si introduce la programmazione della GPU: invece di affidarsi alla pipeline fissa di OpenGL, si scrive uno shader GLSL personalizzato che controlla direttamente come vengono trasformati i vertici e calcolati i colori.

[Step 26 — Scriviamo il primo shader →](26-Scriviamo-il-primo-shader)
