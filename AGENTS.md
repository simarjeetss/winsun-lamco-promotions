# AGENTS.md

## Cursor Cloud specific instructions

### What this repository is
This is a **content-only repository**. It is the output store for the "WinSun Green"
content-marketing automation. It contains **no application code**: there is no package
manager, no dependencies, no build system, no automated tests, no lint config, and no
runnable services. The automation that generates this content lives **outside** this repo.

### Content layout
Marketing content is organized by brand and date:

```
content/<brand>/<YYYY-MM-DD>/
  research-notes.md   # sources + content decisions for that run
  linkedin.md
  instagram.md
  facebook.md
  x.md
```

Each dated folder is one "automation run". New runs add a new dated folder rather than
editing prior ones.

### Build / test / lint / run
There is nothing to build, test, lint, or run — these commands do not exist for this repo.
"Working on" this repo means adding or editing Markdown content files.

### Previewing content (optional, not required)
The files are plain Markdown, so any Markdown viewer works. There is no bundled preview
tool and none is required. If you want a rendered preview, use any external Markdown
renderer (e.g. `python3 -m markdown`, `pandoc`, or a browser Markdown extension) on a copy
outside the working tree — do not add preview tooling to this repo.

### Startup / update script
The startup update script is intentionally a no-op: there are no dependencies to install.
