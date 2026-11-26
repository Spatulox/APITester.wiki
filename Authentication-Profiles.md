# Authentication profiles

A **profile** is a named way to authenticate: usually one per role (`anon`, `user`, `admin`). Each test uses the `defaultAuthProfile` profile, unless it picks another one with `authProfile`.

```json
"defaultAuthProfile": "admin",
"authProfiles": [
  { "name": "anon",  "type": "noauth" },
  { "name": "admin", "type": "bearer", "bearer": { "token": "eyJ..." } }
]
```

Common fields:

| Field | Description |
|---|---|
| `name` | Unique within the config. Two profiles with the same name make every test using that name fail. |
| `type` | `noauth`, `bearer`, `apikey`, `basicAuth`, `oauth2` or `login`. |
| `headers` | Optional. Headers added to every request of the profile: `{ "X-Tenant": "acme" }`. Header name case is kept. |

In the editor, a profile's **Test connection** button only runs the authentication (login, token fetch) and shows what will be added to requests, with values masked.

## `noauth`

No authentication.

```json
{ "name": "anon", "type": "noauth" }
```

## `bearer`

Adds `Authorization: Bearer <token>`.

```json
{ "name": "admin", "type": "bearer", "bearer": { "token": "eyJhbGciOi..." } }
```

## `apikey`

```json
{ "name": "partner", "type": "apikey",
  "apikey": { "keyname": "X-API-Key", "apikeyvalue": "abc123", "addTo": "header" } }
```

| Field | Description |
|---|---|
| `keyname` | Name of the header, query parameter or cookie. Case is kept exactly. |
| `apikeyvalue` | The key. |
| `addTo` | `header` (default), `query` (`?X-API-Key=abc123`) or `cookie`. |

## `basicAuth`

```json
{ "name": "legacy", "type": "basicAuth",
  "basicAuth": { "username": "alice", "password": "secret" } }
```

## `oauth2` (client credentials)

Gets a token from `tokenUrl` (`grant_type=client_credentials`, sent as `application/x-www-form-urlencoded`), then sends it as `Authorization: Bearer`.

```json
{ "name": "service", "type": "oauth2",
  "oauth2": {
    "clientId": "my-client",
    "clientSecret": "s3cr3t",
    "tokenUrl": "https://auth.example.com/oauth/token",
    "tokenField": "access_token",
    "expiresInField": "expires_in"
  } }
```

| Field | Description |
|---|---|
| `clientId`, `clientSecret`, `tokenUrl` | Required (except the secret). `tokenUrl` is a full URL. |
| `tokenField` | Response field holding the token. Default `access_token`. |
| `expiresInField` | Field giving the lifetime in seconds. Default `expires_in`. Set it to `"@empty"` if the server sends none: the token is then kept for the whole run. |

The token is requested again 5 seconds before it expires.

## `login` (call a login endpoint)

Calls a login endpoint, reads the token from the response and injects it into the following requests. Handy for testing with real `user` / `admin` accounts.

```json
{ "name": "user", "type": "login",
  "login": {
    "method": "POST",
    "url": "/auth/login",
    "contentType": "json",
    "body": { "email": "user@example.com", "password": "..." },
    "extractFrom": "json",
    "extractPath": "data.access_token",
    "injectAs": "bearer",
    "ttlSeconds": 0
  } }
```

| Field | Default | Description |
|---|---|---|
| `method` | `POST` | Method of the login request. |
| `url` | (required) | Relative to `basicUrl` (`/auth/login`) or absolute (`https://…`). |
| `contentType` | `json` | `json` or `form` (`application/x-www-form-urlencoded`; `body` must then be a flat object). |
| `body` | | Body sent. |
| `extractFrom` | `json` | Where to read the token: `json`, `header` or `cookie`. |
| `extractPath` | `access_token` (json) | For `json`: a dotted path, with indexes for arrays (`data.tokens.0.value`). For `header` / `cookie`: the header or cookie name (required). |
| `injectAs` | `bearer` | How to send the token: `bearer`, `header`, `cookie` or `query`. |
| `injectName` | | Name of the header, cookie or parameter. Required except for `bearer`. |
| `injectPrefix` | | Text put before the token, e.g. `"Token "`. |
| `ttlSeconds` | `0` | If > 0, logs in again after this delay. `0`: a single login per run. |

The login must answer with a `2xx`, otherwise the profile fails.

### Example: cookie session

```json
"login": {
  "url": "/login",
  "contentType": "form",
  "body": { "username": "admin", "password": "..." },
  "extractFrom": "cookie",
  "extractPath": "SESSIONID",
  "injectAs": "cookie",
  "injectName": "SESSIONID"
}
```

## Behavior during a run

- One HTTP client is created **per profile** and shared by all its tests: the login or OAuth2 token is fetched **only once** per config run (unless it expires / `ttlSeconds`).
- If authentication fails (badly filled profile, login refused, token field not found…), every test of that profile ends in **ERROR `ErrorAuthFailed` (15)** with the error message, and **no new attempt** is made during that run.
- There is **no automatic re-login on a `401`**, because a `401` may be exactly the expected result.
- A test in `ErrorAuthFailed` never fills its `expectedOutput`.

## Security

Secrets (tokens, passwords, `clientSecret`) are stored **in plain text** in the config file. Don't share these files as is and don't commit them.
