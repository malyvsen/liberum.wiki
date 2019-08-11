These are the actions that our app will be able to do:

## Pre-login actions
### Logging in
A user provides their username and password (they also have a list of usernames that were recently logged into to choose from). If the password correctly generates the public key associated with that username, they are logged in; otherwise, an error message is shown.

### Creating an account
A user provides their desired username, their account is immediately locally created. A password is generated and shown to the user, together with a warning ("do not share this password with anyone"). The user is automatically logged in.


## Active
### Link formation
Two users both press the "link" button in the app and, as a measure of additional protection, confirm the public key of the account they are about to link with. Each user is then prompted to enter their password on their own device. The devices communicate, agreeing on the date/time, and each of them produces a digital signature of the date/time and account information involved, which it sends to the other device. The generated link is stored on both devices for later use in syncing.

### Sync
Two users both press the "sync" button in the app. Their devices then attempt every possible way of syncing all valid account and link information they have - Bluetooth, NFC, WiFi, QR, etc., until they find a way to actually communicate. Links are received and validated; the valid ones are saved, while the invalid ones generate warnings visible to the user.


## Passive
### Trust allocation
A user enters the username of someone whose trust status they want to check in a search box. In the search results, they see matching usernames, together with their public keys. Once they select an account whose trust they want to calculate, a trust rating between 0 and 1 is calculated and displayed on a color-coded scale showing suggested interpretations ("trustworthy", "meh", "shady").

### Account verification
A user types in an account name in a search box similar to the trust allocation one. They are then able to verify that another user is indeed the owner of the account they searched for. That other user must actively agree to be verified. This can also be done over long distances, eg. similarly to "log in with Google".


## Meta
### Account management
A user is able to view their trust status (an estimate of how trusted they are, similar to what they see in trust allocation), their username and public key. They are also able to adjust settings (eg. dark mode) and access help articles.