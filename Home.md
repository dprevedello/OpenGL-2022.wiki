# 🎮 Tutorial OpenGL — Guida passo passo

> **Progetto di Grafica 3D in Python** — ISIS Andrea Ponti

Benvenuto nella wiki del tutorial! Ogni pagina corrisponde a un commit del repository e accompagna lo studente dalla configurazione dell'ambiente fino alla realizzazione di una scena 3D completa con luci, texture e modelli.

![Percorso del tutorial](images/commit-timeline.svg)

---

## 📚 Indice degli step

| # | Step | Argomento | Tecnologie |
|:-:|------|-----------|------------|
| 1 | [Initial commit](01-Initial-commit) | Creazione del repository | Git |
| 2 | [Inizia l'avventura](02-Inizia-l'avventura) | Primo file Python | Python |
| 3 | [Preparazione environment](03-Preparazione-environment) | Virtual environment e librerie | pip, venv |
| 4 | [Creiamo la prima finestra](04-Creiamo-la-prima-finestra) | Una finestra con pygame | pygame |
| 5 | [Personalizziamo la finestra](05-Personalizziamo-la-finestra) | Titolo, icona, tastiera | pygame |
| 6 | [Creiamo il primo canvas OpenGL](06-Primo-canvas-OpenGL) | Contesto OpenGL e GPU | PyOpenGL |
| 7 | [Il primo triangolo](07-Il-primo-triangolo) | Prima primitiva 3D | PyOpenGL |
| 8 | [Interpolazione lineare](08-Interpolazione-lineare) | Colore per vertice e interpolazione GPU | PyOpenGL |
| 9 | [Trasformiamo il triangolo](09-Trasformiamo-il-triangolo) | Rotazione, scala, traslazione, matrix stack | PyOpenGL |
| 10 | [Trasformazione prospettica](10-Trasformazione-prospettica) | Proiezione prospettica e frustum | PyOpenGL / GLU |
| 11 | [Aggiungiamo lo zoom](11-Aggiungiamo-lo-zoom) | GL_PROJECTION, GL_MODELVIEW, rotella mouse | PyOpenGL |
| 12 | [Trackball](12-Trackball) | Mouse drag → rotazione 3D | pygame |
| 13 | [Le animazioni](13-Le-animazioni) | Rotazione automatica, variabili globali, toggle | PyOpenGL |
| 14 | [Contatore di FPS](14-Contatore-di-FPS) | Overlay 2D, misura FPS, pygameGUI | pygameGUI |
| 15 | [Impostiamo il frame rate](15-Impostiamo-il-frame-rate) | clock.tick(), animazione indipendente da FPS | pygame |
| 16 | [Passiamo alla OOP](16-Passiamo-alla-OOP) | Classe Scena, metodi pubblici/privati, media mobile FPS | Python |
| 17 | [Resize e full screen](17-Resize-e-full-screen) | RESIZABLE, gluPerspective al resize, Win32 hook | pygame / Win32 |
| 18 | [Interfaccia 2D](18-Interfaccia-2D) | Pulsanti hover/click, fold bar, toggle UI | pygameGUI |
| 19 | [Attiviamo il backface culling](19-Attiviamo-il-backface-culling) | Culling facce posteriori, CCW, pulsante CULL | PyOpenGL |
| 20 | [Carichiamo l'oggetto nella GPU](20-Carichiamo-l-oggetto-nella-GPU) | Vertex Buffer Object (VBO), caricamento unico | PyOpenGL / numpy |
| 21 | [Visualizzazione wireframe](21-Visualizzazione-wireframe) | Modalità wireframe, pulsante WIRE, tasto `w` | PyOpenGL |
| 22 | [Attiviamo il depth-test](22-Attiviamo-il-depth-test) | Depth-test / Z-test, problema del pittore | PyOpenGL |
| 23 | [Disegniamo un cubo](23-Disegniamo-un-cubo) | Cubo con geometria indicizzata e GL_QUADS | PyOpenGL / numpy |
| 24 | [Oggetti solidi e wireframe](24-Oggetti-solidi-e-wireframe) | Doppio passaggio: solido e wireframe sovrapposto | PyOpenGL |
| 25 | [Carichiamo una mesh da file](25-Carichiamo-una-mesh-da-file) | Caricamento geometria da file OBJ esterno | PyOpenGL / numpy / pywavefront |
| 26 | [Scriviamo il primo shader](26-Scriviamo-il-primo-shader) | Pipeline programmabile con vertex e fragment shader | PyOpenGL / GLSL / glm |
| 27 | [Applichiamo una texture](27-Applichiamo-una-texture) | Texture su mesh con coordinate UV e mipmap | PyOpenGL / GLSL / OpenCV |
| 28 | [Illuminiamo la scena](28-Illuminiamo-la-scena) | Modello di Phong: ambient, diffuse e specular | PyOpenGL / GLSL / glm |

---

## 🧰 Prerequisiti

- **Python 3.12** o superiore → [python.org](https://www.python.org/)
- Un terminale (su Windows si consiglia **Windows Terminal**)
- Familiarità di base con Python (variabili, funzioni, cicli)

## 🚀 Come seguire il tutorial

Puoi clonare il repository e spostarti su ogni commit per vedere esattamente il codice di quello step:

```bash
git clone https://github.com/dprevedello/OpenGL-Tutorial.git
cd OpenGL-Tutorial
git checkout <hash-del-commit>   # es. git checkout 7be13f3
```

L'hash di ogni commit è indicato all'inizio di ogni pagina della wiki.
