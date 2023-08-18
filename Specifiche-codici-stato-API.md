#### `{[1-9]}{[0-9]}{[0-9]}{[01]}` ---> `(a)(b)(c)(d)`

***

* `(a)`: ambito generale coinvolto (sequenziale)
  * `1`: generale
  * `2`: login/registrazione/cambio password ecc.
  * `3`: cassaforte
* `(b)`: ambito specifico (sequenziale)
  * `(a)2`:
    * `0`: registrazione
    * `1`: login
    * `2`: cambio password
* `(c)`: errore specifico (sequenziale)
* `(d)`: flag di stato (success):
  * `0`: success
  * `1`: error
