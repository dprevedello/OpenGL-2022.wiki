# 📦 Step 20 — Carichiamo l'oggetto nella GPU

> **Commit:** `3c3bc57` &nbsp;|&nbsp; [← Step 19](19-Attiviamo-il-backface-culling) &nbsp;|&nbsp; [Step 21 →](21-Visualizzazione-wireframe)

---

## 🎯 Obiettivo dello step

Invece di inviare i vertici alla GPU ad ogni frame tramite `glBegin/glEnd`, i dati vengono caricati **una volta sola** nella memoria della scheda grafica usando i **Vertex Buffer Object (VBO)**. Una volta caricato, lo stesso oggetto può essere disegnato **più volte** per frame con un costo minimo, come dimostrato disegnando due triangoli identici affiancati.

---

## 🔀 Cosa cambia rispetto allo step precedente

```diff
+import numpy

 class Scena:
     def __init__(self, ...):
         ...
+        self._load_resouces()

+    def _load_resouces(self):
+        self.buffers = carica_triangolo()

     def draw(self):
         ...
         glPushMatrix()
-        triangolo()
+        glTranslatef(-1, 0, 0)
+        triangolo(self.buffers)
+        glPopMatrix()
+
+        glPushMatrix()
+        glTranslatef(1, 0, 0)
+        triangolo(self.buffers)
         glPopMatrix()


-def triangolo():
-    glBegin(GL_TRIANGLES)
-    glColor3f(1, 0, 0)
-    glVertex3f(-1, -1, 0)
-    glColor3f(0, 0, 1)
-    glVertex3f(1, -1, 0)
-    glColor3f(0, 1, 0)
-    glVertex3f(0, 1, 0)
-    glEnd()
+def carica_triangolo():
+    vertici = numpy.array([-1, -1, 0, 1, -1, 0, 0, 1, 0], dtype='float32')
+    colori  = numpy.array([1, 0, 0, 0, 0, 1, 0, 1, 0],     dtype='float32')
+
+    vertex_bufferId = glGenBuffers(1)
+    glBindBuffer(GL_ARRAY_BUFFER, vertex_bufferId)
+    glBufferData(GL_ARRAY_BUFFER, 4 * len(vertici), vertici, GL_STATIC_DRAW)
+
+    color_bufferId = glGenBuffers(1)
+    glBindBuffer(GL_ARRAY_BUFFER, color_bufferId)
+    glBufferData(GL_ARRAY_BUFFER, 4 * len(colori), colori, GL_STATIC_DRAW)
+
+    glBindBuffer(GL_ARRAY_BUFFER, 0)
+    return vertex_bufferId, color_bufferId
+
+def triangolo(buffers):
+    glBindBuffer(GL_ARRAY_BUFFER, buffers[0])
+    glVertexPointer(3, GL_FLOAT, 0, None)
+    glEnableClientState(GL_VERTEX_ARRAY)
+
+    glBindBuffer(GL_ARRAY_BUFFER, buffers[1])
+    glColorPointer(3, GL_FLOAT, 0, None)
+    glEnableClientState(GL_COLOR_ARRAY)
+
+    glDrawArrays(GL_TRIANGLES, 0, 3)
+
+    glDisableClientState(GL_VERTEX_ARRAY)
+    glDisableClientState(GL_COLOR_ARRAY)
```

---

## 📄 Codice — `carica_triangolo` e `triangolo`

```python
def carica_triangolo():
    # Preparo i dati del triangolo come array numpy (float a 32 bit, come vuole la GPU)
    vertici = numpy.array([-1, -1, 0, 1, -1, 0, 0, 1, 0], dtype='float32')
    colori  = numpy.array([1, 0, 0, 0, 0, 1, 0, 1, 0],     dtype='float32')

    # --- Buffer dei vertici ---
    # Chiedo alla GPU di riservarmi uno spazio di memoria e restituirmi il suo ID
    vertex_bufferId = glGenBuffers(1)
    # "Aggancio" il buffer: le operazioni successive agiranno su questo buffer
    glBindBuffer(GL_ARRAY_BUFFER, vertex_bufferId)
    # Copio i dati dalla RAM alla VRAM (4 byte per float32 × numero di valori)
    glBufferData(GL_ARRAY_BUFFER, 4 * len(vertici), vertici, GL_STATIC_DRAW)

    # --- Buffer dei colori (stessa procedura) ---
    color_bufferId = glGenBuffers(1)
    glBindBuffer(GL_ARRAY_BUFFER, color_bufferId)
    glBufferData(GL_ARRAY_BUFFER, 4 * len(colori), colori, GL_STATIC_DRAW)

    # Sgancio il buffer dalla pipeline (buona pratica)
    glBindBuffer(GL_ARRAY_BUFFER, 0)

    # Restituisco i due ID: serviranno ad ogni draw call
    return vertex_bufferId, color_bufferId


def triangolo(buffers):
    # Aggancio il buffer dei vertici e dico a OpenGL come interpretarlo
    # (3 valori float per vertice, stride 0 = dati compatti, offset None = parte da 0)
    glBindBuffer(GL_ARRAY_BUFFER, buffers[0])
    glVertexPointer(3, GL_FLOAT, 0, None)
    glEnableClientState(GL_VERTEX_ARRAY)

    # Stessa cosa per i colori
    glBindBuffer(GL_ARRAY_BUFFER, buffers[1])
    glColorPointer(3, GL_FLOAT, 0, None)
    glEnableClientState(GL_COLOR_ARRAY)

    # Disegna: GL_TRIANGLES, a partire dal vertice 0, per 3 vertici
    glDrawArrays(GL_TRIANGLES, 0, 3)

    # Disabilito i client state dopo il draw (pulizia)
    glDisableClientState(GL_VERTEX_ARRAY)
    glDisableClientState(GL_COLOR_ARRAY)
```

---

## 🧠 Concetti chiave

### 📤 Perché non usare più `glBegin/glEnd`?

Fino allo step precedente, ogni frame i vertici venivano inviati alla GPU con la **immediate mode**: `glBegin` apriva un blocco, `glVertex3f` inviava un vertice alla volta, `glEnd` chiudeva il blocco. Questo avviene **ad ogni frame**, anche se la geometria non è cambiata: decine di chiamate di funzione, ciascuna con un trasferimento di dati dalla RAM alla VRAM.

Con i **VBO (Vertex Buffer Object)** i dati vengono caricati **una volta sola** all'avvio nella memoria della GPU. Ogni frame la GPU legge i dati direttamente da quella memoria, senza alcun trasferimento aggiuntivo. Disegnare lo stesso oggetto dieci volte costa quasi lo stesso che disegnarlo una.

![Immediate mode vs VBO: confronto del flusso dati per frame](images/vbo-vs-immediate.svg)

---

### 🔢 Perché `numpy` e `dtype='float32'`?

La GPU lavora nativamente con numeri a **32 bit** (4 byte). I normali `float` di Python sono a 64 bit: inviati così alla GPU, verrebbero interpretati come spazzatura. `numpy.array(..., dtype='float32')` crea un array compatto in memoria, con la stessa rappresentazione binaria che la GPU si aspetta.

```python
# Sbagliato: lista Python, float64, non compatta in memoria
vertici = [-1, -1, 0, 1, -1, 0, 0, 1, 0]

# Corretto: array numpy, float32, pronta per glBufferData
vertici = numpy.array([-1, -1, 0, 1, -1, 0, 0, 1, 0], dtype='float32')
```

Il secondo argomento di `glBufferData` è la **dimensione in byte**: `4 * len(vertici)` perché ogni elemento occupa 4 byte.

---

### 🔗 Il meccanismo bind/unbind

OpenGL usa una macchina a stati: non si passa un oggetto direttamente alle funzioni, ma lo si **aggancia** (`glBindBuffer`) e poi le operazioni successive agiscono su di esso implicitamente.

```python
glGenBuffers(1)              # → restituisce un ID numerico (es. 3)
glBindBuffer(GL_ARRAY_BUFFER, 3)   # il buffer 3 è ora "attivo"
glBufferData(...)            # scrive nel buffer attivo (il 3)
glBindBuffer(GL_ARRAY_BUFFER, 0)   # sgancia (nessun buffer attivo)
```

| Funzione | Cosa fa |
|----------|---------|
| `glGenBuffers(n)` | Chiede alla GPU `n` ID liberi per altrettanti buffer |
| `glBindBuffer(target, id)` | Aggancia il buffer `id` al target specificato |
| `glBufferData(target, size, data, usage)` | Copia `data` nel buffer agganciato al `target` |
| `GL_STATIC_DRAW` | Suggerisce alla GPU che i dati non cambieranno (ottimizzazione) |

---

### 🖼️ Disegnare lo stesso oggetto più volte

Una volta che i dati sono in VRAM, disegnare l'oggetto in due posizioni diverse richiede solo di cambiare la matrice di trasformazione prima di ogni `triangolo(buffers)`:

```python
glPushMatrix()
glTranslatef(-1, 0, 0)   # sposta a sinistra
triangolo(self.buffers)  # usa i dati già in GPU
glPopMatrix()

glPushMatrix()
glTranslatef(1, 0, 0)    # sposta a destra
triangolo(self.buffers)  # riusa gli stessi dati, zero copie aggiuntive
glPopMatrix()
```

I dati dei vertici non vengono inviati due volte: la GPU legge **sempre lo stesso buffer**, applicando la trasformazione corrente al momento del draw.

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
| Click su ANIM | Attiva/disattiva animazione |
| Click su FULL | Full screen |
| Click su CULL | Attiva/disattiva backface culling |
| Click su ◄ | Ripiega barra inferiore |

---

## ✅ Risultato

Sullo schermo appaiono **due triangoli identici** affiancati (uno a sinistra, uno a destra), entrambi disegnati dallo stesso buffer in VRAM. I dati geometrici vengono trasferiti alla GPU **una sola volta** all'avvio, rendendo il rendering più efficiente e aprendo la strada al disegno di oggetti complessi.

---

## ➡️ Prossimo step

Nel prossimo step (**Visualizzazione wireframe**) si aggiunge la modalità di rendering in sola griglia, che permette di visualizzare la struttura a triangoli dell'oggetto attivando `glPolygonMode`.

[Step 21 — Visualizzazione wireframe →](21-Visualizzazione-wireframe)
