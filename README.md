# Farmaci e favismo

Web app statica per verificare se un farmaco compare negli elenchi dei farmaci a rischio per il deficit di G6PD (favismo).

- Nessuna build: è HTML/CSS/JS puro.
- Funziona offline (service worker) e si installa sulla schermata Home come app.

## Deploy su Vercel

1. Carica questi file in un repository GitHub.
2. Su vercel.com → **Add New… → Project** → importa il repository.
3. Framework Preset: **Other**. Nessun comando di build. Clicca **Deploy**.

## Aggiungere farmaci

In `index.html`:
- `S` → principi attivi con la categoria (`A`, `I`, `B`, `C`, `D`, `E`, `N`).
- `B` → nomi commerciali collegati ai principi attivi.

Dopo ogni modifica, cambia `CACHE` in `sw.js` (es. `favismo-v2`) così i telefoni scaricano la versione nuova.

## Fonti

Guida "Farmaci e carenza di G6PD", AOU Cagliari (elenco AIFA/ISS); linee guida OMS e CPIC per le voci "fonti internazionali".
