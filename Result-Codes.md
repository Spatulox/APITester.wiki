# Result codes

Results show the names below. The same numeric codes exist on the Go side (`src/struct/enum.go`) and on the interface side (`frontend/src/JS/enum.js`).

## Errors (ERROR tab)

| Code | Name | When |
|---|---|---|
| 1 | `Error` | Generic error. |
| 2 | `ErrorNoContent` | Response with no body while an `expectedOutput` (other than `"_@empty"`) is set. |
| 3 | `ErrorWrongHttpStatusRange` | HTTP status in another hundred than the expected one (`200` / `403`). |
| 4 | `ErrorMissingKeyValue` | A key of `expectedOutput` is missing from the response. |
| 6 | `ErrorUnexpectedResponse` | `expectedOutput` is `"_@empty"` / `"_@nothing"` but the response has a body. |
| 9 | `ErrorInvalidExpectedJSON` | `expectedOutput` can't be used (array holding something other than objects…). |
| 10 | `ErrorInvalidAPIJSON` | The response is not JSON, or not in the expected shape. The raw body is shown. |
| 14 | `ErrorExpectedOrActualOuputNotMatch` | Arrays of different lengths, or array vs object. |
| 15 | `ErrorAuthFailed` | The profile could not authenticate, is badly filled, unknown or duplicated. The message is shown. |
| 16 | `ErrorUnknownMethod` | Unsupported HTTP method: the test was not sent. |
| 400–511 | `ErrorBadRequest`, `ErrorUnauthorized`, `ErrorForbidden`, `ErrorNotFound`… | The received HTTP status (≥ 401) is not in the expected hundred. The name matches the received status. |
| 408 | `ErrorTimeout` | Also used when no response arrives within 10 s or the server can't be reached. |

Codes 5, 7, 8 and 11 to 13 (`ErrorIncorrectKeyValue`, `ErrorInvalidJSON`, `ErrorInvalidInputJSON`, `ErrorNetwork`, `ErrorHTTP`, `ErrorConnectionRefused`) exist but are not produced at the moment.

## Warnings (WARNING tab)

| Code | Name | When |
|---|---|---|
| 1 | `WarningHttpStatusNotSame` | Same hundred, different status (`200` / `201`). |
| 2 | `WarningUnknownExpectedHttpStatus` | `expectedHttpState` empty or non-numeric. |
| 3 | `WarningUnknownExpectedOutput` | `expectedOutput` empty: the body was not checked. |
| 4 | `WarningExtraKeyValue` | The response has keys that are not in `expectedOutput`. **Check it: possible data leak.** |
| 5 | `WarningNotSameValue` | A key has a different value. |
| 9 | `WarningInconsistentDataTypes` | A key has a different type (number vs string…). |

Codes 6 (`WarningNoResponse`), 7 (`WarningDeprecatedField`) and 8 (`WarningPerformanceIssue`) exist but are not produced at the moment.

See [[Comparison rules|Comparison-Rules]] for the order in which these cases are checked.
