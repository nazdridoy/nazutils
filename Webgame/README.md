# Webgame

`webgame` is a lightweight local HTTP server for playing HTML, JavaScript, and WebAssembly games from any folder, automatically opening them on a `<folder-name>.localhost` origin with live access logs and clean shutdown on exit or window close.

## Features

- **Isolated Local Origins (`*.localhost`)**: Per RFC 6761, modern browsers and local resolvers resolve `*.localhost` subdomains to `127.0.0.1` without `/etc/hosts` edits — serving `hollow_knight_fan/` opens `http://hollow-knight-fan.localhost:8000/index.html` with its own isolated storage and origin.
- **Auto Port Selection**: Starts at port `8000` (or `--port`) and automatically increments if the port is already in use.
- **WebAssembly & Game Engine Ready**: Serves `.wasm` as `application/wasm` and `.data`, `.pck`, and `.mem` as `application/octet-stream`, with optional `--sab` (`COOP`/`COEP`) headers for `SharedArrayBuffer` / multi-threaded WASM builds.
- **Live Colorized Access Logs**: Color-codes HTTP status codes in TTY output and supports optional `--log-file` logging.
- **Graceful Shutdown**: Handles `SIGINT`, `SIGTERM`, and `SIGHUP` cleanly without leaving sockets hanging.

---

## Installation & Setup

Ensure you have Python 3.8+ installed. No external packages are required (standard library only).

1. Make the script executable:
   ```bash
   chmod +x webgame
   ```

2. Run it directly or symlink it into your local `PATH` (such as `~/.local/bin` or `/usr/local/bin`):
   ```bash
   ln -s "$(pwd)/webgame" ~/.local/bin/webgame
   ```

---

## Usage

```bash
./webgame [directory] [options]
```

### Options

| Flag | Long Option | Description | Default |
| :--- | :--- | :--- | :--- |
| | `directory` | Target game directory to serve | `.` |
| `-p` | `--port` | Preferred starting port (auto-increments if busy) | `8000` |
| | `--entry` | Entry HTML file appended to the launch URL | `index.html` |
| | `--bind` | Interface address to bind (`0.0.0.0` for LAN access) | `127.0.0.1` |
| | `--no-open` | Do not automatically launch the browser | `False` |
| | `--no-cache` | Send `Cache-Control: no-store` (caching is enabled by default) | `False` |
| | `--sab` | Add `COOP`/`COEP` headers for `SharedArrayBuffer` / threaded WASM | `False` |
| | `--cors` | Add permissive CORS header (`Access-Control-Allow-Origin: *`) | `False` |
| `-i` | `--case-insensitive` | Resolve request paths case-insensitively | `False` |
| | `--no-color` | Disable ANSI colors in server logs | `False` |
| | `--log-file` | Also append access logs to a file | `None` |
| | `--version` | Show program version and exit | - |
| `-h` | `--help` | Show usage help and exit | - |

---

## Examples

```bash
# Serve current directory and open in browser
./webgame

# Serve a specific game folder on a custom port and entry file
./webgame ~/games/rpg -p 9000 --entry play.html

# Multi-threaded WebAssembly / Godot / Unity Web builds (SharedArrayBuffer)
./webgame --sab

# Disable browser caching while actively editing files
./webgame --no-cache

# Serve a Windows-authored game with mismatched filename casing
./webgame -i

# Log requests to a file without opening a browser
./webgame --no-open --log-file /tmp/webgame.log
```

> [!NOTE]
> Browser caching is enabled by default for faster level loads and smoother frame pacing; pass `--no-cache` when actively tweaking local files.
