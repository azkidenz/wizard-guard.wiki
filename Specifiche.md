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
POST user/logout			logout

GET user/profile			info profilo
PUT user/profile/edit			modifica profilo

POST user/delete			richiesta eliminazione utente ( mail)
DELETE user/delete/verify		verifica e eliminazione utente		

POST user/password/reset		richiesta cambio password (manda mail)
PUT user/password/edit		verifica e cambio password

	
POST devices/enroll			registrazione nuovo Device
PUT devices/edit			abilita/disabilita device
DELETE   devices/delete		elimina un device
DELETE   devices/delete/all		elimina tutti


POST magic				salva sul server la nuova magic password
GET magic				riceve dal server la magic password aggiornata

GET session                             verifica la sessione corrente


GET vault/sync				scarica il blocco cassaforte
PUT vault/sync				modifica il blocco cassaforte

POST vault/login/new			creazione nuovo login
PUT vault/login/edit			modifica
DELETE vault/login/delete		eliminazione


POST vault/paymentCards/new	creazione nuova carta
PUT vault/paymentCards/edit			modifica
DELETE vault/paymentCards/delete		eliminazione

POST vault/secureNotes/new	creazione nuova nota
PUT vault/secureNotes/edit			modifica
DELETE vault/secureNotes/delete		eliminazione



