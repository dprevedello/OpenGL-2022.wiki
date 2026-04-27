# 📊 Step 14 — Contatore di FPS

> **Commit:** `321924f` &nbsp;|&nbsp; [← Step 13](13-Le-animazioni) &nbsp;|&nbsp; [Step 15 →](15-Impostiamo-il-frame-rate)

---

## 🎯 Obiettivo dello step

Visualizzare il contatore degli **FPS** (fotogrammi al secondo) sovrapposto alla scena 3D. Si introduce il file `pygameGUI.py` con le classi per il rendering 2D su canvas OpenGL.

---

## 🔀 Cosa cambia rispetto allo step precedente

```diff
+from pygameGUI import *
+import time

-def disegna(zoom, rotx, roty, animate):
+def disegna(zoom, rotx, roty, animate, canvas2D):
     ...
+    canvas2D.draw()

+    fps_text = Gl2D_Text("0 FPS")
+    top_bar = FoldableBar({'fps': fps_text}, foldButton=False)
+    canvas2D = Gl2D_Canvas(window_size).addWidget(top_bar)

+    fps = 0
+    t0 = time.time()

+        fps += 1
+        if time.time() - t0 >= 0.5:
+            fps_text.setText(f"{fps*2} FPS")
+            fps = 0
+            t0 = time.time()
```

---

## 📄 Codice — `main.py` (parti rilevanti)

```python
from pygameGUI import *
import time

def disegna(zoom, rotx, roty, animate, canvas2D):
    # ... (3D invariato) ...
    canvas2D.draw()        # ← disegna l'overlay 2D sopra la scena 3D
    pygame.display.flip()

def main():
    # ...
    fps_text = Gl2D_Text("0 FPS")
    top_bar  = FoldableBar({'fps': fps_text}, foldButton=False)
    canvas2D = Gl2D_Canvas(window_size).addWidget(top_bar)

    fps = 0
    t0 = time.time()
    running = True
    while running:
        # ... (eventi invariati) ...
        fps += 1
        if time.time() - t0 >= 0.5:
            fps_text.setText(f"{fps*2} FPS")
            fps = 0
            t0 = time.time()
        disegna(zoom, rotx, roty, animate, canvas2D)
```

---

## 🧠 Concetti chiave

### 📐 Architettura: 2D sopra il 3D

![Interfaccia 2D](images/gui-2d.svg)

OpenGL lavora interamente in 3D, ma è possibile disegnare elementi 2D sopra la scena usando `glWindowPos2d` + `glDrawPixels`. L'idea è: il testo viene prima renderizzato da pygame in una surface 2D, poi i pixel vengono copiati nel framebuffer OpenGL nella posizione esatta desiderata, **dopo** il disegno della scena 3D.

---

### ⏱️ Misura degli FPS

![FPS Timer](images/fps-timer.svg)

Il contatore usa una finestra temporale di **0.5 secondi**: si conta quanti frame vengono completati in quel periodo, poi si moltiplica per 2 per ottenere gli FPS:

```python
fps += 1                          # incrementa ad ogni frame

if time.time() - t0 >= 0.5:      # ogni mezzo secondo
    fps_text.setText(f"{fps*2} FPS")  # es. 30 frames × 2 = 60 FPS
    fps = 0                       # reset contatore
    t0 = time.time()              # reset timer
```

Usare una finestra da 0.5s (invece di misurare singoli frame) produce un valore più stabile e leggibile, meno soggetto a picchi momentanei.

---

### 🏗️ Le classi di `pygameGUI.py`

| Classe | Ruolo |
|--------|-------|
| `Gl2D_Text` | Renderizza testo pygame come texture OpenGL. Supporta bordi, sfondi colorati, hover e click |
| `FoldableBar` | Barra orizzontale di widget, posizionabile in alto o in basso, con pulsante di chiusura opzionale |
| `Gl2D_Canvas` | Contenitore principale che gestisce tutti i widget e li disegna in ordine |

La gerarchia è: `Gl2D_Canvas` → contiene `FoldableBar` → contiene `Gl2D_Text`.

---

### 🔗 Metodo a catena (fluent interface)

```python
canvas2D = Gl2D_Canvas(window_size).addWidget(top_bar)
```

`addWidget()` restituisce `self` (il canvas stesso), permettendo di concatenare le chiamate su una riga. Questo stile — chiamato *fluent interface* — rende il codice più compatto quando si configurano oggetti complessi.

---

## ✅ Risultato

In alto a sinistra compare il contatore FPS che si aggiorna ogni 0.5 secondi. Tutta l'interazione precedente (trackball, zoom, animazione) continua a funzionare.

---

## ➡️ Prossimo step

[Step 15 — Impostiamo il frame rate →](15-Impostiamo-il-frame-rate)
