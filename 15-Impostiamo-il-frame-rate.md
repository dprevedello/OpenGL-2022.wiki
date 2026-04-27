# ⏱️ Step 15 — Impostiamo il frame rate

> **Commit:** `9cc70ea` &nbsp;|&nbsp; [← Step 14](14-Contatore-di-FPS) &nbsp;|&nbsp; [Step 16 →](16-Passiamo-alla-OOP)

---

## 🎯 Obiettivo dello step

Limitare il frame rate a **60 FPS** con `pygame.time.Clock` e correggere la velocità dell'animazione perché sia indipendente dalla velocità della macchina.

---

## 🔀 Cosa cambia rispetto allo step precedente

```diff
+    clock = pygame.time.Clock()

-        animation_angle += 0.02
+        animation_angle += (360 / 5 / 60)   # 1 giro ogni 5 secondi a 60 FPS

         disegna(...)
+        clock.tick(60)
```

---

## 📄 Codice — modifiche rilevanti

```python
clock = pygame.time.Clock()     # ← crea il clock una sola volta

# Nel game loop, in disegna():
animation_angle += (360 / 5 / 60)   # ← angolo per frame = giro/secondi/fps

# Alla fine del loop:
clock.tick(60)                  # ← aspetta il tempo necessario per non superare 60 FPS
```

---

## 🧠 Concetti chiave

### 🕐 `pygame.time.Clock` e `clock.tick(fps)`

`clock.tick(n)` va chiamato **una volta per frame**, alla fine del loop. Il suo comportamento è semplice: calcola quanto tempo è trascorso dall'ultima chiamata, e se il frame è stato completato **troppo velocemente** (es. in 5ms invece dei 16.7ms necessari per 60 FPS), **attende** la differenza prima di tornare.

```
frame completato in 5ms  →  clock.tick(60) attende altri 11.7ms  →  totale 16.7ms ✓
frame completato in 20ms →  clock.tick(60) non attende            →  totale 20ms  (< 60 FPS, normale)
```

Il risultato: il programma non consuma il 100% della CPU girando più veloce del necessario, e l'animazione è più regolare.

> 💡 `clock.tick()` non è una garanzia esatta: su sistemi occupati il frame potrebbe durare più del previsto, ma non durerà mai **meno** del minimo stabilito.

---

### 📐 Animazione indipendente dal frame rate

Nel passo precedente l'angolo cresceva di `0.02°` per frame, il che significa che su una macchina che gira a 120 FPS l'oggetto ruoterebbe **il doppio** rispetto a una a 60 FPS. La soluzione corretta è esprimere la velocità di rotazione in **gradi al secondo** e dividere per il frame rate:

```python
# Vogliamo: 1 giro completo (360°) ogni 5 secondi
# A 60 FPS ci sono 5 × 60 = 300 frame in 5 secondi
# Quindi ogni frame incrementiamo di 360 / 300 = 1.2°

animation_angle += (360 / 5 / 60)   # = 1.2° per frame
```

In questo modo, qualunque sia il frame rate (entro i limiti), l'oggetto compie sempre un giro ogni 5 secondi di tempo reale. Nei prossimi step `60` verrà sostituito da `self.frame_rate` per rendere il tutto parametrico.

---

## ✅ Risultato

Il contatore FPS mostra ora **60 FPS** costanti (o meno se la macchina è lenta). L'animazione ruota a velocità costante indipendentemente dalle prestazioni hardware.

---

## ➡️ Prossimo step

[Step 16 — Passiamo alla OOP →](16-Passiamo-alla-OOP)
