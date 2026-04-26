# 🔺 Step 7 — Il primo triangolo

> **Commit:** `7be13f3` &nbsp;|&nbsp; [← Step 6](06-Primo-canvas-OpenGL) &nbsp;|&nbsp; [Step 8 →](08-Interpolazione-lineare)

---

## 🎯 Obiettivo dello step

Disegnare il primo oggetto geometrico: un **triangolo giallo** su sfondo nero. Si introducono i concetti fondamentali di OpenGL: le **primitive**, i **vertici** e il **colore**.

---

## 🔀 Cosa cambia rispetto allo step precedente

```diff
-    glClearColor(1, 0, 0, 1)   # sfondo rosso
+    glClearColor(0, 0, 0, 1)   # sfondo nero
     glClear(GL_COLOR_BUFFER_BIT)

+    glBegin(GL_TRIANGLES)
+    glColor3f(1, 0.8, 0)
+    glVertex3f(-1, -1, 0)
+    glVertex3f( 0,  1, 0)
+    glVertex3f( 1, -1, 0)
+    glEnd()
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
    glColor3f(1, 0.8, 0)
    glVertex3f(-1, -1, 0)
    glVertex3f( 0,  1, 0)
    glVertex3f( 1, -1, 0)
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

### 🏗️ La pipeline di rendering OpenGL

Prima di vedere le singole funzioni, è utile capire il **percorso** che compie un triangolo dalla CPU allo schermo:

![Pipeline OpenGL](images/opengl-pipeline.svg)

In questo step stiamo nella fase più a sinistra: inviamo i **vertici** alla GPU con il vecchio metodo "immediato" (`glBegin`/`glEnd`). Nei prossimi step scriveremo direttamente gli **shader** in GLSL per controllare le fasi centrali della pipeline.

---

### 📐 Il sistema di coordinate OpenGL

![Sistema di coordinate e triangolo](images/coordinate-system.svg)

OpenGL usa un sistema di coordinate chiamato **NDC — Normalized Device Coordinates**. Lo spazio visibile va da `-1.0` a `+1.0` su tutti gli assi:

| Coordinata | Significato |
|------------|-------------|
| `x = -1` | bordo sinistro della finestra |
| `x = +1` | bordo destro |
| `y = -1` | bordo inferiore |
| `y = +1` | bordo superiore |
| `z` | profondità (verso o lontano dallo schermo) |

Qualsiasi punto fuori dall'intervallo `[-1, +1]` non è visibile. Nei prossimi step introdurremo le **matrici di trasformazione** che permettono di usare coordinate più naturali (es. in metri) e lasciare a OpenGL la conversione in NDC.

---

### 🔲 `glBegin()` e `glEnd()`

Tutto ciò che si vuole disegnare va racchiuso tra queste due chiamate:

```python
glBegin(GL_TRIANGLES)   # 👈 inizio blocco vertici
# ... definizione vertici ...
glEnd()                 # 👈 fine blocco, la GPU riceve i dati
```

`glBegin` riceve come argomento il tipo di **primitiva**. Le più comuni sono:

| Costante | Descrizione | Vertici necessari |
|----------|-------------|:-----------------:|
| `GL_TRIANGLES` | Ogni gruppo di 3 vertici → un triangolo | multiplo di 3 |
| `GL_LINES` | Ogni coppia di vertici → una linea | multiplo di 2 |
| `GL_POINTS` | Ogni vertice → un punto | qualsiasi |
| `GL_QUADS` | Ogni gruppo di 4 vertici → un quadrilatero | multiplo di 4 |

> 🔺 Il **triangolo** è la primitiva fondamentale della grafica 3D moderna. Qualunque forma complessa — una sfera, un volto umano, un'auto — è composta da migliaia o milioni di triangoli. Si usa il triangolo (e non il quadrilatero) perché **tre punti definiscono sempre un piano unico**: non si può avere un triangolo "storto", cosa che invece può accadere con i quad.

---

### 📍 `glVertex3f(x, y, z)`

Definisce la posizione di un vertice nello spazio 3D. Il suffisso `3f` significa "3 valori float":

```python
glVertex3f(-1, -1, 0)   # ↙ basso sinistra
glVertex3f( 0,  1, 0)   # ↑ cima centro
glVertex3f( 1, -1, 0)   # ↘ basso destra
```

> 💡 OpenGL disegna i vertici nell'ordine in cui vengono forniti. L'ordine — orario o antiorario — determina quale è il "fronte" del triangolo. Questo è importante quando si abilita il **backface culling** (step 19).

---

### 🎨 `glColor3f(R, G, B)`

Imposta il colore corrente per i vertici successivi. I valori vanno da `0.0` a `1.0`:

```python
glColor3f(1, 0.8, 0)   # 🟡 giallo-oro
glColor3f(1, 0,   0)   # 🔴 rosso
glColor3f(0, 0,   1)   # 🔵 blu
glColor3f(1, 1,   1)   # ⬜ bianco
```

In questo step il colore è unico per tutto il triangolo. Nel **prossimo step** assegneremo colori diversi a ogni vertice e vedremo come OpenGL **interpola automaticamente** i colori nel mezzo — è il meccanismo che sta alla base di ombre, sfumature e texture.

---

## ✅ Risultato

Un triangolo **giallo-oro** 🟡 su sfondo nero, che occupa quasi tutta la finestra.

---

## ➡️ Prossimo step

Nel prossimo step (**Interpolazione lineare**) vedremo come assegnare un colore diverso a ogni vertice per ottenere sfumature automatiche — il primo assaggio della vera potenza della GPU.
