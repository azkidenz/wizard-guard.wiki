

`GET ` => root to test api service

### auth
* `POST auth/refreshTokens` => generate new auth tokens and replace session

### user
* `POST user/signup` => signup new user
* `POST user/signup/verify` => verify and activate user
* `POST user/signin` => signin user
* `POST user/signout` 🔒 => signout user
* `GET user/profile` 🔒 => get user details (name and email)
* `PUT user/signup` 🔒 => edit user details (name and email)
* `POST user/delete` 🔒 => send email for user deletetion
* `DELETE user/delete/verify` => verify and delete user
* `POST user/password/reset` 🔒 => send email for user change password
* `PUT user/password/edit` => user change password

### sessions
* `GET sessions` 🔒 => get sessions list (specifying the current session)
* `DELETE sessions` 🔒 => delete all sessions (eventually exept current session)
* `DELETE sessions/one` 🔒 => delete one session

### magicKey
* `POST magicKey` 🔒 => add or replace magic key
* `GET magicKey` 🔒 => get magic key

### vault
* `GET vault` 🔒 => get user vault
* `POST vault` 🔒 => add many items at vault
* `PUT vault` 🔒 => edit many vault items
* `DELETE vault` 🔒 => delete all vault items
* `POST vault/one` 🔒 => add single item at vault
* `PUT vault/one` 🔒 => edit single vault item
* `DELETE vault/one` 🔒 => delete single vault item