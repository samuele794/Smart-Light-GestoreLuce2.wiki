## API

* **CAMBIO STATUS**
  * **URL**: `/SmartLight/OutputState`
  * **METODO**: `POST`     
  * **OUTPUT**: Status attuale lampadina, formato `JSON`

* **OTTENIMENTO STATUS**
  * **URL**: `/SmartLight/Switch`
  * **METODO**: `GET`
  * **OUTPUT**: Status attuale lampadina, formato `JSON`

* **PULSAZIONE SINGOLA**
  * **URL**: `/SmartLight/loop`
  * **METODO**: `GET`
  * **PARAMETRI**: `time`
  * **OUTPUT**: Status attuale lampadina, formato `JSON`



## FORMATO JSON
* **CAMBIO STATUS**:
      Json sia per la richiesta sia d'output.
      `{ "statusLampadina": "0" }`
* **MESSAGGIO ERRORE**:
      `{ "error": "Errore parlante" }`
