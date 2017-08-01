# Deployment

Steps:
1. [Write goldfish approle](https://github.com/Caiyeon/goldfish/wiki/Production-Deployment#1-write-goldfish-approle) (only needs to be done once)
2. [Deploy goldfish binary](https://github.com/Caiyeon/goldfish/wiki/Production-Deployment#2-deploy-goldfish-binary)
3. [Bootstrap goldfish with an approle secret id](https://github.com/Caiyeon/goldfish/wiki/Production-Deployment#3-bootstrap-goldfish-with-an-approle-secret-id)

---

### 1. Write goldfish approle
This part only needs to be done once

```bash
# goldfish repo contains goldfish policy
git clone https://github.com/Caiyeon/goldfish.git

vault auth-enable approle

vault policy-write goldfish goldfish/vagrant/policies/goldfish.hcl

vault write auth/approle/role/goldfish role_name=goldfish policies=default,goldfish \
secret_id_num_uses=1 secret_id_ttl=5m period=24h token_ttl=0 token_max_ttl=0

vault write auth/approle/role/goldfish/role-id role_id=goldfish

# production goldfish needs a generic secret endpoint. See Configuration page for details
vault write secret/goldfish DefaultSecretPath="secret/" UserTransitKey="usertransit" \
ServerTransitKey="goldfish" BulletinPath="secret/bulletins/"
```

### 2. Deploy goldfish binary
```bash
# on the host, disable swap for security
sudo swapoff -a
# IMPORTANT: don't forget to also disable ssh access!

# Download goldfish executable. Everything is packed inside.
GOLDFISH_VERSION=v0.6.0
curl -L -o goldfish https://github.com/Caiyeon/goldfish/releases/download/$GOLDFISH_VERSION/goldfish-linux-amd64

# provision a deployment config file (see repo config/sample.hcl for a full list of params)
cat <<EOF > config.hcl
listener "tcp" {
  address       = ":443"         # listen on default https port
  tls_cert_file = "path/to/cert"
  tls_key_file  = "path/to/key"
}
vault {
  address       = "https://vault.com:8200"
}
EOF

# launch the server (detached from shell by nohup) [Recommended: write as systemd service instead]
# sudo is required if you are using port 443
nohup sudo ./goldfish -config=config.hcl
```


### 3. Bootstrap goldfish with an approle secret id
```bash
# generate a secret-id from approle. This MUST be wrapped!
vault write -f -wrap-ttl=5m auth/approle/role/goldfish/secret-id
```

Head to the login page of Goldfish. You should see this tile. 

Insert the wrapping token to bootstrap goldfish. Upon success, goldfish is ready!
![Bootstrap](https://raw.githubusercontent.com/Caiyeon/goldfish/master/screenshots/Bootstrap.png)


---

### Configuration
For more details on launch configurations, [see here](https://github.com/Caiyeon/goldfish/wiki/Configuration#deploy-time-configurations)

For more details on run-time configurations, [see here](https://github.com/Caiyeon/goldfish/wiki/Configuration#run-time-configurations)

For optional transit encryption and self-compiled goldfish, see here
