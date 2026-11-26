# Config format

A config is a JSON file. Structure: `Config` → `endpoints[]` → `tests[]`.

## Full example

```json
{
  "basicUrl": "https://api.example.com",
  "defaultAuthProfile": "admin",
  "authProfiles": [
    { "name": "anon", "type": "noauth" },
    { "name": "admin", "type": "bearer", "bearer": { "token": "eyJ..." } },
    {
      "name": "user",
      "type": "login",
      "login": {
        "url": "/auth/login",
        "body": { "email": "user@example.com", "password": "..." },
        "extractFrom": "json",
        "extractPath": "data.access_token",
        "injectAs": "bearer"
      }
    }
  ],
  "endpoints": [
    {
      "path": "/users",
      "isAlreadyAskedToFillExpectedOutput": "false",
      "tests": [
        { "method": "GET", "expectedHttpState": "200", "expectedOutput": [{ "id": 1, "name": "Alice" }] },
        { "method": "GET", "authProfile": "user", "expectedHttpState": "403" },
        { "method": "GET", "authProfile": "anon", "expectedHttpState": "401" }
      ]
    },
    {
      "path": "/users",
      "tests": [
        {
          "method": "POST",
          "input": { "name": "Bob" },
          "expectedHttpState": "201",
          "expectedOutput": { "id": 2, "name": "Bob" }
        }
      ]
    }
  ],
  "globalAskedToFillExpectedOutPut": "false"
}
```

## Root (`Config`)

| Field | Type | Description |
|---|---|---|
| `basicUrl` | string | Base URL. Each endpoint `path` is appended to it as is: `basicUrl` without a trailing `/`, `path` with a leading `/`. |
| `authProfiles` | array | Named authentication profiles. See [[Authentication profiles|Authentication-Profiles]]. |
| `defaultAuthProfile` | string | Profile used by tests that don't name one. If empty: the first profile in the list. |
| `endpoints` | array | The endpoints to test. |
| `globalAskedToFillExpectedOutPut` | `"true"` / `"false"` | A **string**, not a boolean. `"false"`: on the next run the app will offer to fill the empty `expectedOutput`s. |
| `authentication` | object | Old single-authentication format. See below. |

## Endpoint

| Field | Type | Description |
|---|---|---|
| `path` | string | Path relative to `basicUrl`, query string included (`/users?page=2`). |
| `tests` | array | The tests for this endpoint. |
| `isAlreadyAskedToFillExpectedOutput` | `"true"` / `"false"` | String. Set to `"true"` after the endpoint's first run. Automatic filling only touches endpoints still at `"false"`. |

The same `path` can appear in several endpoints.

## Test

| Field | Type | Description |
|---|---|---|
| `method` | string | `GET`, `POST`, `PUT`, `PATCH` or `DELETE` (case-insensitive). Any other method is not sent and gives the `ErrorUnknownMethod` (16) error. |
| `input` | JSON | Request body, sent as `application/json`. Also sent with a `GET` if present. **Never sent with `DELETE`.** |
| `expectedHttpState` | string | Expected HTTP status, **as a string**: `"200"`, `"403"`… Empty or non-numeric: `WarningUnknownExpectedHttpStatus` warning. |
| `expectedOutput` | JSON | Expected body: an object, an array of objects, or `"_@empty"` for no body. See [[Comparison rules|Comparison-Rules]]. |
| `authProfile` | string | Name of the profile to use. Empty: `defaultAuthProfile`. An unknown name gives `ErrorAuthFailed` (15). |

### Writing `expectedOutput`

- **Object** `{ ... }`: the response must be an object containing at least these keys.
- **Array** `[ {...}, {...} ]`: the response must be an array **of the same length**, compared item by item. Each item must be an object.
- Only put the keys that matter: a key missing from the response is an ERROR, an extra key is only a WARNING.
- **`"_@empty"`** (or `"_@nothing"`): the response must have **no body** (e.g. `204 No Content`). A body is an ERROR.
- Left empty (`{}` or absent): the body is not checked. A response with a body ends in WARNING `WarningUnknownExpectedOutput`; a response without a body is OK.

The HTTP status is checked in every case.

Details are in [[Comparison rules|Comparison-Rules]].

## Old format: `authentication`

Files created before profiles existed have a single `authentication` block:

```json
"authentication": {
  "type": "apikey",
  "apikey": { "keyname": "X-API-Key", "apikeyvalue": "abc123" }
}
```

Recognized types: `apikey`, `basicAuth`, `oauth2`; anything else means no authentication. As long as `authProfiles` is empty, this block is read as a profile named **`default`**. As soon as the config is saved from the editor, it is rewritten in the new `authProfiles` format.

## When is the file rewritten?

- When you save from the editor.
- After a run, **only if the run changed it**: `expectedOutput`s filled, forced update, or `"false"` flags set to `"true"`.

So a file edited by hand between two runs is not overwritten by a run that changes nothing.
