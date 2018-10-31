## API

* **CAMBIO STATUS**
  * **URL**: N/A
  * **INPUT**: - Metodo: `POST`  
               - Body: `JSON`, **CAMBIO STATUS**
               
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
