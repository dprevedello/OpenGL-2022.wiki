# 🔍 Step 22 — Attiviamo il depth-test

> **Commit:** `15a8bb8` &nbsp;|&nbsp; [← Step 21](21-Visualizzazione-wireframe) &nbsp;|&nbsp; [Step 23 →](23-Disegniamo-un-cubo)

---

## 🎯 Obiettivo dello step

Il **depth-test** (o Z-test) permette a OpenGL di disegnare correttamente oggetti 3D sovrapposti: ogni pixel che viene scritto sul canvas viene confrontato con la profondità del pixel già presente, e viene visualizzato solo quello più vicino alla camera. Senza questo meccanismo, un oggetto disegnato "dopo" nel codice sovrascrive sempre quello disegnato "prima", indipendentemente dalla posizione nello spazio — un artefatto visivo noto come **painter's problem**.

---

## 🔀 Cosa cambia rispetto allo step precedente

```diff
 class Scena:
     def __init__(self, ...):
         ...
         self.wireframe = False
+        # Depth-test
+        self.depth_test = True

+        self.depth_test_button = Gl2D_Text("DEPTH",
+                                           border=True,
+                                           radius=5,
+                                           bg=True,
+                                           bgColor="#D2691E",
+                                           overBgColor="#e47c34",
+                                           clickColor="#841CC3")
         self.bottom_bar = FoldableBar(
             {
                 ...
-                'wireframe': self.wireframe_button
+                'wireframe': self.wireframe_button,
+                'depth-test': self.depth_test_button
             }, ...)

     def _update_opengl_state(self):
         ...
+        if self.depth_test:
+            glEnable(GL_DEPTH_TEST)
+        else:
+            glDisable(GL_DEPTH_TEST)

     def draw(self):
         ...
-        # Cancello il canvas
+        # Cancello il canvas compreso il depth buffer
         glClearColor(0, 0, 0, 1)
-        glClear(GL_COLOR_BUFFER_BIT)
+        glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

+    def toggle_depth_test(self):
+        self.depth_test = not self.depth_test
+        if self.depth_test:
+            glEnable(GL_DEPTH_TEST)
+        else:
+            glDisable(GL_DEPTH_TEST)

 # Nel loop principale:
+        if event.type == pygame.KEYUP and event.unicode == 'd':
+            scena.toggle_depth_test()
```

---

## 📄 Codice — `toggle_depth_test` e `draw`

```python
def toggle_depth_test(self):
    # Inverte lo stato: True → False, False → True
    self.depth_test = not self.depth_test
    # Applica immediatamente il cambiamento a OpenGL
    if self.depth_test:
        glEnable(GL_DEPTH_TEST)   # OpenGL confronta i pixel per profondità
    else:
        glDisable(GL_DEPTH_TEST)  # Ogni pixel disegnato sovrascrive sempre il precedente


def draw(self):
    ...
    # FONDAMENTALE: ogni frame bisogna azzerare ENTRAMBI i buffer:
    # - GL_COLOR_BUFFER_BIT  → pulisce i colori (come prima)
    # - GL_DEPTH_BUFFER_BIT  → reimposta tutte le profondità a "infinito"
    #   senza questa pulizia, il depth buffer dell'ultimo frame "blocca"
    #   i disegni del frame corrente
    glClearColor(0, 0, 0, 1)
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
    ...
```

---

## 🧠 Concetti chiave

### 🎨 Perché senza depth-test i pixel "si sovrascrivono a caso"?

OpenGL disegna i triangoli **nell'ordine in cui vengono inviati**: l'ultimo triangolo disegnato per un certo pixel è quello che rimane sul canvas, indipendentemente da quale fosse più vicino alla camera. Se un oggetto lontano viene caricato per ultimo, copre quelli vicini — il classico **painter's problem** (come un pittore che dipinge prima lo sfondo, poi il primo piano: se inverte l'ordine, lo sfondo copre tutto).

Attivando `GL_DEPTH_TEST`, OpenGL confronta automaticamente la profondità di ogni pixel da disegnare con quella del pixel già presente nel **depth buffer**: vince solo il pixel con profondità minore (più vicino alla camera).

![Il depth buffer: come funziona il confronto di profondità per pixel](images/depth-test-zbuffer.svg)

---

### 🗂️ Il depth buffer: cos'è e come funziona

Il **depth buffer** (o **Z-buffer**) è una griglia di valori float, della stessa dimensione del color buffer (cioè della finestra), in cui OpenGL memorizza la profondità del pixel più vicino scritto finora per ogni cella.

| Buffer | Contiene | Viene pulito con |
|--------|----------|-----------------|
| Color buffer | Il colore RGBA di ogni pixel | `GL_COLOR_BUFFER_BIT` |
| Depth buffer | La profondità (Z) del pixel più vicino | `GL_DEPTH_BUFFER_BIT` |

All'inizio di ogni frame il depth buffer va azzerato (tutti i valori a "infinito"), altrimenti i valori del frame precedente impedirebbero di disegnare qualsiasi cosa:

```python
# Il | è l'operatore OR bit a bit: combina i due flag in un unico intero
glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
```

---

### ⚙️ `glEnable` e `glDisable`: la macchina a stati di OpenGL

OpenGL è una **macchina a stati**: si attivano o disattivano funzionalità globali con `glEnable`/`glDisable`, e rimangono attive finché non vengono cambiate. Il depth-test non fa eccezione:

```python
glEnable(GL_DEPTH_TEST)   # accende il test: d'ora in poi ogni pixel viene confrontato
# ... qualsiasi numero di glDrawArrays, glBegin/glEnd, ecc.
glDisable(GL_DEPTH_TEST)  # spegne il test: torna alla sovrascrittura diretta
```

Lo stesso meccanismo è già stato usato in questo tutorial con `GL_CULL_FACE` (step 19).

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
| `d` | Attiva/disattiva depth-test |
| Click su ANIM | Attiva/disattiva animazione |
| Click su FULL | Full screen |
| Click su CULL | Attiva/disattiva backface culling |
| Click su WIRE | Attiva/disattiva wireframe |
| Click su DEPTH | Attiva/disattiva depth-test |
| Click su ◄ | Ripiega barra inferiore |

---

## ✅ Risultato

Il depth-test è attivo per default. Quando gli oggetti 3D si sovrappongono, vengono visualizzati correttamente in ordine di profondità: quelli più vicini alla camera coprono quelli più lontani, indipendentemente dall'ordine di disegno nel codice. Il tasto `d` e il pulsante **DEPTH** (arancione bruciato) permettono di disattivarlo per osservare in tempo reale il painter's problem.

---

## ➡️ Prossimo step

Nel prossimo step (**Disegniamo un cubo**) si sostituisce il triangolo con un cubo, aggiungendo più buffer di vertici e la gestione degli indici, e il depth-test diventa essenziale per visualizzare correttamente le facce sovrapposte.

[Step 23 — Disegniamo un cubo →](23-Disegniamo-un-cubo)
