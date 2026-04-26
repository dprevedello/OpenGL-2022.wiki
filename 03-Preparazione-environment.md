# 📦 Step 3 — Preparazione environment

> **Commit:** `d61ba64` &nbsp;|&nbsp; [← Step 2](02-Inizia-l'avventura) &nbsp;|&nbsp; [Step 4 →](04-Creiamo-la-prima-finestra)

---

## 🎯 Obiettivo dello step

Configurare l'ambiente di sviluppo: creare un **virtual environment** isolato e installare tutte le librerie necessarie al progetto.

---

## 📄 File creato — `requirements.txt`

```
numpy
pygame
pyglet
PyWavefront
PyGLM
opencv-python
./PyOpenGL-3.1.5-cp310-cp310-win_amd64.whl
./PyOpenGL_accelerate-3.1.5-cp310-cp310-win_amd64.whl
```

> 📌 I file `.whl` di PyOpenGL vanno scaricati manualmente da [lfd.uci.edu/~gohlke](https://www.lfd.uci.edu/~gohlke/pythonlibs/#pyopengl) e copiati nella cartella del progetto. Il suffisso `cp310` indica Python 3.10, `win_amd64` indica Windows 64-bit.

---

## 🧠 Concetti chiave

### 🐍 Cos'è un Virtual Environment?

Un virtual environment è una **cartella isolata** che contiene una copia di Python e dei pacchetti installati, separata dal Python di sistema. Senza di esso, tutti i progetti del computer condividono gli stessi pacchetti — e le stesse versioni — con il rischio di conflitti.

![Virtual Environment](images/virtual-env.svg)

Come si vede nel diagramma: ogni progetto ha il suo ambiente con le sue versioni specifiche. Aggiornare una libreria per un progetto non rompe gli altri.

> 💡 La cartella `venv/` è nel `.gitignore` e **non viene caricata su GitHub**: ogni sviluppatore la ricrea localmente con `pip install -r requirements.txt`.

---

## 🔧 Librerie utilizzate

| Libreria | 🎯 Scopo nel progetto |
|----------|-----------------------|
| 🎮 **pygame** | Crea la finestra e gestisce eventi (mouse, tastiera) |
| 🔺 **PyOpenGL** | Binding Python delle API OpenGL — parla con la GPU |
| ⚡ **PyOpenGL_accelerate** | Versione ottimizzata di PyOpenGL (prestazioni migliori) |
| 📐 **PyGLM** | Matematica vettoriale e matriciale (vettori, matrici 4×4) |
| 🗿 **PyWavefront** | Carica modelli 3D in formato `.obj` |
| 🔢 **numpy** | Operazioni su array numerici ad alte prestazioni |
| 🖼️ **opencv-python** | Elaborazione immagini (usato per le texture) |

---

## ⚙️ Istruzioni di configurazione

**1️⃣ Crea il virtual environment**

```bash
python -m venv venv
```

**2️⃣ Attivalo**

```bash
# Windows (Command Prompt)
.\venv\Scripts\activate.bat

# Windows (PowerShell)
.\venv\Scripts\Activate.ps1

# macOS / Linux
source venv/bin/activate
```

> Quando il venv è attivo, vedrai `(venv)` all'inizio del prompt del terminale.

**3️⃣ Aggiorna pip**

```bash
python -m pip install --upgrade pip
```

**4️⃣ Installa tutte le librerie**

```bash
pip install -r requirements.txt
```

---

## ➡️ Prossimo step

[Step 4 — Creiamo la prima finestra →](04-Creiamo-la-prima-finestra)
