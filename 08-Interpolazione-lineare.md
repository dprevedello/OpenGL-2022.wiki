# 🌈 Step 8 — Interpolazione lineare

> **Commit:** `2bfe470` &nbsp;|&nbsp; [← Step 7](07-Il-primo-triangolo) &nbsp;|&nbsp; [Step 9 →](09-Trasformiamo-il-triangolo)

---

## 🎯 Obiettivo dello step

Assegnare un **colore diverso a ogni vertice** del triangolo. La GPU si occupa automaticamente di sfumare i colori nell'area interna — è il meccanismo alla base di ombre, sfumature e texture.

---

## 🔀 Cosa cambia rispetto allo step precedente

```diff
     glBegin(GL_TRIANGLES)
-    glColor3f(1, 0.8, 0)
+    glColor3f(1, 0, 0)
     glVertex3f(-1, -1, 0)
+    glColor3f(0, 1, 0)
     glVertex3f(0, 1, 0)
+    glColor3f(0, 0, 1)
     glVertex3f(1, -1, 0)
     glEnd()
```

---

## 📄 Codice completo — `main.py`

```python
import pygame
from pygame.locals import *
from OpenGL.GL import *
from OpenGL.GLU import *


def disegna():
    glClearColor(0, 0, 0, 1)
    glClear(GL_COLOR_BUFFER_BIT)

    glBegin(GL_TRIANGLES)
    glColor3f(1, 0, 0)        # 🔴 rosso
    glVertex3f(-1, -1, 0)
    glColor3f(0, 1, 0)        # 🟢 verde
    glVertex3f(0, 1, 0)
    glColor3f(0, 0, 1)        # 🔵 blu
    glVertex3f(1, -1, 0)
    glEnd()

    pygame.display.flip()


def main():
    pygame.init()
    window_size = (500, 500)
    window = pygame.display.set_mode(window_size, DOUBLEBUF | OPENGL)
    pygame.display.set_caption("3D Lab - ISIS Ponti")
    pygame.display.set_icon(pygame.image.load('icon.png'))

    running = True
    while running:
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False
            if event.type == pygame.KEYUP and event.key == pygame.K_ESCAPE:
                running = False
            if event.type == pygame.KEYUP and event.unicode == 'q':
                running = False
        disegna()
    pygame.quit()


if __name__ == "__main__":
    main()
```

---

## 🧠 Concetti chiave

### 🎨 Colore per vertice

Nel passo precedente `glColor3f` veniva chiamato **una sola volta** prima del blocco `glBegin`, e il colore impostato si applicava a tutti i vertici. In OpenGL "immediato", il colore è uno **stato globale** che rimane attivo finché non viene cambiato.

In questo step `glColor3f` viene chiamato immediatamente **prima di ogni `glVertex3f`**, impostando un colore diverso per ciascuno dei tre vertici:

```python
glColor3f(1, 0, 0)      # ← imposta rosso
glVertex3f(-1, -1, 0)   # ← vertice basso-sinistra usa il rosso

glColor3f(0, 1, 0)      # ← imposta verde
glVertex3f(0, 1, 0)     # ← vertice in cima usa il verde

glColor3f(0, 0, 1)      # ← imposta blu
glVertex3f(1, -1, 0)    # ← vertice basso-destra usa il blu
```

---

### 🖥️ Cos'è l'interpolazione e perché la fa la GPU?

Dopo aver ricevuto i tre vertici con i loro colori, la GPU deve calcolare il colore di **ogni singolo pixel** all'interno del triangolo. Questo avviene nella fase di **rasterizzazione** della pipeline.

![Interpolazione lineare](images/interpolazione.svg)

La GPU usa l'**interpolazione lineare baricentrica**: il colore di un punto interno al triangolo è una media pesata dei colori dei tre vertici, dove il peso dipende dalla distanza dal vertice. Un pixel al centro del triangolo riceve un terzo di rosso, un terzo di verde e un terzo di blu.

> 💡 Questo meccanismo non vale solo per i colori: la GPU interpola allo stesso modo qualsiasi attributo associato ai vertici — coordinate texture, vettori normali per l'illuminazione, qualsiasi dato passato attraverso la pipeline. È uno dei meccanismi più potenti e sfruttati della grafica 3D.

---

### ⚡ Perché è efficiente?

Calcolare l'interpolazione per milioni di pixel ogni frame sembrerebbe lentissimo — ma la GPU è progettata esattamente per questo. I suoi migliaia di core eseguono questo calcolo **in parallelo** su blocchi di pixel (tipicamente 2×2 o 4×4 alla volta), rendendo l'operazione praticamente gratuita dal punto di vista delle prestazioni.

---

## ✅ Risultato

Un triangolo sfumato 🌈: rosso in basso a sinistra, verde in cima, blu in basso a destra, con tutte le gradazioni intermedie calcolate automaticamente dalla GPU.

---

## ➡️ Prossimo step

[Step 9 — Trasformiamo il triangolo →](09-Trasformiamo-il-triangolo)
