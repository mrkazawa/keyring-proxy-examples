# Sign in with Keycloak in front of any app

| File | |
|---|---|
| `compose.yaml` | copy it as it is |

## Run it

1. Put an HTTPS proxy in front that sends `X-Forwarded-Proto` to port 3000.
2. A teacher adds the app in keyring, with the callback address `https://<its address>/oauth2/callback`.
3. Save what **Copy all as .env** gives as `.env`, and start it:

```bash
docker compose up -d
```

---

Made from keyring's own repository, which tests it: a change made here is overwritten, one in your copy is yours.
