# APITester

APITester is a desktop app (Linux and Windows) that runs **JSON test configs** against a web API. Each test says which request to send, with which **authentication profile** (anonymous, user, admin…), and what to expect back (HTTP status and JSON body).

Its main use is checking per-role permissions: a `user` should get `403` on `/admin/users`, an anonymous caller `401`, an `admin` `200` with the list. An endpoint that answers `200` to everyone stands out right away.

Results are sorted into three tabs:

| Tab | Meaning |
|---|---|
| **OK** | The HTTP status and the body match what was expected. |
| **WARNING** | Minor differences: a different status in the same hundred (`200` / `201`), extra keys, different values… |
| **ERROR** | A status in another hundred (`200` expected, `403` received), a missing expected key, an authentication failure, a network error… |

## Contents

- [[Installation]]: download and install the app
- [[Getting started|Getting-Started]]: the interface, create and run a first config
- [[Config format|Config-Format]]: full reference of the JSON file
- [[Authentication profiles|Authentication-Profiles]]: `noauth`, `bearer`, `apikey`, `basicAuth`, `oauth2`, `login`
- [[Running tests and results|Running-Tests-and-Results]]: run a config or a group, fill the `expectedOutput`s, read the results
- [[Comparison rules|Comparison-Rules]]: how a test ends up OK, WARNING or ERROR
- [[Result codes|Result-Codes]]: the error and warning codes shown in the results
- [[Postman and Insomnia import|Postman-and-Insomnia-Import]]: start from an existing collection
- [[Known limitations|Known-Limitations]]: behaviors to know before trusting a result
- [[Development]]: architecture, building, releasing

## A 20-line example

```json
{
  "basicUrl": "https://api.example.com",
  "defaultAuthProfile": "admin",
  "authProfiles": [
    { "name": "anon",  "type": "noauth" },
    { "name": "admin", "type": "bearer", "bearer": { "token": "eyJ..." } }
  ],
  "endpoints": [
    {
      "path": "/users",
      "tests": [
        { "method": "GET", "expectedHttpState": "200", "expectedOutput": [{ "id": 1 }] },
        { "method": "GET", "authProfile": "anon", "expectedHttpState": "401" }
      ]
    }
  ]
}
```

The same `GET /users` is tested twice: as admin (expecting `200` and a list of objects with at least an `id` key) and anonymously (expecting `401`).

## License

GNU GPL v3, see [LICENSE](https://github.com/Spatulox/APITester/blob/master/LICENSE).
