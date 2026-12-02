# ArchScript Diagrams for GitHub

Write your architecture as code in a README, and GitHub shows the diagram. This action
turns ` ```archscript ` blocks and `.archs` files into images (or Mermaid) on every
push and keeps them up to date. The source stays readable in the file; the diagram can
no longer go stale.

![Example](examples/diagrams/examples-readme-1.svg)

<sub>Drawn by this action from [examples/README.md](examples/README.md).</sub>

## Quick start

`.github/workflows/archscript.yml`:

```yaml
name: ArchScript diagrams
on:
  push:
    branches: [main]
    paths: ["**/*.md", "**/*.archs"]
permissions:
  contents: write
jobs:
  diagrams:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: schlummer13/archscript-action@v1
```

Then write a block in any Markdown file:

````markdown
```archscript
project Shop
element service "Orders" as orders { tech "Rust" }
element database "Orders DB" as db
relation orders -> db : SQL
```
````

After the next push the action adds the diagram right below the block and commits it.
Everything between `<!-- archscript:start -->` and `<!-- archscript:end -->` is generated:
edit the block, not the region. Readers with GitHub's dark theme get a dark diagram.

`.archs` files get a sibling image: `docs/shop.archs` → `docs/shop.archs.svg`.

## Options

| Input | Default | |
| --- | --- | --- |
| `markdown` | `**/*.md` | Markdown files to scan, globs separated by commas or new lines |
| `files` | `**/*.archs` | ArchScript files to render |
| `output-dir` | `docs/diagrams` | where images for Markdown blocks go |
| `format` | `svg` | `svg` adds an image, `mermaid` a Mermaid block GitHub draws itself |
| `theme` | `auto` | `auto` (light and dark), `light`, `dark`, `blueprint-light`, `blueprint-dark` |
| `colors` | `false` | colour elements by category |
| `direction` | `down` | or `right` |
| `check` | `false` | only check: fail when something is out of date, change nothing |
| `commit` | `true` | commit and push the updates |
| `commit-message` | `Update ArchScript diagrams` | |

Output: `changed`, the number of updated files.

## Pull requests

Pull requests from forks cannot push. Check them instead:

```yaml
on: pull_request
jobs:
  diagrams:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: schlummer13/archscript-action@v1
        with:
          check: true
```

Syntax errors show up as annotations on the right line in either mode.

## Good to know

- Commits made with the default `GITHUB_TOKEN` do not start new workflow runs, so there
  is no loop.
- Images are plain SVG files; GitHub, GitLab and every browser show them.
- The action checks syntax only. Architecture rules, reviews and visual editing are in the
  [ArchScript apps](https://archscript.dev): the Playground, the VS Code extension and the
  apps for Mac, iPad and iPhone.
- On websites and in wikis you can show live diagrams instead:
  [archscript-diagram](https://github.com/schlummer13/archscript-diagram).

Documentation: <https://archscript.dev/github/> · Language: <https://archscript.dev/docs/>

## License

[MIT](LICENSE). The bundled layout engine ELK keeps its own license, see
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
