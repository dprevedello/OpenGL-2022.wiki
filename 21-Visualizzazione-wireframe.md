# 🔲 Step 21 — Visualizzazione wireframe

> **Commit:** `c6843d9` &nbsp;|&nbsp; [← Step 20](20-Carichiamo-l-oggetto-nella-GPU) &nbsp;|&nbsp; [Step 22 →](22-Attiviamo-il-depth-test)

---

## 🎯 Obiettivo dello step

Attiviamo la modalità di rendering **wireframe**: invece di disegnare i triangoli come superfici piene, OpenGL disegna solo i loro bordi. La modalità è alternabile con un pulsante nella barra inferiore oppure con il tasto `w`, e può essere combinata con il backface culling già presente.

---

## 🔀 Cosa cambia rispetto allo step precedente

```diff
 class Scena:
     def __init__(self, ...):
         self.culling = True
+        self.wireframe = False

+        self.wireframe_button = Gl2D_Text("WIRE",
+                                          border=True,
+                                          radius=5,
+                                          bg=True,
+                                          bgColor="#8046A4",
+                                          overBgColor="#9842D7",
+                                          clickColor="#841CC3")
         self.bottom_bar = FoldableBar(
             {
                 ...
-                'culling': self.culing_button
+                'culling': self.culing_button,
+                'wireframe': self.wireframe_button
             },
             position="bottom")

     def handle_events(self, ...):
         elif element == 'culling':
             self.toggle_culling()
+        elif element == 'wireframe':
+            self.toggle_wireframe()

+    def toggle_wireframe(self):
+        self.wireframe = not self.wireframe
+        glLineWidth(2.0)
+        if self.wireframe:
+            glPolygonMode(GL_FRONT_AND_BACK, GL_LINE)
+        else:
+            glPolygonMode(GL_FRONT_AND_BACK, GL_FILL)

 # Nel loop principale:
+        if event.type == pygame.KEYUP and event.unicode == 'w':
+            scena.toggle_wireframe()
```

---

## 📄 Codice — `toggle_wireframe`

```python
def toggle_wireframe(self):
    # Inverte lo stato booleano
    self.wireframe = not self.wireframe

    # Imposta lo spessore delle linee wireframe a 2 pixel
    glLineWidth(2.0)

    if self.wireframe:
        # GL_LINE: disegna solo i bordi di ogni triangolo (wireframe)
        # GL_FRONT_AND_BACK: vale sia per le facce frontali che per quelle posteriori
        glPolygonMode(GL_FRONT_AND_BACK, GL_LINE)
    else:
        # GL_FILL: comportamento predefinito, riempie i triangoli con il colore/texture
        glPolygonMode(GL_FRONT_AND_BACK, GL_FILL)
```

---

## 🧠 Concetti chiave

### 🖊️ Perché esiste la modalità wireframe?

Durante lo sviluppo di una scena 3D capita spesso di voler vedere la **struttura geometrica** sottostante: quanti triangoli ha il modello? Sono distribuiti uniformemente? Le mesh si sovrappongono? Guardando la superficie piena di un oggetto è impossibile rispondere a queste domande; in modalità wireframe ogni triangolo diventa visibile come contorno.

La modalità wireframe è perciò uno **strumento di debug visivo**: permette di capire in un colpo d'occhio come è fatta la geometria, senza scrivere shader speciali né modificare la struttura del codice.

### 🔧 Come funziona `glPolygonMode`

`glPolygonMode` è una funzione che modifica lo **stato globale** di OpenGL: tutti i poligoni disegnati dopo la sua chiamata seguiranno la nuova modalità, finché non si chiama di nuovo con un parametro diverso.

```python
glPolygonMode(GL_FRONT_AND_BACK, GL_LINE)   # → wireframe
glPolygonMode(GL_FRONT_AND_BACK, GL_FILL)   # → solido (default)
```

Il primo argomento indica **quali facce** della modalità riguarda:

| Costante | Facce coinvolte |
|----------|----------------|
| `GL_FRONT` | Solo le facce rivolte verso la camera |
| `GL_BACK` | Solo le facce rivolte all'opposto |
| `GL_FRONT_AND_BACK` | Entrambe |

Il secondo argomento è la **modalità di riempimento**:

| Costante | Effetto |
|----------|---------|
| `GL_FILL` | Triangoli pieni (comportamento predefinito) |
| `GL_LINE` | Solo i bordi (wireframe) |
| `GL_POINT` | Solo i vertici (meno usato) |

In questo step si usa sempre `GL_FRONT_AND_BACK` per garantire che il wireframe sia visibile indipendentemente dall'orientamento dell'oggetto e dallo stato del culling.

![Modalità di rendering: GL_FILL vs GL_LINE vs GL_POINT](images/polygon-mode.svg)

---

### 📐 Perché `glLineWidth(2.0)`?

Di default OpenGL disegna le linee con spessore 1 pixel, che su schermi ad alta risoluzione possono risultare quasi invisibili. `glLineWidth(2.0)` porta lo spessore a 2 pixel, rendendo la griglia wireframe leggibile. Il valore `2.0` è passato come `float` perché la funzione lo richiede in pixel logici.

```python
glLineWidth(2.0)   # spessore in pixel; va chiamato PRIMA di glPolygonMode
```

> **Nota:** su alcuni driver moderni (OpenGL Core Profile) `glLineWidth` accetta solo il valore `1.0`; in Compatibility Profile (quello usato in questo tutorial) valori più grandi sono invece supportati.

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
| `w` | Attiva/disattiva wireframe |
| Click su ANIM | Attiva/disattiva animazione |
| Click su FULL | Full screen |
| Click su CULL | Attiva/disattiva backface culling |
| Click su WIRE | Attiva/disattiva wireframe |
| Click su ◄ | Ripiega barra inferiore |

---

## ✅ Risultato

Il triangolo può ora essere visualizzato in due modalità: **solido** (con i colori interpolati come prima) oppure **wireframe**, dove sono visibili solo i tre bordi. La transizione è istantanea e reversibile tramite il pulsante **WIRE** (viola) nella barra inferiore o con il tasto `w`.

---

## ➡️ Prossimo step

Nel prossimo step (**Attiviamo il depth-test**) si introduce il **depth buffer**: il meccanismo che permette a OpenGL di determinare automaticamente quale oggetto è davanti all'altro, risolvendo i problemi di sovrapposizione quando si disegnano più oggetti nello spazio 3D.

[Step 22 — Attiviamo il depth-test →](22-Attiviamo-il-depth-test)
