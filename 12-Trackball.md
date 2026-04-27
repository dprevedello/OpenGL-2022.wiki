# 🖱️ Step 12 — Trackball

> **Commit:** `c853b5e` &nbsp;|&nbsp; [← Step 11](11-Aggiungiamo-lo-zoom) &nbsp;|&nbsp; [Step 13 →](13-Le-animazioni)

---

## 🎯 Obiettivo dello step

Implementare la **trackball**: trascinando il mouse con il tasto sinistro premuto si ruota liberamente l'oggetto attorno agli assi X e Y. È il primo vero controllo 3D interattivo del programma.

---

## 🔀 Cosa cambia rispetto allo step precedente

```diff
-def disegna(zoom):
+def disegna(zoom, rotx, roty):
     glMatrixMode(GL_MODELVIEW)
     glLoadIdentity()
     glTranslatef(0, 0, -5 + zoom)
+    glRotatef(-rotx, 1, 0, 0)
+    glRotatef(-roty, 0, 1, 0)

-    zoom = 0
+    zoom = 0
+    old_x, old_y, rotx, roty = 0, 0, 0, 0
+    dragging = False

+            if event.type == pygame.MOUSEBUTTONDOWN and event.button == 1:
+                dragging = True
+                old_x, old_y = event.pos
+            if event.type == pygame.MOUSEBUTTONUP and event.button == 1:
+                dragging = False
+            if event.type == pygame.MOUSEMOTION:
+                if dragging:
+                    rotx = rotx - (event.pos[1] - old_y)
+                    roty = roty - (event.pos[0] - old_x)
+                    old_x, old_y = event.pos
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


def disegna(zoom, rotx, roty):
    glClearColor(0, 0, 0, 1)
    glClear(GL_COLOR_BUFFER_BIT)

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    glTranslatef(0, 0, -5 + zoom)
    glRotatef(-rotx, 1, 0, 0)
    glRotatef(-roty, 0, 1, 0)

    glPushMatrix()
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
    old_x, old_y, rotx, roty = 0, 0, 0, 0
    dragging = False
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

            if event.type == pygame.MOUSEBUTTONDOWN and event.button == 1:
                dragging = True
                old_x, old_y = event.pos
            if event.type == pygame.MOUSEBUTTONUP and event.button == 1:
                dragging = False
            if event.type == pygame.MOUSEMOTION:
                if dragging:
                    rotx = rotx - (event.pos[1] - old_y)
                    roty = roty - (event.pos[0] - old_x)
                    old_x, old_y = event.pos
        disegna(zoom, rotx, roty)
    pygame.quit()


if __name__ == "__main__":
    main()
```

---

## 🧠 Concetti chiave

### 🖱️ Come funziona la trackball

![Trackball](images/trackball.svg)

L'idea è semplice: il **movimento orizzontale** del mouse corrisponde a una rotazione attorno all'asse **Y** (come girare la testa), e il **movimento verticale** corrisponde a una rotazione attorno all'asse **X** (come annuire). Il delta di movimento (quanti pixel si è spostato il mouse dall'ultimo frame) viene accumulato nelle variabili `rotx` e `roty`, che vengono poi passate a `glRotatef` ogni frame.

---

### 🔘 Lo stato `dragging`

La rotazione deve avvenire solo mentre il tasto sinistro è **tenuto premuto**, non ad ogni movimento del mouse. Viene usata una variabile booleana `dragging` come interruttore:

```python
# Tasto premuto → attiva il drag e salva la posizione iniziale
if event.type == pygame.MOUSEBUTTONDOWN and event.button == 1:
    dragging = True
    old_x, old_y = event.pos   # ← posizione di partenza

# Tasto rilasciato → disattiva
if event.type == pygame.MOUSEBUTTONUP and event.button == 1:
    dragging = False

# Movimento → calcola il delta solo se dragging è attivo
if event.type == pygame.MOUSEMOTION:
    if dragging:
        rotx -= (event.pos[1] - old_y)   # delta Y mouse → rotX
        roty -= (event.pos[0] - old_x)   # delta X mouse → rotY
        old_x, old_y = event.pos         # ← aggiorna per il prossimo evento
```

> 💡 Notare `old_x, old_y = event.pos` alla fine del blocco `MOUSEMOTION`: è fondamentale aggiornare il punto di riferimento ad ogni evento, altrimenti il delta si accumulerebbe rispetto alla posizione iniziale del drag invece che al frame precedente, causando rotazioni enormi.

---

### 📐 L'ordine delle rotazioni in `disegna`

```python
glTranslatef(0, 0, -5 + zoom)   # 1. posiziona a distanza 5 dalla camera
glRotatef(-rotx, 1, 0, 0)       # 2. ruota attorno X (pitch)
glRotatef(-roty, 0, 1, 0)       # 3. ruota attorno Y (yaw)
```

Le rotazioni vengono applicate **prima** della traslazione (come sempre nelle matrici OpenGL: l'ultima istruzione scritta è la prima applicata). Questo significa che l'oggetto ruota attorno al proprio centro, non attorno all'origine della scena. Il segno negativo inverte la direzione per rendere il trascinamento intuitivo (dragging a destra ruota l'oggetto in senso antiorario guardandolo dall'alto).

---

## ✅ Risultato

🖱️ Trascinando con il tasto sinistro si ruota liberamente il triangolo in 3D. Combinato con la rotella per lo zoom, la scena è ora completamente interattiva.

---

## ➡️ Prossimo step

[Step 13 — Le animazioni →](13-Le-animazioni)
