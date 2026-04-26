# 🔄 Step 9 — Trasformiamo il triangolo

> **Commit:** `f81ac8a` &nbsp;|&nbsp; [← Step 8](08-Interpolazione-lineare) &nbsp;|&nbsp; [Step 10 →](10-Trasformazione-prospettica)

---

## 🎯 Obiettivo dello step

Applicare al triangolo le tre trasformazioni fondamentali della grafica 3D: **rotazione**, **scala** e **traslazione**. Si introduce inoltre il concetto di **matrix stack** con `glPushMatrix` e `glPopMatrix`.

---

## 🔀 Cosa cambia rispetto allo step precedente

```diff
+    glPushMatrix()
+
+    glRotatef(10, 0, 0, 1)
+    glScalef(0.7, 0.5, 1)
+    glTranslatef(0, 0, -1.0)
+    glTranslatef(0, 0.5, 0)
+
     glBegin(GL_TRIANGLES)
     ...
     glEnd()
+
+    glPopMatrix()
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

    glPushMatrix()

    glRotatef(10, 0, 0, 1)
    glScalef(0.7, 0.5, 1)
    glTranslatef(0, 0, -1.0)
    glTranslatef(0, 0.5, 0)

    glBegin(GL_TRIANGLES)
    glColor3f(1, 0, 0)
    glVertex3f(-1, -1, 0)
    glColor3f(0, 1, 0)
    glVertex3f(0, 1, 0)
    glColor3f(0, 0, 1)
    glVertex3f(1, -1, 0)
    glEnd()

    glPopMatrix()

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

### 📐 Le matrici di trasformazione

In OpenGL tutte le trasformazioni geometriche — rotazione, scala, traslazione — sono rappresentate da **matrici 4×4**. Quando chiami `glRotatef`, `glScalef` o `glTranslatef`, OpenGL costruisce la matrice corrispondente e la **moltiplica** alla matrice corrente.

La posizione finale di ogni vertice si ottiene moltiplicando le coordinate del vertice per la matrice risultante. Tutto questo calcolo avviene sulla GPU in modo estremamente efficiente.

![Matrix Stack](images/matrix-stack.svg)

---

### 📦 Matrix Stack: `glPushMatrix` e `glPopMatrix`

OpenGL mantiene internamente uno **stack** (pila) di matrici. Le operazioni di push e pop funzionano come i parantesi in matematica: delimitano una zona in cui le trasformazioni sono locali e non "inquinano" il resto della scena.

| Funzione | Effetto |
|----------|---------|
| `glPushMatrix()` | Copia la matrice corrente in cima allo stack e la "isola" |
| `glPopMatrix()` | Rimuove la copia dall'alto dello stack, ripristinando lo stato precedente |

Questo è fondamentale quando si disegnano più oggetti: ogni oggetto può avere le sue trasformazioni senza influenzare gli altri.

---

### 🔄 Le tre funzioni di trasformazione

**`glRotatef(angolo, x, y, z)`** — ruota di `angolo` gradi attorno all'asse definito dal vettore `(x, y, z)`:

```python
glRotatef(10, 0, 0, 1)   # ruota 10° attorno all'asse Z (piano XY)
glRotatef(45, 1, 0, 0)   # ruota 45° attorno all'asse X (pitch)
glRotatef(30, 0, 1, 0)   # ruota 30° attorno all'asse Y (yaw)
```

**`glScalef(x, y, z)`** — scala lungo i tre assi. Valori < 1 rimpiccioliscono, valori > 1 ingrandiscono:

```python
glScalef(0.7, 0.5, 1)   # schiaccia a 70% in X e 50% in Y, invariato in Z
glScalef(2, 2, 2)        # raddoppia in tutte le direzioni
```

**`glTranslatef(x, y, z)`** — sposta l'origine del sistema di riferimento:

```python
glTranslatef(0, 0.5, 0)    # sposta in su di 0.5 unità
glTranslatef(0, 0, -5.0)   # sposta "dentro" lo schermo di 5 unità
```

---

### ⚠️ L'ordine delle trasformazioni conta

Le trasformazioni si applicano nell'ordine **inverso** rispetto a come compaiono nel codice, perché la moltiplicazione matriciale non è commutativa. Nel codice:

```python
glRotatef(10, 0, 0, 1)    # 3° applicata
glScalef(0.7, 0.5, 1)     # 2° applicata
glTranslatef(0, 0, -1.0)  # 1° applicata (prima di tutto)
glTranslatef(0, 0.5, 0)   # 0° applicata (prima ancora)
```

> 💡 Un modo per ricordarlo: l'ultima trasformazione scritta è la prima applicata all'oggetto. Pensa alle istruzioni come a operazioni "che si avvolgono attorno" all'oggetto dal basso verso l'alto.

---

## ✅ Risultato

Il triangolo appare ruotato di 10° e ridimensionato, spostato leggermente verso l'alto. I colori interpolati rimangono invariati.

---

## ➡️ Prossimo step

[Step 10 — Trasformazione prospettica →](10-Trasformazione-prospettica)
