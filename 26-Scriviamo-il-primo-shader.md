# ⚡ Step 26 — Scriviamo il primo shader

> **Commit:** `f4340f8` &nbsp;|&nbsp; [← Step 25](25-Carichiamo-una-mesh-da-file) &nbsp;|&nbsp; [Step 27 →](27-Applichiamo-una-texture)

---

## 🎯 Obiettivo dello step

La pipeline di rendering fissa di OpenGL — quella basata su `glMatrixMode`, `glRotatef`, `glVertexPointer` — è considerata obsoleta da oltre un decennio. Questo step la sostituisce con la **pipeline programmabile**: si scrivono due piccoli programmi in linguaggio GLSL (un *vertex shader* e un *fragment shader*) che vengono compilati e caricati direttamente nella GPU. Da questo momento in poi, il codice Python non dice più a OpenGL *cosa fare* con i vertici, ma *come la GPU stessa deve elaborarli*.

---

## 🔀 Cosa cambia rispetto allo step precedente

In `main.py` — le matrici di trasformazione escono dalla pipeline fissa di OpenGL ed entrano nelle variabili Python, calcolate con la libreria `glm`:

```diff
+import glm

 def setup(self, width, height):
-    glMatrixMode(GL_PROJECTION)
-    glLoadIdentity()
-    gluPerspective(45, width / height, 0.1, 50.0)
+    # Imposto la matrice di proiezione
+    self.m_proiezione = glm.perspective(glm.radians(45), float(width)/height, 0.1, 50.0)

 def _pre_draw(self):
-    glMatrixMode(GL_MODELVIEW)
-    glLoadIdentity()
-    glTranslatef(0, 0, -5 + self.zoom)
-    glRotatef(-self.rotx, 1, 0, 0)
-    glRotatef(-self.roty, 0, 1, 0)
+    self.m_vista = glm.mat4(1.0)
+    self.m_vista = glm.translate(self.m_vista, glm.vec3(0, 0, -5 + self.zoom))
+    self.m_vista = glm.rotate(self.m_vista, glm.radians(-self.rotx), glm.vec3(1, 0, 0))
+    self.m_vista = glm.rotate(self.m_vista, glm.radians(-self.roty), glm.vec3(0, 1, 0))

 def draw(self):
-    glRotatef(self.animation_angle, 0, 1, 0)
+    m_modello = glm.rotate(glm.mat4(1.0), glm.radians(self.animation_angle), glm.vec3(0, 1, 0))
     ...
-    self.mesh.draw()
+    self.mesh.draw(m_modello, self.m_vista, self.m_proiezione)
```

In `mesh.py` — il metodo `draw` riceve le tre matrici e le fonde in MVP; si aggiunge `_compila_shaders` che costruisce e carica il programma GLSL nella GPU:

```diff
+import glm

+    def _compila_shaders(self):
+        vertex_shader = """
+            #version 330 core
+            layout(location = 0) in vec3 vertexPosition_modelspace;
+            layout(location = 1) in vec3 vertexColor;
+            out vec3 fragmentColor;
+            uniform mat4 MVP;
+            void main(){
+                gl_Position = MVP * vec4(vertexPosition_modelspace, 1);
+                fragmentColor = vertexColor;
+            }
+        """
+        fragment_shader = """
+            #version 330 core
+            in vec3 fragmentColor;
+            out vec3 color;
+            void main(){
+                color = fragmentColor;
+            }
+        """
+        self.program = glCreateProgram()
+        ...  # compilazione, collegamento, recupero uniform location
+        self.MVP_uniform = glGetUniformLocation(self.program, "MVP")

-    def draw(self):
+    def draw(self, model, view, projection):
+        MVP = projection * view * model
+        glUseProgram(self.program)
+        glUniformMatrix4fv(self.MVP_uniform, 1, GL_FALSE, glm.value_ptr(MVP))
+        glEnableVertexAttribArray(0)
         glBindBuffer(GL_ARRAY_BUFFER, self.vertex_bufferId)
-        glVertexPointer(3, GL_FLOAT, 0, None)
-        glEnableClientState(GL_VERTEX_ARRAY)
+        glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 0, None)
+        glEnableVertexAttribArray(1)
         glBindBuffer(GL_ARRAY_BUFFER, self.color_bufferId)
-        glColorPointer(3, GL_FLOAT, 0, None)
-        glEnableClientState(GL_COLOR_ARRAY)
+        glVertexAttribPointer(1, 3, GL_FLOAT, GL_FALSE, 0, None)
-        glDrawArrays(self.type, 0, self.length)
+        glDrawArrays(self.type, 0, self.length * 3)
+        glUseProgram(0)
```

---

## 📄 Codice — `Mesh._compila_shaders` e `Mesh.draw`

```python
def _compila_shaders(self):
    vertex_shader = """
        #version 330 core

        // Dati in input, variabili per ciascun vertice
        // ATTENZIONE agli indici scelti
        layout(location = 0) in vec3 vertexPosition_modelspace;
        layout(location = 1) in vec3 vertexColor;

        // Dati in output, interpolati per ciascun frammento
        out vec3 fragmentColor;

        // Valore passato allo shader che rimane costante per tutto il draw call
        uniform mat4 MVP;

        void main(){
            // Trasforma la posizione del vertice in clip space
            gl_Position = MVP * vec4(vertexPosition_modelspace, 1);

            // Passa il colore al fragment shader (verrà interpolato)
            fragmentColor = vertexColor;
        }
    """

    fragment_shader = """
        #version 330 core

        // Colore interpolato ricevuto dal vertex shader
        in vec3 fragmentColor;

        // Colore del pixel in output
        out vec3 color;

        void main(){
            color = fragmentColor;
        }
    """

    # Creo il contenitore del programma sulla GPU
    self.program = glCreateProgram()

    # Compilazione del vertex shader
    vs = glCreateShader(GL_VERTEX_SHADER)
    glShaderSource(vs, vertex_shader)
    glCompileShader(vs)
    if GL_TRUE != glGetShaderiv(vs, GL_COMPILE_STATUS):
        print(glGetShaderInfoLog(vs))
        return False
    glAttachShader(self.program, vs)

    # Compilazione del fragment shader
    fs = glCreateShader(GL_FRAGMENT_SHADER)
    glShaderSource(fs, fragment_shader)
    glCompileShader(fs)
    if GL_TRUE != glGetShaderiv(vs, GL_COMPILE_STATUS):
        print(glGetShaderInfoLog(vs))
        return False
    glAttachShader(self.program, fs)

    # Collegamento (linking) dei due shader in un unico programma
    glLinkProgram(self.program)
    if GL_TRUE != glGetProgramiv(self.program, GL_LINK_STATUS):
        print(glGetProgramInfoLog(self.program))
        return False

    # Recupero la posizione della variabile uniform "MVP" nel programma
    self.MVP_uniform = glGetUniformLocation(self.program, "MVP")
    return True


def draw(self, model, view, projection):
    if not self.shaders_ok:
        return

    # La matrice MVP combina le tre trasformazioni in un'unica moltiplicazione
    # NOTA: l'ordine è cruciale — prima model, poi view, poi projection
    MVP = projection * view * model

    # Attivo il programma shader sulla GPU
    glUseProgram(self.program)

    # Invio la matrice MVP al vertex shader tramite la variabile uniform
    glUniformMatrix4fv(self.MVP_uniform, 1, GL_FALSE, glm.value_ptr(MVP))

    # Collego il buffer delle posizioni all'attributo 0 (location = 0 nel vertex shader)
    glEnableVertexAttribArray(0)
    glBindBuffer(GL_ARRAY_BUFFER, self.vertex_bufferId)
    glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 0, None)

    # Collego il buffer dei colori all'attributo 1 (location = 1 nel vertex shader)
    glEnableVertexAttribArray(1)
    glBindBuffer(GL_ARRAY_BUFFER, self.color_bufferId)
    glVertexAttribPointer(1, 3, GL_FLOAT, GL_FALSE, 0, None)

    glDrawArrays(self.type, 0, self.length * 3)

    glDisableClientState(GL_VERTEX_ARRAY)
    glDisableClientState(GL_COLOR_ARRAY)

    # Disattivo il programma e sgancio i buffer
    glUseProgram(0)
    glBindBuffer(GL_ARRAY_BUFFER, 0)
```

---

## 🧠 Concetti chiave

### 🏭 Perché la pipeline fissa è stata abbandonata?

Negli step precedenti le trasformazioni dei vertici venivano delegate a OpenGL tramite funzioni come `glRotatef` e `glTranslatef`. Questo meccanismo si chiama **pipeline fissa** (*fixed-function pipeline*): OpenGL applicava una sequenza predeterminata di operazioni, e lo sviluppatore poteva solo regolare alcuni parametri.

Il problema è che la pipeline fissa non è flessibile: non permette, ad esempio, di implementare ombre dinamiche, deformazioni dei modelli, effetti di luce personalizzati o post-processing. Per questo OpenGL 3.3 (2010) l'ha dichiarata obsoleta, sostituendola con la **pipeline programmabile**: lo sviluppatore scrive i programmi che la GPU esegue su ogni vertice e su ogni pixel. Questi programmi si chiamano **shader**.

Con la pipeline programmabile:
- `glMatrixMode` + `glRotatef` → calcolata manualmente con `glm.rotate` e passata come `uniform`
- `glVertexPointer` + `glEnableClientState` → `glVertexAttribPointer` + `glEnableVertexAttribArray`
- Le trasformazioni non sono più una *black box* di OpenGL: il codice GLSL nel vertex shader dice esattamente come ogni vertice viene spostato

---

### 🔢 Cos'è la matrice MVP e perché l'ordine conta

Ogni vertice della mesh ha coordinate nel suo **spazio locale** (model space). Prima di arrivare allo schermo, deve attraversare tre trasformazioni successive:

| Matrice | Trasformazione | Spazio risultante |
|---------|---------------|-------------------|
| **M** — Model | Posiziona e ruota l'oggetto nel mondo | World space |
| **V** — View | Sposta la scena in modo che la telecamera sia nell'origine | Camera space |
| **P** — Projection | Applica la prospettiva, schiaccia su [-1, 1] | Clip space |

Moltiplicarle una sola volta prima del draw call, ottenendo `MVP = P * V * M`, è più efficiente che applicarle separatamente su ogni vertice. Il vertex shader le applica tutte e tre in un'istruzione:

```glsl
gl_Position = MVP * vec4(vertexPosition_modelspace, 1);
```

L'ordine di moltiplicazione è **non commutativo**: `P * V * M` è diverso da `M * V * P`. La regola è che la matrice più a destra si applica per prima: prima il modello viene posizionato nel mondo (M), poi la scena viene vista dalla telecamera (V), poi si applica la prospettiva (P).

![Pipeline di trasformazione MVP](images/shader-pipeline-mvp.svg)

---

### 🖥️ Come funziona la compilazione degli shader

Un programma shader è testo sorgente GLSL — proprio come il Python che scriviamo noi, ma viene compilato ed eseguito dalla GPU. Il processo segue questi passi:

**1. Creare e compilare i singoli shader**

```python
vs = glCreateShader(GL_VERTEX_SHADER)   # alloca uno slot per il vertex shader
glShaderSource(vs, vertex_shader)        # carica il codice sorgente
glCompileShader(vs)                      # compila (come fa `python -m py_compile`)
if GL_TRUE != glGetShaderiv(vs, GL_COMPILE_STATUS):
    print(glGetShaderInfoLog(vs))        # stampa gli errori di compilazione
```

**2. Collegare gli shader in un programma**

```python
self.program = glCreateProgram()   # il "programma" che gira sulla GPU
glAttachShader(self.program, vs)   # aggiungo il vertex shader
glAttachShader(self.program, fs)   # aggiungo il fragment shader
glLinkProgram(self.program)        # li collego (come fa il linker in C)
```

**3. Attivarlo durante il draw**

```python
glUseProgram(self.program)   # da questo momento la GPU usa il nostro codice
# ... draw call ...
glUseProgram(0)              # ripristina la pipeline di default (disabilita gli shader)
```

La separazione in vertex shader e fragment shader rispecchia i due momenti distinti della pipeline: prima si calcolano le posizioni dei vertici, poi si calcola il colore di ogni pixel (frammento) tra un vertice e l'altro.

---

### 🔌 Uniform e attributi: due modi per passare dati agli shader

Gli shader ricevono dati dalla CPU in due modi fondamentalmente diversi:

| Tipo | Dichiarazione GLSL | Valore | Cambia tra vertici? |
|------|--------------------|--------|---------------------|
| **Attributo** | `layout(location = N) in vec3 nome;` | Diverso per ogni vertice | Sì — letto dal VBO |
| **Uniform** | `uniform mat4 nome;` | Uguale per tutti i vertici del draw call | No — costante per tutto il draw |

Gli **attributi** sono i dati che variano vertice per vertice: posizione, colore, normale, coordinate UV. Il numero `location = 0` e `location = 1` nel GLSL corrisponde all'indice passato a `glVertexAttribPointer(0, ...)` e `glVertexAttribPointer(1, ...)` in Python — è il "canale" attraverso cui il VBO raggiunge lo shader.

Gli **uniform** sono valori che rimangono costanti per l'intera chiamata `glDrawArrays`: la matrice MVP è un uniform perché è la stessa per tutti i vertici dell'oggetto. Si impostano con:

```python
# Recupero la posizione dell'uniform nel programma (fatto una volta sola)
self.MVP_uniform = glGetUniformLocation(self.program, "MVP")

# Invio il valore corrente prima di ogni draw call
glUniformMatrix4fv(self.MVP_uniform, 1, GL_FALSE, glm.value_ptr(MVP))
```

`glm.value_ptr(MVP)` converte la matrice `glm.mat4` in un puntatore a dati grezzi compatibile con OpenGL.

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

Al termine dello step il cubo viene visualizzato esattamente come prima, ma la pipeline che lo produce è completamente diversa: ogni vertice passa attraverso il vertex shader che applica la matrice MVP, e ogni pixel viene colorato dal fragment shader con il colore interpolato dai vertici vicini. La pipeline fissa di OpenGL non viene più usata.

---

## ➡️ Prossimo step

Nel prossimo step (**Applichiamo una texture**) si estende il vertex shader per gestire le coordinate UV e si carica un'immagine dalla CPU alla GPU, così da applicare una texture all'oggetto invece di usare colori per vertice.

[Step 27 — Applichiamo una texture →](27-Applichiamo-una-texture)
