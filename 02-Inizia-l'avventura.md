# Step 2 — Inizia l'avventura

> **Commit:** `02ce269`

## Cosa succede in questo step

Viene creato il primo file Python del progetto: `main.py`. Per ora contiene solo un classico "Hello world", ma definisce già la struttura che useremo per tutto il tutorial: una funzione `main()` richiamata dal blocco `if __name__ == "__main__"`.

## Codice — `main.py`

```python
def main():
    print("Hello world!")


if __name__ == "__main__":
    main()
```

## Concetti chiave

**`if __name__ == "__main__"`**
Questo blocco è un idioma fondamentale in Python. Quando esegui direttamente un file con `python main.py`, Python assegna alla variabile `__name__` il valore `"__main__"`. La condizione diventa vera e `main()` viene chiamata.

Se invece il file venisse importato da un altro modulo, `__name__` conterrebbe il nome del modulo e il blocco non verrebbe eseguito. Questo permette di scrivere file Python che funzionano sia come script autonomi sia come moduli riutilizzabili.

**Funzione `main()`**
Racchiudere il codice principale in una funzione (per convenzione chiamata `main`) è una buona pratica: rende il codice più leggibile, testabile e organizzato.

## Come eseguire

```bash
python main.py
```

Output atteso:
```
Hello world!
```

## Prossimo step

[Preparazione environment →](03-Preparazione-environment)
