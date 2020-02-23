The following are screens that the standard application displays.
* Landing screen
  * Log in
    * User is asked to provide account name, with the last used name being pre-filled
    * Depending on whether the provided account name has been used on the device, one of two additional components appears:
      * If the account has been used, a grayed-out fingerprint symbol appears - it turns green when a fingerprint is successfully matched, and then the application proceeds to the home screen
      * If the account has not been used, this is communicated with the user - and a nudge to use the "New account" or "Sync account" screen is displayed
  * New account
    * User is prompted for account name and a confirmation that intend to create a new account (and not sync one from another device)
    * Authorization - in the form of a fingerprint - is required, as is the case with logging in
    * If all checks pass, the application proceeds to the home screen for the newly created user
  * Sync account
    * This page is used for syncing an account which was used on another device
    * Very similar to the "New account" screen, but requires touching the backs of devices - like with linking
* Main screen
  * Home
    * The currently logged in account's name and public key are displayed
    * A trust-o-meter is visible showing whether the account's identity is well-established
    * Any notifications (service messages, nudges to link) are displayed here
  * Link
    * A search bar asks the user to enter the name of an account with which they'd like to be linked - both a known and an unknown account name can be picked
    * When they do, they are asked for authorization using their fingerprint
    * When that succeeds, the back of the device can be touched with the back of another user's device to form a link between their accounts
  * Verify
    * A search bar asks for the name of an account whose identity is to be verified - only known, existing accounts can be picked from suggestions
    * When an account is selected, a trust-o-meter for it appears
    * There is also a "browse" button which lets the user browse for liberum-signed files to check who they were signed by and if the signature is valid
* Auxiliary screens - accessed only when opening liberum:// urls or sharing to liberum
  * Sign
    * A preview of the object (text, photo, PDF, etc) being signed is displayed
    * The remainder of the screen is exactly like "Log in"
    * After a successful login, a signature for the object is generated and the user is sent back to the original app
  * Present
    * Information is displayed as to what service has requested the presentation of a liberum ID
    * The remainder of the screen is exactly like "Sign"