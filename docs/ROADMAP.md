# Hugo migration roadmap

## Phase 1 — Inspection and documentation

Snapshot on 2026-12-25, before adding documentation.

- **Git** — `feat/hugo-migration`, local `main` and cached `origin/main` pointed to `517b9c8`. Only `.gitmodules` and the PaperMod gitlink were staged. The theme checkout was clean at `2ede2cdb9cdbfffdf2419a40d238bc80dd87c227`. No unstaged tracked edits. Untracked paths were `hugo.yaml`, `archetypes/`, `content/`, `.hugo_build.lock` and `public/`. No root ignore file, project README, AGENTS or docs directory existed. The theme has its own README.
- **Legacy site** — Root `index.html` includes experience, selected work, technical focus, research, education, teaching, personal interests and resume. It references `images/AmirHoseinAsaadi.png`. Root and `images/` copies of `AmirHoseinAsaadi.jpg` have identical checksums. The tracked root PDF is `Amirhosein Asaadi CV.pdf`. A root `.DS_Store` is tracked.
- **Publishing** — GitHub Pages API reported `legacy`, source `main` at `/`, status `built`. No repository workflow in the working tree or cached main tree. The live homepage title and CV href matched the legacy site. A GET of [the CV](https://amirasaadi.github.io/Amirhosein%20Asaadi%20CV.pdf) returned HTTP 200, application/pdf, byte-identical to the local file. No Hugo deployment configured in this tree.
- **Hugo** — `hugo.yaml` sets the GitHub Pages origin, en-us locale, PaperMod Home Info, automatic theme, GitHub, LinkedIn, Scholar and RSS icons, and Blog and Tags menu links. Blog is the main section. Reading time, word count, breadcrumbs, post navigation, code copy and a collapsed table of contents are enabled. Site-local `layouts/`, `assets/`, `static/`, `data/` and `i18n/` are empty.
- **Blog** — `content/blog/_index.md` and one draft bundle, `hello-world/index.md` (Personal tag, Notes category). The default archetype sets draft true. A separate `-D` build generated the post, highlighted Python markup and a JSON search entry. Existing `public/` also contains the draft. PaperMod supplies `archives.html` and `search.html`, but neither has a content page. No math setup or Hugo Projects, Research or CV page found.

### Production baseline

Ran the [isolated build](../README.md#production-check) on the working tree with Hugo v0.173.1+withdeploy (darwin/arm64). Exit 0 in 89 ms, no warnings or errors. Hugo reported 12 pages, 2 aliases, 0 static files and 0 processed images. These counts include generated outputs. Published blog posts numbered zero.

Home, Blog, Tags, Categories, site and blog RSS, empty JSON index (`[]`), sitemap, robots, 404 and CSS were generated. No sample draft title, slug or localhost reference was found. The legacy PDF and portraits were absent. Deploying this output would break the CV URL.

**NOT VERIFIED** — browser appearance, keyboard and interactive features, running development server (owner reported success), third-party links, accuracy of CV and professional claims, fresh-clone reproducibility and end-to-end Hugo deployment. Future acceptance checks below remain **NOT VERIFIED** until executed.

## Migration tasks

Each row is a separate task. Dependencies reference task IDs. A dash means no prior task. Apply [AGENTS.md](../AGENTS.md) to every task and use [SPEC](SPEC.md) test cases. Keep test content isolated.

### Phase 2 — Protect the migration inputs

| ID | Task | Depends on | Done when |
| --- | --- | --- | --- |
| A1 | **Complete (2026-12-25)** — Configure Git ignore rules. | — | Verified that Git ignores `/public/`, `/resources/_gen/` and `/.hugo_build.lock`. Config, archetype and content remain visible. Staged entries and tracked files stayed unchanged. Production build passed. |
| A2 | **Complete (2026-12-25)** — Mount the existing root CV as a single static file. | — | The PDF was the only addition to production output. The legacy link `/Amirhosein%20Asaadi%20CV.pdf` returned HTTP 200 (`application/pdf`) locally. Source, output and response matched byte-for-byte and by SHA-256. Navigation remains in C4. |
| A3 | **Complete (2026-12-25)** — Map legacy sections, fragments, external blog links and portraits to proposed destinations. | — | Each has a destination or explicit owner decision. Record approved text, images and omissions. |
| A4 | **Complete (2026-12-25)** — Validate the migration source set in a clean temporary copy. | A1, A2 | With only intended sources and pinned theme, build succeeds without existing output. Check PDF and draft exclusion. List files awaiting commit approval. |

#### A3 — Legacy destinations for owner review

Keep the original HTML and assets. These are proposed destinations for phase 4. Only the supplied name, role, company and existing CV are confirmed here. No additional copy, images or omissions have been approved. Preserve fragment access on Home when implementing C5.

| Legacy source | Proposed destination |
| --- | --- |
| Intro, footer, profile and contact links | Home. Review social links and contact visibility with the owner. |
| `#experience`, `#skills` | Home summary and CV for detail. Review employer disclosures. |
| `#work` | Projects for approved personal work only. Retain other experience in the existing CV. |
| `#research`, `#education` | Research for publications and scholarly links, CV for education. |
| `#teaching` | CV for teaching and training. Retain the [book post](https://amirasaadi.blog.ir/1397/01/25/python-book) as an external Blog reference. |
| `#personal` | Home for approved interests and photo links. Link to [previous writing](https://amirasaadi.wordpress.com/) from Blog without importing posts. |
| `#cv` | CV destination with the unchanged PDF URL. |
| `images/AmirHoseinAsaadi.png` | Candidate Home portrait. Keep both identical JPEGs (`AmirHoseinAsaadi.jpg` at root and under `images/`) as legacy originals pending review. |

#### A4 — Reproducibility

A temporary copy of Hugo inputs with the theme exported from the staged gitlink built without prior output. Production matched the working tree build byte-for-byte, excluded the draft and preserved the PDF. Pending commit approval: staged `.gitmodules` and `themes/PaperMod`, plus untracked `.gitignore`, `AGENTS.md`, `README.md`, `docs/{SPEC,ROADMAP}.md`, `hugo.yaml`, `archetypes/{default,blog}.md`, `content/{archives,search}.md`, `content/blog/_index.md`, `content/blog/hello-world/index.md` (review draft visibility first), `layouts/_markup/render-passthrough.html` and `assets/css/extended/math.css`.

### Phase 3 — Blog

| ID | Task | Depends on | Done when |
| --- | --- | --- | --- |
| B1 | **Complete (2026-12-25)** — Exercise Markdown, draft exclusion and syntax highlighting with test bundles. | — | F2 and the code portion of F6 pass in preview and clean production output. |
| B2 | **Complete (2026-12-25)** — Check tag navigation and feeds against published fixtures. | B1 | Tag portion of F3 and F5 pass. A tag link opens the correct list. |
| B3 | **Complete (2026-12-25)** — Add the native PaperMod archive page. | B1 | Archive portion of F3 passes. Drafts and unrelated sections are absent. |
| B4 | **Complete (2026-12-25)** — Add PaperMod search using the existing JSON output. | B1 | F4 passes in a browser and no draft is searchable. |
| B5 | **Complete (2026-12-25)** — Select and verify a math rendering approach. | B1 | Document script source, privacy and dependency implications. Obtain owner approval before adding a dependency. |
| B6 | **Complete (2026-12-25)** — Enable optional math rendering. | B5 | Math portion of F6 passes in both themes. Ordinary posts load no math script. |
| B7 | **Complete (2026-12-25)** — Expose blog discovery links. | B2, B3, B4 | Blog links reach Tags, Archive, Search and blog RSS on mobile and desktop. |

#### Blog validation — 2026-12-25

- The new blog archetype generated a draft bundle. A draft-enabled preview rendered Markdown, a local SVG and highlighted Python. A clean production build excluded the bundle. Two temporary published articles and an unrelated page exercised tag ordering, monthly archive groups, search and both RSS feeds. Blog RSS contained only the two article URLs, once each.
- Hugo v0.173.1 renders opt-in MathML at build time using the built-in TeX engine. No additional package, external request or client math script is needed. See [authoring instructions](../README.md#write-and-preview-an-article).
- Chrome tested 375 and 1280 CSS pixels in light and dark modes. Discovery links, title/body/tag searches, clearing stale results, code passed to the clipboard API, inline and display math, literal text and page width passed. Production has 14 Hugo pages, one static PDF and no published posts. The legacy PDF returned HTTP 200 locally with matching SHA-256.
- Resolved in C5. PaperMod previously referenced four missing default icons (`favicon.ico`, `favicon-16x16.png`, `favicon-32x32.png`, `apple-touch-icon.png`). All other checked local HTML resource and page paths resolved.
- **NOT VERIFIED** — OS clipboard contents, other browsers, physical mobile devices, full keyboard accessibility, external links, owner approval of migration content, remote fresh clone and live Hugo deployment.

### Phase 4 — Personal site

| ID | Task | Depends on | Done when |
| --- | --- | --- | --- |
| C1 | **Complete** — Home | A3 | Identity, links, legacy portrait and recent blog posts verified with empty and populated builds. |
| C2 | **Complete** — Projects | A3 | Public descriptions of Ariverse work match the legacy site. No invented personal projects or internal implementation details. |
| C3 | **Complete** — Research | A3 | Research, education and teaching match the legacy source. Publication title and DOI matched PubMed. |
| C4 | **Complete** — Direct CV link | A2, A3 | Menu and Home use the original case-sensitive PDF path. Local HTTP 200 and matching SHA-256 verified. |
| C5 | **Complete** — Navigation and legacy anchors | C1–C4, B7 | All eight legacy Home IDs resolve. Blog-only lists, feeds and search passed with temporary posts. All four icons are present. |

#### Phase 4 review — 2026-12-25

The owner selected a direct PDF link and public company project summaries. The legacy HTML remains intact. Home retains the old anchors and links to the relevant sections. Projects and Research appear in the sitemap. Chrome checks passed at 375 and 1280 CSS pixels in light and dark modes. No real posts have been published.

The publisher returned HTTP 503 during testing. The article also links to [PubMed](https://pubmed.ncbi.nlm.nih.gov/38644370/). **NOT VERIFIED** — reliable access to all third-party links, other browsers, physical mobile devices, final owner review and deployment.

### Phase 5 — Release readiness

| ID | Task | Depends on | Done when |
| --- | --- | --- | --- |
| D1 | **Complete** — Audit production | A4, B6, C5 | Owner approved the release with an empty blog. Production, privacy and draft checks passed. |
| D2 | **Complete** — Cutover and rollback | A4 | Owner approved the [rollback procedure](#rollback). Legacy baseline preserved at `517b9c8609ddc51e86fefc101ea0d29579312969`. |
| D3 | **Complete** — Build and deployment workflow | D2 | [PR build](https://github.com/amirasaadi/amirasaadi.github.io/actions/runs/51782744469) passed. Pages switched to GitHub Actions with HTTPS enforced. |
| D4 | **Complete** — Release and smoke test | D1, D3 | [PR #1](https://github.com/amirasaadi/amirasaadi.github.io/pull/1) merged into main at `751b03394017030a4654b936a063fec670863369`. [Build and deployment](https://github.com/amirasaadi/amirasaadi.github.io/actions/runs/51782832684) succeeded. |

#### Live verification — 2026-12-25

All 28 files served by [GitHub Pages](https://amirasaadi.github.io/) matched the local production build byte-for-byte, including the PDF, RSS feeds, sitemap and search index. Chrome loaded Home, Blog and Search. The search field accepted input and returned zero results for the empty index. Both the sample permalink and its source path returned 404. No rollback was needed.

#### Release review — 2026-12-25

- Before cutover, GitHub reported branch publishing from `main` at the root, HTTPS enforced, Actions enabled and the `github-pages` environment restricted to `main`.
- F1–F6 passed locally with empty and isolated populated builds. Checked keyboard focus, search navigation, Chrome at 375 and 1280 pixels in both themes, internal links, fragments, canonical URLs, robots, sitemap and feeds. No sample or draft entered the 28-file artifact.
- F7 content matches the legacy source. Nature returned 503 and the old blog.ir hostname failed DNS resolution here. The alternative PubMed record was reachable. F8 passed locally with HTTP 200 and a byte-identical PDF. The public CV contains email and phone details.
- Search and Archive now use section indexes so PaperMod does not label them as articles. Home identifies the author as a person. The sample bundle stays local. This replaces the earlier A4 staging inventory. The migration includes the workflow, site sources, icons and documentation. It removes tracked OS metadata and retains legacy assets for rollback.
- **NOT VERIFIED** — rollback execution, full external availability, other browsers and physical devices. Positive search matches were tested only with local fixtures because the live blog is empty.

### Rollback

For a failed Hugo release, revert the offending change through a reviewed pull request. To retry a failed deployment of the current `main`, run `gh workflow run pages.yml --ref main`.

To restore the pre-Hugo site, obtain approval, stop pending deployments and use a clean checkout. The migration merge is `751b03394017030a4654b936a063fec670863369`. Its first parent is the legacy baseline. Later commits exist, so review their effects before reverting the migration.

```sh
git fetch origin main
git switch -c rollback/hugo-migration origin/main
merge=751b03394017030a4654b936a063fec670863369
baseline=517b9c8609ddc51e86fefc101ea0d29579312969
git log --oneline "$merge"..HEAD
git rev-parse "$merge^1"
```

Confirm the first parent matches the baseline. Revert the specific merge, resolve conflicts with later changes and inspect the resulting tree.

```sh
git revert -m 1 --no-edit "$merge"
git diff --stat "$baseline" HEAD
git diff --exit-code "$baseline" HEAD -- index.html images "Amirhosein Asaadi CV.pdf"
```

After review, push the rollback branch and merge it into `main` without force-pushing. In GitHub **Settings → Pages**, select **Deploy from a branch**, `main` and `/ (root)`. Keep HTTPS enabled. Verify the original homepage, images and [CV](https://amirasaadi.github.io/Amirhosein%20Asaadi%20CV.pdf) after the Pages build.

The Hugo migration is closed. Future releases require separate authorization.
