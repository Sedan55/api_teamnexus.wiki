# Documentazione API piattaforma TEAM NEXUS

1. Scaricare ed installare con il comando: `python setup.py install`
2. Rinominare `/docs/config_sample.yml` in `/docs/config.yml` e riempire i campi mancati


* Username e password verranno fornite dall’amministratore
* TOKEN vi verrà fornito dall’amministratore

***
## ⚠ Utilizzare solo metodo POST ⚠

### GET PRODUCTS
Scarica la lista dei prodotti COMPLETA

`[nazione]` = nazionalità dei prodotti

`[filtro]` = Usare sempre "ALL"


Response:

`[{"asin":"B07Y58HB3J","nome":"hub multiporta tipo c 4k hdmi (B07Y58HB3J)","codice":"F1-AG000","nazione":"IT","pezzitot":"7","pezzigg":"2","pezzi":"1","tasse":"NO","note":"","commissione":"1","attivo":"no"}]`

***

### Check Blacklist
Controllare sempre prima di procedere con il booking se l'utente è in blacklist

`[search]` = dato che si vuole verificare nella blacklist (email o profilo amazon)

**Utente NON in blacklist**

Response
`1`

**Utente in blacklist**

Response
`0`


***

### GET ASIN
`[codice]` = codice di cui si vuole ottenere l’ASIN

Response:
`B08531VXWF`

***

### BOOKING
**⚠ La prenotazione ha durata massima di 30 minuti, dopodichè non si potrà inserire l'ordine ⚠**

_Si consiglia di effettuare il controllo dell'esistenza del codice prima di effettuare la prenotazione._


`[asin]` = asin del prodotto da prenotare (estraibile dal codice tramite API “GET ASIN”)

`[codice]` = codice che del prodotto che si vuole prenotare

`[nazione]` = nazione del prodotto che si vuole prenotare (es. “IT”)

Ritorna:
* -3: Codice del prodotto non trovato
* -1: Errore del server
* -2: Prodotto esaurito
* data: Dizionario contente stato della richiesta, id della prenotazione e link del prodotto


**Response "Prodotto esaurito":**

`{'success': False}`


**Response "Prenotazione effettuata":**

`{'success': True, 'id': 8087, 'link': 'https://*******.com/?id=*******'}`


***

### DEL BOOKING
Cancella la prenotazione

`[id]` = id della prenotazione che si vuole cancellare

Ritorna:
* -1: Errore server
* resp1: Dizionario JSON contente stato della richiesta

Response:

`1`

***

### INSERT ORDER
Controllare prima dell'inserimento dell'ordine i dati utente nella blacklist per evitare errori.

`[id]` = id della prenotazione

`[cliente]` = nominativo del cliente

`[ordine]` = numero ordine nel formato xxx-xxxxxxx-xxxxxxx

`[profilo]` = link profilo Amazon

`[paypal]` = mail PayPal


**Response "Errore":**

`{'success': False, 'error': 'Profilo non valido'}`


**Response "Successo":**

`{'success': True}`

***
### INSERT SCREEN

`[asin]` = asin del prodotto
`[ordine]` = numero dell'ordine
`[url]` = url dello screenshoot


***

### INSERT REVIEW

`[asin]` = asin del prodotto

`[ordine]` = numero ordine di cui si vuole inserire la recensione

`[review]` = link della recensione

**Response "Successo":**

`{'success': True}`


***

### CHECK REFUND

`[asin]` = asin del prodotto

`[nazione]` = nazione dell’ordine

`[ordine]` = numero ordine di cui si vuole controllare lo stato del rimborso nel formato xxx-xxxxxxx-xxxxxxx


Response:

`{'success': True, 'rimborso': None, 'imgrimborso': None}`


