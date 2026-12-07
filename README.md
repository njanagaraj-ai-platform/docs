# handbook

The AI Platform Lab handbook is where to start if you are new to AI Platform Lab, a small AI platform built as code. It
explains what the platform does, how its parts fit together and how to run it.

## Read the handbook

- [Read it online](https://njanagaraj-ai-platform.github.io/handbook/), with search and links between pages.
- [Download the PDF](https://github.com/njanagaraj-ai-platform/handbook/releases/latest/download/ai_platform_lab_handbook.pdf),
  to read offline or print. This link always serves the PDF from the newest release.

Or go straight to the page you need:

| If you want to | Read |
|---|---|
| Know what the platform is, and which repo holds each part | [What AI Platform Lab is](src/what-it-is.md) |
| See who uses it, what runs inside it, and where it runs | [Architecture](src/architecture.md) |

## Change the handbook

The handbook holds no code. It describes the code in `infra`, `training` and `model-service`. When a change in one of
those repos changes how the platform works, update the matching page here.

- Each page is a MyST Markdown file in `src/`. The `toc` list in `myst.yml` sets their order.
- Draw diagrams as Mermaid code blocks in the page, using the
  [flowchart syntax](https://mermaid.js.org/syntax/flowchart.html). GitHub and the site draw them as they are. For the
  PDF, CI turns each one into an image.

Then open a pull request. CI builds the site and the PDF, so a broken page shows up before the merge. When the pull
request merges, the site updates a few minutes later.

## Preview a change on your Mac

You need Node.js 22 or later. From the root of this repo, run:

```bash
npx mystmd@1.15.0 start
```

MyST serves the site at http://localhost:3000 and rebuilds a page each time you save it. Press Ctrl+C to stop it.

The PDF build needs LaTeX and Chrome, so let CI build it. Each pull request's `pdf` check keeps the PDF as an artifact
called `handbook-pdf`. Open the check's run page on GitHub to download it.

## Publish a new PDF

Publish a release, and the `pdf` workflow attaches the PDF to it:

```bash
gh release create v0.2.0 --generate-notes
```

You can also do it on GitHub: open Releases, click "Draft a new release", pick a new tag and click "Publish release".
