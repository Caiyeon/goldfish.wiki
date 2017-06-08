## Philosophy

Goldfish aims to be more than a glorified REST client. It aims to provide functionality that vault API does not easily provide. Writing scripts to manage vault seems unwieldy when they can be rolled into goldfish.

Goldfish also aims to reduce the amount of human interaction needed for root token actions. Instead of requiring unseal admins to gather and achieve a quorum, they can instead approve/reject requests in goldfish vault UI.

## Persistence

Goldfish's entire persistence layer resides in vault. Goldfish stores time-sensitive information in vault wrapped tokens, and stores generic information inside its token's cubbyhole. Thus, if goldfish's memory is not compromised, the entire persistence layer is as secure as vault itself.

## Authentication and sessions

Goldfish relies entirely on vault's authentication methods. Any actions performed in the UI will be authenticated with the logged in user's credentials. A user's token is transit-encrypted, wrapped by gorilla securecookie package, and times out in 8 hours (hard-limit). This ensures that a user's token is not forgeable, and even if the cookie is compromised, the user's token is secured by vault transit backend. Securecookie's seed is strictly randomly generated each time goldfish is deployed, so that a secondary deployment of goldfish cannot mimic and decode user's cookie. See below for full authentication pipeline.

## Auditing

Goldfish policy contains a minimal number of privileges (one transit key and one generic endpoint). This means that every action a user performs on goldfish is audit-able by virtue of vault's audit pipeline. This ensures that every activity is traceable, and that each user is no more privileged than they would be if goldfish was not active.

## Packages

Goldfish implements 3 packages:
* `main`: this is where `server.go` lives. API endpoints are declared here
* `handlers`: this package defines the handler functions that the API endpoints are directed to
* `vault`: this package connects handler functions to vault specific actions
* `slack`: if `SlackWebhook` is configured in `config_path`, policy change request IDs will be sent using this pacakge
* `github`: enables vault policies to be terraform'd according to a github commit. See Features for details

## Authentication Pipeline

1. User logs in with his token (userpass, GitHub, and LDAP are also supported)
2. Goldfish takes user's token, checks to see if it is valid
   * `valid` = user is able to lookup-self (included in default policy)
3. If user token is valid, goldfish encrypts user token with transit key
4. The cipher returned from vault is wrapped around gorilla's secure cookie package
   * secure cookie encryption key is generated randomly each goldfish launch
5. Cookie is sent back to user (if `-dev` is false, cookie is only sent through https)

User is now authenticated. Any further actions (such as listing policies or reading a policy):
1. User sends request to list policies. Auth cookie is sent with request
2. Goldfish unwraps the cookie with gorilla's secure cookie package
3. The unwrapped cipher is sent to vault's transit key to be decrypted
4. The returned plaintext is the user's raw token value, and goldfish checks if it is valid
5. If it is valid, goldfish attempts to perform the requested action (e.g. list policies) by calling vault with the user's token
6. Vault returns result successfully (or reports 403: permission denied)
7. Goldfish either returns error or the successful result

Note: the vault action is done using the user's token, and is therefore traceable. Goldfish's vault actions were only to write to the transit key.
 