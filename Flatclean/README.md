# Flatclean

`flatclean` is an interactive terminal utility for removing orphaned Flatpak data directories from `~/.var/app/`. When a Flatpak application is uninstalled, its user data directory is not automatically removed. `flatclean` scans for these leftovers, presents them in an `fzf` multi-select menu with disk-usage previews, and permanently removes the ones you choose after a confirmation prompt.

## Features

- Scans `~/.var/app/` and identifies directories with no matching installed Flatpak
- Interactive `fzf` multi-select: pick any combination of entries to remove
- Preview pane shows disk usage (`du -sh`) and top-level contents for each entry
- Prints cumulative freed-space summary after cleanup
- `--dry-run` mode lists all orphans with sizes and exits without deleting anything
- Coloured output with per-entry success/failure reporting

## Requirements

| Dependency | Package   | Purpose                                         |
| :--------- | :-------- | :---------------------------------------------- |
| `flatpak`  | `flatpak` | Check whether an app ID is still installed      |
| `fzf`      | `fzf`     | Interactive multi-select menu with preview pane |

## Usage

```bash
flatclean [options]
```

### Options

| Flag              | Description                                              |
| :---------------- | :------------------------------------------------------- |
| `-n, --dry-run`   | List orphaned directories and sizes without deleting     |
| `-V, --version`   | Print version and exit                                   |
| `-h, --help`      | Show help message and exit                               |

### Examples

```bash
# Interactive cleanup: scan, select, confirm, delete
./flatclean

# Preview orphans without touching anything
./flatclean --dry-run
```

> [!NOTE]
> `flatclean` only removes **user data** directories under `~/.var/app/`. It does not uninstall Flatpak runtimes, extensions, or anything system-wide.

> [!CAUTION]
> Removal is **permanent**. Deleted directories are not sent to Trash. Review your selection in the fzf preview pane before confirming.

## Getting Started

```bash
chmod +x flatclean

# Optional: symlink to PATH
ln -s "$(pwd)/flatclean" ~/.local/bin/flatclean
```
