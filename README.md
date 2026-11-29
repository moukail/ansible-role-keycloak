### connect to Keycloak
```bash
KCADM_CFG=/tmp/kcadm.config

sudo /opt/keycloak/bin/kcadm.sh config credentials \
  --config "$KCADM_CFG" \
  --server https://keycloak.lab.example.com:8443 \
  --user kcadmin --password redhatkeycloak --realm master
```

### Create realm
```bash
sudo /opt/keycloak/bin/kcadm.sh create realms -s realm=demorealm -s enabled=true
```

### Create client
```bash
sudo /opt/keycloak/bin/kcadm.sh create clients -r external_providers -s clientId=ocp_rhbk
```

### Create groups
```bash
sudo /opt/keycloak/bin/kcadm.sh create groups --config "$KCADM_CFG" -r demorealm -s name=developers -i
```

### List the groups 
```bash
sudo /opt/keycloak/bin/kcadm.sh get groups -r demorealm --fields 'id,name'
```

### Create users
```bash
sudo /opt/keycloak/bin/kcadm.sh create users -r demorealm \
  -s username=alice \
  -s firstName=Alice \
  -s lastName=Smith \
  -s email=alice@example.test \
  -s emailVerified=true \
  -s enabled=true \
  -o --fields id,username

sudo /opt/keycloak/bin/kcadm.sh set-password -r demorealm \
  --username alice \
  --new-password 'Strong-User-Password-123!'

sudo /opt/keycloak/bin/kcadm.sh update "users/$USER_ID/groups/$GROUP_ID" --config "$KCADM_CFG" -r demorealm -n  
```

### List the users
```bash
sudo /opt/keycloak/bin/kcadm.sh get users -r demorealm --fields 'id,username'
```

### Remove the user's membership of a group
```bash
sudo /opt/keycloak/bin/kcadm.sh delete \
users/958fde0c-360c-48f8-b5e5-942708fbb36e\
/groups/e92319be-d5df-4a0c-833a-687fd25ca34c \
-r external_providers
```

### Delete user
```bash
sudo /opt/keycloak/bin/kcadm.sh delete \
users/958fde0c-360c-48f8-b5e5-942708fbb36e -r external_providers
```

### List the groups for the user
```bash
sudo /opt/keycloak/bin/kcadm.sh get users/$USER_ID/groups -r demorealm
```

### List the information for the my-app client 
```bash
sudo /opt/keycloak/bin/kcadm.sh get clients \
-r external_providers -q clientId=my-app
```

### Generate a JSON file, which contains the client ID, the authentication server URL, and the client secret. 
```bash
sudo /opt/keycloak/bin/kcadm.sh get \
  clients/$CLIENT_ID/installation/providers/keycloak-oidc-keycloak-json \
  -r external_providers > rhbk.json
```


### Add the groups protocol mapper to client
```bash
KCADM=/opt/keycloak/bin/kcadm.sh
KCADM_CFG=/tmp/kcadm.config

sudo $KCADM config credentials --config "$KCADM_CFG" \
  --server http://127.0.0.1:8080 --realm master \
  --user kcadmin --password 'pass_1234!@#'

CLIENT_UUID=$(sudo $KCADM get clients --config "$KCADM_CFG" \
  -r external_providers -q clientId=ocp_rhbk --fields id --format csv --noquotes)

sudo $KCADM create "clients/$CLIENT_UUID/protocol-mappers/models" \
  --config "$KCADM_CFG" -r external_providers \
  -s name=groups \
  -s protocol=openid-connect \
  -s protocolMapper=oidc-group-membership-mapper \
  -s 'config."claim.name"=groups' \
  -s 'config."full.path"=false' \
  -s 'config."id.token.claim"=true' \
  -s 'config."access.token.claim"=true' \
  -s 'config."userinfo.token.claim"=true'
```

### Set edirect URI
```bash
sudo $KCADM update "clients/$CLIENT_UUID" --config "$KCADM_CFG" \
  -r external_providers \
  -s 'redirectUris=["https://oauth-openshift.apps-crc.testing/*"]' \
  -s 'webOrigins=["https://oauth-openshift.apps-crc.testing"]'
```