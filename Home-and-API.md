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
      `{ "id":"1" , statusLampadina": "0" }`
* **MESSAGGIO ERRORE**:
      `{ "id":"1", "error": "Errore parlante" }`
