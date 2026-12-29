# Mdweb

`mdweb` serves a local Markdown file or directory of Markdown files as a clean, readable web book on `<name>.localhost` and automatically opens it in your browser. It is the companion reader for [`epub2md`](../Epub2md) output and requires no external packages.

## Features

- **Single File or Directory Mode**: Serve one `.md` file with a heading-based sidebar, or serve a folder of Markdown files with a chapter sidebar, previous/next pagination, and keyboard navigation (`ArrowLeft` / `ArrowRight`).
- **Auto Book Title & Index Detection**: Prefers `README.md` or `INDEX.md` as the landing page and detects book titles from YAML frontmatter (`book` key).
- **Reader Themes & Font Controls**: Built-in `dark`, `sepia`, and `light` themes plus `A-` / `A+` font-size controls persisted in `localStorage`.
- **Clean Markdown Rendering**: Renders headings with GitHub-style anchor slugs, YAML frontmatter metadata, fenced code blocks, blockquotes, nested lists, pipe tables, horizontal rules, inline code, links, and images with `<figure>` captions.
- **Isolated Local Origins (`*.localhost`)**: Serves on `<name>.localhost:<port>` with automatic port selection starting at `8080`.
- **Live Colorized Access Logs & Safe Shutdown**: Color-codes HTTP status codes in TTY output, supports `--log-file`, prevents path traversal outside the target directory, and shuts down cleanly on `SIGINT`, `SIGTERM`, and `SIGHUP`.

---

## Installation & Setup

Ensure you have Python 3.8+ installed. No external packages are required (standard library only).

1. Make the script executable:
   ```bash
   chmod +x mdweb
   ```

2. Run it directly or symlink it into your local `PATH` (such as `~/.local/bin` or `/usr/local/bin`):
   ```bash
   ln -s "$(pwd)/mdweb" ~/.local/bin/mdweb
   ```

---

## Usage

```bash
./mdweb [target] [options]
```

### Options

| Flag | Long Option | Description | Default |
| :--- | :--- | :--- | :--- |
| | `target` | Markdown file or directory to serve | `.` |
| `-p` | `--port` | Preferred starting port (auto-increments if busy) | `8080` |
| | `--bind` | Interface address to bind (`0.0.0.0` for LAN access) | `127.0.0.1` |
| | `--title` | Custom site title shown in the top bar and sidebar | Auto-detected |
| | `--no-open` | Do not automatically launch the browser | `False` |
| | `--no-cache` | Disable browser caching while editing Markdown or images | `False` |
| | `--no-color` | Disable ANSI colors in server logs | `False` |
| | `--log-file` | Also append access logs to a file | `None` |
| | `--version` | Show program version and exit | - |
| `-h` | `--help` | Show usage help and exit | - |

---

## Examples

```bash
# Serve the current directory and open in browser
./mdweb

# Serve a directory of chapters
./mdweb markdown

# Serve a single Markdown file
./mdweb markdown/04-chapter-1-the-pitch.md

# Custom port without opening a browser
./mdweb markdown -p 8080 --no-open

# Custom title with browser caching disabled while editing
./mdweb markdown --title "My Book" --no-cache
```
