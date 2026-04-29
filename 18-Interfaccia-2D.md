# 🎛️ Step 18 — Interfaccia 2D

> **Commit:** `3023256` &nbsp;|&nbsp; [← Step 17](17-Resize-e-full-screen) &nbsp;|&nbsp; [Step 19 →](19-Attiviamo-il-backface-culling)

---

## 🎯 Obiettivo dello step

Completare l'interfaccia 2D con una **barra inferiore** contenente pulsanti cliccabili con effetti hover e click. Si aggiunge anche la possibilità di nascondere e mostrare l'intera interfaccia con il tasto `i`.

---

## 🔀 Cosa cambia rispetto allo step precedente

```diff
+        self.interface_2D = True

     def _build_2D_interface(self, width, height):
+        self.animate_button   = Gl2D_Text("ANIM",  border=True, radius=5,
+                                          bg=True, bgColor="#B2473D",
+                                          overBgColor="#D22C1D", clickColor="#A4160A")
+        self.fullscreen_button = Gl2D_Text("FULL", border=True, radius=5,
+                                           bg=True, bgColor="#8AB23D",
+                                           overBgColor="#A4D21D", clickColor="#6AA40A")
+        self.bottom_bar = FoldableBar({'animate': ..., 'fullscreen': ...}, position="bottom")
+        self.bottom_bar.content['fold'].setText('◄')
         # top_bar e canvas2D invariati, ma addWidget aggiunge anche bottom_bar
+        self.canvas2D.addWidget(self.top_bar, self.bottom_bar)

     def draw(self):
         ...
-        self.canvas2D.draw()
+        if self.interface_2D:
+            self.canvas2D.draw()

+    def on_click_2D(self):
+        element = self.canvas2D.overElement()
+        if not self.bottom_bar.folded:
+            if element == 'animate':    self.toggle_animation()
+            elif element == 'fullscreen': self.toggle_fullscreen()
+        if element == 'fold':
+            self.bottom_bar.folded = not self.bottom_bar.folded
+            self.bottom_bar.content['fold'].setText('►' if self.bottom_bar.folded else '◄')

+    def toggle_interface_2D(self):
+        self.interface_2D = not self.interface_2D

+            if event.type == pygame.MOUSEBUTTONUP and event.button == 1:
+                scena.on_click_2D()
+            if event.type == pygame.KEYUP and event.unicode == 'i':
+                scena.toggle_interface_2D()
```

---

## 📄 Codice — `_build_2D_interface` e `on_click_2D`

```python
def _build_2D_interface(self, width, height):
    self.animate_button = Gl2D_Text(
        "ANIM", border=True, radius=5, bg=True,
        bgColor="#B2473D", overBgColor="#D22C1D", clickColor="#A4160A"
    )
    self.fullscreen_button = Gl2D_Text(
        "FULL", border=True, radius=5, bg=True,
        bgColor="#8AB23D", overBgColor="#A4D21D", clickColor="#6AA40A"
    )
    self.bottom_bar = FoldableBar(
        {'animate': self.animate_button, 'fullscreen': self.fullscreen_button},
        position="bottom"
    )
    self.bottom_bar.content['fold'].setText('◄')

    self.fps_text = Gl2D_Text("")
    self.top_bar  = FoldableBar({'fps': self.fps_text}, foldButton=False)

    self.canvas2D = Gl2D_Canvas((width, height))
    self.canvas2D.addWidget(self.top_bar, self.bottom_bar)
    self.update_FPS()

def on_click_2D(self):
    if self.interface_2D:
        element = self.canvas2D.overElement()
        if not self.bottom_bar.folded:
            if element == 'animate':
                self.toggle_animation()
            elif element == 'fullscreen':
                self.toggle_fullscreen()
        if element == 'fold':
            self.bottom_bar.folded = not self.bottom_bar.folded
            fold_btn = self.bottom_bar.content['fold']
            fold_btn.setText('►' if self.bottom_bar.folded else '◄')
```

---

## 🧠 Concetti chiave

### 🎨 I tre stati del pulsante in `Gl2D_Text`

`Gl2D_Text` supporta tre varianti grafiche per ogni pulsante, pre-renderizzate alla creazione:

| Parametro | Quando viene mostrato | Esempio ANIM |
|-----------|----------------------|:------------:|
| `bgColor` | Stato normale | 🟫 rosso scuro `#B2473D` |
| `overBgColor` | Mouse sopra (hover) | 🔴 rosso brillante `#D22C1D` |
| `clickColor` | Click tenuto premuto | 🟥 rosso molto scuro `#A4160A` |

Tutte e tre le texture vengono generate una volta sola in `setText()` e scambiate in `draw()` a seconda dello stato del mouse — zero overhead ogni frame.

---

### 🗂️ `canvas2D.overElement()` — hit testing

Per sapere su quale elemento si trova il mouse al momento del click, `Gl2D_Canvas` propaga la domanda attraverso la gerarchia dei widget:

```
canvas2D.overElement()
  └─ top_bar.overElement()   → None (fps non è cliccabile)
  └─ bottom_bar.overElement()
       └─ fold.isMouseOver()    → "fold"   se il mouse è sopra ◄
       └─ animate.isMouseOver() → "animate"
       └─ fullscreen.isMouseOver() → "fullscreen"
```

Il risultato è il **nome** dell'elemento (`str`) oppure `None`. `on_click_2D()` usa questo nome per decidere quale azione eseguire.

---

### 📂 Barra ripiegabile (fold)

La barra inferiore ha un pulsante `◄` / `►` che la **ripiega**: quando `folded = True`, `FoldableBar.draw()` disegna solo il pulsante di fold e si ferma, nascondendo gli altri widget. Il testo del pulsante cambia per indicare la direzione:

```python
self.bottom_bar.folded = not self.bottom_bar.folded
fold_btn.setText('►' if self.bottom_bar.folded else '◄')
```

---

### 👁️ Toggle interfaccia con `i`

```python
if event.type == pygame.KEYUP and event.unicode == 'i':
    scena.toggle_interface_2D()
```

Con il tasto `i` l'intera interfaccia 2D (sia top che bottom bar) viene nascosta completamente. Comodo per screenshot della scena 3D pulita. La scena 3D continua a girare normalmente.

---

## ⌨️ Tutte le scorciatoie da tastiera

| Tasto | Azione |
|-------|--------|
| `q` / `Esc` | Esci |
| `+` / rotella ↑ | Zoom in |
| `-` / rotella ↓ | Zoom out |
| Drag sinistro | Ruota (trackball) |
| `a` | Attiva/disattiva animazione |
| `f` | Full screen |
| `i` | Mostra/nasconde interfaccia 2D |
| Click su ANIM | Attiva/disattiva animazione |
| Click su FULL | Full screen |
| Click su ◄ | Ripiega barra inferiore |

---

## ✅ Risultato

La scena ha ora una barra inferiore con pulsanti **ANIM** (rosso) e **FULL** (verde), con effetti hover e click visibili. La barra può essere ripiegata con `◄` e l'intera interfaccia nascosta con `i`.

---

## ➡️ Prossimo step

Nel prossimo step (**Attiviamo il backface culling**) si inizia a ottimizzare il rendering eliminando le facce degli oggetti che non sono visibili dalla camera.

[Step 19 — Attiviamo il backface culling →](19-Attiviamo-il-backface-culling)