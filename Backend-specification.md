# Network
The "backend manager" - an instance of `Network` is created when a user logs in and persists until they log out.
* _static_ `loggableAccounts`
    * list of accounts that can be logged into
* _constructor_ `create(account, password)`
    * creates a new network
* _constructor_ `logIn(account, password)`
    * loads a saved `Network` from local storage
* _constructor_ `merge(network1, network2)`
    * used during synchronization
* `loggedInAccount`
    * the current user's account
* `accounts`
    * list of all accounts known to the currently logged in one
* `save()`
    * save everything to local storage

# Account
Represents a user and stores the list of that user's connections.
* _constructor_ `Account(name, {key})`
    * creates a new account, optionally generating a key for it
* _constructor_ `fromPublicData(name, publicKey)`
    * used to create an account whose signatures we can verify
* _constructor_ `logIn(fingerprint)`
    * used when creating a new `Network` to load its main account from local storage
* _constructor_ `load(fingerprint)`
    * used when creating a new `Network` to load a verifiable account from local storage
* `name`
    * human-readable identifier, eg. "Cave Johnson"
* `key`
    * used to sign/verify link signatures
* `links`
    * list of `Link` objects which connect this account to the rest of the network
* `getTrustOf(account)`
    * number between 0 and 1

# Link
A connection between two accounts, digitally signed by both to ensure authenticity.
* _constructor_ `Link(accounts, signatures, validFrom, {verify=true})`
* `validFrom`
* `validUntil`
* `isValid`

# Key
Used to sign/verify links.
* _constructor_ `fromPublicKey(publicKey)`
    * a `Key` constructed this way can only be used to verify links - a typical use would be for accounts that cannot be logged into
* _constructor_ `fromKeys(public, private)`
    * can be used both to sign and verify links
* _constructor_ `fromStorage(publicFingerprint)`
    * load public parts only from database
* _constructor_ `fromSecureStorage(publicFingerprint)`
    * load both public and private parts from database
* _constructor_ `generate()`
    * the generated `Key` can be used both to sign and verify
* `sign(plainText)`
    * used to sign links (and, at some point, maybe other material)
* `verify(plainText, signature) -> bool`
    * used to check the authenticity of a signature
* `publicFingerprint`
    * used to uniquely identify the key and related objects in databases
    * can also be shown to the user as an identifier

# Password
Made of 4 emoji, each from a different category.
* _static_ `allowedChars`
    * list of strings: `allowedChars[i]` is a string containing all characters that can appear in the password at position `i`
* _constructor_ `Password(string)`
* _constructor_ `random()`
    * generates a random password