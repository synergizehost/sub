# Sub by Synergize

Host your HTML page at **you.click.gt.tc**. Apply through a GitHub pull request.

[Sub](https://sub.synergize.co/) · [Synergize](https://se.synergize.co/)

## Apply

1. [Fork the repository](https://github.com/synergizehost/sub/fork).
2. In your fork, open the `domain/` directory and create a new JSON file. Use [domain/ct.json](https://github.com/synergizehost/sub/blob/main/domain/ct.json) as your template. Leave the original file unchanged.
3. Replace the example values with your site name, requested subdomain and HTML filename.
4. Upload your HTML file to the same branch. Make sure its filename matches the `file` value exactly.
5. Open a pull request with both files and check back for feedback.

## JSON template

```json
{
  "name": "example",
  "subdomain": "example",
  "file": "index.html"
}
```

| Field | Value |
| --- | --- |
| `name` | Your site's name |
| `subdomain` | Enter only your chosen name. For example, `example` gives you `example.click.gt.tc`. |
| `file` | The name of the HTML file you upload |

This repository is public. Keep passwords, API keys and private information out of both files.