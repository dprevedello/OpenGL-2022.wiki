# 🔺 Step 19 — Attiviamo il backface culling

> **Commit:** `7c39523` &nbsp;|&nbsp; [← Step 18](18-Interfaccia-2D) &nbsp;|&nbsp; [Step 20 →](20-Carichiamo-l-oggetto-nella-GPU)

---

## 🎯 Obiettivo dello step

Attivare il **backface culling**: una ottimizzazione del rendering che fa sì che OpenGL disegni **solo le facce rivolte verso l'osservatore**, ignorando quelle posteriori. Per funzionare correttamente, i vertici di ogni faccia devono essere inviati in **senso antiorario (CCW)** rispetto alla camera. Si aggiunge anche un pulsante **CULL** nella barra inferiore e la scorciatoia `c` per attivare e disattivare la funzionalità.

---

## 🔀 Cosa cambia rispetto allo step precedente

```diff
         self.interface_2D = True
         self.destroyed = False
+        # Backface culling
+        self.culling = True

+        self.culing_button = Gl2D_Text("CULL",
+                                       border=True,
+                                       radius=5,
+                                       bg=True,
+                                       bgColor="#3D97B2",
+                                       overBgColor="#1DB5D2",
+                                       clickColor="#0A80A4")
         self.bottom_bar = FoldableBar(
             {
                 'animate': self.animate_button,
-                'fullscreen': self.fullscreen_button
+                'fullscreen': self.fullscreen_button,
+                'culling': self.culing_button
             },
             position="bottom")

     def setup(self, width, height):
         ...
+        glCullFace(GL_BACK)
+        if self.culling:
+            glEnable(GL_CULL_FACE)
+        else:
+            glDisable(GL_CULL_FACE)

+    def toggle_culling(self):
+        self.culling = not self.culling
+        if self.culling:
+            glEnable(GL_CULL_FACE)
+        else:
+            glDisable(GL_CULL_FACE)

     def on_click_2D(self):
         ...
             elif element == 'fullscreen':
                 self.toggle_fullscreen()
+            elif element == 'culling':
+                self.toggle_culling()

+            if event.type == pygame.KEYUP and event.unicode == 'c':
+                scena.toggle_culling()

 def triangolo():
     glBegin(GL_TRIANGLES)
     glColor3f(1, 0, 0)
     glVertex3f(-1, -1, 0)
-    glColor3f(0, 1, 0)
-    glVertex3f(0, 1, 0)
     glColor3f(0, 0, 1)
     glVertex3f(1, -1, 0)
+    glColor3f(0, 1, 0)
+    glVertex3f(0, 1, 0)
     glEnd()
```

---

## 📄 Codice — `setup`, `toggle_culling` e `triangolo`

```python
def setup(self, width, height):
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(45, width / height, 0.1, 50.0)

    # Attiva il backface culling all'avvio e ad ogni resize
    glCullFace(GL_BACK)
    if self.culling:
        glEnable(GL_CULL_FACE)
    else:
        glDisable(GL_CULL_FACE)

def toggle_culling(self):
    self.culling = not self.culling
    if self.culling:
        glEnable(GL_CULL_FACE)
    else:
        glDisable(GL_CULL_FACE)


def triangolo():
    glBegin(GL_TRIANGLES)
    glColor3f(1, 0, 0)
    glVertex3f(-1, -1, 0)   # vertice in basso a sinistra  ← ordine
    glColor3f(0, 0, 1)
    glVertex3f(1, -1, 0)    # vertice in basso a destra    ← CCW
    glColor3f(0, 1, 0)
    glVertex3f(0, 1, 0)     # vertice in alto al centro    ← rispetto alla camera
    glEnd()
```

---

## 🧠 Concetti chiave

### 🔺 Cos'è il backface culling?

Ogni faccia di un oggetto 3D ha un **lato frontale** (rivolto verso la camera) e un **lato posteriore** (nascosto all'interno dell'oggetto). Normalmente OpenGL disegna **entrambi i lati**, sprecando tempo GPU per pixel che non saranno mai visibili.

Il **backface culling** dice alla GPU di scartare le facce posteriori prima ancora che vengano rasterizzate. Su oggetti chiusi (come un cubo o una sfera) questo elimina circa il 50% del lavoro di disegno.

```
         Camera
            |
    ✅ fronte  ❌ retro
   (disegnato)  (scartato)
```

---

### 🔄 Come OpenGL riconosce fronte e retro: il winding order

OpenGL non usa la normale della faccia per decidere se è frontale o posteriore — usa l'**ordine con cui i vertici vengono inviati**, visto dalla camera:

| Ordine vertici visto dalla camera | Faccia |
|:----------------------------------:|:------:|
| **Antiorario (CCW)** ↺ | ✅ Frontale |
| **Orario (CW)** ↻ | ❌ Posteriore (scartata) |

![Winding order: CCW vs CW](images/winding-order.svg)

Questo è il motivo per cui in questo step l'ordine dei vertici del triangolo viene corretto: il vertice `(0, 1, 0)` viene spostato come ultimo, rendendo il giro **antiorario** rispetto alla camera e quindi la faccia **visibile**.

> 📌 Il winding order di default in OpenGL è **CCW = frontale**. Si può invertire con `glFrontFace(GL_CW)`, ma la convenzione CCW è quella standard.

---

### ⚙️ Le chiamate OpenGL coinvolte

```python
glCullFace(GL_BACK)      # scarta le facce posteriori (default, ma meglio dichiararlo)
glEnable(GL_CULL_FACE)   # attiva il culling
glDisable(GL_CULL_FACE)  # disattiva il culling
```

`glCullFace` può ricevere anche `GL_FRONT` (scarta le facce frontali, effetto "raggi X") o `GL_FRONT_AND_BACK` (nulla viene disegnato — utile solo per testare). In questo tutorial si usa sempre `GL_BACK`.

---

### 🔵 Il pulsante CULL nella barra inferiore

Il pulsante **CULL** è azzurro, in continuità visiva con i pulsanti già presenti:

| Pulsante | Colore normale | Hover | Click |
|----------|:--------------:|:-----:|:-----:|
| ANIM     | `#B2473D` (rosso scuro) | `#D22C1D` | `#A4160A` |
| FULL     | `#8AB23D` (verde scuro)  | `#A4D21D` | `#6AA40A` |
| CULL     | `#3D97B2` (azzurro)      | `#1DB5D2` | `#0A80A4` |

La gestione del click in `on_click_2D` segue lo stesso schema degli altri pulsanti:

```python
elif element == 'culling':
    self.toggle_culling()
```

---

### 📐 Perché `setup()` riapplica il culling ad ogni resize?

`setup()` viene chiamato anche ogni volta che la finestra viene ridimensionata (vedi Step 17). Poiché `glEnable` e `glDisable` sono **stati globali del contesto OpenGL**, è buona pratica riapplicarli in `setup()` per garantire che lo stato sia sempre quello atteso, indipendentemente da cosa potrebbe averlo modificato nel frattempo.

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
| `c` | Attiva/disattiva backface culling |
| Click su ANIM | Attiva/disattiva animazione |
| Click su FULL | Full screen |
| Click su CULL | Attiva/disattiva backface culling |
| Click su ◄ | Ripiega barra inferiore |

---

## ✅ Risultato

Il backface culling è attivo per default. Il triangolo rimane visibile frontalmente e **scompare** quando viene ruotato di 180° (la faccia posteriore viene scartata). Si può attivare e disattivare con il pulsante **CULL** (azzurro) nella barra inferiore oppure con il tasto `c`, osservando in tempo reale la differenza.

---

## ➡️ Prossimo step

Nel prossimo step (**Carichiamo l'oggetto nella GPU**) si passa dalla definizione immediata dei vertici in `glBegin/glEnd` al caricamento dei dati nella memoria della scheda grafica tramite i **Vertex Buffer Object (VBO)**.

[Step 20 — Carichiamo l'oggetto nella GPU →](20-Carichiamo-l-oggetto-nella-GPU)
