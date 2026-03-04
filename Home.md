# 🌌 Benvenuti nel Progetto ppse-lab-firmware

Questo repository ospita il firmware sviluppato per il laboratorio **PPSE (Progettazione di Sistemi Embedded)**. Il sistema è basato su **Raspberry Pi Pico (RP2040)** e implementa una pipeline professionale di Continuous Integration e documentazione automatizzata.

---

## 🚀 Link Rapidi
* [📚 Standard di Documentazione](Documentation-&-Coding-Standards) - Linee guida per i commenti Doxygen (Issue #9).
* [🔌 Schema Pinout Hardware](Hardware-Pinout-Page) - Mappatura dei GPIO dell'RP2040 (Issue #12).
* [🛠️ Guida alla Configurazione](Environment-Setup) - Come impostare PlatformIO e i tool necessari.

---

## 🛠️ Architettura del Firmware
Il codice è strutturato in modo modulare per gestire le diverse periferiche del laboratorio:

* **Core Logic:** Gestione dei task principali e del loop di controllo.
* **Periferiche I2C:** Driver per sensori ambientali e display.
* **UART/Serial:** Gestione della comunicazione per il modulo GPS e il debug.
* **CI/CD:** Pipeline automatizzata per build, analisi statica e deploy della documentazione.

---

## 📋 Regole per i Collaboratori
Per mantenere il codice stabile e pulito, seguiamo queste regole:
1. **Branching:** Non lavorare mai direttamente sul `main`. Crea un branch (es. `feat-descrizione`).
2. **Pull Requests:** Il merge è consentito solo se i test della GitHub Action sono **verdi** ✅.
3. **Documentazione:** Ogni funzione deve essere documentata secondo gli [Standard definiti](Documentation-&-Coding-Standards).

---

## 🤖 Automazione (Issue #7)
Il sistema genera automaticamente:
* **Sito Web API:** Disponibile su GitHub Pages tramite Doxygen.
* **Report Tecnico:** PDF generato via LaTeX con i listati del codice aggiornati.

---

> *Progetto sviluppato per il corso di Progettazione di Sistemi Embedded.*
