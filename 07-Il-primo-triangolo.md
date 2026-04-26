# Step 7 — Il primo triangolo

> **Commit:** `7be13f3`

## Cosa succede in questo step

Viene disegnato il primo oggetto geometrico: un triangolo giallo su sfondo nero. Si introducono i concetti fondamentali di OpenGL: le **primitive**, i **vertici** e il **colore per vertice**.

## Cosa cambia rispetto allo step precedente

```diff
-    glClearColor(1, 0, 0, 1)
+    glClearColor(0, 0, 0, 1)
     glClear(GL_COLOR_BUFFER_BIT)
 
+    glBegin(GL_TRIANGLES)
+    glColor3f(1, 0.8, 0)
+    glVertex3f(-1, -1, 0)
+    glVertex3f(0, 1, 0)
+    glVertex3f(1, -1, 0)
+    glEnd()
```

## Codice completo — `main.py`

```python
import pygame
from pygame.locals import *
from OpenGL.GL import *
from OpenGL.GLU import *


def disegna():
    # R=0 G=0 B=0 A=1
    glClearColor(0, 0, 0, 1)
    glClear(GL_COLOR_BUFFER_BIT)

    glBegin(GL_TRIANGLES)
    glColor3f(1, 0.8, 0)
    glVertex3f(-1, -1, 0)
    glVertex3f(0, 1, 0)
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

## Concetti chiave

**`glBegin()` / `glEnd()`**
Tutto ciò che si vuole disegnare con OpenGL immediato va racchiuso tra queste due chiamate. `glBegin` riceve come argomento il tipo di *primitiva* da disegnare. `glEnd` chiude il blocco e invia i dati alla GPU.

**Le primitive di OpenGL**
OpenGL non conosce concetti come "sfera" o "cubo": lavora solo con primitive geometriche di base. Le più comuni sono:

| Costante | Descrizione |
|----------|-------------|
| `GL_TRIANGLES` | Ogni gruppo di 3 vertici forma un triangolo |
| `GL_LINES` | Ogni coppia di vertici forma una linea |
| `GL_POINTS` | Ogni vertice è un punto |
| `GL_QUADS` | Ogni gruppo di 4 vertici forma un quadrilatero |

Il triangolo è la primitiva fondamentale della grafica 3D: qualunque forma complessa (una sfera, un volto umano, un'auto) è in realtà composta da migliaia o milioni di triangoli.

**`glVertex3f(x, y, z)`**
Definisce la posizione di un vertice nello spazio 3D. Le coordinate vanno da `-1.0` a `+1.0` nello spazio normalizzato di OpenGL (*Normalized Device Coordinates*):
- `x`: da sinistra (`-1`) a destra (`+1`)
- `y`: dal basso (`-1`) all'alto (`+1`)
- `z`: dalla profondità (`-1`) verso lo schermo (`+1`)

Il triangolo di questo step ha:
- vertice in basso a sinistra: `(-1, -1, 0)`
- vertice in cima al centro: `(0, 1, 0)`
- vertice in basso a destra: `(1, -1, 0)`

**`glColor3f(R, G, B)`**
Imposta il colore corrente. Tutti i vertici definiti *dopo* questa chiamata useranno questo colore. I valori vanno da `0.0` a `1.0`. `(1, 0.8, 0)` produce un giallo-oro.

> **Nota:** il colore impostato prima del primo vertice si applica a tutti e tre i vertici del triangolo. Nei prossimi step vedremo come assegnare colori diversi a ogni vertice per ottenere effetti di interpolazione.

**Il sistema di coordinate**
In questa fase OpenGL usa direttamente le *Normalized Device Coordinates* (NDC): lo spazio visibile va da -1 a +1 su tutti gli assi. Nei prossimi step introdurremo le **matrici di trasformazione**, che permettono di lavorare in uno spazio più naturale (ad esempio in metri o unità arbitrarie) e proiettare correttamente la scena sulla finestra.

## Risultato

Un triangolo giallo-oro su sfondo nero, che occupa l'intera altezza della finestra.

## Prossimo step

Nel commit successivo (**Interpolazione lineare**) vedremo come assegnare un colore diverso a ogni vertice, ottenendo un triangolo con colori sfumati grazie all'interpolazione automatica di OpenGL.
