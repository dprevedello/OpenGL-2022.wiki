# 💡 Step 28 — Illuminiamo la scena

> **Commit:** `8890738` &nbsp;|&nbsp; [← Step 27](27-Applichiamo-una-texture) &nbsp;|&nbsp; [Step 29 →](29-Prossimo-step)

---

## 🎯 Obiettivo dello step

Finora i colori dei frammenti vengono ricavati direttamente dalla texture, senza alcuna considerazione della luce: il modello appare piatto e uniforme in ogni punto della superficie. In questo step si aggiunge agli shader l'**algoritmo di illuminazione locale**, noto come modello di Phong: ogni frammento riceve un colore che dipende dall'angolo tra la sua normale e la direzione della luce, producendo ombre, sfumature e riflessi speculari realistici.

---

## 🔀 Cosa cambia rispetto allo step precedente

In `mesh.py` — si estraggono le normali dal formato T2F_N3F_V3F (già presenti nei dati ma finora ignorate) e si caricano in un terzo buffer sulla GPU:

```diff
  self.vertici = data[:, 5:8].reshape(-1)
  self.texel   = data[:, 0:2].reshape(-1)
+ self.normali = data[:, 2:5].reshape(-1)

+ self.normal_bufferId = glGenBuffers(1)
+ glBindBuffer(GL_ARRAY_BUFFER, self.normal_bufferId)
+ glBufferData(GL_ARRAY_BUFFER, 4 * len(self.normali), self.normali, GL_STATIC_DRAW)
```

Nel **vertex shader** — si aggiunge l'attributo di input per la normale, due nuovi uniform (`M` e `V`) e tre variabili di output verso il fragment shader:

```diff
+ layout(location = 2) in vec3 vertexNormal_modelspace;

+ out vec3 vertexPosition_worldspace;
+ out vec4 vertexToCamera_cameraspace;
+ out vec4 normal_cameraspace;

+ uniform mat4 M;
+ uniform mat4 V;

+ vertexPosition_worldspace = ( M * vec4(vertexPosition_modelspace, 1) ).xyz;
+ vertexToCamera_cameraspace = normalize(vec4(0,0,0,1) - V * M * vec4(vertexPosition_modelspace, 1));
+ normal_cameraspace = normalize( V * M * vec4(vertexNormal_modelspace, 0) );
```

Nel **fragment shader** — si introducono le struct `Material` e `Light`, la funzione `computeLight` che implementa il modello Phong, e il colore finale diventa `vec4` anziché `vec3`:

```diff
+ struct Material { vec4 color; float ambientIntensity; vec3 specularColor; float specularIntensity; float flareIntensity; };
+ struct Light    { vec3 color; vec4 directionOrPosition; float intensity; };

+ uniform Material material;
+ uniform Light light1;

+ vec4 computeLight(Light light, in vec4 materialDiffuseColor){ ... }

- color = texture2D( textureSampler, UV ).rgb;
+ vec4 materialDiffuseColor = texture2D( textureSampler, UV );
+ color = computeLight(light1, materialDiffuseColor);
```

Nel metodo `draw` — si recuperano e si passano alla GPU le uniform `M` e `V`, e si collega il buffer delle normali all'attributo 2:

```diff
+ self.M_uniform = glGetUniformLocation(self.program, "M")
+ self.V_uniform = glGetUniformLocation(self.program, "V")

+ glUniformMatrix4fv(self.M_uniform, 1, GL_FALSE, glm.value_ptr(model))
+ glUniformMatrix4fv(self.V_uniform, 1, GL_FALSE, glm.value_ptr(view))

+ glEnableVertexAttribArray(2)
+ glBindBuffer(GL_ARRAY_BUFFER, self.normal_bufferId)
+ glVertexAttribPointer(2, 3, GL_FLOAT, GL_FALSE, 0, None)

+ glDisableVertexAttribArray(2)
```

---

## 📄 Codice — `computeLight` (fragment shader)

```python
# Estratto dallo shader GLSL incorporato in mesh.py

fragment_shader = """
    #version 330 core

    in vec2 UV;
    in vec3 vertexPosition_worldspace;
    in vec4 vertexToCamera_cameraspace;
    in vec4 normal_cameraspace;

    out vec4 color;

    uniform sampler2D textureSampler;

    // Struttura che rappresenta il materiale dell'oggetto
    struct Material {
        vec4  color;
        float ambientIntensity;
        vec3  specularColor;
        float specularIntensity;
        float flareIntensity;
    };

    // Struttura che rappresenta una luce
    struct Light {
        vec3  color;
        vec4  directionOrPosition;  // w=0 -> direzione, w=1 -> posizione
        float intensity;
    };

    uniform Material material = Material(vec4(1,1,1,1), 0.15, vec3(255,153,0)/255., 0.08, 3);
    uniform Light light1 = Light(vec3(1,1,1), vec4(1,0,0.5,0), 1.6);

    vec4 computeLight(Light light, in vec4 materialDiffuseColor){
        // Normale interpolata del frammento, normalizzata
        vec4 n = normalize( normal_cameraspace );

        // Direzione verso la luce (w=0 -> luce direzionale, w=1 -> luce puntuale)
        vec4 l = normalize( light.directionOrPosition.w * vertexToCamera_cameraspace
                          + light.directionOrPosition );

        // Vettore verso la camera
        vec4 E = normalize(vertexToCamera_cameraspace);

        // Direzione di riflessione speculare
        vec4 R = normalize( reflect(-l, n) );

        // Distanza dalla luce: per le luci direzionali (w=0) vale sempre 1
        float distance = length( light.directionOrPosition.xyz - vertexPosition_worldspace );
        distance = abs(light.directionOrPosition.w - 1)
                 + distance * distance * light.directionOrPosition.w;

        // Componente ambient
        vec3 materialAmbientColor = (light.intensity * material.ambientIntensity)
                                  * materialDiffuseColor.rgb;

        // Componente speculare
        vec3 materialSpecularColor = material.specularIntensity * material.specularColor;

        // cosTheta: angolo tra normale e direzione luce (range 0..1)
        //   = 1 quando la luce è perpendicolare alla superficie
        //   = 0 quando è radente o dietro
        float cosTheta = max( 0.0, dot(n, l) );

        // cosAlpha: angolo tra la camera e la riflessione speculare (range 0..1)
        //   = 1 quando la camera guarda dritto verso il riflesso
        float cosAlpha = max( 0.0, dot(E, R) );

        vec4 finalColor = vec4( clamp(
            // Ambient: luce indiretta costante
            materialAmbientColor / distance

            // Diffuse: dipende dall'angolo luce-normale
            + materialDiffuseColor.rgb * light.color * (light.intensity + 0.015)
              * cosTheta / distance

            // Specular: riflesso brillante con esponente flareIntensity
            + materialSpecularColor * light.color * light.intensity
              * pow(cosAlpha, material.flareIntensity) / distance

            , 0, 1 ), materialDiffuseColor.a * material.color.a);

        return finalColor;
    }

    void main(){
        vec4 materialDiffuseColor = texture2D( textureSampler, UV );
        color = computeLight(light1, materialDiffuseColor);
    }
"""
```

---

## 🧠 Concetti chiave

### 💡 Perché serve il modello di illuminazione?

Senza illuminazione, ogni frammento riceve il colore grezzo della texture: il lato del modello rivolto verso la luce e quello in ombra appaiono identici. L'occhio umano percepisce la tridimensionalità di un oggetto principalmente grazie alle **variazioni di luminosità** sulla sua superficie — una sfera illuminata appare sferica proprio perché un lato è chiaro e l'altro è scuro.

Il modello di **Phong** (1975) scompone il contributo luminoso in tre componenti indipendenti che, sommate, producono un risultato visivamente convincente senza richiedere il calcolo del percorso reale dei fotoni:

- **Ambient**: luce indiretta, costante su tutta la superficie — simula la luce riflessa dall'ambiente.
- **Diffuse**: luce diretta che dipende dall'angolo tra la normale e la sorgente — è la componente principale che dà forma al modello.
- **Specular**: riflesso brillante, dipende dall'angolo tra la camera e la direzione di riflessione — produce il tipico punto di luce su superfici lucide.

![Modello di illuminazione di Phong — componenti ambient, diffuse e specular](images/phong-lighting-model.svg)

---

### 📐 Perché la normale si trasforma con V·M e non con MVP?

La normale è un vettore di direzione, non una posizione: non ha senso proiettarla in clip space (la proiezione distorce gli angoli). La trasformazione corretta è portarla in **camera space** usando solo la matrice di vista e di modello (V·M):

```glsl
// La w=0 indica che è un vettore (direzione), non un punto (posizione):
// la traslazione non lo sposta
normal_cameraspace = normalize( V * M * vec4(vertexNormal_modelspace, 0) );
```

Impostare `w = 0` nel vettore della normale prima di moltiplicarlo per la matrice è il modo standard in GLSL per applicare solo la parte rotazionale della matrice, ignorando la traslazione. Questo è corretto **solo se la matrice modello non scala il modello in modo non uniforme**: in caso di scala non uniforme occorrerebbe usare l'inversa trasposta di M.

---

### 🔦 Luci direzionali vs luci puntiformi: il trucco con `w`

Il codice gestisce entrambi i tipi di luce con un unico campo `directionOrPosition` di tipo `vec4`, usando la coordinata `w` come selettore:

| Valore di `w` | Tipo di luce | Significato |
|--------------|-------------|-------------|
| `0` | Direzionale (es. sole) | Il vettore indica la direzione; la distanza non attenuisce |
| `1` | Puntiforme (es. lampadina) | Il vettore indica la posizione; l'intensità decresce con `d²` |

```glsl
// Se w=0: l è semplicemente light.directionOrPosition (direzione costante)
// Se w=1: l è la combinazione della direzione verso la camera e la posizione della luce
vec4 l = normalize( light.directionOrPosition.w * vertexToCamera_cameraspace
                  + light.directionOrPosition );

// Distanza: se w=0, abs(0-1)=1 e il termine quadratico è annullato → nessuna attenuazione
// Se w=1, abs(1-1)=0 e la distanza è d²
float distance = abs(light.directionOrPosition.w - 1)
               + distance * distance * light.directionOrPosition.w;
```

Questa tecnica, ispirata alle coordinate omogenee, permette di scrivere un'unica funzione `computeLight` che si comporta correttamente per entrambi i casi.

---

### 🔢 Il calcolo Phong passo per passo

La funzione `computeLight` segue esattamente tre prodotti scalari:

**1. cosTheta** — angolo luce / normale (componente diffuse):

```glsl
float cosTheta = max( 0.0, dot(n, l) );
// dot(n,l) = cos dell'angolo tra normale n e direzione luce l
// max(..., 0) azzera la luce per i frammenti rivolti dall'altra parte
```

**2. cosAlpha** — angolo camera / riflessione (componente specular):

```glsl
vec4 R = normalize( reflect(-l, n) );   // direzione di riflessione
float cosAlpha = max( 0.0, dot(E, R) );
// Elevato a flareIntensity: più alto è l'esponente, più piccolo e concentrato è il riflesso
```

**3. Somma finale:**

```glsl
finalColor = ambient / distance
           + diffuse * cosTheta / distance
           + specular * pow(cosAlpha, flareIntensity) / distance
```

`clamp(..., 0, 1)` garantisce che il risultato rimanga nell'intervallo valido per il colore RGB.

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

Al termine dello step la sfera terrestre mostra una vera illuminazione tridimensionale: il lato esposto alla luce è luminoso, il lato opposto è scuro (componente diffuse), e sulla zona di massima riflessione compare un piccolo riflesso brillante color arancio (componente specular). L'effetto visivo trasforma immediatamente il modello da un pallone piatto con una foto incollata sopra a un globo dall'aspetto solido e realistico.

---

## ➡️ Prossimo step

Questo è l'ultimo step del tutorial disponibile nel repository. Il progetto ha ora tutte le fondamenta di un renderer OpenGL moderno: finestra, input, pipeline programmabile, texture e illuminazione.
