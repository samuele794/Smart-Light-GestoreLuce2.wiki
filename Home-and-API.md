## API

* **CAMBIO STATUS**
  * **URL**: N/A
  * **INPUT**: Azione di accensione/spegnimento, formato `JSON`.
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
      Json sia per la richiesta sia d'output.
      `{ "StatusLampadina": "0" }`
* **MESSAGGIO ERRORE**:
      `{ "Error": "Errore parlante" }`
