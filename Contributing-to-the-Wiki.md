# Contributing to the Wiki

This wiki is a guide for Curator users, and improvements are welcome. It has its own Git repository and history, separate from the Curator source code. Wiki edits do not change the application repository, and application changes do not rewrite the wiki.

## Editing the Wiki

If your account can edit wikis in this repository, the web editor is the easiest path:

1. Open the wiki tab of the [Curator repository](https://github.com/ModifAmorphic/darktide-modificus-curator/wiki).
2. Open the page you want to change and press **Edit** (or create a **New Page**).
3. Write your change and save. The wiki renders its default branch (`master`) immediately.

There is no pull-request step for the wiki. Saving writes directly to the wiki repository. Discuss a substantial rewrite or new page in an [issue](https://github.com/ModifAmorphic/darktide-modificus-curator/issues) first. You can also open an issue when editing is unavailable or you are unsure how to correct a page.

## Editing Locally (Maintainers)

The wiki is an ordinary Git clone:

```sh
git clone https://github.com/ModifAmorphic/darktide-modificus-curator.wiki.git
```

Edit the Markdown files, commit, and push to `master`. Each page is one file: `Home.md` is the landing page, and `_Sidebar.md` and `_Footer.md` shape navigation. Only the default branch is rendered.

## Writing Conventions

- Write for end users: task-oriented, plain language, no source-code jargon.
- Use exact UI labels (in bold) where they help a reader find a control.
- One `#` heading per page, matching the page title.
- Link wiki pages with their full URLs, for example `https://github.com/ModifAmorphic/darktide-modificus-curator/wiki/Updates`; use absolute HTTPS links for anything external.
- Put shell commands in fenced code blocks, and place an explicit warning next to destructive commands.
- Document current behavior only, verified against the app. When behavior changes, update the affected page rather than appending changelogs.
