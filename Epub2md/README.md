# Epub2md

`epub2md` converts EPUB files (EPUB 2 and EPUB 3) into a directory of per-chapter Markdown files with a linked Table of Contents merged into the title file, prev/next navigation, cross-chapter link rewriting, and optional image extraction. It can also export the entire book into a single combined Markdown file.

## Features

- **EPUB 2 and EPUB 3 Support**: Parses `META-INF/container.xml`, OPF metadata/manifest/spine, EPUB 3 `nav` documents (with an `HTMLParser` fallback for non-strict XML), and EPUB 2 NCX tables of contents.
- **Per-Chapter Export with Navigation**: Writes each spine item to its own Markdown file, merges the linked Table of Contents into the title file (or a separate index file via `--index-name`), and adds prev/next/ToC footer links.
- **Single-File Mode**: Pass `--single-file` to combine the entire EPUB into one Markdown file with internal `#anchor` links.
- **Cross-Chapter Link Rewriting**: Rewrites internal EPUB links and fragments across chapters to point to the generated Markdown files and heading slugs.
- **Optional Image Extraction**: Extracts embedded images (including SVG `<image>` covers) into an images directory and rewrites links in the Markdown output.
- **YAML Frontmatter & Heading Shifting**: Supports optional `--frontmatter` metadata blocks and `--shift-headings` to adjust heading hierarchy.

---

## Installation & Setup

Ensure you have Python 3.8+ installed. No external packages are required (standard library only).

1. Make the script executable:
   ```bash
   chmod +x epub2md
   ```

2. Run it directly or symlink it into your local `PATH` (such as `~/.local/bin` or `/usr/local/bin`):
   ```bash
   ln -s "$(pwd)/epub2md" ~/.local/bin/epub2md
   ```

---

## Usage

```bash
./epub2md INPUT [OUTPUT] [options]
```

### Options

| Flag | Long Option | Description | Default |
| :--- | :--- | :--- | :--- |
| | `INPUT` | Path to the input `.epub` file | - |
| | `OUTPUT` | Export directory (or `.md` file with `--single-file`) | `<INPUT_STEM>/` |
| `-o` | `--output-path` | Explicit export directory (or `.md` file with `--single-file`) | `None` |
| | `--single-file` | Export all chapters into a single combined Markdown file | `False` |
| | `--index-name` | Write ToC to a separate index file (e.g. `README.md`) instead of merging into the title file | `None` |
| `-i` | `--extract-images` | Extract embedded images and link them in Markdown | `False` |
| | `--images-dir` | Directory for extracted images (implies `--extract-images`) | `None` |
| | `--frontmatter` | Prepend YAML frontmatter with book/chapter metadata | `False` |
| | `--no-nav` | Omit prev/next/ToC navigation footer from chapter files | `False` |
| | `--toc-title` | Heading text for the generated ToC | `Table of Contents` |
| | `--shift-headings` | Shift chapter heading levels by `N` (e.g. `1` turns `h1` into `h2`) | `0` |
| | `--title` | Override the book title from EPUB metadata | `None` |
| | `--version` | Show program version and exit | - |
| `-h` | `--help` | Show usage help and exit | - |

---

## Examples

```bash
# Export chapters into ./book/ with the ToC inside the title file
./epub2md book.epub

# Export to notes/book/ with YAML frontmatter and extracted images
./epub2md book.epub -o notes/book --frontmatter -i

# Write the ToC to a separate README.md and omit prev/next footers
./epub2md book.epub --index-name README.md --no-nav

# Combine the entire EPUB into a single Markdown file
./epub2md book.epub --single-file -o book.md

# Shift chapter headings down one level and override the book title
./epub2md book.epub --shift-headings 1 --title "My Book"
```

---

## Companion Tool

Pair `epub2md` with [`mdweb`](../Mdweb) to read the exported Markdown chapters in a styled local web reader with a sidebar, themes, and keyboard navigation:

```bash
./epub2md book.epub -o book -i
../Mdweb/mdweb book
```
