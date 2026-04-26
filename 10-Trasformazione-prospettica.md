# 📐 Step 10 — Trasformazione prospettica

> **Commit:** `4c54484` &nbsp;|&nbsp; [← Step 9](09-Trasformiamo-il-triangolo) &nbsp;|&nbsp; [Step 11 →](11-Aggiungiamo-lo-zoom)

---

## 🎯 Obiettivo dello step

Aggiungere una **proiezione prospettica** alla scena: gli oggetti lontani appaiono più piccoli, esattamente come accade nella realtà e come vede un occhio umano o una fotocamera.

---

## 🔀 Cosa cambia rispetto allo step precedente

```diff
-    window_size = (500, 500)
+    window_size = width, height = 500, 500
     window = pygame.display.set_mode(window_size, DOUBLEBUF | OPENGL)
     ...

+    gluPerspective(45, width / height, 0.1, 50.0)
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
    window_size = width, height = 500, 500
    window = pygame.display.set_mode(window_size, DOUBLEBUF | OPENGL)
    pygame.display.set_caption("3D Lab - ISIS Ponti")
    pygame.display.set_icon(pygame.image.load('icon.png'))

    gluPerspective(45, width / height, 0.1, 50.0)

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

### 👁️ Proiezione ortografica vs prospettica

Senza `gluPerspective`, OpenGL usa la **proiezione ortografica**: tutti i raggi di proiezione sono paralleli, e un oggetto appare della stessa dimensione indipendentemente da quanto è lontano. Questo è utile per interfacce tecniche (CAD, mappe), ma non è come funziona la visione umana.

Con la **proiezione prospettica** i raggi convergono verso il punto di vista dell'osservatore: gli oggetti lontani appaiono più piccoli, producendo l'effetto realistico di profondità.

![Proiezione prospettica](images/prospettiva.svg)

---

### 📷 `gluPerspective(fov, aspect, near, far)`

Questa funzione della libreria GLU imposta la matrice di proiezione prospettica. Accetta quattro parametri:

| Parametro | Descrizione | Valore usato |
|-----------|-------------|:------------:|
| `fov` | Campo visivo verticale in gradi (Field Of View) | `45` |
| `aspect` | Rapporto larghezza/altezza della finestra | `width / height` |
| `near` | Distanza del piano di clipping vicino | `0.1` |
| `far` | Distanza del piano di clipping lontano | `50.0` |

**FOV (Field of View):** un valore di 45° produce una prospettiva naturale, simile a un obiettivo fotografico normale (50mm). Valori più alti (es. 90°) producono l'effetto "fisheye" — molto larghi ma distorcenti. Valori bassi (es. 20°) danno un effetto teleobiettivo.

**Near e Far — il Frustum:** la scena visibile non è infinita ma è delimitata da due piani:
- Il piano **near** (0.1): tutto ciò che è più vicino di 0.1 unità viene tagliato
- Il piano **far** (50.0): tutto ciò che è più lontano di 50 unità viene tagliato

Lo spazio visibile tra questi due piani forma un tronco di piramide chiamato **frustum** (visibile nel diagramma). Oggetti fuori dal frustum non vengono disegnati dalla GPU.

> ⚠️ Attenzione a scegliere `near` e `far`: un valore `near` molto piccolo (es. 0.001) o un rapporto `far/near` molto grande degradano la precisione del **depth buffer**, causando artefatti visivi noti come *z-fighting* (sfarfallio di superfici coplanari).

---

### 🐍 Unpacking di tuple in Python

Il codice introduce anche un piccolo trick Python:

```python
window_size = width, height = 500, 500
```

Questa riga fa due cose in una:
1. Assegna `width = 500` e `height = 500` (tuple unpacking)
2. Assegna `window_size = (500, 500)` (la tupla)

In questo modo si possono usare sia la tupla (per `set_mode`) sia le variabili separate (per `width / height` nel calcolo dell'aspect ratio), senza ripetere i valori.

---

### 📍 Dove viene chiamata `gluPerspective`?

Notare che `gluPerspective` viene chiamata **una sola volta**, subito dopo la creazione della finestra, **fuori dal game loop**. La matrice di proiezione descrive le proprietà della "fotocamera" e non cambia frame per frame (a meno che non si voglia cambiare il FOV dinamicamente). Nel prossimo step vedremo come separare correttamente questa matrice dalla matrice di modello.

---

## ✅ Risultato

Il triangolo appare ora in prospettiva: più piccolo e correttamente posizionato nella scena 3D, con una visibile sensazione di profondità rispetto agli step precedenti.

---

## ➡️ Prossimo step

[Step 11 — Aggiungiamo lo zoom →](11-Aggiungiamo-lo-zoom)
