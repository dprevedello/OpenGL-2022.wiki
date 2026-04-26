# 🎨 Step 5 — Personalizziamo la finestra

> **Commit:** `1d00141` &nbsp;|&nbsp; [← Step 4](04-Creiamo-la-prima-finestra) &nbsp;|&nbsp; [Step 6 →](06-Primo-canvas-OpenGL)

---

## 🎯 Obiettivo dello step

Aggiungere **titolo** e **icona** alla finestra e introdurre le prime **scorciatoie da tastiera** per chiudere il programma.

---

## 🔀 Cosa cambia rispetto allo step precedente

```diff
+    pygame.display.set_caption("3D Lab - ISIS Ponti")
+    pygame.display.set_icon(pygame.image.load('icon.png'))

+            if event.type == pygame.KEYUP and event.key == pygame.K_ESCAPE:
+                running = False
+            if event.type == pygame.KEYUP and event.unicode == 'q':
+                running = False
```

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

---

## 🧠 Concetti chiave

### 🏷️ Titolo e icona

**`pygame.display.set_caption(testo)`** — imposta il testo nella barra del titolo della finestra.

**`pygame.display.set_icon(surface)`** — imposta l'icona della finestra. `pygame.image.load()` carica un file immagine dal disco (qui `icon.png`) e lo converte in una surface pygame.

---

### ⌨️ Gestione degli eventi da tastiera

In pygame, gli eventi di tastiera si dividono in due tipi:

| Tipo evento | Quando scatta |
|-------------|---------------|
| `pygame.KEYDOWN` | Il tasto viene **premuto** |
| `pygame.KEYUP` | Il tasto viene **rilasciato** |

In questo step usiamo `KEYUP` per evitare che l'azione si ripeta mentre il tasto è tenuto premuto (il `KEYDOWN` si ripete in automatico sulla maggior parte dei sistemi).

---

### 🆚 `event.key` vs `event.unicode`

Esistono due modi per identificare quale tasto è stato premuto, e scegliere quello giusto fa la differenza:

**`event.key`** — contiene un **codice numerico** indipendente dalla lingua della tastiera.
È il metodo corretto per tasti speciali che non producono un carattere:

```python
# ✅ Corretto per tasti speciali
if event.key == pygame.K_ESCAPE:   # Escape
if event.key == pygame.K_SPACE:    # Barra spazio
if event.key == pygame.K_UP:       # Freccia su
```

**`event.unicode`** — contiene il **carattere testuale** prodotto dal tasto, dipendente dal layout e dalla lingua della tastiera. Comodo per rilevare lettere:

```python
# ✅ Comodo per lettere
if event.unicode == 'q':    # tasto Q
if event.unicode == 'f':    # tasto F (fullscreen più avanti)
```

> 💡 **Regola pratica:** usa `event.key` con le costanti `pygame.K_*` per tasti speciali (frecce, Esc, F1...) e `event.unicode` per le lettere dell'alfabeto.

---

## ✅ Risultato

La finestra ora mostra **"3D Lab - ISIS Ponti"** nella barra del titolo e un'icona personalizzata. Si può chiudere con la ❌, con `Esc` oppure con il tasto `q`.

---

## ➡️ Prossimo step

[Step 6 — Creiamo il nostro primo canvas OpenGL →](06-Primo-canvas-OpenGL)
