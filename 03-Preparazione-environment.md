# Step 3 — Preparazione environment

> **Commit:** `d61ba64`

## Cosa succede in questo step

Viene creato il file `requirements.txt` con l'elenco di tutte le librerie necessarie al progetto. Il codice Python non cambia ancora: questo step riguarda la corretta configurazione dell'ambiente di sviluppo.

## File — `requirements.txt`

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

> **Nota:** i file `.whl` di PyOpenGL vanno scaricati manualmente da [https://www.lfd.uci.edu/~gohlke/pythonlibs/#pyopengl](https://www.lfd.uci.edu/~gohlke/pythonlibs/#pyopengl) e copiati nella cartella del progetto prima di eseguire l'installazione. Il suffisso `cp310` indica Python 3.10, `win_amd64` indica Windows a 64 bit.

## Librerie utilizzate

| Libreria | Scopo |
|----------|-------|
| **pygame** | Creazione della finestra e gestione degli eventi (mouse, tastiera) |
| **PyOpenGL** | Binding Python delle API OpenGL per il rendering 3D |
| **PyOpenGL_accelerate** | Versione ottimizzata di PyOpenGL (prestazioni migliori) |
| **PyGLM** | Matematica vettoriale e matriciale (vettori, matrici di trasformazione) |
| **PyWavefront** | Caricamento di modelli 3D in formato `.obj` |
| **numpy** | Operazioni su array numerici |
| **opencv-python** | Elaborazione di immagini (usato in seguito per le texture) |

## Come configurare l'ambiente

**1. Crea il virtual environment**

```bash
python -m venv venv
```

**2. Attivalo**

Su Windows (Command Prompt):
```bash
.\venv\Scripts\activate.bat
```

Su Windows (PowerShell):
```bash
.\venv\Scripts\Activate.ps1
```

Su macOS / Linux:
```bash
source venv/bin/activate
```

**3. Aggiorna pip**

```bash
python -m pip install --upgrade pip
```

**4. Installa le librerie**

```bash
pip install -r requirements.txt
```

## Concetti chiave

**Virtual environment**
Un virtual environment è una cartella isolata che contiene una copia di Python e dei pacchetti installati, separata dal Python di sistema. Questo evita conflitti tra versioni di librerie di progetti diversi. La cartella `venv/` è elencata nel `.gitignore` e non viene caricata su GitHub: ogni sviluppatore la ricrea localmente.

**`requirements.txt`**
È il file che documenta le dipendenze del progetto. Chiunque voglia eseguire il codice può installare tutto con un unico comando (`pip install -r requirements.txt`) senza dover sapere quali librerie servono.

## Prossimo step

[Creiamo la prima finestra →](04-Creiamo-la-prima-finestra)
