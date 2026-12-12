# TOOL_README template

Every SCR tool repository uses this README structure. Replace `<...>`, delete the
sections that do not apply, and keep the remaining wording as it is.

```markdown
# SCR_<repo>

<One sentence: what the tool does, in plain words.>

## What it does

<Three to six lines. What the tool looks at, what it changes, what it never
touches. Mention preview and undo if the tool moves or renames anything.>

## Install

Scrinium ships no tools of its own, every tool arrives as a `.tool` package:

1. Download `<tool>.tool` from the [latest release](../../releases/latest).
2. Open Scrinium, go to Settings, Tools, add tool, and pick the file.
3. The tool appears in the tool list. Open it to see its settings.

## Layout

```
<tool>/                  the tool itself, packable as a .tool file
  tool.json              manifest: id, name, version
  __init__.py            tool contract: NAME, check(), start()
  <subpackages>/         the actual logic
```

The tool runs **inside Scrinium**. It uses the host for settings and paths, so
it is not a standalone program.

## Requirements

* Scrinium, any version that knows the `.tool` package format
* Python 3.11 or newer

<Only if true: No network access, no external packages.>
<Only if true: Name the folders and file types the tool reads.>

## Development

Work from a Scrinium checkout and pack the tool whenever you want to test it:

```python
from scrinium import package
package.pack("<tool>", "<tool>.tool", version="1.0.0")
```

Then add the resulting file in Scrinium under Settings, Tools.

## License

GNU Affero General Public License v3.0 (AGPL-3.0), see [LICENSE](LICENSE).
Copyright (c) 2026 Justin Case.
```

## Rules

* English only, no German identifiers in text, code samples or file paths.
* Umlauts stay as ä, ö, ü, ß, never ä -> ae.
* No feature that does not exist yet. If a tool is not usable, say so instead
  of describing how it will work.
* Same headings, same order, same License block in every tool repository.
