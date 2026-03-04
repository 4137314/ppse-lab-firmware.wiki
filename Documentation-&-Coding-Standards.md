# 📚 Standard di Documentazione Tecnica

Per garantire che la pipeline automatica (**Issue #7**) generi una documentazione chiara, tutti i membri del team devono seguire lo stile **Javadoc** per i commenti.

## 1. Commenti delle Funzioni
Ogni funzione nei file `.h` o `.cpp` deve essere preceduta da un blocco descrittivo.

### Esempio:
```cpp
/**
 * @brief Descrizione breve dell'azione (una riga).
 * * Descrizione dettagliata se necessario, spiegando la logica 
 * o eventuali vincoli hardware dell'RP2040.
 * * @param nome_parametro Spiegazione del parametro.
 * @return Descrizione del valore di ritorno (es. true se successo).
 */
void funzione_esempio(int nome_parametro);