# SCR_index

The index repository for Scrinium - create a PR to publish your own tool!

Scrinium reads `catalog.json` from this repository when the user opens the
tool catalogue. Every entry names the repository the tool lives in, and
Scrinium downloads the `.tool` package from that repository's latest release.

## catalog.json

```json
{
  "schema": 1,
  "tools": [
    {
      "id": "downloadsorter",
      "name": "Your Tool",
      "version": "1.0.0",
      "description": "Short sentence shown in the catalogue.",
      "author": "Justin Case",
      "repo": "JustinCaseCoding/SCR_downloads",
      "asset": "downloadsorter.tool"
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `id` | Must equal the `id` in the package's `tool.json`, `[a-z0-9_-]` only |
| `name` | Display name |
| `version` | Version of the published package |
| `description` | One sentence, shown under the name |
| `author` | Your name or handle |
| `repo` | `owner/name` of the repository that hosts the tool - the download source |
| `asset` | File name of the `.tool` asset in that repository's latest release |

Entries without `repo` or `asset` are ignored by Scrinium.

## Publishing a tool

1. Put the tool source in your own public repository: a folder with
   `__init__.py`, plus a `tool.json` holding `id`, `name` and `version`.
2. Pack the folder into `<id>.tool` (a zip with `tool.json` and `__init__.py`
   at the top level, 8 MB limit).
3. Create a release in your repository and attach the `.tool` file as an asset.
4. Open a pull request against this repository that adds one entry to
   `tools` in `catalog.json`.

Scrinium checks the manifest of every download before installing anything;
packages are never executed during the install.

## Scrinium docs

View my repository [SCR_docs](https://github.com/JustinCaseCoding/SCR_docs) to learn how you can make your own tools!

## License

AGPL-3.0, see [LICENSE](LICENSE).
