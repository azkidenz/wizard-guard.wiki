NOME: WizardGuard


FUNZIONALITA:

Client:
	portale web
	estensione browser (mozilla/chrome)
	app mobile (iOS/Android)

Funzionalità base:
	- salvataggio login (user/password) + otp + campi personalizzati (in chiaro o offuscati) + note
	- salvataggio carte (titolare/numero/scadenza/cvv/pin/marca) + note + campi personalizzati
	- note sicure (nota) + campi personalizzati
	- generatore password con cronologia

Funzionalità avanzate:
	- verifica compromissione login

Funzionalità di processo:
	- registrazione utente (nome/cognome/mail/password principale)



CHIAMATE API backend:
BASE_URI: /api/v1/

POST 	user/signup			registrazione
POST 	user/signup/verify		verifica mail registrazione

POST user/signin			login
POST user/signout			logout

GET user/profile			info profilo
PUT user/profile		modifica profilo

POST user/delete			richiesta eliminazione utente ( mail)
DELETE user/delete/verify		verifica e eliminazione utente		

POST user/password/reset	richiesta cambio password (manda mail)
PUT user/password/edit		verifica e cambio password

	
GET sessions    con opzione current true or false per sessione corrente o meno (device, client, type, id)
DELETE   sessions/one	elimina un device (id
DELETE   sessions	elimina tutti (current option)

POST magic				salva sul server la nuova magic password
GET magic				riceve dal server la magic password aggiornata

GET vault		scarica in blocco cassaforte (id, value, timestamp)
POST vault         carica (array di elementi (value, timestamp) e crea e risposta stesso ordine array di id
PUT vault          carica (array di elementi (id, value, timestamp) e modifica

PUT vault/one			modifica il singolo elemento {value, timestamp}
DELETE vault/one     elimina singolo elemento
POST vault/one
DELETE vault                    elimina più elemeti (array di id)





