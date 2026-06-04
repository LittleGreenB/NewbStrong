# ⚔️ NerdStrength — Themed Workout Configurator

> **Train hard. Roll dice. Stay nerdy.**

NerdStrength is a single-file, zero-dependency web app that generates fully themed, print-ready workout mission posters for gyms, CrossFit boxes, and fitness classes. Configure your parameters, hit **Forge Workout**, and get a complete session plan — from station progression to a Final Boss Battle — wrapped in an immersive story theme.

---

## ✨ Features

- **10 Story Themes** — Zombie Lab, Dragon's Keep, Space Station Meltdown, Pirates, Atlantis, Viking Ragnarok, Jurassic Expedition, Goblin King's Dungeon, Cyberpunk Heist, Temple of Ra — plus a 🎲 *Surprise me!* option
- **Fully configurable workouts** — choose participants (Individual / Group), duration (15 / 30 / 60 / 90 min), and difficulty (Beginner / Intermediate / Advanced)
- **50+ pieces of equipment** supported across 9 categories (Cardio, Free Weights, Functional, Strength, Core, Plyometric, Mobility, Group Accessories, Combat)
- **Intelligent rep scaling** — rep counts auto-adjust to difficulty and session length; every exercise includes a beginner scaling option
- **Random Events** — a mid-workout chaos card (good or bad) drawn at the halfway point keeps things unpredictable
- **Final Boss Battle** — a descending ladder challenge tailored to available equipment and difficulty level
- **Solo & Group rule sets** — round-robin rotation rules are automatically adjusted based on participant mode
- **PDF Export** — one-click A4 poster export via html2pdf.js (Beta)
- **Re-roll** — instantly regenerate a new workout with the same settings
- **Print-ready poster** — clean, high-contrast layout designed for whiteboards and gym walls
- **Zero backend** — pure HTML, CSS, and vanilla JS; runs entirely in the browser

---

## 🎮 How to Use

1. **Choose your participants** — Individual or Group
2. **Set the workout length** — 15, 30, 60, or 90 minutes
3. **Pick a difficulty** — Beginner, Intermediate, or Advanced
4. **Select a story theme** — or let fate decide with 🎲 Surprise me!
5. **Check your available equipment** — use *Select all* / *Clear all* for quick setup
6. **Hit ⚔️ Forge Workout** — your mission poster appears instantly
7. **Export to PDF** or hit 🎲 **Re-roll** for a fresh variation

---

## 🧩 Workout Structure

Each generated workout contains:

| Section | Description |
|---|---|
| **Mission Briefing** | Theme-flavoured narrative intro |
| **Station Progression** | 4–10 stations (scaled to session length), each with movement, rep scheme, equipment, and a scaling option |
| **Random Event** | A mid-session wildcard drawn at the halfway point |
| **Final Boss Battle** | A descending ladder (e.g. 10-9-7-5-3-1) combining two movements |
| **Team Rules** | Round-robin rotation rules for Solo or Group mode |
| **Scaling Notes** | Global scaling guidance for beginners |
| **Victory Condition** | Theme-specific win state |

---

## 🛠️ Customisation

All data lives in clearly labelled JavaScript objects at the top of the `<script>` block:

- **`THEMES`** — add or edit story themes, enemy names, verbs, and victory conditions
- **`EQUIPMENT`** — add new equipment categories or items
- **`MOVES`** — map equipment to movements with scaling options and type tags (`strength`, `cardio`, `core`, `plyo`, `recovery`)
- **`EVENTS`** — add or remove random mid-workout events

---

## 📦 Dependencies

| Library | Version | Purpose |
|---|---|---|
| [html2pdf.js](https://github.com/eKoopmans/html2pdf.js) | 0.10.1 | PDF export (loaded from cdnjs) |

Everything else is vanilla HTML, CSS, and JavaScript — no frameworks, no build tools.

---

*Forged by NerdStrength · Train hard, roll dice, stay nerdy. ⚒️*
