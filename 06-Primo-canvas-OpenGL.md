# Step 6 — Creiamo il nostro primo canvas OpenGL

> **Commit:** `dfb35aa`

## Cosa succede in questo step

È il momento più importante finora: la finestra pygame smette di essere una semplice superficie 2D e diventa un **canvas OpenGL**, cioè una superficie gestita dalla GPU. Da questo punto in poi, tutto il disegno passa attraverso le API di OpenGL.

## Cosa cambia rispetto allo step precedente

```diff
+from OpenGL.GL import *
+from OpenGL.GLU import *

-def disegna(window):
-    window.fill([255, 255, 255])
-    pygame.display.update()
+def disegna():
+    glClearColor(1, 0, 0, 1)
+    glClear(GL_COLOR_BUFFER_BIT)
+    pygame.display.flip()

-    window = pygame.display.set_mode(window_size)
+    window = pygame.display.set_mode(window_size, DOUBLEBUF | OPENGL)

-        disegna(window)
+        disegna()
```

## Codice completo — `main.py`

```python
import pygame
from pygame.locals import *
from OpenGL.GL import *
from OpenGL.GLU import *


def disegna():
    # R=1 G=0 B=0 A=1
    glClearColor(1, 0, 0, 1)
    glClear(GL_COLOR_BUFFER_BIT)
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

## Concetti chiave

**Flag `DOUBLEBUF | OPENGL`**
Questi due flag cambiano completamente il modo in cui pygame gestisce la finestra:

- `OPENGL` — indica a pygame di creare un contesto OpenGL invece di una normale superficie 2D. Da questo momento la finestra è controllata dalla GPU.
- `DOUBLEBUF` (double buffering) — la GPU lavora su due buffer: uno *visibile* (quello che l'utente vede) e uno *nascosto* (quello su cui si disegna il frame corrente). Quando il frame è pronto, i due si scambiano. Questo elimina lo sfarfallio (*flickering*) che si vedrebbe se si disegnasse direttamente sul buffer visibile.

**`glClearColor(R, G, B, A)`**
Imposta il colore con cui verrà cancellato il canvas ad ogni frame. I valori vanno da `0.0` a `1.0` (non da 0 a 255 come in pygame). Il quarto parametro è l'alpha (trasparenza): `1` = completamente opaco.

**`glClear(GL_COLOR_BUFFER_BIT)`**
Esegue effettivamente la cancellazione, riempiendo il buffer nascosto con il colore impostato da `glClearColor`. `GL_COLOR_BUFFER_BIT` indica che vogliamo cancellare il buffer del colore (esistono altri buffer, come il depth buffer, che vedremo in seguito).

**`pygame.display.flip()`**
Con il double buffering, `update()` non funziona più. `flip()` è il comando che scambia i due buffer, rendendo visibile il frame appena disegnato. Va chiamato alla fine di ogni frame.

**CPU vs GPU**
Con pygame puro, il disegno avveniva sulla CPU (il processore principale del computer). Con OpenGL, il disegno avviene sulla **GPU** (la scheda grafica), che è ottimizzata per operazioni grafiche parallele e può gestire milioni di poligoni in tempo reale.

## Risultato

La finestra mostra uno sfondo **rosso** (R=1, G=0, B=0). Nulla di emozionante visivamente, ma internamente è avvenuto il passaggio al rendering hardware via GPU.

## Prossimo step

[Il primo triangolo →](07-Il-primo-triangolo)
