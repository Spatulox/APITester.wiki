# Postman and Insomnia import

You can start from an existing collection instead of writing the config by hand.

## Importing

1. Export the collection as JSON:
   - **Postman**: *Export* a collection (Collection v2.1 format).
   - **Insomnia**: *Export Data* in JSON format.
2. In APITester, click **Import** at the bottom of the explorer and pick the file.
3. Choose the destination **group** (or "Sans groupe").

The config is created with the imported file's name (` (1)`, ` (2)`… if the name already exists in the group).

The app tries the Postman format first, then Insomnia.

## What is imported

- **`basicUrl`**: Postman uses the base URL of the first request; Insomnia uses the prefix shared by all URLs. The rest of each URL becomes the `path`.
- **Endpoints**: one per path, with one test per request (method, and body as `input`), sorted by path. Collection folders are walked through. For Postman, only a *raw* JSON body is kept.
- **Authentication**: converted into [[profiles|Authentication-Profiles]].
  - Postman: the collection's auth becomes the `default` profile (and the default profile); a folder's auth is inherited by its requests; a request's own auth wins.
  - Insomnia: each request's auth becomes a profile.
  - Identical authentications are merged into a single profile. The others are named after their type: `bearer`, `apikey`, `bearer2`…
  - Converted types: bearer, API key (header / query / cookie), basic, OAuth2 (client credentials), none.

## What's left to do

The import doesn't know the expected responses:

- the **`expectedOutput`s** are empty;
- the **`expectedHttpState`s** are empty: fill them in (otherwise you get the `WarningUnknownExpectedHttpStatus` warning);
- add the per-role tests: duplicate a test and change its `authProfile` to check that a `user` or an anonymous caller is refused.

The easiest way to get the `expectedOutput`s: run the config once and accept automatic filling (see [[Running tests and results|Running-Tests-and-Results]]), then review what was saved.

Postman / Insomnia variables (`{{base_url}}`, `{{token}}`…) are not resolved: replace them in the config if they remain in URLs or tokens.
