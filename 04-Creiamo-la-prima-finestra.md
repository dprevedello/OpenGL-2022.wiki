# 🪟 Step 4 — Creiamo la prima finestra

> **Commit:** `9fbd201` &nbsp;|&nbsp; [← Step 3](03-Preparazione-environment) &nbsp;|&nbsp; [Step 5 →](05-Personalizziamo-la-finestra)

---

## 🎯 Obiettivo dello step

Per la prima volta il programma apre una **finestra grafica**. Viene introdotta la libreria **pygame**, che gestisce la finestra, il loop principale e tutti gli eventi (mouse, tastiera, chiusura).

---

## 📄 Codice completo — `main.py`

```python
import pygame
from pygame.locals import *


def disegna(window):
    window.fill([255, 255, 255])
    pygame.display.update()


def main():
    pygame.init()
    window_size = (500, 500)
    window = pygame.display.set_mode(window_size)

    running = True
    while running:
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False
        disegna(window)
    pygame.quit()


if __name__ == "__main__":
    main()
```

---

## 🧠 Concetti chiave

### 🔄 Il Game Loop

Il cuore di ogni applicazione grafica è un **ciclo infinito** che ad ogni iterazione esegue sempre le stesse tre fasi:

![Game Loop](images/game-loop.svg)

Senza questo loop il programma terminerebbe immediatamente dopo aver aperto la finestra, senza mostrare nulla.

---

### 🎮 Le funzioni pygame principali

**`pygame.init()`** — inizializza tutti i sottosistemi di pygame (video, audio, input...). Va sempre chiamata per prima.

**`pygame.display.set_mode(size)`** — crea la finestra con le dimensioni `(larghezza, altezza)` in pixel. Restituisce una *surface*, la superficie su cui disegnare.

**`pygame.event.get()`** — restituisce la lista di tutti gli eventi accumulati dall'ultima chiamata. L'evento `pygame.QUIT` viene generato quando l'utente clicca la ❌ della finestra.

**`window.fill([R, G, B])`** — riempie tutta la superficie con un colore. I valori R, G, B vanno da `0` a `255`. `[255, 255, 255]` è bianco ⬜, `[0, 0, 0]` è nero ⬛.

**`pygame.display.update()`** — rende visibili le modifiche alla finestra. Finché non viene chiamato, i cambiamenti restano in memoria ma non appaiono sullo schermo.

**`pygame.quit()`** — chiude correttamente pygame quando il loop termina, liberando le risorse di sistema.

---

## ✅ Risultato

Una finestra **500×500 pixel** con sfondo bianco. Si chiude cliccando la ❌.

---

## ➡️ Prossimo step

[Step 5 — Personalizziamo la finestra →](05-Personalizziamo-la-finestra)
