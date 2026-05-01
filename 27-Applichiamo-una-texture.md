# 🌍 Step 27 — Applichiamo una texture

> **Commit:** `024598b` &nbsp;|&nbsp; [← Step 26](26-Scriviamo-il-primo-shader) &nbsp;|&nbsp; [Step 28 →](28-Illuminiamo-la-scena)

---

## 🎯 Obiettivo dello step

Finora i modelli venivano colorati assegnando un colore a ciascun vertice, con i colori intermedi interpolati dalla GPU. In questo step si sostituisce la colorazione per vertice con una **texture**: un'immagine JPEG caricata dalla CPU nella memoria della GPU, la cui proiezione sulla superficie è controllata dalle **coordinate UV** associate a ciascun vertice. Il modello utilizzato è una sfera terrestre (`earth.obj`) con la mappa del mondo come texture.

---

## 🔀 Cosa cambia rispetto allo step precedente

In `main.py` — si carica un nuovo modello con texture e si avvicina la telecamera:

```diff
 def _load_resouces(self):
-    self.mesh = Mesh('./mesh/box-C3F_V3F.obj')
+    self.mesh = Mesh('./mesh/earth.obj', './mesh/earthmap.2k.jpg')

-    self.m_vista = glm.translate(self.m_vista, glm.vec3(0, 0, -5 + self.zoom))
+    self.m_vista = glm.translate(self.m_vista, glm.vec3(0, 0, -2 + self.zoom))
```

In `mesh.py` — il formato dei dati cambia da C3F_V3F (6 float) a T2F_N3F_V3F (8 float); il buffer dei colori è sostituito dal buffer UV; si aggiunge il caricamento della texture:

```diff
+import cv2

-def __init__(self, file):
+def __init__(self, file, texture_path):

-    self.length = len(data) // 6
-    data = data.reshape(self.length, 2, 3).astype(numpy.float32)
-    self.vertici = data[:, 1].reshape(-1)
-    self.colori  = data[:, 0].reshape(-1)
+    self.length = len(data) // 8
+    data = data.reshape(self.length, 8).astype(numpy.float32)
+    self.vertici = data[:, 5:8].reshape(-1)
+    self.texel   = data[:, 0:2].reshape(-1)

-    self.color_bufferId = glGenBuffers(1)
-    glBindBuffer(GL_ARRAY_BUFFER, self.color_bufferId)
-    glBufferData(GL_ARRAY_BUFFER, 4 * len(self.colori), self.colori, GL_STATIC_DRAW)
+    self.texel_bufferId = glGenBuffers(1)
+    glBindBuffer(GL_ARRAY_BUFFER, self.texel_bufferId)
+    glBufferData(GL_ARRAY_BUFFER, 4 * len(self.texel), self.texel, GL_STATIC_DRAW)

+    self.texture_id = glGenTextures(1)
+    glBindTexture(GL_TEXTURE_2D, self.texture_id)
+    img = cv2.flip(cv2.imread(texture_path), 0)
+    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB, img.shape[1], img.shape[0], 0, GL_BGR, GL_UNSIGNED_BYTE, img.data)
+    glGenerateMipmap(GL_TEXTURE_2D)
```

Negli shader GLSL — la variabile per vertice passa da `vec3 vertexColor` a `vec2 vertexUVcoords`; il fragment shader campiona la texture tramite `sampler2D`:

```diff
-layout(location = 1) in vec3 vertexColor;
-out vec3 fragmentColor;
+layout(location = 1) in vec2 vertexUVcoords;
+out vec2 UV;

-fragmentColor = vertexColor;
+UV = vertexUVcoords;

 // fragment shader
-in vec3 fragmentColor;
+in vec2 UV;
+uniform sampler2D textureSampler;
-color = fragmentColor;
+color = texture2D(textureSampler, UV).rgb;
```

Nel metodo `draw` si aggiunge il binding della texture e i parametri di campionamento:

```diff
+    glUniform1i(self.texture_sampler_uniform, 0)
+    glBindTexture(GL_TEXTURE_2D, self.texture_id)
+    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_REPEAT)
+    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_REPEAT)
+    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR_MIPMAP_LINEAR)
+    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR)
```

Infine si aggiungono `get_bbox()` e `get_scale_matrix()` per ridimensionare automaticamente il modello in base alle sue dimensioni reali:

```diff
+    self.scale_matrix = self.get_scale_matrix()

-    MVP = projection * view * model
+    MVP = projection * view * model * self.scale_matrix
```

---

## 📄 Codice — `Mesh.__init__` (caricamento texture e UV)

```python
import cv2
from OpenGL.GL import *
from pywavefront import Wavefront
import numpy
import glm


class Mesh:

    def __init__(self, file, texture_path):
        # Carico la mesh dal file .obj
        mesh = Wavefront(file)
        # Stampa il formato dei dati: in questo caso T2F_N3F_V3F
        # (Texture 2 float, Normal 3 float, Vertex 3 float) = 8 float per vertice
        print(mesh.mesh_list[0].materials[0].vertex_format)

        # Estraggo i dati in un vettore piatto
        data = numpy.array([])
        for m_item in mesh.mesh_list:
            for mat in m_item.materials:
                data = numpy.append(data, mat.vertices)

        # N. di vertici: ogni vertice occupa 8 float
        self.length = len(data) // 8
        # Riorganizzazione in matrice (N, 8): ogni riga è un vertice completo
        data = data.reshape(self.length, 8).astype(numpy.float32)

        # Layout T2F_N3F_V3F:
        #  indici 0,1   → U, V      (coordinate texture)
        #  indici 2,3,4 → nx, ny, nz (normali — non usate in questo step)
        #  indici 5,6,7 → x, y, z   (posizione del vertice)
        self.vertici = data[:, 5:8].reshape(-1)
        self.texel   = data[:, 0:2].reshape(-1)

        # Caricamento posizioni vertici nella GPU
        self.vertex_bufferId = glGenBuffers(1)
        glBindBuffer(GL_ARRAY_BUFFER, self.vertex_bufferId)
        glBufferData(GL_ARRAY_BUFFER, 4 * len(self.vertici), self.vertici, GL_STATIC_DRAW)

        # Caricamento coordinate UV nella GPU
        self.texel_bufferId = glGenBuffers(1)
        glBindBuffer(GL_ARRAY_BUFFER, self.texel_bufferId)
        glBufferData(GL_ARRAY_BUFFER, 4 * len(self.texel), self.texel, GL_STATIC_DRAW)

        glBindBuffer(GL_ARRAY_BUFFER, 0)

        # --- Caricamento della texture ---
        # Creo un "contenitore" per la texture sulla GPU
        self.texture_id = glGenTextures(1)
        glBindTexture(GL_TEXTURE_2D, self.texture_id)

        # cv2.imread legge l'immagine in formato BGR (non RGB come OpenGL si aspetta)
        # cv2.flip(..., 0) capovolge verticalmente: OpenGL ha l'asse Y verso l'alto,
        # le immagini lo hanno verso il basso
        img = cv2.flip(cv2.imread(texture_path), 0)

        # Trasferisco i pixel dalla RAM alla VRAM
        glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB,
                     img.shape[1], img.shape[0],
                     0, GL_BGR, GL_UNSIGNED_BYTE, img.data)

        # Genero i mipmap: versioni ridotte della texture per le distanze maggiori
        glGenerateMipmap(GL_TEXTURE_2D)

        glBindTexture(GL_TEXTURE_2D, 0)

        self.type = GL_TRIANGLES
        self.shaders_ok = self._compila_shaders()

    # ... _compila_shaders invariato nella struttura, vedere diff per i dettagli GLSL ...

    def draw(self, model, view, projection):
        if not self.shaders_ok:
            return

        # La scale_matrix ridimensiona il modello per farlo stare nell'unità
        MVP = projection * view * model * self.scale_matrix

        glUseProgram(self.program)
        glUniformMatrix4fv(self.MVP_uniform, 1, GL_FALSE, glm.value_ptr(MVP))

        # Collego le posizioni all'attributo 0
        glEnableVertexAttribArray(0)
        glBindBuffer(GL_ARRAY_BUFFER, self.vertex_bufferId)
        glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 0, None)

        # Collego le coordinate UV all'attributo 1 (vec2, non vec3!)
        glEnableVertexAttribArray(1)
        glBindBuffer(GL_ARRAY_BUFFER, self.texel_bufferId)
        glVertexAttribPointer(1, 2, GL_FLOAT, GL_FALSE, 0, None)

        # Associo la texture all'unità 0 e passo l'indice al sampler
        glUniform1i(self.texture_sampler_uniform, 0)
        glBindTexture(GL_TEXTURE_2D, self.texture_id)

        # Parametri di campionamento
        glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_REPEAT)  # U che supera 1 → ripete
        glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_REPEAT)  # V che supera 1 → ripete
        glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR_MIPMAP_LINEAR)  # distanza → mipmap
        glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR)  # ingrandimento → bilineare

        glDrawArrays(self.type, 0, self.length * 3)

        glDisableVertexAttribArray(0)
        glDisableVertexAttribArray(1)

        glUseProgram(0)
        glBindBuffer(GL_ARRAY_BUFFER, 0)
        glBindTexture(GL_TEXTURE_2D, 0)

    def get_bbox(self):
        """Calcola il bounding box della mesh (min/max per ciascun asse)."""
        if not hasattr(self, 'bbox'):
            self.bbox = [numpy.min(self.vertici[::3]),  numpy.max(self.vertici[::3]),
                         numpy.min(self.vertici[1::3]), numpy.max(self.vertici[1::3]),
                         numpy.min(self.vertici[2::3]), numpy.max(self.vertici[2::3])]
        return self.bbox

    def get_scale_matrix(self):
        """Restituisce una matrice di scala che fa stare la mesh in un cubo unitario."""
        bbox = self.get_bbox()
        width  = abs(bbox[0]) + abs(bbox[1])
        height = abs(bbox[2]) + abs(bbox[3])
        depth  = abs(bbox[4]) + abs(bbox[5])
        scale_factor = 1. / max(width, height, depth)
        return glm.scale(glm.vec3(scale_factor))
```

---

## 🧠 Concetti chiave

### 🗺️ Perché servono le coordinate UV?

Finora ogni vertice portava un colore: la GPU interpolava tra i colori dei vertici per colorare i pixel intermedi. Ma un colore uniforme per zona è limitante — non permette di rappresentare dettagli fini come le coste di un continente o le striature di una superficie in legno.

Una **texture** è un'immagine 2D caricata nella memoria della GPU: invece di un colore `(r, g, b)`, ogni vertice porta una coppia di coordinate `(U, V)` che indicano *quale punto dell'immagine* corrisponde a quel vertice. La GPU interpola le coordinate UV tra un vertice e l'altro, campionando l'immagine al punto giusto per ogni pixel — ottenendo così una mappatura continua dell'immagine sulla superficie 3D.

Le coordinate UV sono normalizzate nell'intervallo `[0, 1]`:
- `U = 0` → bordo sinistro dell'immagine, `U = 1` → bordo destro
- `V = 0` → bordo inferiore dell'immagine, `V = 1` → bordo superiore

Ogni punto della mesh ha le sue coordinate UV memorizzate nel file OBJ dal programma di modellazione (es. Blender) che ha eseguito il **UV unwrapping**: il processo di "srotolamento" della superficie 3D su un piano 2D, simile a come si srotola la buccia di un'arancia per tenerla piatta.

![Coordinate UV e texture mapping](images/uv-texture-mapping.svg)

---

### 📐 Il formato T2F_N3F_V3F e il nuovo reshape

Lo step precedente usava il formato **C3F_V3F** (6 float per vertice). Il file `earth.obj` usa il formato **T2F_N3F_V3F** (8 float per vertice):

| Indici | Dati | Descrizione |
|--------|------|-------------|
| `0, 1` | `U, V` | Coordinate texture |
| `2, 3, 4` | `nx, ny, nz` | Normali (non usate in questo step) |
| `5, 6, 7` | `x, y, z` | Posizione del vertice |

Il reshape si adatta di conseguenza: invece di `(N, 2, 3)` si usa `(N, 8)` — ogni riga è un vettore piatto di 8 float. L'estrazione degli elementi desiderati usa lo **slicing** di NumPy:

```python
data = data.reshape(self.length, 8).astype(numpy.float32)

# Slicing [inizio:fine] → seleziona le colonne da 5 a 7 incluse
self.vertici = data[:, 5:8].reshape(-1)   # (N, 3) → vettore piatto

# Le coordinate UV occupano le prime due colonne
self.texel   = data[:, 0:2].reshape(-1)   # (N, 2) → vettore piatto
```

Le normali ai campi `2:5` vengono lette ma ignorate per ora — serviranno nello step successivo per il calcolo dell'illuminazione.

---

### 🖼️ Come si carica una texture nella GPU

Il percorso di un'immagine dalla CPU alla GPU segue quattro fasi distinte:

**1. Leggere l'immagine dalla CPU con OpenCV**

```python
img = cv2.flip(cv2.imread(texture_path), 0)
```

`cv2.imread` restituisce un array NumPy con i canali nell'ordine **BGR** (Blue-Green-Red), non RGB. Il ribaltamento verticale (`cv2.flip(..., 0)`) è necessario perché OpenGL posiziona `V=0` in basso, mentre le immagini hanno la riga 0 in alto.

**2. Creare un oggetto texture sulla GPU**

```python
self.texture_id = glGenTextures(1)
glBindTexture(GL_TEXTURE_2D, self.texture_id)
```

`glGenTextures` funziona esattamente come `glGenBuffers`: alloca un ID numerico che identifica la texture nella VRAM. `glBindTexture` la rende "corrente" per le successive operazioni.

**3. Trasferire i pixel in VRAM**

```python
glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB,
             img.shape[1], img.shape[0],
             0, GL_BGR, GL_UNSIGNED_BYTE, img.data)
```

I parametri più importanti: `GL_RGB` è il formato interno scelto dalla GPU; `GL_BGR` è il formato dei dati in arrivo da OpenCV; `GL_UNSIGNED_BYTE` significa che ogni canale è un intero da 0 a 255.

**4. Generare i mipmap**

```python
glGenerateMipmap(GL_TEXTURE_2D)
```

I **mipmap** sono versioni pre-ridotte della texture (½, ¼, ⅛, …). Quando un oggetto è lontano dalla telecamera e occupa pochi pixel, la GPU usa il mipmap della dimensione appropriata invece di campionare casualmente l'immagine originale — evitando il **moiré** (l'effetto di scintillio che si vede sulle texture lontane senza mipmap).

---

### 🔧 Parametri di campionamento e wrap mode

Ogni volta che si disegna, si specificano i parametri che controllano *come* la GPU preleva i colori dalla texture:

```python
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_REPEAT)
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_REPEAT)
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR_MIPMAP_LINEAR)
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR)
```

| Parametro | Valore scelto | Significato |
|-----------|--------------|-------------|
| `WRAP_S` (asse U) | `GL_REPEAT` | Se U > 1, la texture si ripete |
| `WRAP_T` (asse V) | `GL_REPEAT` | Se V > 1, la texture si ripete |
| `MIN_FILTER` | `GL_LINEAR_MIPMAP_LINEAR` | Pixel piccoli: interpola tra due mipmap vicini |
| `MAG_FILTER` | `GL_LINEAR` | Pixel grandi: interpolazione bilineare tra texel |

`S` e `T` sono le lettere usate da OpenGL per gli assi della texture (equivalenti a U e V). `GL_LINEAR_MIPMAP_LINEAR` è la modalità di alta qualità chiamata **trilinear filtering**: interpola tra i quattro texel vicini del mipmap più adeguato *e* tra il mipmap di livello superiore e inferiore — 8 campionamenti in totale per pixel.

---

### 📏 Scale matrix dal bounding box

La sfera terrestre è definita nel file OBJ con le sue dimensioni reali (in gradi o in unità arbitrarie del modellatore) — potrebbe avere dimensioni molto diverse dall'unità OpenGL. Il metodo `get_scale_matrix()` calcola automaticamente un fattore di scala che fa stare il modello in un cubo `[-1, 1]³`:

```python
def get_scale_matrix(self):
    bbox = self.get_bbox()
    width  = abs(bbox[0]) + abs(bbox[1])   # estensione lungo X
    height = abs(bbox[2]) + abs(bbox[3])   # estensione lungo Y
    depth  = abs(bbox[4]) + abs(bbox[5])   # estensione lungo Z
    scale_factor = 1. / max(width, height, depth)
    return glm.scale(glm.vec3(scale_factor))
```

La scala viene calcolata una sola volta nel costruttore (`self.scale_matrix = self.get_scale_matrix()`) e poi moltiplicata a destra della MVP ad ogni frame:

```python
MVP = projection * view * model * self.scale_matrix
```

Moltiplicarla per ultima (più a destra) significa che viene applicata **prima** delle altre trasformazioni — la mesh viene prima ridimensionata nel suo spazio locale, poi ruotata, poi vista dalla telecamera, poi proiettata. Questo spiega anche l'avvicinamento della telecamera da `-5` a `-2`: con la scala normalizzata, il modello occupa circa 1 unità, non più le 5-6 unità del cubo precedente.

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

Al termine dello step la scena visualizza una sfera terrestre con la mappa del mondo proiettata sulla superficie tramite coordinate UV. Ruotando il modello con il mouse si può esplorare il globo da ogni angolazione. Il modello si ridimensiona automaticamente in base alle proprie dimensioni reali grazie alla scale matrix calcolata dal bounding box.

---

## ➡️ Prossimo step

Nel prossimo step (**Illuminiamo la scena**) si introducono i modelli di illuminazione: le normali ai vertici — già presenti nel formato T2F_N3F_V3F ma finora ignorate — vengono usate per calcolare l'intensità della luce su ciascun frammento, dando al modello un aspetto tridimensionale realistico.

[Step 28 — Illuminiamo la scena →](28-Illuminiamo-la-scena)
