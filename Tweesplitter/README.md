# Tweesplitter

`tweesplitter` is a Python CLI utility that splits monolithic Twine Twee files into clean, organized, and modular project directory structures. It also automatically generates a `.twee-config.yml` file documenting custom macros and widgets for Twee 3 Language Tools.

## Features

- **Modular Organization**: Automatically classifies and separates passages into dedicated folders:
  - `StoryScripts/`: User JavaScript passages (`[script]`), automatically unpacking bundled scripts with zero-padded ordering.
  - `StyleSheet/`: User CSS passages (`[stylesheet]`), automatically unpacking bundled stylesheets with zero-padded ordering.
  - `Widgets/`: Widget passages (`[widget]`).
  - `SpecialPassages/`: Built-in Twine special passages (such as `StoryInit`, `StoryCaption`, `PassageHeader`, `PassageFooter`).
  - `StoryData/`: Metadata passages (`StoryData`, `StoryTitle`).
  - `Passages/`: All standard story passage files.
- **Dependency Ordering**: Preserves the original compilation sequence of bundled JavaScript and CSS files by assigning zero-padded numeric prefixes.
- **Twee 3 Language Configuration**: Generates `.twee-config.yml` with detected story format, macro names, container states, and child or parent macro relationships.
- **Optional Beautification**: Formats minified passages, CSS rules, and JavaScript via `--beautify` (using `clang-format` if available).
- **Standalone Config Generation**: Run with `--config-only` to scan an existing directory and regenerate `.twee-config.yml` without altering any passage files.

---

## Installation & Setup

Ensure you have Python 3.8+ installed. No external packages are required (standard library only).

1. Make the script executable:
   ```bash
   chmod +x tweesplitter
   ```

2. Run it directly or place it in your local `PATH` (such as `~/.local/bin` or `/usr/local/bin`):
   ```bash
   ln -s "$(pwd)/tweesplitter" ~/.local/bin/tweesplitter
   ```

---

## Usage

```bash
./tweesplitter [input_file] [output_dir] [options]
```

### Options

| Flag | Long Option | Description | Required | Default |
| :--- | :--- | :--- | :---: | :--- |
| | `input_file` | Path to the monolithic `.twee` file (or target folder if using `--config-only`). | No | - |
| | `output_dir` | Directory to write the split project structure. | No | Stem of `input_file` |
| `-b` | `--beautify` | Format minified single-line passages, HTML, CSS, and JS. | No | `False` |
| | `--config-only` | Only generate or regenerate `.twee-config.yml` from an existing output directory. | No | `False` |
| | `--version` | Show program version and exit. | No | - |
| `-h` | `--help` | Show usage help and exit. | No | - |

---

## Examples

### 1. Basic Split

Split `my_story.twee` into a modular folder named `my_story/`:
```bash
./tweesplitter my_story.twee
```

### 2. Custom Output Directory

Split into an explicit destination folder:
```bash
./tweesplitter my_story.twee src/
```

### 3. Split with Code Beautification

Split and format minified passages, HTML blocks, CSS, and JavaScript:
```bash
./tweesplitter my_story.twee src/ --beautify
```

### 4. Regenerate Config Only

Regenerate `.twee-config.yml` from an already split project folder without touching any passage files:
```bash
./tweesplitter --config-only src/
```

---

## Output Structure

When splitting a project, `tweesplitter` creates the following directory layout:

```text
my_project/
├── .twee-config.yml
├── Passages/
│   ├── Start.twee
│   └── Room.twee
├── SpecialPassages/
│   ├── StoryCaption.twee
│   └── StoryInit.twee
├── StoryData/
│   ├── StoryData.twee
│   └── StoryTitle.twee
├── StoryScripts/
│   ├── 001_setup.js
│   └── 002_inventory.js
├── StyleSheet/
│   └── 001_styles.css
└── Widgets/
    └── InventoryWidgets.twee
```

