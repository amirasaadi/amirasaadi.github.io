# Working on this site

- Read the relevant task in [ROADMAP](docs/ROADMAP.md) and its [requirements](docs/SPEC.md). Check `git status --short --branch`, both staged and unstaged diffs, and affected untracked files before editing. Preserve existing work and staging.
- Run `hugo server -D` for local preview. Follow the [isolated production build](README.md#production-check) without drafts. Never treat existing `public/` as production evidence.
- Write public copy in English. Follow existing YAML indentation and Markdown front matter. Use `content/blog/<slug>/index.md` for posts. Keep new posts in draft until approved.
- Prefer Hugo configuration and PaperMod features. Keep necessary overrides small and site-local in `layouts/` or `assets/`. Do not edit `themes/PaperMod`, change its revision or install dependencies without explicit scope approval.
- Preserve legacy HTML, images, content, links and the exact `/Amirhosein%20Asaadi%20CV.pdf` path. Confirm professional claims against owner-approved material. Ask before removing or publishing content.
- Keep credentials and confidential Ariverse code, data, architecture and benchmarks out of source, drafts, examples, logs and outputs. A draft flag provides no repository privacy.
- Never stage unrelated files, generated output, locks or OS metadata. Do not reset, stash or discard user work. Obtain explicit approval before commit, push, merge, changes to Pages or deployment.
- Finish with task acceptance checks, production build, `git diff --check` and a final status comparison. Review new files separately. Report changed paths, results, unresolved decisions and every skipped check as **NOT VERIFIED**.
