# Documentazione API piattaforma TEAM NEXUS
## ⚠Utilizzare solo metodo POST⚠

* Username e password verranno fornite dall’amministratore
* TOKEN_API vi verrà fornito dall’amministratore

### Check Blacklist
Controllare sempre prima di procedere con il booking se l'utente è in blacklist

`[search]` = dato che si vuole verificare nella blacklist (email o profilo amazon)

**Ritorna “0” se l’utente è in blacklist, altrimenti ritorna “1”**


***

### GET ASIN
`[codice]` = codice di cui si vuole ottenere l’ASIN
Ritorna l’ASIN del prodotto inserendo il codice

***

### BOOKING
⚠La prenotazione ha durata massima di 30 minuti, dopodichè non si potrà inserire l'ordine⚠


`[asin]` = asin del prodotto da prenotare (estraibile dal codice tramite API “GET ASIN”)

`[codice]` = codice che del prodotto che si vuole prenotare

`[nazione]` = nazione del prodotto che si vuole prenotare (es. “IT”)

Ritorna:
* -3: Codice del prodotto non trovato
* -1: Errore del server
* -2: Prodotto esaurito
* data: Dizionario JSON contente stato della richiesta, id della prenotazione e link del prodotto


***

### DEL BOOKING
Cancella la prenotazione

`[id]` = id della prenotazione che si vuole cancellare

Ritorna:
* -1: Errore server
* resp1: Dizionario JSON contente stato della richiesta

***

### INSERT ORDER
Controllare prima dell'inserimento dell'ordine i dati utente nella blacklist per evitare errori.

`[id]` = id della prenotazione


`[cliente]` = nominativo del cliente

`[ordine]` = numero ordine nel formato xxx-xxxxxxx-xxxxxxx

`[profilo]` = link profilo Amazon

`[paypal]` = mail PayPal

***

### INSERT REVIEW

`[asin]` = asin del prodotto

`[nazione]` = nazione dell’ordine

`[ordine]` = numero ordine di cui si vuole inserire la recensione

***

### CHECK REFUND

`[asin]` = asin del prodotto

`[nazione]` = nazione dell’ordine

`[ordine]` = numero ordine di cui si vuole controllare lo stato del rimborso nel formato xxx-xxxxxxx-xxxxxxx

