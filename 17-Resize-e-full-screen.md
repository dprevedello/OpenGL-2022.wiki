# 🖥️ Step 17 — Resize e full screen

> **Commit:** `4d72247` &nbsp;|&nbsp; [← Step 16](16-Passiamo-alla-OOP) &nbsp;|&nbsp; [Step 18 →](18-Interfaccia-2D)

---

## 🎯 Obiettivo dello step

Rendere la finestra **ridimensionabile** e aggiungere la modalità **full screen** con il tasto `f`. Quando la finestra cambia dimensione, la proiezione e il canvas 2D vengono aggiornati di conseguenza.

---

## 🔀 Cosa cambia rispetto allo step precedente

```diff
+import sys

     window = pygame.display.set_mode(window_size,
-                                     DOUBLEBUF | OPENGL)
+                                     DOUBLEBUF | OPENGL | RESIZABLE)

     class Scena:
         def __init__(...):
+            self.fullscreen = False
+            self.destroyed = False
+            self.window_id = GetForegroundWindow()
+            self.decorations = [s1-s2 for ...]
+            ...
+            self.oldWndProc = SetWindowLong(...)  # hook resize nativo

+        def _update_on_resize(self):
+            ...setup + canvas2D.setSize()...

+        def destroy(self): self.destroyed = True
+        def toggle_fullscreen(self): ...

+            if event.type == pygame.KEYUP and event.unicode == 'f':
+                scena.toggle_fullscreen()
+            if event.type == pygame.VIDEORESIZE:
+                scena.setup(width, height)
```

---

## 📄 Codice — metodi rilevanti di `Scena`

```python
def __init__(self, width, height, frame_rate):
    # ... (precedente) ...
    self.fullscreen = False
    self.destroyed = False
    self.window_id = GetForegroundWindow()
    # Salva le decorazioni della finestra (bordi, titolo)
    self.decorations = [
        s1 - s2 for s1, s2 in zip(windowSize(self.window_id), (width, height))
    ]
    self._build_2D_interface(width, height)
    self.setup(width, height)
    # Aggancia un hook Windows per gestire il resize nativo
    self.oldWndProc = SetWindowLong(
        self.window_id, GWL_WNDPROC,
        lambda *args: wndProc(self.oldWndProc, self._update_on_resize, *args)
    )

def _update_on_resize(self):
    if not self.destroyed:
        if not self.fullscreen:
            width, height = [
                s1 - s2 for s1, s2 in zip(windowSize(self.window_id), self.decorations)
            ]
        else:
            width, height = windowSize(self.window_id)
        self.setup(width, height)
        self.canvas2D.setSize((width, height))
        self.draw()

def destroy(self):
    self.destroyed = True   # impedisce _update_on_resize dopo la chiusura

def toggle_fullscreen(self):
    self.fullscreen = not self.fullscreen
    pygame.display.toggle_fullscreen()
```

---

## 🧠 Concetti chiave

### 📐 Perché la proiezione va aggiornata al resize?

La chiamata `gluPerspective(45, width/height, 0.1, 50.0)` usa il rapporto larghezza/altezza (**aspect ratio**). Se la finestra viene ridimensionata e l'aspect ratio cambia senza aggiornare la proiezione, l'immagine risulta **schiacciata o allungata**. Il metodo `setup()` viene richiamato ogni volta che le dimensioni cambiano.

---

### 🪟 Due meccanismi di resize

In questo step si usano due approcci complementari per gestire il resize:

**① Evento pygame `VIDEORESIZE`** — lanciato da pygame quando l'utente ridimensiona la finestra trascinando i bordi:

```python
if event.type == pygame.VIDEORESIZE:
    window_size = width, height = event.size
    scena.setup(width, height)
```

**② Hook Win32 `WndProc`** — su Windows, il messaggio `WM_SIZE` viene intercettato direttamente dal sistema operativo tramite `SetWindowLong`. Questo gestisce i casi in cui il resize avviene in modi che pygame non intercetta (es. massimizzare, snap alle finestre, ridimensionamento da API esterna). `wndProc` è definito in `pygameGUI.py` e chiama `_update_on_resize` che ridisegna la scena immediatamente durante il drag del bordo.

> 📌 Il flag `RESIZABLE` nel `set_mode()` è necessario per abilitare il ridimensionamento dalla finestra pygame. Senza di esso la finestra ha dimensioni fisse.

---

### 🖥️ Full screen con `pygame.display.toggle_fullscreen()`

```python
def toggle_fullscreen(self):
    self.fullscreen = not self.fullscreen
    pygame.display.toggle_fullscreen()
```

`toggle_fullscreen()` alterna tra finestra normale e schermo intero. Lo stato `self.fullscreen` serve a `_update_on_resize` per sapere se calcolare la dimensione sottraendo le decorazioni (in modalità finestra) o usare l'intera risoluzione dello schermo.

---

### 🛡️ Il flag `destroyed`

Quando l'utente chiude il programma, `scena.destroy()` viene chiamato **prima** di `pygame.quit()`. Questo imposta `self.destroyed = True`, impedendo che `_update_on_resize` (chiamato dall'hook Win32) tenti di ridisegnare la scena su una finestra già chiusa, il che causerebbe un crash.

---

## ⌨️ Scorciatoie da tastiera

| Tasto | Azione |
|-------|--------|
| `f` | Attiva/disattiva full screen |
| Trascina il bordo | Ridimensiona la finestra |

---

## ✅ Risultato

La finestra è ora ridimensionabile trascinando i bordi. Il tasto `f` alterna il full screen. La proiezione e l'interfaccia 2D si adattano automaticamente alle nuove dimensioni.

---

## ➡️ Prossimo step

[Step 18 — Interfaccia 2D →](18-Interfaccia-2D)
