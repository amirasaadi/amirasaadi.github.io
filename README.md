# Amir Hosein Asaadi

English personal site and technical blog built with Hugo and PaperMod. The legacy homepage remains at the repository root for the Pages cutover. Hugo publishes only the generated site.

## Local preview

Use Hugo 0.173.1. From a checkout containing the migration, initialize the theme at its recorded revision.

```sh
git submodule update --init --recursive
hugo version
hugo server -D
```

Open the local address printed by Hugo. Omit `-D` to hide drafts. The initial blog is empty. The local sample bundle at `content/blog/hello-world/` is ignored and must stay unpublished.

## Personal pages

- Edit the introduction and professional links in `hugo.yaml`. The site-local `layouts/_partials/home_info.html` keeps the legacy Home anchors. PaperMod lists recent blog posts below it.
- Edit `content/projects/_index.md` and `content/research/_index.md` for the two standalone sections. Keep employer descriptions public and high-level.
- The CV menu uses the absolute production URL to preserve filename capitalization. Test the local copy at `/Amirhosein%20Asaadi%20CV.pdf`.
- Keep the root PDF and `images/AmirHoseinAsaadi.png` available for the Hugo mounts. Icons live in `static/` and style overrides in `assets/css/extended/`.

## Write and preview an article

Run `hugo new content blog/my-post/index.md` from the repository root. The blog archetype derives the title from the slug and starts with `draft: true`. Edit the date, description and tags (for example `tags: [Hugo, Search]`). Put images beside `index.md` and reference them with `![Description](diagram.png)`. Use fenced code blocks with a language such as `python` for highlighting and the copy button.

Set `math: true` for equations. Hugo's built-in `transform.ToMath` converts TeX to MathML at build time. Readers need a MathML-capable browser. No math script, external fonts or CDN requests are required. Use these delimiters so ordinary prices remain text.

```markdown
Inline energy \(E = mc^2\).

$$
\frac{a}{b} + \sqrt{x}
$$
```

Preview with `hugo server -D`. Check the article at `/blog/my-post/` in both themes. From `/blog/`, follow Tags, Archive, Search and RSS. Search uses JavaScript and the local `/index.json` index. Serve the site over HTTP for testing. The blog feed is `/blog/index.xml` and the site feed is `/index.xml`.

After editorial approval, set `draft: false`, check the publication date is due and run the production check. Draft source is visible if committed to a public repository.

## Production check

Use an empty destination to prevent old preview files from appearing in the result. The following commands work in a macOS or Linux shell.

```sh
out=$(mktemp -d) &&
  hugo --environment production --minify --noBuildLock --destination "$out" &&
  printf 'Build output in %s\n' "$out"
```

Inspect `archives/index.html`, `search/index.html`, `index.html`, `blog/index.html`, `tags/index.html`, `index.json`, both site and blog `index.xml` feeds, and `sitemap.xml`. Check that private drafts are absent from every output.

Hugo mounts the root PDF at the [existing CV URL](https://amirasaadi.github.io/Amirhosein%20Asaadi%20CV.pdf). Update only the root file and keep its name unchanged. Verify that both SHA-256 hashes match after building.

```sh
shasum -a 256 "Amirhosein Asaadi CV.pdf" "$out/Amirhosein Asaadi CV.pdf"
```

## Maintenance

- Edit site settings in `hugo.yaml` and the blog introduction in `content/blog/_index.md`.
- Keep generated output out of source changes. Never publish a preview directory.
- See [agent instructions](AGENTS.md), [product requirements](docs/SPEC.md) and [migration tasks](docs/ROADMAP.md).

## GitHub Pages release

[Hugo Pages](.github/workflows/pages.yml) builds pull requests targeting `main`. Only a push to `main` or a manual run on `main` uploads and deploys an artifact. Merging triggers deployment. The build checks out the pinned PaperMod gitlink recursively, verifies the Hugo Linux archive checksum and builds into a fresh runner directory. Only the deploy job has Pages and OIDC write permissions. No personal token is required. Update the Hugo version and checksum together.

Before cutover, review the public contact details in the existing CV, the site copy and the staged file list. Keep the legacy HTML, both JPEG paths, the mounted PNG and PDF. Never include a preview directory, OS metadata or private drafts. Record the current live commit and ensure the PR build passes.

1. After approval, open [Settings → Pages](https://github.com/amirasaadi/amirasaadi.github.io/settings/pages). Change Build and deployment → Source from **Deploy from a branch** (`main`, `/ (root)`) to **GitHub Actions**. Keep HTTPS and the `github-pages` environment restriction to `main`. Do not add a second workflow.
2. Merge the reviewed PR using a merge commit. Record the merge SHA and watch [Hugo Pages](https://github.com/amirasaadi/amirasaadi.github.io/actions/workflows/pages.yml). To retry the current main revision after fixing settings, run `gh workflow run pages.yml --ref main`.
3. Check Home, Blog, Projects, Research, Tags, Archive, Search, both feeds, the sitemap and the PDF on the live origin. Compare the downloaded PDF checksum to the source. Expect HTTP 404 for `/blog/hello-world/` and an empty search index at launch.

### Rollback

Before merge, restore **Deploy from a branch** with `main` and `/ (root)`. After the first merge, stop any pending deployments. For an immediate rollback with the migration merge still at the tip of `main`, use a clean checkout and confirm the first parent matches the recorded legacy commit. The reviewed baseline was `517b9c8609ddc51e86fefc101ea0d29579312969`. Run only with rollback approval.

```sh
git fetch origin main
git switch -c rollback/hugo-migration origin/main
git log -1 --format='%H %P'
```

After checking the parents, revert the merge and verify the restored tree before pushing.

```sh
git revert -m 1 --no-edit HEAD
git diff --exit-code 517b9c8609ddc51e86fefc101ea0d29579312969 HEAD &&
  git push origin HEAD:main
```

Restore the branch source above and verify the original homepage and CV. If the branch has advanced or the baseline changed, review a targeted revert against the actual merge instead. Never force-push.
