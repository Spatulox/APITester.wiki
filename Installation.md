# Installation

Packages are published on the [Releases](https://github.com/Spatulox/APITester/releases) page, for amd64 and arm64. Take the latest version.

## Ubuntu / Debian

Download `apitester_<version>+ubuntu<release>_<arch>.deb` for **your Ubuntu release**, then:

```bash
sudo apt install ./apitester_*.deb
```

`apt` also installs WebKitGTK, which the app needs to display its interface.

## Fedora / RHEL / openSUSE

Install the `.rpm` for your architecture:

```bash
sudo dnf install ./apitester-*.rpm
```

## Other Linux

Take the `.tar.gz`, extract it and run the binary. **WebKitGTK 4.1** must be installed (`libwebkit2gtk-4.1`, depending on the distribution).

## Windows

- `APITester-<version>-windows-x64-setup.exe`: installer.
- the `.zip`: portable version, nothing to install.

On first launch, if the **WebView2** runtime is missing, the app offers to download it.

## macOS

No package is published. You can build it yourself with `wails build` (see [[Development]]), but the 📂 button (open the config folder) does not work on macOS.

## Where are the configs stored?

All configs live in the user's config folder, **not** next to the executable:

| System | Folder |
|---|---|
| Linux | `~/.config/ApiTester/` |
| Windows | `%AppData%\ApiTester\` |
| macOS | `~/Library/Application Support/ApiTester/` |

The folder is created on first launch. The 📂 button at the bottom of the explorer opens it in the file manager. See [[Getting started|Getting-Started]] for how groups are organized.

To back up or share configs, just copy these JSON files. Be careful: they contain the secrets of the [[authentication profiles|Authentication-Profiles]] in plain text.
