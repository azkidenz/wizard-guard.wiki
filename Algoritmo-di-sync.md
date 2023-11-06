Di seguito si riporta la funzione di sincronizzazione tra gli elementi locali e quelli remoti precedentemente mostrata tramite diagramma di flusso. Attraverso le funzionalità implementate risulta possibile gestire gli elementi creati su più dispositivi, evitando sovrascritture grazie all’utilizzo di un timestamp relativo all’ultimo aggiornamento.

remoteElements = scarico dal server \
localElements = get items

elementi_da_creare \
elementi_da_modificare \
elementi_da_eliminare

ciclo elementi remoti:
* è presente offline?
    * si:
        * la data remota è superiore: aggiorno
        * la data remota è inferiore: il contenuto è vuoto?
            * si: non faccio niente --> aggiungo a elementi_da_eliminare
            * no: non faccio niente --> aggiungo a elementi_da_modificare
    * no:
        * creo il file offline

ciclo elementi locali:
* è presente in quelli online?
    * si:
        * ho già fatto tutto
    * no:
        * ha id remoto: elimino
        * non ha id remoto: il contenuto è vuoto?
            * si: elimino --> aggiungo a elementi_da_eliminare
            * no: non faccio niente --> aggiungo a elementi_da_creare