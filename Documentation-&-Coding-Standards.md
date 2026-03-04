# 📚 Standard di Documentazione Tecnica (holos/)

Per garantire che la pipeline automatica (**Issue #7**) generi correttamente il sito web e il report PDF, tutti i membri del team devono seguire questo standard basato su **Doxygen**.

---

## 1. Funzioni e Metodi
Ogni funzione nei file `.h` (o `.cpp` se non presente l'header) deve avere il seguente blocco di commento.

### Esempio Standard:
/**
 * @brief Descrizione sintetica dell'azione (max una riga).
 * * Descrizione dettagliata opzionale. Spiegare qui la logica complessa, 
 * i tempi di attesa o le interazioni con l'hardware RP2040.
 * * @param nome_parametro Spiegazione del parametro e del suo range.
 * @return Descrizione del valore restituito (es. codice errore o booleano).
 * @note Nota importante per il team (es. "Questa funzione blocca l'esecuzione per 10ms").
 */
void funzione_esempio(int nome_parametro);

---

## 2. Definizione dei PIN e Costanti
Per mappare l'hardware, usa i commenti "after-member" con tre slash per permettere a Doxygen di associarli correttamente.

### Esempio Pinout:
#define BUZZER_PIN 15  ///< Pin PWM per segnali acustici
#define I2C_SDA_PIN 4   ///< Linea dati I2C per sensore meteo e display
#define I2C_SCL_PIN 5   ///< Linea clock I2C per sensore meteo e display

---

## 3. Intestazione dei Moduli (File)
In cima a ogni nuovo file creato, inserire il riferimento del modulo.

### Esempio Header File:
/**
 * @file weather.cpp
 * @author Il Tuo Nome / Team holos/
 * @brief Modulo per la gestione dei sensori meteo via I2C.
 * @version 1.0
 * @date 2026-03-04
 */

---

## 4. Glossario dei Tag Doxygen
| Tag | Obbligatorio | Scopo |
| :--- | :---: | :--- |
| `@brief` | ✅ | Titolo della funzione nella documentazione rapida. |
| `@param` | ✅ | Spiega ogni input (nome e significato). |
| `@return` | ✅ | Spiega l'output (non necessario per funzioni `void`). |
| `@note` | ❌ | Avvisi critici o dipendenze hardware specifiche. |
| `@see` | ❌ | Riferimento ad altre funzioni o issue correlate. |

---

## 🛠️ Come verificare la documentazione
Prima di fare il push, puoi generare la documentazione localmente per controllare che i commenti appaiano correttamente:
1. Apri il terminale nella root del progetto.
2. Esegui: `doxygen Doxyfile`.
3. Apri `docs/html/index.html` nel tuo browser.