# Development

APITester is written in **Go** with [Wails v2](https://wails.io); the interface is framework-free JavaScript, built with Vite.

## Requirements

- Go (see `go.mod`) and Node.js / npm
- the Wails CLI: `go install github.com/wailsapp/wails/v2/cmd/wails@latest`
- Linux: `libgtk-3-dev` and `libwebkit2gtk-4.1-dev`

## Commands

| Command | Effect |
|---|---|
| `wails dev` | Run with hot reload. A dev server is also served at http://localhost:34115, where Go methods can be called from the devtools. |
| `wails build` | Production build in `build/bin/`. On recent Linux: `wails build -tags webkit2_41`. |
| `go build ./...` / `go vet ./...` | Backend-only check. `main.go` embeds `frontend/dist`: run `cd frontend && npm run build` first. |

There are no automated tests or lint config yet.

`frontend/wailsjs/` (the generated JS bindings for Go methods) is gitignored. Wails regenerates it on every `wails dev` / `wails build`, or with `wails generate module`. Regenerate it after adding or changing an exported method on `App`.

## Architecture

```
main.go, app.go, popups.go   Wails entry point and methods exposed to JS
src/
  struct/       Config → Endpoint → Test schema, RequestResult, error enums
  request/      HTTP client and authentication (profiles)
  checkConfig/  execution and comparison engine
  import/       Postman / Insomnia → Config conversion
  json/         reading / writing configs, paths, groups
  log/          colored console logs
frontend/src/
  main.js
  JS/explorer/  config tree (state, tree, actions, menu, inline-edit, dnd)
  JS/config/    editor, auth profiles, saving, running
  JS/print-test-result.js   result tabs
  JS/enum.js    mirror of the Go enums
```

### Go ↔ JS bridge

Every exported method on `*App` (`app.go`, `popups.go`) becomes a JS function importable from `wailsjs/go/main/App`. Packages under `src/` are not exposed directly: to add a feature, add a method on `App`.

Main methods:

| Method | Role |
|---|---|
| `ListConfigTree` | Groups and files (`[]{name, files}`), empty groups included, `root` last. |
| `CreateConfig`, `SaveConfig`, `RenameConfig`, `MoveConfig`, `DeleteConfig` | File management, by `(group, file)`. `SaveConfig` only overwrites an existing file. |
| `CreateGroup`, `RenameGroup`, `DeleteGroup` | Group management. |
| `PrintJsonFile` | Reads a config (relative path `group/file`). |
| `CheckSoloConfig`, `CheckGroupConfig` | Runs a config or a group (`group/`, `root/`). |
| `CheckEndpoint` | Runs a `Config` passed by the frontend, without reading or writing any file. |
| `TestAuthProfile` | Authenticates a profile and returns a masked preview. |
| `ParseExtractionJsonToGoFunction` | Postman import, then Insomnia. |

Every path is resolved inside the config folder; names containing `/`, `\` or `..` are rejected.

### Engine (`src/checkConfig`)

`CheckFolderConfig` → `CheckConfig` (reads the file, runs it, rewrites it only if changed) → `ExecuteConfig` → `checkEndpoint` per test. Both levels use goroutines limited by a semaphore (`maxConcurrentChecks = 2`). `ExecuteConfig` creates one `*Api` per profile, shared across goroutines.

The rules are described in [[Comparison rules|Comparison-Rules]].

### Conventions

- Packages under `src/` are dot-imported (`. "ApiTester/src/..."`): identifiers are used without a prefix.
- `JS/enum.js` mirrors `ResultError` / `ResultWarning` by numeric value: **change both sides together**.
- The `globalAskedToFillExpectedOutPut` and `isAlreadyAskedToFillExpectedOutput` flags are the strings `"true"` / `"false"`.
- Comments and messages mix French and English.

## Releasing

1. Add a `## [vX.Y.Z_beta] - YYYY-MM-DD` section to `CHANGELOG.md`.
2. Push a tag `vX.Y.Z_beta`, `vX.Y.Z_rc`, `vX.Y.Z_release` or `vX.Y.Z`.

The `.github/workflows/release.yml` workflow ([release-kit](https://github.com/Spatulox/release-kit)) sets the tag's version in `packaging.toml`, builds with [PackagingOnLinux](https://github.com/Spatulox/PackagingOnLinux) the `.deb`s (per Ubuntu release), `.rpm`, `.tar.gz` (amd64 and arm64), the Windows installer and zip, then creates the GitHub release with the matching CHANGELOG section.

Locally: `packagingonlinux build [-f deb,tarball,zip,nsis] [-o dist]`.
