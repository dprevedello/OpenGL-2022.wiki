# 🖥️ Step 6 — Creiamo il nostro primo canvas OpenGL

> **Commit:** `dfb35aa` &nbsp;|&nbsp; [← Step 5](05-Personalizziamo-la-finestra) &nbsp;|&nbsp; [Step 7 →](07-Il-primo-triangolo)

---

## 🎯 Obiettivo dello step

È il momento più importante finora: la finestra pygame smette di essere una semplice superficie 2D e diventa un **canvas OpenGL**, gestito dalla GPU. Da questo punto in poi, tutto il disegno passa attraverso le API di OpenGL.

---

## 🔀 Cosa cambia rispetto allo step precedente

```diff
+from OpenGL.GL import *
+from OpenGL.GLU import *

-def disegna(window):
-    window.fill([255, 255, 255])
-    pygame.display.update()
+def disegna():
+    glClearColor(1, 0, 0, 1)   # sfondo rosso
+    glClear(GL_COLOR_BUFFER_BIT)
+    pygame.display.flip()

-    window = pygame.display.set_mode(window_size)
+    window = pygame.display.set_mode(window_size, DOUBLEBUF | OPENGL)
```

---

## 📄 Codice completo — `main.py`

```python
import pygame
from pygame.locals import *
from OpenGL.GL import *
from OpenGL.GLU import *


def disegna():
    # R=1 G=0 B=0 A=1  →  rosso pieno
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

---

## 🧠 Concetti chiave

### 🤔 Cos'è OpenGL?

**OpenGL** (Open Graphics Library) è uno standard aperto che definisce un insieme di funzioni per comunicare con la scheda grafica. Non è una libreria da scaricare: è un'**interfaccia** (API) che il driver della GPU implementa.

Quando scrivi `glClear(...)` in Python, il messaggio percorre questa catena:

```
Codice Python → PyOpenGL → Driver GPU → GPU hardware → Pixel sullo schermo
```

OpenGL esiste dal 1992 ed è ancora oggi alla base di molte applicazioni 3D, simulatori, motori di gioco e software scientifico.

---

### 💻 CPU vs 🎮 GPU — Quale differenza?

![CPU vs GPU e Double Buffering](images/cpu-gpu-double-buffer.svg)

Prima di OpenGL, con `pygame.draw` o `window.fill()`, il disegno avveniva sulla **CPU** (il processore principale). La CPU è potente ma ha pochi core (4-32) ottimizzati per eseguire compiti complessi uno alla volta.

La **GPU** è invece costruita diversamente: ha **migliaia di core più semplici** progettati per fare tantissimi calcoli in parallelo. Disegnare un'immagine 3D significa calcolare il colore di milioni di pixel — esattamente il tipo di lavoro in cui la GPU eccelle.

Con `DOUBLEBUF | OPENGL` l'intera finestra viene consegnata alla GPU.

---

### 🔁 Flag `DOUBLEBUF | OPENGL`

Questi due flag cambiano completamente il funzionamento della finestra:

🔺 **`OPENGL`** — crea un **contesto OpenGL**: una connessione diretta tra il programma e la GPU. Da questo momento le funzioni `gl*` parlano direttamente con la scheda grafica.

🔁 **`DOUBLEBUF`** (double buffering) — la GPU lavora con **due buffer** in memoria:
- **Back buffer** (nascosto): la GPU ci disegna il frame corrente
- **Front buffer** (visibile): quello che l'utente vede sullo schermo

Quando il frame è pronto, i due si **scambiano** (`flip()`). Il risultato: l'utente vede sempre un frame completo, mai a metà. Senza questo si vedrebbe un fastidioso **flickering** (sfarfallio).

---

### 🎨 Le funzioni OpenGL di questo step

**`glClearColor(R, G, B, A)`** — imposta il colore di sfondo. I valori vanno da `0.0` a `1.0` (non da 0 a 255 come in pygame). Il quarto parametro è l'**alpha**: `1` = opaco, `0` = trasparente.

```python
glClearColor(1, 0, 0, 1)   # 🔴 rosso
glClearColor(0, 1, 0, 1)   # 🟢 verde
glClearColor(0, 0, 1, 1)   # 🔵 blu
glClearColor(0, 0, 0, 1)   # ⬛ nero
```

**`glClear(GL_COLOR_BUFFER_BIT)`** — esegue la cancellazione del buffer, riempiendolo con il colore impostato da `glClearColor`. Il parametro `GL_COLOR_BUFFER_BIT` indica quale buffer cancellare (più avanti useremo anche `GL_DEPTH_BUFFER_BIT` per il depth test).

**`pygame.display.flip()`** — con il double buffering `update()` non funziona più. `flip()` è il comando che **scambia i due buffer**, rendendo visibile il frame appena disegnato dalla GPU.

---

## ✅ Risultato

La finestra mostra uno sfondo **rosso** 🔴. Visivamente non è emozionante, ma internamente è avvenuto il passaggio al rendering hardware via GPU — il passo fondamentale di tutto il tutorial.

---

## ➡️ Prossimo step

[Step 7 — Il primo triangolo →](07-Il-primo-triangolo)
