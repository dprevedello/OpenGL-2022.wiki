# 🔍 Step 11 — Aggiungiamo lo zoom

> **Commit:** `99f2e32` &nbsp;|&nbsp; [← Step 10](10-Trasformazione-prospettica) &nbsp;|&nbsp; [Step 12 →](12-Trackball)

---

## 🎯 Obiettivo dello step

Collegare la **rotella del mouse** e i tasti `+` / `-` a uno zoom che avvicina o allontana la scena. Si introduce la separazione corretta tra le due matrici fondamentali di OpenGL: `GL_PROJECTION` e `GL_MODELVIEW`.

---

## 🔀 Cosa cambia rispetto allo step precedente

```diff
+def triangolo():
+    glBegin(GL_TRIANGLES)
+    ...
+    glEnd()

-def disegna():
+def disegna(zoom):
     glClearColor(0, 0, 0, 1)
     glClear(GL_COLOR_BUFFER_BIT)
+    glMatrixMode(GL_MODELVIEW)
+    glLoadIdentity()
+    glTranslatef(0, 0, zoom)
     glPushMatrix()
     ...
-    glBegin(GL_TRIANGLES) ... glEnd()
+    triangolo()
     glPopMatrix()

+    glMatrixMode(GL_PROJECTION)
     gluPerspective(45, width / height, 0.1, 50.0)

+    zoom = 0
     ...
+    if rotella su o tasto +:  zoom += 0.5
+    if rotella giù o tasto -: zoom -= 0.5
-    disegna()
+    disegna(zoom)
```

---

## 📄 Codice completo — `main.py`

```python
import pygame
from pygame.locals import *
from OpenGL.GL import *
from OpenGL.GLU import *


def triangolo():
    glBegin(GL_TRIANGLES)
    glColor3f(1, 0, 0)
    glVertex3f(-1, -1, 0)
    glColor3f(0, 1, 0)
    glVertex3f(0, 1, 0)
    glColor3f(0, 0, 1)
    glVertex3f(1, -1, 0)
    glEnd()


def disegna(zoom):
    glClearColor(0, 0, 0, 1)
    glClear(GL_COLOR_BUFFER_BIT)

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    glTranslatef(0, 0, zoom)

    glPushMatrix()
    glRotatef(10, 0, 0, 1)
    glScalef(0.7, 0.5, 1)
    glTranslatef(0, 0, -1.0)
    glTranslatef(0, 0.5, 0)
    triangolo()
    glPopMatrix()

    pygame.display.flip()


def main():
    pygame.init()
    window_size = width, height = 500, 500
    window = pygame.display.set_mode(window_size, DOUBLEBUF | OPENGL)
    pygame.display.set_caption("3D Lab - ISIS Ponti")
    pygame.display.set_icon(pygame.image.load('icon.png'))

    glMatrixMode(GL_PROJECTION)
    gluPerspective(45, width / height, 0.1, 50.0)

    zoom = 0
    running = True
    while running:
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False
            if event.type == pygame.KEYUP and event.key == pygame.K_ESCAPE:
                running = False
            if event.type == pygame.KEYUP and event.unicode == 'q':
                running = False

            if event.type == pygame.MOUSEBUTTONDOWN and event.button == 4 or \
               event.type == pygame.KEYDOWN and event.key == pygame.K_PLUS:
                zoom += 0.5
            if event.type == pygame.MOUSEBUTTONDOWN and event.button == 5 or \
               event.type == pygame.KEYDOWN and event.key == pygame.K_MINUS:
                zoom -= 0.5
        disegna(zoom)
    pygame.quit()


if __name__ == "__main__":
    main()
```

---

## 🧠 Concetti chiave

### 🗂️ Le due matrici fondamentali di OpenGL

OpenGL gestisce due matrici separate che svolgono ruoli distinti. In questo step finalmente le separiamo correttamente con `glMatrixMode`:

![Matrici e zoom](images/matrix-modes-zoom.svg)

**`GL_PROJECTION`** — la matrice "fotocamera". Definisce come il mondo 3D viene proiettato sullo schermo 2D (FOV, aspect ratio, near/far). Si imposta **una sola volta** all'avvio e non cambia frame per frame.

**`GL_MODELVIEW`** — la matrice "scena". Definisce dove si trovano gli oggetti nel mondo e come sono orientati. Va **resettata ogni frame** con `glLoadIdentity()` prima di applicare le trasformazioni dell'oggetto corrente.

---

### 🔁 `glMatrixMode(mode)`

Seleziona quale delle due matrici è quella "attiva", ovvero quella su cui agiscono le successive chiamate a `glTranslatef`, `glRotatef`, ecc.:

```python
# All'avvio: imposta la proiezione
glMatrixMode(GL_PROJECTION)
gluPerspective(45, width / height, 0.1, 50.0)

# Ogni frame: lavora sulla scena
glMatrixMode(GL_MODELVIEW)
glLoadIdentity()
glTranslatef(0, 0, zoom)
```

**`glLoadIdentity()`** — carica la **matrice identità** (equivalente a "nessuna trasformazione") nella matrice corrente, annullando tutto ciò che c'era prima. È fondamentale chiamarla all'inizio di ogni frame prima di posizionare gli oggetti, altrimenti le trasformazioni si **accumulerebbero** frame per frame.

---

### 🖱️ Gestione degli eventi mouse — rotella

In pygame, la rotella del mouse genera eventi `MOUSEBUTTONDOWN` con un numero di bottone specifico:

| `event.button` | Significato |
|:--------------:|-------------|
| `1` | Click sinistro |
| `2` | Click centrale (rotella premuta) |
| `3` | Click destro |
| `4` | Rotella in su 🔼 |
| `5` | Rotella in giù 🔽 |

```python
if event.type == pygame.MOUSEBUTTONDOWN and event.button == 4 or \
   event.type == pygame.KEYDOWN and event.key == pygame.K_PLUS:
    zoom += 0.5
```

Notare il pattern `condizione_mouse or condizione_tastiera`: in questo modo la stessa azione è accessibile in due modi diversi, migliorando l'usabilità.

---

### 🏗️ Refactoring: la funzione `triangolo()`

Il codice del triangolo viene estratto in una funzione dedicata `triangolo()`. Questo è il primo passo verso un'organizzazione più pulita: presto ogni oggetto della scena avrà la sua funzione (o la sua classe). Separare il "cosa disegna" dal "come è posizionato" rende il codice più leggibile e riutilizzabile.

---

### 🔍 Come funziona lo zoom

Lo zoom non è implementato cambiando il FOV (che distorcerebbe la prospettiva), ma **traslando la scena sull'asse Z** nella matrice ModelView:

```python
glTranslatef(0, 0, zoom)   # zoom > 0 → avvicina, zoom < 0 → allontana
```

Spostare il mondo verso la "fotocamera" (zoom positivo) è visivamente equivalente ad avvicinarsi, ma è molto più semplice da implementare di spostare il punto di vista.

---

## ✅ Risultato

La scena risponde alla rotella del mouse 🖱️ e ai tasti `+` / `-`: ruotare la rotella in su avvicina il triangolo, in giù lo allontana. Le trasformazioni di proiezione e di modello sono ora correttamente separate.

---

## ➡️ Prossimo step

Nel prossimo step (**Trackball**) implementeremo la rotazione interattiva dell'oggetto con il trascinamento del mouse — il vero controllo 3D.

[Step 12 — Trackball →](12-Trackball)
