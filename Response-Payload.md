```json
{
  "access_token": "<access-token>",
  "token_type": "bearer",
  "expires_in": 43200,
  "refresh_token": "<refresh-token>",
  "scope": "",
  "uid": "<uid>",
  "info": {
    "name": "{tenant-name} Gateway Service Client",
    "email": null,
    "first_name": "{tenant-name} Gateway",
    "last_name": "Service Client"
  },
  "extra": {
    "raw_info": {
      "user_id": "<user-id>",
      "tenant_id": "{tenant-id}",
      "primary_user_group_id": "<primary-user-group-id>",
      "user_group_ids": [...],
      "name": "{tenant-name} Gateway Service Client",
      "email": null,
      "first_name": "{tenant-name} Gateway",
      "last_name": "Service Client",
      "permissions": [...],
      "auth_uid": null
    }
  }
}
```

The `access_token` in the response will then be used in subsequent requests to
Partner-Engine. The tokens expire after 12 hours, after this point you can use
the `refresh_token` to
[refresh the token](https://www.oauth.com/oauth2-servers/making-authenticated-requests/refreshing-an-access-token/)
, or request a new `access_token` using the steps above.