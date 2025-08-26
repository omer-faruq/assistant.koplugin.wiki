### Script Installation

1. Download the [Install script](https://gist.github.com/boypt/3a9ec68832f27df6d0d0efb913071595/raw/4f84ea698a2ee13de01e9d4d1bd7c80a1bf275ac/assi.sh) and save as `assi` (without extension, shorter name easier to type).
2. Put `assi` to the koreader installation directory.
3. Put your modified `configuration.lua` there too (skip if installed before).
3. Open KOReader, `Main Menu` -> Tools -> `More Tools` -> `Terminal emulator` -> `Open terminal session`
4. Type in the screen keyboard: `sh assi` , press enter ⮠.
5. Exit and restart KOReader: `X` -> `Quit` -> TopLeft Button -> Exit -> `Restart KOReader`

In **step 4**, `sh assi` pulls the latest code from github main branch.
If you want to install a stable release, type:

```sh
sh assi v1.07
```

### Manual Installation

1. Download a [stable release](https://www.github.com/omer-faruq/assistant.koplugin/releases) from GitHub.
Or the latest development version by click `Code`->`Download ZIP` (or clone the repo if you know what that means.)
2. Extract to a `assistant.koplugin` folder under your KOReader `plugins` directory:
      -   **Kobo:** `.adds/koreader/plugins/`
      -   **Kindle:** `koreader/plugins/`
      -   **PocketBook:** `applications/koreader/plugins/`
      -   **Android:** `koreader/plugins/`
      -   **Mac:** `~/Library/Application Support/koreader/plugins/`
3. Create/modify `configuration.lua` as needed.