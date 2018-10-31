## API

* **CAMBIO STATUS**
  * **URL**: N/A
  * **METODO**: `POST`
  * **INPUT**: `JSON`, formato json: **CAMBIO STATUS**      
  * **OUTPUT**: Status attuale lampadina, formato `JSON`

* **OTTENIMENTO STATUS**
  * **URL**: N/A
  * **METODO**: `GET`
  * **OUTPUT**: Status attuale lampadina, formato `JSON`


## FORMATO JSON
* **CAMBIO STATUS**:
      Json sia per la richiesta sia d'output.
      `{ "StatusLampadina": "0" }`
* **MESSAGGIO ERRORE**:
      `{ "Error": "Errore parlante" }`
