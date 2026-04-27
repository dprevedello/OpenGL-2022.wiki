# 🎬 Step 13 — Le animazioni

> **Commit:** `57897ba` &nbsp;|&nbsp; [← Step 12](12-Trackball) &nbsp;|&nbsp; [Step 14 →](14-Contatore-di-FPS)

---

## 🎯 Obiettivo dello step

Aggiungere una **rotazione automatica** dell'oggetto, attivabile e disattivabile con il tasto `a`. L'angolo di rotazione si accumula frame dopo frame, producendo un'animazione continua.

---

## 🔀 Cosa cambia rispetto allo step precedente

```diff
+animation_angle = 0

-def disegna(zoom, rotx, roty):
+def disegna(zoom, rotx, roty, animate):
     ...
+    global animation_angle
+    glRotatef(animation_angle, 0, 1, 0)
+    if animate:
+        animation_angle += 0.02

+    animate = False

+            if event.type == pygame.KEYUP and event.unicode == 'a':
+                animate = not animate

-        disegna(zoom, rotx, roty)
+        disegna(zoom, rotx, roty, animate)
```

---

## 📄 Codice completo — `main.py`

```python
import pygame
from pygame.locals import *
from OpenGL.GL import *
from OpenGL.GLU import *

animation_angle = 0


def triangolo():
    glBegin(GL_TRIANGLES)
    glColor3f(1, 0, 0)
    glVertex3f(-1, -1, 0)
    glColor3f(0, 1, 0)
    glVertex3f(0, 1, 0)
    glColor3f(0, 0, 1)
    glVertex3f(1, -1, 0)
    glEnd()


def disegna(zoom, rotx, roty, animate):
    glClearColor(0, 0, 0, 1)
    glClear(GL_COLOR_BUFFER_BIT)

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    glTranslatef(0, 0, -5 + zoom)
    glRotatef(-rotx, 1, 0, 0)
    glRotatef(-roty, 0, 1, 0)

    global animation_angle
    glRotatef(animation_angle, 0, 1, 0)
    if animate:
        animation_angle += 0.02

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
    animate = False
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

            if event.type == pygame.KEYUP and event.unicode == 'a':
                animate = not animate

        disegna(zoom, rotx, roty, animate)
    pygame.quit()


if __name__ == "__main__":
    main()
```

---

## 🧠 Concetti chiave

### 🔄 L'angolo come variabile globale accumulata

La chiave dell'animazione è che `animation_angle` non viene resettato ogni frame, ma **si accumula**:

```python
animation_angle = 0          # parte da 0 all'avvio

# ogni frame, se animate è True:
animation_angle += 0.02      # cresce di 0.02 gradi per frame
```

Dopo 18.000 frame (a velocità non limitata) l'angolo ha compiuto un giro completo (360°). L'oggetto ruota continuamente perché `glRotatef(animation_angle, 0, 1, 0)` viene chiamato ogni frame con un angolo sempre diverso.

> ⚠️ In questo step la velocità dell'animazione **dipende dall'FPS**: su una macchina veloce l'oggetto gira più in fretta, su una lenta più piano. Nei prossimi step risolveremo questo problema legando l'incremento al frame rate.

---

### 🔁 Toggle con `not`

Il pattern `animate = not animate` è il modo più compatto per alternare un valore booleano:

```python
# Prima pressione di 'a': False → True  (animazione ON)
# Seconda pressione:       True → False (animazione OFF)
# Terza pressione:         False → True (animazione ON)
```

---

### 🌍 La keyword `global`

`animation_angle` è definita a livello di modulo (fuori da tutte le funzioni). Per **modificarla** dall'interno di `disegna()` è necessario dichiararla `global`, altrimenti Python creerebbe una variabile locale con lo stesso nome:

```python
global animation_angle    # ← senza questa riga, animation_angle += 0.02
animation_angle += 0.02   #   crea una variabile locale e non modifica quella globale
```

> 💡 L'uso di variabili globali è considerato una cattiva pratica perché rende il codice difficile da mantenere. Nei prossimi step sostituiremo questo approccio raccogliendo tutto lo stato nella classe `Scena`.

---

## ✅ Risultato

Premendo `a` l'oggetto inizia a ruotare automaticamente attorno all'asse Y. Premendolo di nuovo si ferma. La trackball e lo zoom continuano a funzionare anche durante l'animazione.

---

## ➡️ Prossimo step

[Step 14 — Contatore di FPS →](14-Contatore-di-FPS)
