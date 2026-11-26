# Known limitations

Current behaviors (v1.2.0_beta) to know before trusting a result.

## Empty body: the HTTP status is not checked

When the response has an **empty body** and the test has **no `expectedOutput`** (absent or `null`), the test is OK **without the HTTP status being compared**.

Example: you expect `403` for a `user` on `DELETE /users/1`, the API answers `204` with an empty body → the test is **OK** although the action was allowed.

Until this is fixed, for endpoints that may answer without a body, set `"expectedOutput": {}`: the test will end in ERROR `ErrorNoContent` whenever the body is empty, which at least hides nothing.

## `_@empty` / `_@nothing` does not work

These markers were meant to say "this endpoint returns nothing". Today, an empty body with `"expectedOutput": "_@empty"` gives **ERROR `ErrorNoContent`**. Same with `{}`, which is what the editor saves when the field is empty.

## Automatic filling of object responses

When the API returns an **object** (`{"id": 1}`), automatic filling (first run or forced update) saves it as a one-item **array** (`[{"id": 1}]`). On the next run, the test ends in **ERROR `ErrorExpectedOrActualOuputNotMatch` (14)**.

Workaround: after filling, remove the square brackets around those `expectedOutput`s in the editor or the file.

## Other limitations

- Comparison on a single level of keys: nested objects are compared as a whole.
- Arrays must have **exactly** the same length and order.
- JSON responses only (no XML or YAML).
- `input` is always sent as JSON; no `multipart/form-data` and no separate query parameters (put them in `path`).
- `DELETE` never sends a body.
- No variables, and no values reused from one response to the next (except the `login` profile's token).
- No button to stop a run in progress.
- Only one run at a time.
- Secrets are stored in plain text in the config files.
