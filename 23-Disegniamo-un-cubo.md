# 🧊 Step 23 — Disegniamo un cubo

> **Commit:** `9261ec1` &nbsp;|&nbsp; [← Step 22](22-Attiviamo-il-depth-test) &nbsp;|&nbsp; [Step 24 →](24-Oggetti-solidi-e-wireframe)

---

## 🎯 Obiettivo dello step

Siamo pronti a disegnare il primo oggetto complesso: un **cubo**. Si sostituisce il vecchio triangolo con un cubo a sei facce colorate, introducendo la tecnica della **geometria indicizzata**: i vertici vengono definiti una sola volta e le facce vengono costruite referenziandoli tramite indici.

---

## 🔀 Cosa cambia rispetto allo step precedente

```diff
 def _load_resouces(self):
-    self.buffers = carica_triangolo()
+    self.buffers = carica_cubo()

 def draw(self):
     ...
     glPushMatrix()
-    glTranslatef(-1, 0, 0)
-    triangolo(self.buffers)
-    glPopMatrix()
-
-    glPushMatrix()
-    glTranslatef(1, 0, 0)
-    triangolo(self.buffers)
+    cubo(self.buffers)
     glPopMatrix()

-def carica_triangolo():
-    vertici = numpy.array([-1, -1, 0, 1, -1, 0, 0, 1, 0], dtype='float32')
-    colori  = numpy.array([1, 0, 0, 0, 0, 1, 0, 1, 0],    dtype='float32')
+def carica_cubo():
+    vertici   = numpy.array([[1,-1,-1],[1,1,-1],[-1,1,-1],[-1,-1,-1],
+                              [1,-1,1],[1,1,1],[-1,-1,1],[-1,1,1]], dtype='float32')
+    colori    = numpy.array([[0,1,0],[0,0,1],[1,0,0],[1,1,1]], dtype='float32')
+    superfici = numpy.array([[3,2,1,0],[6,7,2,3],[4,5,7,6],
+                              [0,1,5,4],[2,7,5,1],[6,3,0,4]]).reshape(-1)
+    vertici = vertici[superfici].reshape(-1)
+    colori  = numpy.tile(colori, (6,1)).reshape(-1)
     ...
-    return vertex_bufferId, color_bufferId
+    return {'v': vertex_bufferId, 'c': color_bufferId, 'type': GL_QUADS, 'len': len(superfici)}

-def triangolo(buffers):
-    glBindBuffer(GL_ARRAY_BUFFER, buffers[0])
+def cubo(buffers):
+    glBindBuffer(GL_ARRAY_BUFFER, buffers['v'])
     ...
-    glBindBuffer(GL_ARRAY_BUFFER, buffers[1])
+    glBindBuffer(GL_ARRAY_BUFFER, buffers['c'])
     ...
-    glDrawArrays(GL_TRIANGLES, 0, 3)
+    glDrawArrays(buffers['type'], 0, buffers['len'])
```

---

## 📄 Codice — `carica_cubo` e `cubo`

```python
def carica_cubo():
    # 8 vertici del cubo, ciascuno come [x, y, z]
    # (array 2D: 8 righe × 3 colonne)
    vertici = numpy.array([[1, -1, -1], [1,  1, -1], [-1,  1, -1], [-1, -1, -1],
                           [1, -1,  1], [1,  1,  1], [-1, -1,  1], [-1,  1,  1]],
                          dtype='float32')

    # 4 colori "base" per i vertici (saranno poi replicati alle 6 facce)
    colori = numpy.array([[0, 1, 0], [0, 0, 1], [1, 0, 0], [1, 1, 1]],
                         dtype='float32')

    # 6 facce del cubo: ogni riga elenca i 4 indici dei vertici che la compongono
    # Alla fine .reshape(-1) converte la matrice 6×4 in un vettore piatto di 24 indici
    superfici = numpy.array([[3, 2, 1, 0], [6, 7, 2, 3], [4, 5, 7, 6],
                             [0, 1, 5, 4], [2, 7, 5, 1], [6, 3, 0, 4]]).reshape(-1)

    # Fancy indexing: usa l'array di indici per costruire la lista piatta dei vertici
    # vertici[superfici] seleziona le 24 righe nell'ordine indicato da superfici
    # .reshape(-1) porta il risultato a un vettore piatto di 24×3 = 72 float
    vertici = vertici[superfici].reshape(-1)

    # numpy.tile(colori, (6, 1)) replica la tabella colori 6 volte (una per faccia)
    # → array 24×3; .reshape(-1) lo porta a 72 float
    colori = numpy.tile(colori, (6, 1)).reshape(-1)

    # Stessa procedura degli step precedenti: VAO + due VBO
    vertex_array_id = glGenVertexArrays(1)
    glBindVertexArray(vertex_array_id)

    vertex_bufferId = glGenBuffers(1)
    glBindBuffer(GL_ARRAY_BUFFER, vertex_bufferId)
    glBufferData(GL_ARRAY_BUFFER, vertici.nbytes, vertici, GL_STATIC_DRAW)

    color_bufferId = glGenBuffers(1)
    glBindBuffer(GL_ARRAY_BUFFER, color_bufferId)
    glBufferData(GL_ARRAY_BUFFER, colori.nbytes, colori, GL_STATIC_DRAW)

    glBindBuffer(GL_ARRAY_BUFFER, 0)

    # Restituisce un dizionario: tipo primitiva e numero di vertici
    # non sono più hardcoded nella funzione cubo(), ma passati come dati
    return {'v': vertex_bufferId, 'c': color_bufferId,
            'type': GL_QUADS, 'len': len(superfici)}


def cubo(buffers):
    # Agganciamo il buffer dei vertici tramite la chiave 'v' del dizionario
    glBindBuffer(GL_ARRAY_BUFFER, buffers['v'])
    glVertexPointer(3, GL_FLOAT, 0, None)
    glEnableClientState(GL_VERTEX_ARRAY)

    # Agganciamo il buffer dei colori tramite la chiave 'c'
    glBindBuffer(GL_ARRAY_BUFFER, buffers['c'])
    glColorPointer(3, GL_FLOAT, 0, None)
    glEnableClientState(GL_COLOR_ARRAY)

    # La primitiva (GL_QUADS) e il conteggio (24) vengono letti dal dizionario,
    # non sono più valori fissi scritti nel codice
    glDrawArrays(buffers['type'], 0, buffers['len'])

    glDisableClientState(GL_VERTEX_ARRAY)
    glDisableClientState(GL_COLOR_ARRAY)
```

---

## 🧠 Concetti chiave

### 📦 Perché usare la geometria indicizzata?

Un cubo ha **8 angoli** (vertici), ma disegnando le 6 facce come quadrilateri separati ogni vertice viene condiviso da 3 facce diverse. Se dovessimo elencare direttamente tutti i vertici nell'ordine di disegno, alcuni andrebbero ripetuti più volte, sprecando memoria nella VRAM.

La soluzione classica in 3D è la **geometria indicizzata**: si definisce una sola volta la lista dei vertici unici, poi si descrivono le facce come sequenze di *indici* che puntano a quella lista. In questo step la tecnica viene implementata "a mano" con numpy, senza usare un buffer di indici OpenGL dedicato: l'array `superfici` contiene gli indici, e `vertici[superfici]` ricostruisce la lista espansa pronta per il VBO.

```python
# Definisco 8 vertici unici (array 8×3)
vertici = numpy.array([[1,-1,-1], [1,1,-1], ...], dtype='float32')

# Definisco le facce come indici (array 6×4, poi appiattito a 24)
superfici = numpy.array([[3,2,1,0], [6,7,2,3], ...]).reshape(-1)

# Fancy indexing: espande i 24 indici in 24 righe della tabella vertici
vertici_espansi = vertici[superfici]   # shape: (24, 3)
```

![Geometria indicizzata: da vertici compatti a vertici espansi via superfici](images/indexed-geometry-cube.svg)

---

### 🟦 Perché GL_QUADS invece di GL_TRIANGLES?

Finora si è usata la primitiva `GL_TRIANGLES`, che interpreta ogni gruppo di 3 vertici come un triangolo. Le facce di un cubo sono però dei **quadrilateri** (4 vertici), quindi si usa `GL_QUADS`: ogni gruppo di 4 vertici consecutivi nel buffer diventa una faccia.

| Primitiva | Vertici per forma | Totale vertici per un cubo (6 facce) |
|-----------|------------------|-------------------------------------|
| `GL_TRIANGLES` | 3 | 6 × 2 triangoli × 3 = **36** |
| `GL_QUADS` | 4 | 6 × 4 = **24** |

Con `GL_QUADS` si risparmiano 12 vertici nel buffer. L'ordine di elencazione dei 4 vertici segue la regola del **winding order** già vista allo step 19: la faccia è "frontale" se i vertici sono in senso antiorario visti dall'esterno.

---

### 🎨 Come funziona `numpy.tile` per i colori

I 4 colori definiti in `colori` devono corrispondere ai 24 vertici espansi. `numpy.tile(colori, (6, 1))` replica la tabella colori 6 volte in verticale, producendo un array 24×3: i primi 4 colori coprono la prima faccia, i successivi 4 la seconda, e così via.

```python
colori = numpy.array([[0,1,0], [0,0,1], [1,0,0], [1,1,1]])  # 4×3

# tile(X, (6,1)) → "ripeti 6 volte lungo le righe, 1 volta lungo le colonne"
colori_espansi = numpy.tile(colori, (6, 1))  # 24×3
# risultato: [[0,1,0],[0,0,1],[1,0,0],[1,1,1],  ← faccia 0
#             [0,1,0],[0,0,1],[1,0,0],[1,1,1],  ← faccia 1
#             ...]
```

---

### 🗂️ Perché restituire un dizionario invece di una tupla?

Negli step precedenti `carica_triangolo()` restituiva una semplice coppia `(vertex_bufferId, color_bufferId)` e le funzioni di disegno accedevano ai due elementi con `buffers[0]` e `buffers[1]`: un contratto fragile, in cui l'ordine ha un significato implicito.

Passando a un **dizionario**, il contratto diventa esplicito e leggibile:

```python
# Prima: accesso per posizione — fragile
glBindBuffer(GL_ARRAY_BUFFER, buffers[0])  # cos'è buffers[0]?

# Adesso: accesso per chiave — chiaro
glBindBuffer(GL_ARRAY_BUFFER, buffers['v'])  # 'v' = vertici
```

Il dizionario porta con sé anche `'type'` (`GL_QUADS`) e `'len'` (24), così la funzione `cubo()` non ha valori hardcoded e potrebbe in futuro funzionare con qualsiasi geometria che restituisca lo stesso formato.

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

Al termine dello step viene visualizzato un **cubo colorato** che ruota nello spazio. Le sei facce hanno colori diversi grazie all'interpolazione tra i vertici, e il depth-test (attivato nello step precedente) assicura che le facce posteriori siano correttamente nascoste da quelle anteriori.

---

## ➡️ Prossimo step

Nel prossimo step (**Oggetti solidi e wireframe**) si estende il sistema per poter disegnare lo stesso oggetto in due passate: prima come solido, poi come wireframe sovrapposto, ottenendo un effetto visivo che mette in evidenza la struttura delle facce.

[Step 24 — Oggetti solidi e wireframe →](24-Oggetti-solidi-e-wireframe)
