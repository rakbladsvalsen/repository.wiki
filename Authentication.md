The repository uses the `Bearer` HTTP authentication scheme, making it easy for everyone to use the system.

To obtain a repository token, make a **POST** request to the `/user` endpoint with the following payload:

```
{
    "username": "USERNAME",
    "password": "PASSWORD"
}
```

Upon successful authentication, the system will return the following `200 OK` response:

```
{
    "token": "...ENCODED TOKEN...",
    "user": {
        "id": "178eb914-abc5-4981-9d87-dc18e7a8eda7",
        "username": "admin",
        "createdAt": "2023-09-17T19:31:07.765313Z",
        "isSuperuser": true,
        "active": true
    }
}
```

You're most likely interested in the `token` part, though the system will send you your user's details in case you need them.

The `token` contains an Ed25519-signed, base64 encoded JWT, which you can decode if you want to. It contains the following payload:

```
{
  "sub": "178eb914-abc5-4981-9d87-dc18e7a8eda7", // User ID
  "user": "admin", // User's username
  "su": true, // User's superuser status
  "iat": 1696875955, // iat: Issued at
  "exp": 1696879555 // exp: Expires at
}
```

If the repository's public Ed25519 key is available, you can optionally validate repository tokens. This is usually only useful if you're using the repository as a source of truth to authenticate users in another system.