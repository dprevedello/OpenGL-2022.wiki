# 🏗️ Step 16 — Passiamo alla OOP

> **Commit:** `931875e` &nbsp;|&nbsp; [← Step 15](15-Impostiamo-il-frame-rate) &nbsp;|&nbsp; [Step 17 →](17-Resize-e-full-screen)

---

## 🎯 Obiettivo dello step

**Refactoring completo**: tutto lo stato del programma e tutta la logica di rendering vengono raccolti nella classe `Scena`. Il game loop in `main()` si riduce a una sequenza di chiamate pulite e leggibili.

---

## 🔀 Cosa cambia rispetto allo step precedente

Il codice viene **completamente ristrutturato**. Le variabili globali sparpagliate in `main()` diventano attributi di `Scena`, e le funzioni `disegna()` e la logica FPS diventano metodi della classe.

---

## 📄 Codice completo — `main.py`

```python
from pygameGUI import *
import pygame
from pygame.locals import *
from OpenGL.GL import *
from OpenGL.GLU import *


class Scena:

    def __init__(self, width, height, frame_rate):
        self.frame_rate = frame_rate
        self.zoom = 0
        self.old_x, self.old_y = 0, 0
        self.rotx, self.roty = 0, 0
        self.dragging = False
        self.animate = False
        self.animation_angle = 0
        # FPS: media mobile su 4 finestre da 0.5s
        self.fps = [frame_rate / 2] * 4
        self.fps_timer = pygame.USEREVENT
        pygame.time.set_timer(self.fps_timer, 500)
        self.clock = pygame.time.Clock()

        self._build_2D_interface(width, height)
        self.setup(width, height)

    def _build_2D_interface(self, width, height):
        self.fps_text = Gl2D_Text("")
        self.top_bar  = FoldableBar({'fps': self.fps_text}, foldButton=False)
        self.canvas2D = Gl2D_Canvas((width, height)).addWidget(self.top_bar)
        self.update_FPS()

    def setup(self, width, height):
        glMatrixMode(GL_PROJECTION)
        glLoadIdentity()
        gluPerspective(45, width / height, 0.1, 50.0)

    def _pre_draw(self):
        self.fps[0] += 1
        glClearColor(0, 0, 0, 1)
        glClear(GL_COLOR_BUFFER_BIT)
        glMatrixMode(GL_MODELVIEW)
        glLoadIdentity()
        glTranslatef(0, 0, -5 + self.zoom)
        glRotatef(-self.rotx, 1, 0, 0)
        glRotatef(-self.roty, 0, 1, 0)

    def draw(self):
        self._pre_draw()
        glRotatef(self.animation_angle, 0, 1, 0)
        if self.animate:
            self.animation_angle += (360 / 5 / self.frame_rate)
        glPushMatrix()
        triangolo()
        glPopMatrix()
        self.canvas2D.draw()
        self._post_draw()

    def _post_draw(self):
        pygame.display.flip()
        self.clock.tick(self.frame_rate)

    def zoom_in(self):   self.zoom += 0.5
    def zoom_out(self):  self.zoom -= 0.5

    def trackball(self, dragging, position=None):
        self.dragging = dragging
        if position:
            self.old_x, self.old_y = position

    def update_trackball(self, position):
        if self.dragging:
            self.rotx -= (position[1] - self.old_y)
            self.roty -= (position[0] - self.old_x)
            self.old_x, self.old_y = position

    def toggle_animation(self):
        self.animate = not self.animate

    def update_FPS(self):
        self.fps_text.setText(f"{sum(self.fps)/4*2:.1f} FPS")
        self.fps = [0, self.fps[0], self.fps[1], self.fps[2]]


def triangolo():
    glBegin(GL_TRIANGLES)
    glColor3f(1, 0, 0); glVertex3f(-1, -1, 0)
    glColor3f(0, 1, 0); glVertex3f( 0,  1, 0)
    glColor3f(0, 0, 1); glVertex3f( 1, -1, 0)
    glEnd()


def main():
    pygame.init()
    window_size = width, height = 500, 500
    window = pygame.display.set_mode(window_size, DOUBLEBUF | OPENGL)
    pygame.display.set_caption("3D Lab - ISIS Ponti")
    pygame.display.set_icon(pygame.image.load('icon.png'))

    scena = Scena(width, height, 60)

    running = True
    while running:
        for event in pygame.event.get():
            if event.type == pygame.QUIT:                              running = False
            if event.type == pygame.KEYUP and event.key == pygame.K_ESCAPE: running = False
            if event.type == pygame.KEYUP and event.unicode == 'q':   running = False

            if event.type == pygame.MOUSEBUTTONDOWN and event.button == 4 or \
               event.type == pygame.KEYDOWN and event.key == pygame.K_PLUS:
                scena.zoom_in()
            if event.type == pygame.MOUSEBUTTONDOWN and event.button == 5 or \
               event.type == pygame.KEYDOWN and event.key == pygame.K_MINUS:
                scena.zoom_out()

            if event.type == pygame.MOUSEBUTTONDOWN and event.button == 1:
                scena.trackball(True, event.pos)
            if event.type == pygame.MOUSEBUTTONUP and event.button == 1:
                scena.trackball(False)
            if event.type == pygame.MOUSEMOTION:
                scena.update_trackball(event.pos)

            if event.type == pygame.KEYUP and event.unicode == 'a':
                scena.toggle_animation()
            if event.type == scena.fps_timer:
                scena.update_FPS()

        scena.draw()
    pygame.quit()
```

---

## 🧠 Concetti chiave

### 🏛️ Perché la OOP?

![Classe Scena](images/oop-scena.svg)

Con l'approccio procedurale il game loop passava una lista sempre più lunga di parametri a `disegna()` e le variabili di stato erano disperse in `main()`. La classe `Scena` risolve questo raccogliendo **stato e comportamento** nello stesso posto. Il loop si riduce a:

```python
scena = Scena(width, height, 60)   # una riga di inizializzazione
while running:
    # ... gestione eventi con chiamate pulite ...
    scena.draw()                   # una riga di rendering
```

---

### 🔒 Metodi pubblici vs privati (convenzione `_`)

In Python non esiste una vera restrizione di accesso, ma per convenzione i metodi il cui nome inizia con `_` sono considerati **privati** (implementazione interna) e non dovrebbero essere chiamati dall'esterno:

```python
# Pubblici — chiamati dal game loop in main()
scena.draw()
scena.zoom_in()
scena.toggle_animation()

# Privati — usati solo all'interno della classe
self._pre_draw()
self._post_draw()
self._build_2D_interface()
```

---

### 📊 Media mobile per gli FPS

Il calcolo degli FPS è migliorato con una **media mobile su 4 finestre** da 0.5s ciascuna (2 secondi totali):

```python
self.fps = [frame_rate / 2] * 4   # inizializza con 4 valori plausibili

def update_FPS(self):
    # media delle ultime 4 finestre, ×2 perché ogni finestra dura 0.5s
    self.fps_text.setText(f"{sum(self.fps)/4*2:.1f} FPS")
    # scorre i valori: il più vecchio cade, il nuovo entra
    self.fps = [0, self.fps[0], self.fps[1], self.fps[2]]
```

Questo produce un valore molto più stabile rispetto alla singola finestra da 0.5s del passo precedente.

---

### ⏰ `pygame.USEREVENT` e `pygame.time.set_timer`

Per aggiornare il testo FPS ogni 0.5s si usa il sistema di timer di pygame:

```python
self.fps_timer = pygame.USEREVENT          # ID dell'evento personalizzato
pygame.time.set_timer(self.fps_timer, 500) # lancia l'evento ogni 500ms
```

Nel loop, l'evento viene intercettato come qualsiasi altro:

```python
if event.type == scena.fps_timer:
    scena.update_FPS()
```

Questo approccio è più elegante del confronto `time.time() - t0 >= 0.5` usato prima: si integra nel sistema di eventi di pygame invece di aggiungere logica ad ogni frame.

---

## ✅ Risultato

Il codice è più pulito e organizzato. Comportamento identico al passo precedente, ma la struttura è ora pronta per essere estesa nei prossimi step.

---

## ➡️ Prossimo step

[Step 17 — Resize e full screen →](17-Resize-e-full-screen)
