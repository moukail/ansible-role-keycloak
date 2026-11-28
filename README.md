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

### List the groups for the user
```bash
sudo /opt/keycloak/bin/kcadm.sh get users/$USER_ID/groups -r demorealm
```

### List the information for the my-app client 
```bash
sudo /opt/keycloak/bin/kcadm.sh get clients \
-r external_providers -q clientId=my-app
```

### 
```bash
sudo /opt/keycloak/bin/kcadm.sh get \
clients/b9c916b7-086e-4407-8729-882e387efd2f/installation/providers/keycloak-oidc-keycloak-json \
-r external_providers > rhbk.json
```
