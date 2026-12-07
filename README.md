# handbook

This repo holds the handbook for AI Platform Lab, a small AI platform built as code.

## Read it

- [Online](https://njanagaraj-ai-platform.github.io/handbook/)
- [PDF](https://github.com/njanagaraj-ai-platform/handbook/releases/latest/download/ai_platform_lab_handbook.pdf)

## Change it

Each page is a Markdown file in `src/`, and `myst.yml` sets their order. Draw diagrams as Mermaid code blocks.

Preview your change at http://localhost:3000, then open a pull request. The preview needs Node.js 22 or later.

```bash
npx mystmd@1.15.0 start
```

## Publish a new PDF

Create a release. CI attaches the PDF to it.

```bash
gh release create v0.2.0 --generate-notes
```
