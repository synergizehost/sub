# Sub by Synergize

Host your HTML page in a subdirectory on one of eight domains. For example, choosing `smp.rf.gd` and the folder `lifesteal` gives you `https://smp.rf.gd/lifesteal/`. Apply through a GitHub pull request.

[Sub](https://sub.synergize.co/) · [Synergize](https://se.synergize.co/)

## General websites

| `domain` value | Address with `path` set to `example` |
| --- | --- |
| `click.gt.tc` | `click.gt.tc/example/` |
| `sub.nfy.fyi` | `sub.nfy.fyi/example/` |
| `io.nfy.fyi` | `io.nfy.fyi/example/` |
| `itsmy.nichesite.org` | `itsmy.nichesite.org/example/` |
| `my-really.great-site.net` | `my-really.great-site.net/example/` |

## Minecraft SMP websites

Use these domains for your Minecraft community's HTML page.

| `domain` value | Example website |
| --- | --- |
| `smp.rf.gd` | `smp.rf.gd/example/` |
| `smp.nfy.fyi` | `smp.nfy.fyi/example/` |
| `smp.gt.tc` | `smp.gt.tc/example/` |

## Apply

1. [Fork the repository](https://github.com/synergizehost/sub/fork).
2. In your fork, open the `domain/` directory and create a new JSON file. Use [domain/ct.json](https://github.com/synergizehost/sub/blob/main/domain/ct.json) as your template. Leave the original file unchanged.
3. Replace the example values with your site name, requested folder name, domain and HTML filename.
4. Upload your HTML file to the same branch. Make sure its filename matches the `file` value exactly.
5. Open a pull request with both files and check back for feedback.

## JSON template

```json
{
  "name": "example",
  "path": "example",
  "domain": "click.gt.tc",
  "file": "index.html"
}
```

| Field | Value |
| --- | --- |
| `name` | Your site's name |
| `path` | Enter a single folder name such as `example`, without slashes. |
| `domain` | Copy one domain from either table above without a leading dot. |
| `file` | The HTML file to serve at the folder URL, usually `index.html` |

This repository is public. Keep passwords, API keys and private information out of both files.