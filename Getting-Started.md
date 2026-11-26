# Getting started

## The interface

The window has two parts:

- on the left, the **explorer** ("Configs"): the list of groups and config files;
- on the right, the **workspace** with two tabs: **Editor** (the open config) and **Results** (the results of the last run).

## Groups and configs

A config is a `.json` file. A **group** is a folder holding several configs (for example one per API, or one per environment). There is only one level of groups: no sub-groups.

Files that are not in any group are listed under **Sans groupe** ("no group").

Files are stored in the config folder (see [[Installation]]). The explorer re-reads that folder every 3 seconds: a file copied or edited by hand shows up on its own.

### Buttons at the bottom of the explorer

| Button | Action |
|---|---|
| **+ Config** | Creates an empty config in the current group. If the name is taken, ` (1)`, ` (2)`… is appended. |
| **+ Group** | Creates an empty group. |
| **Import** | Imports a Postman or Insomnia export (see [[Postman and Insomnia import|Postman-and-Insomnia-Import]]). |
| 📂 | Opens the config folder in the file manager. |

The **Filter…** field at the top filters the list by name.

### Actions on files and groups

- **Double-click** or **F2**: rename in place (Enter confirms, Escape cancels). The `.json` extension is added if needed.
- **Drag and drop** a file onto a group (or onto "Sans groupe"): move it.
- **Right-click** a file: Open, ▶ Run, Rename, Move to, Delete.
- **Right-click** a group: ▶ Run group, + New config here, Rename, Delete group.

Deleting a group also deletes all its configs. "Sans groupe" can be neither renamed nor deleted.

In the editor the file name is read-only: renaming and moving only happen from the explorer.

## The editor

Clicking a config opens it in the **Editor** tab. It contains:

1. **Basic URL**: the API base URL (`https://api.example.com`). Endpoint paths are appended to it as is.
2. **Authentication profiles**: one tab per profile, `★` marks the default profile. The **+** button adds a profile, **Test connection** checks that it can authenticate. See [[Authentication profiles|Authentication-Profiles]].
3. **Endpoints**: each endpoint has a path and a list of tests (method, `Input`, `Expected Output`, `Expected HTTP State`, `Auth profile`).

Buttons:

- **Add an Endpoint** adds an endpoint; **Add a method** inside an endpoint adds a test.
- 🗑️ deletes an endpoint or a test (after confirmation).
- **Save** or **Ctrl+S** saves. A `●` next to the name means there are unsaved changes.
- The ▶ buttons are described in [[Running tests and results|Running-Tests-and-Results]].

The `Input` and `Expected Output` fields take JSON. Invalid JSON is saved as `{}`, except the `_@empty` marker (a response with no body, see [[Comparison rules|Comparison-Rules]]), which is kept as is.

## A first config, step by step

1. **+ Group**, name it `my-api`.
2. Right-click `my-api` → **+ New config here**, name it `users.json`.
3. In the editor, fill in the **Basic URL**.
4. In **Authentication profiles**, create for example `admin` (type `bearer`) and `anon` (type `noauth`). Click **Test connection** on `admin`.
5. **Add an Endpoint**, path `/users`. Add a `GET` test with `Expected HTTP State` = `200`, and a second `GET` with the `anon` profile and `401`.
6. **Ctrl+S**, then the first ▶ in the Endpoints title.
7. On the first run, the app offers to **automatically fill the empty `expectedOutput`s** with the responses it receives. See [[Running tests and results|Running-Tests-and-Results]].
8. The **Results** tab opens with the OK / WARNING / ERROR counters.

You can also write the file by hand in a text editor: see [[Config format|Config-Format]].
