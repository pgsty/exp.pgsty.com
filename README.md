# PG Exporter Documentation on OINK

This repository is the OINK-based standalone bilingual
[PG Exporter](https://github.com/pgsty/pg_exporter) documentation site. It uses
Hugo Extended and the reusable [OINK](https://github.com/pgsty/oink) theme, with
English at `/` and Simplified Chinese at `/zh/`. Production builds pin OINK
to the exact version in `go.mod`.

- Site: <https://exp.pgsty.com>
- Product source: <https://github.com/pgsty/pg_exporter>
- Theme source: <https://github.com/pgsty/oink>
- Latest stable release documented: `v1.6.1`

## Content layout

Documentation pages live at the site root. `/docs/` is the documentation
overview; the actual pages are `/start/`, `/install/`, `/deploy/`, `/config/`,
`/api/`, and so on. Chinese translations use the same paths below `/zh/`.

```text
content/
  docs/_index.md              # documentation overview
  intro.md                    # architecture and execution model
  start.md                    # quick-start manual for the first scrape
  download.md                 # landing page: choose an installation method
  install.md                  # packages, archives, containers, source
  compatibility.md            # target and artifact matrix
  deploy.md                   # production deployment
  security.md                 # database and HTTP hardening
  troubleshooting.md          # symptom-driven runbook
  config.md                   # complete collector schema
  collectors.md               # all 58 bundled definition files
  api.md                      # HTTP API
  cmd.md                      # stable command-line and environment reference
  development.md              # build, test, collector, release workflow
  authors/vonng/_index.md     # author taxonomy profile, with its portrait
  blog/article/<slug>/        # original-language articles plus bundled media
  blog/design/*.md            # bilingual, dated design and decision records
  release/vX.Y.Z.md      # one post per Git tag
```

`/start/` uses the documentation sidebar and page outline. Both translations
keep the same section IDs for links to individual steps. The `/download/`
landing page takes its sections from `data/landing/download/<lang>.yaml`
and its offline search summary from the Markdown body.

Every English `.md` page has a `.zh.md` peer. Blog content stays under
`content/blog/`, but its public URL drops the `blog` component: for example,
`content/release/v1.4.1.md` publishes at `/release/v1.4.1/`, while
`content/blog/design/snapshot-histograms.md` publishes at
`/design/snapshot-histograms/`.

## Editorial style

Follow [ASD-STE100 Issue 9](https://www.asd-ste100.org/assets/files/ASD-STE100_ISSUE9.pdf)
writing rules for the manuals:

- Give information in the order readers need it. Explain a concept before its exceptions.
- Use active voice and one instruction per sentence. State a required condition before the action.
- Keep English instructions within 20 words and descriptions within 25 words per sentence.
- Use one term for one concept. Preserve exact flags, metric names, paths, and SQL.
- Keep each paragraph on one topic. Use complete sentences rather than compressed lists of nouns.
- Put prerequisites and expected results beside the relevant step. Explain each limitation where it affects a decision.
- Keep Chinese and English equivalent. Use natural Chinese sentence structure.
- Preserve necessary explanations, examples, and the author's voice in historical articles.
- Keep review reports out of published prose. Record version status once; link to detail instead of repeating it.

## Theme boundary

OINK owns the documentation and blog shell, composable homepage, navigation
tree, table of contents, language switcher, offline search, syntax highlighting,
print/Markdown outputs, content components, and footer. PG Exporter fills those
theme surfaces through configuration and content:

- `data/home/en.yaml` and `data/home/zh.yaml`: bilingual OINK homepage sections
- `data/landing/download/{en,zh}.yaml` supplies the download page copy.
- `data/download/pg-exporter.yaml` supplies install channels and release assets to the download page and shortcode.
- `data/footer/en.yaml` and `data/footer/zh.yaml`: bilingual OINK footer data
- `data/home/metrics.yaml`: traceability ledger for product facts repeated in page data
- `assets/scss/_variables_project.scss`: supported brand design tokens
- `assets/css/project.css` styles the download page and adjusts narrow-screen anchor offsets.
- `layouts/_partials/pgx/content-section.html`: content scope for landing sections that carry authored content
- `layouts/404.html`: deterministic OINK-partial composition for the bilingual 404 output
- `layouts/robots.txt`: environment-aware crawler policy

The homepage uses OINK's linked capability boards and its `system` typography
preset, and its hero carries the generated architecture diagram (see below).
The main Docs entry uses OINK's one-level navigation menu, and the Command
Palette projects Download, Docs, and Blog from that same menu while adding a
bilingual latest-release command and the shared page actions. The documentation
overview uses the native `{.cards}` link-list form; the manuals use the `tabs`
component, enhanced code blocks, and native `filetree` fences.

On `/download/`, `layouts/_partials/pgx/download-hero.html` groups release
files by operating system, package format, and CPU. It uses OINK's checksum
parser to build the direct links from the same manifest as the asset table.
The native OINK download section below it supplies installation tabs, copyable
commands, and individual SHA-256 digests.

Page comments come from GitHub Discussions on this repository through giscus,
in the Announcements category, with one thread per page path so an English page
and its Chinese peer stay separate. They render at the end of manuals, blog
posts, and section indexes. Front matter `comments: false` opts a page out. The frame is
lazy, so reading a page requests nothing from `giscus.app` until the reader
reaches the end of it.

The blog declares the `authors` taxonomy, a page-end share bar, and reading
time. The Article archive republishes the original long-form PostgreSQL monitoring
and operations articles with their original publication dates, authorship,
featured images, and inline media. The Design archive keeps dated rationale, rejected alternatives,
invariants, and explicit implementation/release boundaries; it is the canonical
replacement for source-repository `docs/design/` files. The release archive
publishes the compact `blog_index: table` form with
the reader-side toggle enabled, and the whole section reads immersively:
`featured_image: hero`, no sidebar, a `toc_style: flow` rail with no term
clouds. Each note carries `release_url` and closes with `{{< release-card >}}`,
so its links are derived from that one URL rather than hand-written.

The Blog, Design, and Release front matter cascades provide section-specific
fallback images (`pg_exporter.webp`, `pg_exporter-design.webp`, and
`pg_exporter-release.webp`). A page-bundle featured image or an explicit
page-level `images` value still wins, while `images: []` opts one page out.

There is no local homepage, footer, search, or download layout. The pinned OINK
module supplies those implementations; the sibling checkout provides the latest
theme during local migration QA.

The download styles use the active OINK palette. At narrow widths the platform
cards stack above the install commands. The site also restores the full navbar
offset below the `md` breakpoint so a deep-linked manual heading clears the
56px sticky mobile subnav.

`layouts/_partials/pgx/content-section.html` is a landing-section wrapper, not a
copy of one. OINK styles its content components — the enhanced code block above
all — under `.td-content`, which the landing shell does not establish, so a
`markdown`, `download`, or `faq` section renders those components unframed. The
wrapper emits that scope and then calls the theme's own section partial;
landing data selects it with `partial: pgx/content-section`.

The 404 template is the sole local page layout. It composes OINK's public head,
navbar, footer, script, and translation partials because the theme's block-only
404 template can inherit either the document or print base during concurrent
multilingual, multi-output builds. Keeping the complete outer frame here makes
`404.html` deterministic without forking any theme component implementation.

Because the manuals intentionally remain physical root-level content files,
`data/docs_nav.json` supplies their hierarchy to OINK without moving them under
`content/docs/` or overriding the theme's sidebar templates.

The local `layouts/` directory should therefore remain minimal. Do not copy an
OINK layout into this site merely to restyle it; prefer theme configuration,
data-driven homepage sections, native content components, and supported Sass
variables first.

## Authoritative sources

The bilingual product manuals, landing data, design records and release notes
are authored under `docs/` in [pgsty/pg_exporter](https://github.com/pgsty/pg_exporter).
Use that working tree for content changes. This checkout also builds the
published site. Apply the corresponding files from the source repository when
preparing it for publication.

The [English](https://exp.pgsty.com/docs/) and [Chinese](https://exp.pgsty.com/zh/docs/)
manuals describe the stable release. Use the exact source tag and release
artifacts for behavior. Pigsty documents its own service configuration,
playbooks, and target registration in the [English PGSQL module](https://pigsty.io/docs/pgsql/monitor/)
and [Chinese PGSQL module](https://pigsty.cc/docs/pgsql/monitor/).

The former Pigsty manual URLs redirect to the matching language here.
On the seven destinations, `layouts/_partials/hooks/body-end.html` loads
`assets/js/pigsty-bookmarks.js` to resolve renamed sections and old print
bookmarks. It checks the current page's headings before following a legacy link.
`bin/sync_pg_exporter_content.py` is an archival converter for historical
checkouts. Use a scratch output directory to inspect an old edition.

## Generated images

```bash
python3 bin/build_architecture_diagram.py
```

This writes four homepage diagrams to `static/img/architecture*.svg`: English
and Chinese, each with light and dark variants. Edit the generator rather than
the SVGs. The diagram describes stable v1.6.1: one process targets a PostgreSQL
instance or PgBouncer and serves `/metrics`. Unreleased components belong in
the Design archive. Product counts and their source boundary are recorded in
`data/home/metrics.yaml`.

The three site-owned Blog fallback images are checked-in WebP assets under
`static/img/`: `pg_exporter.webp`, `pg_exporter-design.webp`, and
`pg_exporter-release.webp`.

## Local development

Install Hugo Extended 0.168.0, Go 1.27.3, and Git. For theme development and migration QA,

keep the OINK checkout beside this directory:

```text
~/pgsty/
├── oink/
└── exp.pgsty.com/
```

`make d` (or `make dev`) applies a one-command replacement that points Hugo at
the sibling theme checkout without creating `go.work`. It does not pin the preview port, and no Node.js
toolchain or CDN is required:

```bash
make d
```

Build the static output with the pinned remote theme using `make b`. Run the
strict, reproducible acceptance gate with:

```bash
make c
```

The gate disables workspace replacement, verifies `go.sum`, treats all Hugo path
and translation diagnostics for review, checks Markdown source/render hygiene, and
validates rendered internal links. Use `make check-local` to run the same site
checks against an in-progress sibling OINK checkout. `make s` is the short form
of the pinned production-environment preview; the long targets remain available.

## Publishing caution

The canonical Git remote is `git@github.com:pgsty/exp.pgsty.com.git`. Before any
push or deployment, verify that target together with the Pages project, custom
domain, and pinned OINK revision. Never publish this site through the historical
copied `pig.pgsty.com` remote.

## License

Unless otherwise noted, the original documentation text and site-specific
content in this repository are licensed under the
[Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/)
(CC BY 4.0). When sharing or adapting that material, credit the PG Exporter
Contributors, link to the license and this documentation site, and indicate
whether changes were made. The complete legal code is in [LICENSE](LICENSE).

This content license does not relicense the OINK theme, PG Exporter software,
project names or trademarks, or third-party assets. Those retain their own
licenses and terms.
