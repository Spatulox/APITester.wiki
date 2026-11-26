# Comparison rules

For each test, APITester sends the request, then compares, in this order: the HTTP status, then the body. The first error stops the comparison.

## 1. Before comparing

| Situation | Result |
|---|---|
| Method other than GET/POST/PUT/PATCH/DELETE | ERROR `ErrorUnknownMethod` (16), nothing is sent |
| Authentication impossible | ERROR `ErrorAuthFailed` (15) |
| No response (10 s timeout, server unreachable) | ERROR `ErrorTimeout` (408) |

## 2. HTTP status

The status is **always** checked, whether the response has a body or not. `expectedHttpState` is compared to the received status **by hundred** (2xx, 3xx, 4xx, 5xx):

| Expected | Received | Result |
|---|---|---|
| `200` | `200` | OK |
| `200` | `201` | WARNING `WarningHttpStatusNotSame` |
| `403` | `401` | WARNING `WarningHttpStatusNotSame` |
| `200` | `403` | ERROR `ErrorWrongHttpStatusRange` (3), or the received status itself (`ErrorForbidden` 403…) |
| `403` | `200` | ERROR `ErrorWrongHttpStatusRange` (3) |
| empty or non-numeric | (any) | WARNING `WarningUnknownExpectedHttpStatus`, comparison goes on |

The `403` / `200` row matters most for a permission test: a `user` getting `200` where `403` is expected is an **ERROR**, with or without a response body.

## 3. Empty response body

When the status check passes and the response has no body:

| `expectedOutput` | Result |
|---|---|
| absent, `null`, `{}`, `""` | OK |
| `"_@empty"` or `"_@nothing"` | OK |
| anything else | ERROR `ErrorNoContent` (2) |

Use `"_@empty"` to state explicitly that an endpoint returns nothing (typically a `204` on `DELETE`). In the editor, type `_@empty` in the Expected Output field, with or without quotes.

If `expectedOutput` is `"_@empty"` / `"_@nothing"` and the response **does** have a body: ERROR `ErrorUnexpectedResponse` (6).

## 4. JSON body

A body that is not JSON gives ERROR `ErrorInvalidAPIJSON` (10); the raw body is shown in the results.

### Empty `expectedOutput`

If `expectedOutput` is absent, `null` or `{}`, the body is not checked: WARNING `WarningUnknownExpectedOutput`.

### Object expected, object received

For each key of `expectedOutput`:

| Case | Result |
|---|---|
| Key missing from the response | **ERROR** `ErrorMissingKeyValue` (4) |
| Key present, different type (`1` vs `"1"`) | WARNING `WarningInconsistentDataTypes` |
| Key present, same type, different value | WARNING `WarningNotSameValue` |
| Extra key in the response | WARNING `WarningExtraKeyValue` |

If several warnings apply, only one is reported, in this priority order: extra key, then different type, then different value.

Only the **first level** of keys is compared: a nested object is compared as a whole value (`WarningNotSameValue` if it differs).

An **extra key** is only a warning, but it is often the sign of a data leak (a `password_hash`, `email`… field returned to a role that shouldn't see it). Read the WARNING tab.

### Array expected, array received

- Different lengths: **ERROR** `ErrorExpectedOrActualOuputNotMatch` (14).
- Otherwise each item is compared as an object (rules above); the first failing item gives the result.
- An item that is not an object: ERROR `ErrorInvalidExpectedJSON` (9) on the expected side, `ErrorInvalidAPIJSON` (10) on the response side.

### Array expected, object received

ERROR `ErrorExpectedOrActualOuputNotMatch` (14).

### Object expected, array received

ERROR `ErrorExpectedOrActualOuputNotMatch` (14), unless the received array is empty (`[]`), in which case the test is OK.

### Exact match

If the response JSON text is identical to the serialized `expectedOutput`, the test is OK with no further check.
