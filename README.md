# Amir Hosein Asaadi

Personal website and technical blog on AI engineering, information retrieval and computational neuroscience.

[Website](https://amirasaadi.github.io/) · [Blog](https://amirasaadi.github.io/blog/) · [Projects](https://amirasaadi.github.io/projects/) · [Research](https://amirasaadi.github.io/research/)

## Tech stack

[Hugo](https://gohugo.io/) 0.173.1 builds the site from Markdown using the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme. GitHub Actions deploys it to GitHub Pages.

## Local development

Install Git and Hugo, then run these commands from the repository root.

```sh
git submodule update --init --recursive
hugo server -D
```

Open [localhost:1313](http://localhost:1313/). Omit `-D` to hide drafts.

## Write and preview an article

```sh
hugo new content blog/my-post/index.md
```

Edit the generated Markdown file and keep images beside it. Set the title, date, description and tags. Enable `math: true` for inline `\(…\)` and display `$$…$$` equations.

Preview at `/blog/my-post/`. Set `draft: false` when ready to publish. Drafts are excluded from production, but committed source files are public.

## Production check

Build into a fresh directory to keep preview files out of the output.

```sh
out=$(mktemp -d) &&
  hugo --environment production --minify --noBuildLock --destination "$out" &&
  printf 'Build output in %s\n' "$out"
```

## Deployment

The [Pages workflow](.github/workflows/pages.yml) builds and checks pull requests targeting `main`. Pushes to `main` trigger deployment. Only the generated site is published.

## Project structure

| Path | Purpose |
| --- | --- |
| `hugo.yaml` | Site settings, navigation and file mounts |
| `content/` | Pages and blog posts |
| `archetypes/` | Templates for new content |
| `layouts/` | Hugo templates and PaperMod overrides |
| `assets/`, `static/` | Stylesheets and static files |
| `themes/PaperMod/` | Theme pinned as a Git submodule |
