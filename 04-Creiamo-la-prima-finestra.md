# Step 4 — Creiamo la prima finestra

> **Commit:** `9fbd201`

## Cosa succede in questo step

Per la prima volta il programma apre una finestra grafica. Viene introdotta la libreria **pygame**, che gestisce la finestra, il loop principale e gli eventi. Il contenuto della finestra è per ora uno sfondo bianco.

## Codice — `main.py`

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

## Concetti chiave

**`pygame.init()`**
Inizializza tutti i sottosistemi di pygame (video, audio, input...). Va chiamato prima di qualsiasi altra funzione della libreria.

**`pygame.display.set_mode(size)`**
Crea la finestra con le dimensioni indicate (larghezza, altezza) in pixel. Restituisce una *surface*, cioè una superficie su cui disegnare.

**Il game loop**
Il cuore di ogni applicazione grafica è un ciclo infinito (qui `while running`) che ad ogni iterazione:
1. **Legge gli eventi** (click, tasti, chiusura finestra)
2. **Aggiorna lo stato** del programma
3. **Ridisegna** la finestra

Senza questo loop il programma terminerebbe immediatamente dopo aver aperto la finestra.

**`pygame.event.get()`**
Restituisce la lista di tutti gli eventi accumulati dall'ultima chiamata. L'evento `pygame.QUIT` viene generato quando l'utente clicca la X della finestra.

**`window.fill([R, G, B])`**
Riempie tutta la superficie con un colore. I valori R, G, B vanno da 0 a 255. `[255, 255, 255]` è bianco.

**`pygame.display.update()`**
Rende visibili le modifiche alla finestra. Finché non viene chiamato, i cambiamenti al disegno restano in memoria ma non appaiono sullo schermo.

**`pygame.quit()`**
Chiude correttamente pygame quando il loop termina, liberando le risorse.

## Risultato

Una finestra 500×500 pixel con sfondo bianco. Si chiude cliccando la X.

## Prossimo step

[Personalizziamo la finestra →](05-Personalizziamo-la-finestra)
