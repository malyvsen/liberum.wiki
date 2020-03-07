Each loggable account has a separate network.

# `loggableAccounts`
List of accounts that can be logged into on this device. Primary key: `fingerprint`.
* `fingerprint`
    * foreign key - `fingerprint` from `Accounts`
* local data
    * eg. per-account settings

# Who-knows-whom
Primary key: `owner`-`known` pairs (each is unique).
* `owner`
    * a loggable account
    * foreign key -`fingerprint` from `Accounts`
* `known`
    * an account whose existence is acknowledged by the `owner`
    * foreign key -`fingerprint` from `Accounts`

# `accounts`
List of all known accounts in all networks. Primary key: `fingerprint`.
* `fingerprint`
    * calculated when adding to database
    * directly deductible from `publicKey`
    * stored to improve perf and have a neater database :))
* `publicKey`
    * (hopefully) globally unique
* `name`

# `links`
List of all edges in all networks. Primary key: `ownerFingerprint`-`fingerprint1`-`fingerprint2` triples.
* `ownerFingerprint`
    * foreign key - `fingerprint` from `accounts`
* `fingerprint1`
    * fingerprint of one of the connected accounts
    * foreign key - `fingerprint` from `accounts`
* `fingerprint2`
    * fingerprint of the other connected account
    * foreign key - `fingerprint` from `accounts`
* `signature1`
    * cryptographic signature of the account corresponding to `fingerprint1`
* `signature2`
    * like `signature1`
* `validFrom`
    * date on which link was created (needed because links expire after a while)