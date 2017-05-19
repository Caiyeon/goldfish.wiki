## Prerequisite

This page assumes you have basic vault knowledge, and are able to securely deploy a vault instance in production already.

Most of Goldfish's deployment details follow vault's suit.

* Goldfish's system should have swap completely disabled
* Goldfish runs in memory, just like vault, and therefore the system should have all ssh access disabled
  * Any upgrades and fixes should involve a complete tear-down and redeployment

## Deployment

Goldfish needs these components to run properly.
1. Production vault, prepared with required setup data
2. The goldfish server executable
3. The static frontend folder, built by webpack
4. A machine that can host the executable + static folder

---
Fetch goldfish
```bash
go get github.com/caiyeon/goldfish
```

---
Let's prepare vault first
```bash
# transit backend and approle auth backend need to be enabled
vault mount transit
vault auth-enable approle

# see the policy file for details
vault policy-write goldfish $GOPATH/src/github.com/caiyeon/goldfish/vagrant/policies/goldfish.hcl
vault write auth/approle/role/goldfish role_name=goldfish secret_id_ttl=5m token_ttl=480h \
token_max_ttl=720h secret_id_num_uses=1 policies=default,goldfish
vault write auth/approle/role/goldfish/role-id role_id=goldfish

# initialize transit key, since goldfish policy is not authorized to do so
vault write -f transit/keys/goldfish

# production goldfish needs a generic secret endpoint to hot reload settings from. See below for explanations
vault write secret/goldfish DefaultSecretPath="secret/" TransitBackend="transit" \
UserTransitKey="usertransit" ServerTransitKey="goldfish" BulletinPath="secret/bulletins/"

# jq is a very useful tool for interpreting json on the fly
sudo apt-get install -y jq

# generate a wrapped approle token, this will be used to launch goldfish later
vault write -f -wrap-ttl=20m -format=json auth/approle/role/goldfish/secret-id | jq -r .wrap_info.token
```

---
The server executable can be easily cross-compiled.
```bash
env GOOS=linux GOARCH=amd64 go build -v github.com/caiyeon/goldfish
```

---
The static folder can be built and zipped up
```bash
cd $GOPATH/src/github.com/caiyeon/goldfish/frontend

# download node modules
sudo npm install -g cross-env
npm install
npm run build

# static files are generated in goldfish/public
zip -r -X public.zip ../public
```

---
Provision the executable and zipped folder to the machine goldfish will live (swim?) in
```bash
# disable swap for security
sudo swapoff -a

# unzip the frontend static folder
unzip public.zip

# launch the server (detached from shell by nohup)
nohup sudo ./goldfish \
-goldfish_addr ":443" -cert_file /path/to/certificate.crt -key_file /path/to/privatekey.pem \
-vault_addr $VAULT_ADDR -vault_token $VAULT_TOKEN \
-approle_path auth/approle/login -role_id goldfish \
-config_path secret/goldfish &

# don't forget to disable all ssh access!
```

---
Explanation for start-up settings:
* `goldfish_addr`: the listening address & port of goldfish.
  * If you're deploying for production, this should just be the https port (443)
* `cert_file`: the certificate for the goldfish web server to use to run in https
* `key_file`: the private key for the matching certificate
* `vault_addr`: self-explanatory
* `vault_token`: the wrapping token for the generated secret_id from approle (see first step, prepping vault)
* `approle_path`: the approle path in which vault will use to login
  * If you didn't mount approle at some funky location, this can be left empty, and it will default to `auth/approle/login`
* `role_id`: the role_id for approle. I would highly recommend leaving as `goldfish` to avoid confusion
* `config_path`: a generic backend endpoint where values will be read every minute and hot-reloaded

---
Explanation for run-time settings:

See: https://github.com/Caiyeon/goldfish#configuration
