# Sub by Synergize

Apply to host a single HTML page by opening a pull request with two files.

[Sub](https://sub.synergize.co/) · [Synergize](https://se.synergize.co/) · [Download the JSON template](https://sub.synergize.co/example.json)

## Apply on GitHub

1. [Fork this repository](https://github.com/synergizelabs/sub/fork).
2. Pick a subdomain and check the `sites/` folder and [open pull requests](https://github.com/synergizelabs/sub/pulls) for the same name.
3. In your fork, choose **Add file → Create new file**. Enter `sites/my-portfolio/site.json`, replacing `my-portfolio` with your chosen subdomain.
4. Paste the JSON below, edit the values and commit the file.
5. Open the folder you just created. Choose **Add file → Upload files**, upload your `index.html` and commit it to the same branch.
6. Select **Contribute → Open pull request**. Check that only your two files are included, then submit the request.

## Example application

```text
sites/
└── my-portfolio/
    ├── site.json
    └── index.html
```

### site.json

```json
{
  "name": "My Portfolio",
  "subdomain": "my-portfolio",
  "file": "index.html"
}
```

| Field | What to enter |
| --- | --- |
| `name` | The display name of your site. |
| `subdomain` | The folder name only, without a domain or URL. Use 1–63 lowercase letters, digits or hyphens. Start and end with a letter or digit. |
| `file` | Keep this as `index.html`. It must match your uploaded filename exactly. |

### index.html

Put your CSS and JavaScript inside the HTML file. Open it in a browser before submitting and check that images and links work without files on your computer.

**Your submission is public.** Keep passwords, API keys and private information out of both files.

## After you apply

Watch your pull request for feedback from Synergize. If a reviewer requests changes, commit them to the same branch to update your existing request. Submitting a pull request does not automatically publish your site.
