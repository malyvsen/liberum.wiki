## Engine
* accounts
* currentAccount
    * read-only
    * the only account to also have the .privateKey property
* logIn(account, password)
* logOut()
* discoverAccounts(timeout=16)
    * accounts in the vicinity
* syncWith(account)
* linkWith(account)

## Account
* name
* publicKey
* links
    * list of Link objects
* getTrustOf(account)
    * number between 0 and 1
* iterateAccounts()
    * iterator over all accounts in the network, guarantees accounts which are closer link-wise to come first
* addLink(link)

## Link
* signatures
    * pair of Signature objects
* validFrom
    * date/time when the link was created

## Signature
* constructor(account, privateKey)
* account
* proof
    * a few thousand bytes
* verify()

## Key
* data
* encrypt(bytes)
* fromPassword(password)
    * class method
    * returns pair: public, private

## Password
* random(seed, length=12)
* passwordCharacters
    * list of all characters that can appear in passwords
