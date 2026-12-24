# v4xx OTA feeds

Static LineageOS 14.1 Updater feeds for GitHub Pages.

The ROM checks:

```text
https://amdev01.github.io/v4xx-releases/api/v1/{device}/{type}.json
```

`{device}` is `v400`, `v410`, `v480`, or `v490`. `{type}` is `unofficial`.

Each JSON file currently has an empty `response` list. Fill in a build
object when the next signed zip is published:

```json
{
  "response": [
    {
      "datetime": 0,
      "filename": "lineage-14.1-YYYYMMDD-UNOFFICIAL-v400.zip",
      "id": "sha256-or-unique-id",
      "romtype": "UNOFFICIAL",
      "size": 0,
      "url": "",
      "version": "14.1"
    }
  ]
}
```

`url` should be the GitHub Release download link for that zip.
`datetime` must be newer than the installed `ro.build.date.utc`.
