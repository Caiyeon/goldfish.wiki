### Transit encryption
Goldfish can use transit encryption for user credentials
```bash
vault mount transit
vault write -f transit/keys/goldfish

# tell goldfish to use this key by writing to runtime config 'ServerTransitKey'
vault write secret/goldfish ServerTransitKey="goldfish" DefaultSecretPath="secret/" \
TransitBackend="transit" UserTransitKey="usertransit" BulletinPath="secret/bulletins/"

# goldfish will hot-reload runtime config every minute
```