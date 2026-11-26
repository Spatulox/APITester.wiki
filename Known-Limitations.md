# Known limitations

Current behaviors (v1.2.1_beta) to know before trusting a result.

## Configs filled before v1.2.1_beta

Before v1.2.1_beta, automatic filling saved an **object** response (`{"id": 1}`) as a one-item **array** (`[{"id": 1}]`). Those tests end in **ERROR `ErrorExpectedOrActualOuputNotMatch` (14)**.

Fix: remove the square brackets around those `expectedOutput`s, or run the editor's *update the expected outputs* action again (see [[Running tests and results|Running-Tests-and-Results]]).

## Comparison

- Comparison on a single level of keys: nested objects are compared as a whole.
- Arrays must have **exactly** the same length and order.
- JSON responses only (no XML or YAML).

## Requests

- `input` is always sent as JSON; no `multipart/form-data` and no separate query parameters (put them in `path`).
- `DELETE` never sends a body.
- No variables, and no values reused from one response to the next (except the `login` profile's token).

## Running

- No button to stop a run in progress.
- Only one run at a time.
- A forced update during a network failure (no response, 10 s timeout) writes `408` as the expected HTTP status. Check the server is reachable before forcing an update.

## Security

- Secrets are stored in plain text in the config files.
