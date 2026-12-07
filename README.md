# handbook

This repo holds the handbook for AI Platform Lab. The handbook explains what the platform is, how its parts fit together
and how to use it.

Read it at **https://njanagaraj-ai-platform.github.io/handbook/**. You can also read the pages in [`src/`](src/)
here on GitHub, which draws the diagrams too.

The handbook holds no code. It describes the code in `infra`, `training` and `model-service`. When a change in one of
those repos changes how the platform works, update the matching page here.

## Preview a change on your machine

Preview your page before you open a PR, so you see it as readers will. You need Node.js 22 or later.

From the root of this repo, run:

```bash
npx mystmd@1.15.0 start
```

MyST builds the site and serves it at http://localhost:3000. It rebuilds the page each time you save a file. Press
Ctrl+C to stop it.

## Add or change a page

Each page is a Markdown file in `src/`. The `toc` list in `myst.yml` sets which pages the site shows, in order.

To add a page:

1. Create `src/<name>.md` and start it with a `# Title` line.
2. Add `- file: src/<name>.md` to the `toc` list in `myst.yml`.
3. Preview it, then open a PR.

### Diagrams

Draw diagrams as Mermaid code blocks inside the page. GitHub and the site both draw them, and a change to a diagram
shows up in the PR diff like any other text.

````markdown
```mermaid
flowchart LR
  training["Training job"] -->|logs runs| mlflow["MLflow"]
```
````

The [Mermaid flowchart guide](https://mermaid.js.org/syntax/flowchart.html) lists the shapes and arrows you can use.

## How it is published

The [`pages` workflow](.github/workflows/pages.yml) builds the site on every PR, so a broken page fails the check.
When a PR merges to `main`, the workflow publishes the site to GitHub Pages. The new version is live a few minutes
later.
