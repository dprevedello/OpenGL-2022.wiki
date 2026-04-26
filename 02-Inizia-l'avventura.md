# 🐍 Step 2 — Inizia l'avventura

> **Commit:** `02ce269` &nbsp;|&nbsp; [← Step 1](01-Initial-commit) &nbsp;|&nbsp; [Step 3 →](03-Preparazione-environment)

---

## 🎯 Obiettivo dello step

Creare il primo file Python del progetto: `main.py`. Il programma per ora si limita a stampare "Hello world!", ma introduce già la struttura che useremo per tutto il tutorial.

---

## 📄 Codice — `main.py`

```python
def main():
    print("Hello world!")


if __name__ == "__main__":
    main()
```

### ▶️ Come eseguire

```bash
python main.py
```

Output atteso:
```
Hello world!
```

---

## 🧠 Concetti chiave

### 🔑 Il blocco `if __name__ == "__main__"`

Questo è uno degli idiomi più importanti in Python. Quando esegui un file con `python main.py`, Python assegna alla variabile speciale `__name__` il valore `"__main__"`. La condizione diventa vera e `main()` viene chiamata.

Se invece il file venisse **importato** da un altro modulo, `__name__` conterrebbe il nome del modulo e il blocco **non** verrebbe eseguito. Questo permette di scrivere file Python che funzionano sia come script autonomi sia come moduli riutilizzabili.

```python
# Se esegui:  python main.py   → __name__ == "__main__"  ✅ main() viene chiamata
# Se importi: import main      → __name__ == "main"      ❌ main() NON viene chiamata
```

### 📦 La funzione `main()`

Racchiudere il codice principale in una funzione (per convenzione chiamata `main`) è una **buona pratica** che rende il codice:

- 📖 più **leggibile** — è chiaro dove inizia il programma
- 🧪 più **testabile** — si può richiamare in isolamento
- 🔧 più **organizzato** — le variabili locali non "inquinano" lo scope globale

---

## ➡️ Prossimo step

[Step 3 — Preparazione environment →](03-Preparazione-environment)
