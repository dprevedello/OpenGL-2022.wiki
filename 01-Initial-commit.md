# 📁 Step 1 — Initial commit

> **Commit:** `aeff9ec` &nbsp;|&nbsp; [← Home](Home) &nbsp;|&nbsp; [Step 2 →](02-Inizia-l'avventura)

---

## 🎯 Obiettivo dello step

Creare il repository su GitHub. Nessun codice ancora: si tratta di preparare la struttura che ospiterà tutto il progetto.

---

## 📂 File creati automaticamente da GitHub

| File | Scopo |
|------|-------|
| `README.md` | Descrizione del progetto, visibile nella pagina principale del repo |
| `.gitignore` | Elenco di file e cartelle che Git deve ignorare (es. `venv/`, `*.pyc`) |
| `LICENSE` | Licenza open source del progetto (Apache 2.0) |

---

## 🧠 Concetti chiave

### 🗂️ Cos'è un repository Git?

Un repository è una cartella **tracciata da Git**. Ogni modifica al codice viene salvata come un **commit**: una fotografia dello stato del progetto in quel momento, con data, autore e messaggio descrittivo.

I commit si accumulano in una **catena cronologica** — la storia del progetto — e permettono di:

- 🔍 vedere cosa è cambiato in ogni step
- ⏪ tornare indietro a qualsiasi versione precedente
- 🌿 creare rami paralleli di sviluppo (branch)

### 🌿 Il ramo `main`

Tutto il codice di questo tutorial vive nel ramo principale `main`. Puoi navigare liberamente tra i commit:

```bash
# vai allo step X
git checkout <hash-del-commit>

# torna all'ultimo stato
git checkout main
```

### 🙈 Il `.gitignore`

Alcune cartelle **non devono mai** essere caricate su GitHub:

```
venv/          ← ambiente virtuale (ricreato da ogni sviluppatore)
__pycache__/   ← file compilati Python (generati automaticamente)
*.pyc          ← bytecode Python
.DS_Store      ← file di sistema macOS
```

Inserirle nel `.gitignore` fa sì che Git le ignori completamente.

---

## ➡️ Prossimo step

[Step 2 — Inizia l'avventura →](02-Inizia-l'avventura)
