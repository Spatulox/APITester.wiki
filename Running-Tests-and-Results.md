# Running tests and results

## Ways to run tests

| Where | Button | What runs | Can the file be changed? |
|---|---|---|---|
| Explorer, config row | ▶ (or right-click → ▶ Run) | The config saved on disk | Yes (filling) |
| Explorer, group row | ▶ (or right-click → ▶ Run group) | Every config in the group (not sub-folders) | Yes (filling) |
| Editor, "Endpoints" title, 1st ▶ | *Save and run this config* | Saves, then runs the config | Yes (filling) |
| Editor, "Endpoints" title, 2nd ▶ | *Save, run and update the expected outputs* | Saves, then runs in **forced update** mode (after confirmation) | Yes (everything is overwritten) |
| Editor, an endpoint's ▶ | | Only that endpoint, **with what is on screen**, even unsaved | No |

Only one run at a time: clicking again while a run is in progress shows "Already running conf".

## Concurrency and timeouts

- Inside a config, **2 tests** run at the same time.
- Inside a group, **2 configs** run at the same time, so up to 4 requests at once.
- Each request has a **10-second timeout**. Past that, or if the server can't be reached, the test ends in `ErrorTimeout` (408).

The order in which tests run is therefore not guaranteed: a test must not depend on another one (for example a `DELETE` removing the resource that a `GET` in the same run reads).

## First run: automatic filling

Writing every `expectedOutput` by hand takes a while. On the **first run** of a config (`globalAskedToFillExpectedOutPut` set to `"false"`), the app asks:

> This is the first time you're running this config file. Do you want to automatically fill the expected output with the actual output ?

If you accept, for every endpoint never run before (`isAlreadyAskedToFillExpectedOutput` set to `"false"`), the **empty** `expectedOutput`s receive the API's actual response: the object or array as returned, or `"_@empty"` if the response had no body. `expectedOutput`s that are already filled are left alone, and so are the `expectedHttpState`s.

For a group, the question is asked if at least one config of the group has never been run.

The question is asked only once: the flag goes to `"true"` whatever the answer.

> ⚠️ Review what was saved: filling captures the response **as is**, including data that perhaps shouldn't be there. Configs filled before v1.2.1_beta may need a fix, see [[Known limitations|Known-Limitations]].

## Forced update

The editor's 2nd ▶ (*update the expected outputs*), after confirmation, replaces **all** `expectedOutput`s **and** `expectedHttpState`s with what the API returned, then saves. Errors and warnings caused by the old expected values are removed from the displayed result.

Use it when the API changed on purpose. It can't be undone: copy the file first if needed. Make sure the server is reachable: a forced update during a network failure writes `408` as the expected status.

## Reading the results

The **Results** tab opens after each run. The counters show how many tests are in each category:

- **ERROR**: the test has at least one error.
- **WARNING**: no error, but at least one warning.
- **OK**: no error and no warning.

In each tab, tests are grouped by `path`; click a path to expand it. For each test you see:

- the method and the profile used (`🔑 admin`);
- the error and/or warnings, by name (see [[Result codes|Result-Codes]]);
- the expected and received HTTP status;
- the expected body and the received body (raw text when it isn't JSON).

Detailed error messages (missing key, different type…) are written to the console the app was started from, not in the interface.

What makes a test OK, WARNING or ERROR is described in [[Comparison rules|Comparison-Rules]].
