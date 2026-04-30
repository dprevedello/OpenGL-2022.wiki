# 🔳 Step 24 — Oggetti solidi e wireframe

> **Commit:** `2b531fe` &nbsp;|&nbsp; [← Step 23](23-Disegniamo-un-cubo) &nbsp;|&nbsp; [Step 25 →](25-Carichiamo-una-mesh-da-file)

---

## 🎯 Obiettivo dello step

Si sovrappone al cubo solido un secondo cubo disegnato in modalità wireframe, così da avere contemporaneamente la superficie colorata e la griglia degli spigoli in evidenza. L'obiettivo è testare l'interazione tra le tre funzionalità già introdotte — backface culling, depth-test e wireframe — osservando come si combinano quando un oggetto viene disegnato in due passate successive.

---

## 🔀 Cosa cambia rispetto allo step precedente

```diff
 def draw(self):
     ...
     glPushMatrix()
     cubo(self.buffers)
+    glPolygonMode(GL_FRONT_AND_BACK, GL_LINE)
+    glLineWidth(3.0)
+    cubo(self.buffers, [1, 1, 1])
+    if not self.wireframe:
+        glPolygonMode(GL_FRONT_AND_BACK, GL_FILL)
     glPopMatrix()

-def cubo(buffers):
+def cubo(buffers, colore=None):
     ...
-    # Agganciamo il buffer dei colori
-    glBindBuffer(GL_ARRAY_BUFFER, buffers['c'])
-    glColorPointer(3, GL_FLOAT, 0, None)
-    glEnableClientState(GL_COLOR_ARRAY)
+    if colore is None:
+        glBindBuffer(GL_ARRAY_BUFFER, buffers['c'])
+        glColorPointer(3, GL_FLOAT, 0, None)
+        glEnableClientState(GL_COLOR_ARRAY)
+    else:
+        glColor3fv(colore)
```

---

## 📄 Codice — `draw` e `cubo`

```python
def draw(self):
    self._pre_draw()

    glRotatef(self.animation_angle, 0, 1, 0)
    if self.animate:
        self.animation_angle += (360 / 5 / self.frame_rate)

    glPushMatrix()

    # --- Passata 1: cubo solido con colori dal VBO ---
    cubo(self.buffers)

    # --- Passata 2: wireframe bianco sovrapposto ---
    # Passa alla modalità "solo bordi": ogni quad viene disegnato
    # come quattro segmenti invece che come un poligono pieno
    glPolygonMode(GL_FRONT_AND_BACK, GL_LINE)
    glLineWidth(3.0)
    # Il parametro colore=[1,1,1] forza il bianco, ignorando il VBO colori
    cubo(self.buffers, [1, 1, 1])

    # Ripristina GL_FILL solo se la modalità wireframe globale non è attiva;
    # in caso contrario la scena rimane interamente in GL_LINE
    if not self.wireframe:
        glPolygonMode(GL_FRONT_AND_BACK, GL_FILL)

    glPopMatrix()

    if self.interface_2D:
        self.canvas2D.draw()
    self._post_draw()


def cubo(buffers, colore=None):
    # Agganciamo il buffer dei vertici (invariato)
    glBindBuffer(GL_ARRAY_BUFFER, buffers['v'])
    glVertexPointer(3, GL_FLOAT, 0, None)
    glEnableClientState(GL_VERTEX_ARRAY)

    if colore is None:
        # Modalità normale: colori interpolati dal VBO
        glBindBuffer(GL_ARRAY_BUFFER, buffers['c'])
        glColorPointer(3, GL_FLOAT, 0, None)
        glEnableClientState(GL_COLOR_ARRAY)
    else:
        # Modalità colore uniforme: un solo colore flat per tutti i vertici
        # Non si aggancia nessun buffer; glColor3fv sovrascrive lo stato corrente
        glColor3fv(colore)

    glDrawArrays(buffers['type'], 0, buffers['len'])

    glDisableClientState(GL_VERTEX_ARRAY)
    glDisableClientState(GL_COLOR_ARRAY)
```

---

## 🧠 Concetti chiave

### 🎨 Perché disegnare lo stesso oggetto due volte?

Supponiamo di voler vedere sia la superficie colorata di un cubo sia la griglia degli spigoli. Non esiste una singola chiamata OpenGL che produca entrambi gli effetti in un solo passaggio: le modalità `GL_FILL` e `GL_LINE` sono mutuamente esclusive per ogni singola chiamata a `glDrawArrays`.

La soluzione è il **doppio passaggio di rendering** (*double pass*): si chiama `glDrawArrays` una prima volta per disegnare il solido, poi si modifica lo stato OpenGL e si richiama `glDrawArrays` una seconda volta per sovrapporre il wireframe. L'oggetto in memoria (i VBO) non viene duplicato: cambia solo la modalità di interpretazione dei dati da parte della GPU.

```python
# Passata 1 — stato: GL_FILL (default)
cubo(self.buffers)               # disegna le facce piene con i colori

# Passata 2 — cambio di stato
glPolygonMode(GL_FRONT_AND_BACK, GL_LINE)
glLineWidth(3.0)
cubo(self.buffers, [1, 1, 1])    # ridisegna gli stessi vertici, solo bordi bianchi
```

![Doppio passaggio: solido poi wireframe sovrapposto](images/double-pass-rendering.svg)

---

### 🔲 Come funziona `glPolygonMode`

`glPolygonMode(faccia, modalità)` controlla come OpenGL rasterizza i poligoni: non cambia i dati nei buffer, ma dice alla GPU *come* convertire i vertici in pixel.

| Modalità | Effetto |
|----------|---------|
| `GL_FILL` | Le facce vengono riempite completamente (comportamento di default) |
| `GL_LINE` | Solo i bordi di ogni faccia vengono tracciati come linee |
| `GL_POINT` | Solo i vertici vengono disegnati come punti |

Il primo parametro, `GL_FRONT_AND_BACK`, specifica che la modalità si applica sia alle facce frontali che a quelle posteriori. Si usa `GL_FRONT_AND_BACK` perché in questo step non è garantito che il backface culling sia sempre attivo: applicando la modalità a entrambe le facce, il wireframe è visibile in ogni configurazione.

`glLineWidth(3.0)` imposta lo spessore delle linee in pixel. Il valore predefinito è `1.0`; aumentarlo a `3.0` rende gli spigoli del wireframe chiaramente distinguibili dal solido sottostante.

---

### 🎨 Colore uniforme con `glColor3fv` invece del buffer

Fino allo step precedente, la funzione `cubo` usava sempre il VBO dei colori: ogni vertice aveva il proprio colore interpolato. Per la passata wireframe serve un colore unico (bianco `[1,1,1]`) per tutti i vertici, senza dover caricare un nuovo VBO nella GPU.

La soluzione è aggiungere un parametro opzionale `colore=None` alla funzione:

```python
def cubo(buffers, colore=None):
    ...
    if colore is None:
        # percorso normale: aggancia il VBO dei colori
        glBindBuffer(GL_ARRAY_BUFFER, buffers['c'])
        glColorPointer(3, GL_FLOAT, 0, None)
        glEnableClientState(GL_COLOR_ARRAY)
    else:
        # percorso flat: imposta un colore uniforme per tutti i vertici
        glColor3fv(colore)
```

Quando si chiama `glColor3fv([1,1,1])`, OpenGL memorizza quel colore come *colore corrente*: ogni vertice successivo lo usa come proprio colore, finché non viene abilitato `GL_COLOR_ARRAY` o finché non si chiama di nuovo `glColor3fv`. Disabilitare `GL_COLOR_ARRAY` (o semplicemente non abilitarlo) è sufficiente perché il colore flat abbia effetto.

Il parametro di default `None` (non `[]` o `[0,0,0]`) ha un significato preciso: il valore `None` segnala esplicitamente l'assenza di un colore imposto, a differenza di una lista vuota che potrebbe causare errori, o di un colore di default arbitrario che renderebbe il comportamento poco intuitivo.

---

### 🔁 Interazione con il flag `self.wireframe`

La condizione `if not self.wireframe` alla fine della sequenza di disegno garantisce la coerenza con la modalità wireframe globale già introdotta allo step 21:

- **`self.wireframe = False`** (modalità normale): dopo la passata wireframe overlay, si ripristina `GL_FILL`. La 2D interface e tutto ciò che viene disegnato dopo vengono resi come poligoni pieni.
- **`self.wireframe = True`** (modalità wireframe globale attivata dall'utente): si lascia OpenGL nello stato `GL_LINE` già impostato. L'intera scena rimane in wireframe, compresa la prima passata del cubo — che in questo caso mostra solo gli spigoli anch'essa.

Questa logica evita di introdurre un ulteriore flag o di controllare lo stato OpenGL corrente: si sfrutta la variabile già esistente come fonte di verità.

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

Al termine dello step il cubo viene visualizzato con le facce colorate e, sovrapposta, una griglia bianca di spigoli più spessa. Attivando o disattivando backface culling, depth-test e wireframe tramite i tasti `c`, `d` e `w` è possibile osservare in tempo reale come ciascuna funzionalità influisce sulla resa dell'oggetto.

---

## ➡️ Prossimo step

Nel prossimo step (**Carichiamo una mesh da file**) il cubo hardcoded viene sostituito da una geometria caricata da un file esterno, rendendo la scena capace di visualizzare qualsiasi modello 3D.

[Step 25 — Carichiamo una mesh da file →](25-Carichiamo-una-mesh-da-file)
