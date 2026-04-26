# Step 5 — Personalizziamo la finestra

> **Commit:** `1d00141`

## Cosa succede in questo step

Vengono aggiunti titolo e icona alla finestra. Si introducono anche due scorciatoie da tastiera per chiudere il programma: il tasto `Esc` e il tasto `q`.

## Cosa cambia rispetto allo step precedente

```diff
+    pygame.display.set_caption("3D Lab - ISIS Ponti")
+    pygame.display.set_icon(pygame.image.load('icon.png'))

+            if event.type == pygame.KEYUP and event.key == pygame.K_ESCAPE:
+                running = False
+            if event.type == pygame.KEYUP and event.unicode == 'q':
+                running = False
```

## Codice completo — `main.py`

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
        disegna(window)
    pygame.quit()


if __name__ == "__main__":
    main()
```

## Concetti chiave

**`pygame.display.set_caption(testo)`**
Imposta il testo che appare nella barra del titolo della finestra.

**`pygame.display.set_icon(surface)`**
Imposta l'icona della finestra. `pygame.image.load()` carica un file immagine dal disco (qui `icon.png`) e lo converte in una surface pygame.

**Gestione degli eventi da tastiera**
Gli eventi di tastiera in pygame hanno due tipi principali:
- `pygame.KEYDOWN` — il tasto viene premuto
- `pygame.KEYUP` — il tasto viene rilasciato

In questo step usiamo `KEYUP` per evitare che l'azione si ripeta mentre il tasto è tenuto premuto.

**`event.key` vs `event.unicode`**
- `event.key` contiene un codice numerico indipendente dalla lingua della tastiera (ad esempio `pygame.K_ESCAPE` per il tasto Escape). È il metodo corretto per tasti speciali.
- `event.unicode` contiene il carattere testuale prodotto dal tasto, quindi dipende dalla lingua e dal layout della tastiera. Comodo per rilevare lettere come `'q'`.

## Risultato

La finestra ora mostra "3D Lab - ISIS Ponti" nella barra del titolo e un'icona personalizzata. Si può chiudere con la X, con `Esc` o con il tasto `q`.

## Prossimo step

[Creiamo il nostro primo canvas OpenGL →](06-Primo-canvas-OpenGL)
