# Wiki Smart Light Gestore Luce gruppo 2!

## API

* **CAMBIO STATUS**
  * **URL**: N/A
  * **OUTPUT**: Status attuale lampadina, formato `JSON`
  * **Codici Errore**: 
    * 200: Success
    * 506: Impossibile creare la connessione
* **OTTENIMENTO STATUS**
  * **URL**: N/A
  * **OUTPUT**: Status attuale lampadina, formato `JSON`
  * **Codici Errore**:
    * 200: Success
    * 506: Impossibile creare la connessione


## FORMATO JSON
* **CAMBIO STATUS**:
      `{ "StatusLampadina": "0" }`
* **MESSAGGIO STATUS**:
      `{ "Error": "0" }`
