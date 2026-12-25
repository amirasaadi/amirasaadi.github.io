# Product specification

## Purpose

Give readers a direct route to Amir Hosein Asaadi’s technical writing, personal projects, research and CV. Introduce him as an AI Engineer at Ariverse using owner-approved information. Keep the blog central to the English site.

## Proposed information architecture

| Destination | Proposed path | Reader outcome |
| --- | --- | --- |
| Home | `/` | Identify the author, find recent writing and reach all primary destinations. |
| Blog | `/blog/` | Browse published posts newest first and open individual articles. |
| Projects | `/projects/` | Read about selected work and follow available public links. |
| Research | `/research/` | Find verified publications and scholarly references. |
| CV | `/Amirhosein%20Asaadi%20CV.pdf` | Open the current PDF at its existing address. |

Use the site title as a Home link. Keep Tags (`/tags/`), Archive (`/archives/`), Search (`/search/`) and RSS (`/blog/index.xml`) accessible from Blog. Preserve the site feed at `/index.xml`. Link directly to the existing PDF from the main menu. Keep the exact filename and capitalization.

## Functional requirements and acceptance

| ID | Requirement | Acceptance test |
| --- | --- | --- |
| F1 | English identity and navigation | From Home, reach each destination and return via the title. Recent writing opens the correct permalink. Empty lists show no fabricated entries. |
| F2 | Markdown and drafts | Preview a test bundle with headings, links, lists and a local image. With draft enabled, its page and references disappear from a fresh production build, including feeds, search, tags, archive and sitemap. |
| F3 | Tags and chronological archive | Two temporary published posts with different dates and a shared tag appear under that tag and in the right archive periods, newest first. |
| F4 | Client-side search | A unique title or body term finds the expected published article. An unmatched query clears stale results. |
| F5 | RSS | Both feeds parse as XML. The blog feed contains the published test article once with its absolute canonical link and excludes unrelated pages. |
| F6 | Technical writing | A fenced Python example renders highlighted code and copies accurately. Inline and display math render on opted-in posts. Literal code and ordinary dollar amounts remain intact. |
| F7 | Portfolio and research | Each entry matches approved source material. Check every included project or publication link against its intended destination. |
| F8 | CV continuity | Direct access to `/Amirhosein%20Asaadi%20CV.pdf` returns HTTP 200 and the approved PDF. The CV link resolves to that same file. |

Use synthetic posts only in an isolated test copy. Never publish fixtures or change a real draft to satisfy tests.

## Quality and constraints

- Keep PaperMod’s typography, responsive layout and light/dark behavior. At 375 and 1280 CSS pixels, check readable text, visible keyboard focus and no page-wide horizontal scrolling, including code and equations.
- Keep core navigation and articles usable without JavaScript. Limit extra scripts to features that need them. Prefer native Hugo and PaperMod support and review any additional dependency first.
- Require a clean production build with no new warnings, broken internal links, localhost URLs or draft references. Preserve the production origin `https://amirasaadi.github.io/`.
- Inventory old sections, fragment links and assets before cutover. Resolve omissions with the owner. Preserve legacy sources until removal is explicitly authorized.
- Publish only approved facts and public materials. Apply the [confidentiality rules](../AGENTS.md) to all generated formats and repository files.

## Outside scope

Phase one covers inspection and documentation only. A custom theme, CMS, comments, analytics, multilingual editions and automated imports from previous blogs are outside this plan. No publication or deployment change is authorized by this specification.
