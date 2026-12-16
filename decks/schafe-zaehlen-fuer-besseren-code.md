---
theme: seriph
background: /images/schafe-code-cover.png
title: Schafe zählen für besseren Code
info: |
  # Softwareentwicklung auf der Weide
class: text-center
drawings:
  persist: false
transition: slide-left
comark: true
duration: 5min
---

# Schafe zählen für besseren Code 🐑

## Vom Einschlafen zum ersten Unit-Test

---
layout: cover
class: text-center
---

**Wer beim Schafezählen einschläft, hat endlich einen reproduzierbaren Fehler.** 💤

---

# Erste Lektion: bei null anfangen 🔢

<v-clicks>

- Vor dem ersten Sprung steht der Zähler auf `0`.
- Nach dem ersten Sprung steht er auf `1`.
- Steht er auf `2`, hast du entweder einen Bug oder ein sehr schnelles Schaf.

</v-clicks>

---

# Drei Tests für einen Zaun 🧪

<v-clicks>

- Kein Schaf springt: `0`. Die Fachabteilung nennt das „Montag“.
- Ein Schaf springt: `1`. Der Test ist grün, das Schaf ist beleidigt.
- Ein Schaf läuft unten durch: Ist „über den Zaun“ eigentlich eine Anforderung?

</v-clicks>

---
layout: image-right
image: /images/schafe-code-zaun.png
---

# Duplikate 🥸

Dasselbe Schaf ist zweimal gesprungen, beim zweiten Mal mit Schnurrbart.

---
layout: image-right
image: /images/schafe-code-review.png
---

# Code-Review 🦙

Das Lama gibt den Zaun erst frei, wenn jemand erklärt, warum er `final_final_zaun` heißt.

---

# Zwei Schafe, ein Zähler 🐑🐑

<v-clicks>

- Beide Schafe springen gleichzeitig; beide lesen den Zählerstand `7`.
- Beide schreiben `8`. Das neunte Schaf möchte mit der IT sprechen.
- Jetzt schreiben wir einen Test für gleichzeitige Sprünge. Die Schafe verweigern jede Choreografie.

</v-clicks>

---

# Grenzen der Methode 🔬

<v-clicks>

- Wir wollten ein Heilmittel gegen Krebs erfinden.
- Nach drei Sprints konnten wir zuverlässig bis neun zählen.
- Das Labor hat uns gebeten, die Schafe wieder abzuholen.

</v-clicks>

---

# Ab ins Bett 🌙

<v-clicks>

- Schreib den fehlschlagenden Test auf, bevor dir die Augen zufallen.
- Lass den Laptop zu. Das Schaf gehört nicht in die Nachtschicht.
- Lies den Test morgens nochmal: Vielleicht war der Zaun nie das Problem.

</v-clicks>

---
layout: cover
class: text-center
---

**Zähl Schafe, bis der Test fehlschlägt, und schlaf, bevor du den Zaun neu programmierst.** 🐑
