# faugus-runner

Lightweight CLI utility to run a game or an arbitrary Windows executable (such as mod converters like `divine.exe`) inside an existing [Faugus Launcher](https://github.com/Faugus/faugus-launcher) Proton/Wine prefix using `umu-run`.

It uses only Python's standard library and reads Faugus's user data files directly (`games.json`, `config.json`, `envar.json`), so it stays fast and avoids coupling to Faugus Launcher's internal GTK/UI modules.

## Requirements

- **Python 3.8+** (standard library only, no `pip install`)
- **Faugus Launcher** data files (`games.json`, `config.json`) and `umu-run` (bundled by Faugus or available in `PATH`)

## Installation

```bash
chmod +x Faugusrunner/faugus-runner

# Optional: symlink into PATH
ln -s "$(pwd)/Faugusrunner/faugus-runner" ~/.local/bin/faugus-runner
```

## Usage

```bash
./faugus-runner <gameid> [options] [-- extra_args...]
```

`faugus-runner`'s own flags (`--exe`, `--wine`, `--dry-run`, `--list`) can be placed **before or after** `<gameid>`. Use `--` before any arguments intended for the target executable (everything before `--` is strictly parsed by `faugus-runner`, so typos fail loudly; everything after `--` is forwarded verbatim).

### Options

| Option | Description |
| :--- | :--- |
| `--list` | List game IDs, titles, and prefixes from `games.json` and exit. |
| `--dry-run` | Print resolved environment variables, command, and working directory without executing. |
| `--exe PATH` | Run an arbitrary executable inside the game's prefix. Skips `game-performance`, `gamemoderun`, `mangohud`, `SPLASHICON`, and saved `game_arguments`, and keeps your current working directory. |
| `--wine` | Run directly via the resolved Proton's `wine` binary (`files/bin/wine` or `dist/bin/wine`) instead of `umu-run`. Preserves stdout/stderr for Windows CLI tools like `Divine.exe`. |
| `--version` | Show version number and exit. |
| `-h`, `--help` | Show help message and exit. |

### Examples

List configured Faugus games:
```bash
./faugus-runner --list
```

Preview the resolved environment and command for a game:
```bash
./faugus-runner bg3 --dry-run -- -continueGame
```

Preview running a Windows tool inside a game's prefix:
```bash
./faugus-runner bg3 --exe "/path/to/ConverterApp.exe" --dry-run
```

Run a Windows CLI tool (e.g. `Divine.exe`) directly via Proton's Wine binary so stdout/stderr appear in your terminal:
```bash
./faugus-runner bg3 --wine --exe /path/to/Divine.exe -- -g bg3 -a create-package -s ./mod -d ./out.pak
```

## How It Works

1. Respects `XDG_DATA_HOME` (`~/.local/share`) and `XDG_CONFIG_HOME` (`~/.config`).
2. Loads `games.json`, `config.json`, and `envar.json`.
3. Resolves `PROTONPATH`:
   - Maps `"Default"` to `config.json`'s `default-runner`.
   - Passes `umu-*` runtime names through as-is.
   - Handles `Proton-CachyOS (System)` and absolute paths.
   - Searches `~/.local/share/Steam/compatibilitytools.d`, `~/.steam/root/compatibilitytools.d`, and `/usr/share/steam/compatibilitytools.d` for `toolmanifest.vdf`.
4. In `umu-run` mode, only sets optional Faugus runtime env vars (`PROTON_BATTLEYE_RUNTIME`, `PROTON_EAC_RUNTIME`, `PROTON_VOICE_FILES`) when their directories exist. With `--wine`, skips `UMU_*` / `PROTON_*` runtime env vars and runs Proton's `wine` binary directly.
5. Prints `=== ENVIRONMENT VARIABLES ===` and `=== UMU-LAUNCHER COMMAND ===` (or `=== WINE COMMAND ===` with `--wine`), then replaces itself via `os.execvpe`.

## License

MIT — see [LICENSE](../LICENSE).
