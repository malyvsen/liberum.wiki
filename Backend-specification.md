The fields in **bold** are created with the intention of use in frontend.

## Graph
* **accounts**
* **currentAccount**
* **logIn(account, password)**
* **logOut()**
* merge(graph)
    * merge information from another graph
    * throws errors on conflicts / invalid information

## Account
* **name**
* **key**
* unlock(password)
* **links**
    * list of Link objects, some of which may be invalid (eg. expired)
* **getTrustOf(account)**
    * number between 0 and 1
* sign(text)

## Link
* constructor(accounts, validFrom)
    * is not valid initially, needs to be signed
* **accounts**
* addSignatures(signatures)
    * signatures should be a dictionary of {account: signature}
    * throws error if forged signature encountered
* **valid**
    * true if signatures are ok and not expired
* **validFrom**
    * date/time when the link was created
* **validUntil**

## Key
* constructor(publicKey | (secret, [bitLength]))
* locked
    * whether the key can be used to sign, or only to verify
* unlock(secret, [bitLength])
* lock()
* sign(plaintext)
* verify(plaintext, signature)
    * returns true if signature matches
* **publicKey**

## Password
* **random(seed)**
    * seed is a string used to generate randomness (be creative! make the user doodle on the screen?)
    * returns a string that the user needs to memorize
* **length**