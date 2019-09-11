**Basic Auth Example**
```sh
curl --request POST \
  --url 'https://{subdomain}-auth.boldpenguin.com/auth/token?grant_type=client_credentials' \
  --header 'Authorization: Basic <basic-auth-token>'
```

**POST Params Example**
```sh
curl --request POST \
  --url 'https://{subdomain}-auth.boldpenguin.com/auth/token?grant_type=client_credentials' \
  --header 'content-type: application/x-www-form-urlencoded' \
  --data client_id={beta-client-id} \
  --data client_secret={beta-client-secret}