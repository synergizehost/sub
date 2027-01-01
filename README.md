# Sub by Synergize

Host your HTML page on one of seven domains. Apply through a GitHub pull request.

[Sub](https://sub.synergize.co/) · [Synergize](https://se.synergize.co/)

## General websites

| `domain` value | Address with `subdomain` set to `example` |
| --- | --- |
| `click.gt.tc` | `example.click.gt.tc` |
| `sub.nfy.fyi` | `example.sub.nfy.fyi` |
| `io.nfy.fyi` | `example.io.nfy.fyi` |
| `itsmy.nichesite.org` | `example.itsmy.nichesite.org` |

## Minecraft SMP websites

Use these domains for your Minecraft community?s HTML page.

| `domain` value | Example website |
| --- | --- |
| `smp.rf.gd` | `example.smp.rf.gd` |
| `smp.nfy.fyi` | `example.smp.nfy.fyi` |
| `smp.gt.tc` | `example.smp.gt.tc` |

## Apply

1. [Fork the repository](https://github.com/synergizehost/sub/fork).
2. In your fork, open the `domain/` directory and create a new JSON file. Use [domain/ct.json](https://github.com/synergizehost/sub/blob/main/domain/ct.json) as your template. Leave the original file unchanged.
3. Replace the example values with your site name, requested subdomain, domain and HTML filename.
4. Upload your HTML file to the same branch. Make sure its filename matches the `file` value exactly.
5. Open a pull request with both files and check back for feedback.

## JSON template

```json
{
  "name": "example",
  "subdomain": "example",
  "domain": "click.gt.tc",
  "file": "index.html"
}
```

| Field | Value |
| --- | --- |
| `name` | Your site's name |
| `subdomain` | Enter just the first part of your address, such as `example`. |
| `domain` | Copy one domain from either table above without a leading dot. |
| `file` | The name of the HTML file you upload |

This repository is public. Keep passwords, API keys and private information out of both files.