# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, Codex, and similar tools) when
working with code in this repository.

## What this is

The Jekyll-based static site for IMPACTLab (Interdisciplinary Methods for Applied Cyber-physical
Technologies in Society), a research lab at Carnegie Mellon University in Qatar. Deployed via
GitHub Pages (custom domain in `CNAME`). There is no application code, build tooling, or test
suite — content changes are made almost entirely by editing YAML/Markdown data files.

## Local development

```bash
./jekyll_serve.sh   # jekyll serve (live reload) in the bretfisher/jekyll Docker image
```
Site is then served at http://127.0.0.1:4000/. There's no Node/npm build step — Jekyll handles
Sass compilation (`style.scss` → site CSS) and Liquid templating directly.

One-off build to check a change (what agents should run; output lands in `_site/`):
```bash
docker run --rm -v "$PWD":/site -v jekyll-bundle:/usr/local/bundle --entrypoint sh \
  bretfisher/jekyll:latest -c 'cd /site && bundle exec jekyll build 2>&1 | grep -iE "error|done"'
```
**Never use `--net=host`**: IPv6 is broken on the lab network and Bundler then times out reaching
rubygems.org. The `jekyll-bundle` volume caches gems (add `bundle install --quiet &&` before
`bundle exec` if gems are missing). The `DidYouMean::SPELL_CHECKERS` deprecation line is harmless.
Then grep the generated HTML in `_site/` to confirm the change rendered.

Alternative (non-Docker) local setup, per README: install Ruby, `gem install github-pages`
(mirrors the GitHub Pages gem set), then `jekyll serve`.

CI (`.gitlab-ci.yml`) just runs `jekyll build -d public` on the `master` branch — GitHub Pages
itself does the equivalent build/deploy on push, no separate deploy step to trigger manually.

There are no automated tests, linters, or CI checks beyond the Jekyll build succeeding. Verifying
a change means building and checking the rendered page (grep `_site/`, or headless Chrome:
`google-chrome --headless --dump-dom` / `--screenshot` against `python3 -m http.server` run in
`_site/`, since pages use root-relative asset paths).

**Working conventions**: don't commit or push unless the user asks; when they do, stage only the
files you changed (`.codex`, `index1.html`, `logo.svg`, `favicon.png` and
`_layouts/project.html.old` are long-standing untracked files that are not part of the site).
Agent docs (`AGENTS.md`, `CLAUDE.md`, `FUTURE_IMPROVEMENTS.md`, `HANDOFF.md`) are listed in
`_config.yml` `exclude:` so they aren't published; add any new notes file there too.

## Content model (the main thing to know)

Three Jekyll collections plus one data file drive nearly all content:

- **`_data/members.yml`** — the single source of truth for every lab member (faculty, current
  students, alumni, collaborators). Each entry has an `id` (used everywhere else to reference
  this person — by convention, their CMU/Andrew username, e.g. `efeoflus`; the README's "use your
  last name" advice is inherited from the upstream template and outdated), `name`, `image`, optional `website`,
  `status` (only `faculty`, `current`, `collab` and `alumni` are rendered by
  `members/index.html`; other values like `past_collab` hide the person), `degree`, `affiliation` (a key into
  `_data/affiliations.yml`).
- **`_projects/*.md`** — one file per research project. Front matter only, no body content is
  rendered by `_layouts/project.html`. Key fields: `authors` (list — mix member `id`s and free-text
  names, see below), `pubs` (list of publication `name`s to cross-link), `onhomepage`,
  `thumbnail`/`image`, `status` (`current`, etc.), `date`.
- **`_publications/*.md`** — one file per paper. Front matter drives `_layouts/publication.html`.
  Key fields: `authors`, `conference`, `date`, `pdf`, `doi` (bare DOI; renders a DOI button to
  the publisher page), `thumbnail`/`image`, `abstract`, `citation`,
  `bibtex` (literal block), `blurb` (one-line homepage summary), `onhomepage`, `name` (short
  slug/name used by `_projects/*.md` `pubs:` lists to cross-reference this paper).
- **`_posts/`** — standard Jekyll blog posts (barely used — one placeholder post).

**Author linking mechanism**: `_includes/author_list.html` takes an `authors` list and, for each
entry, looks it up against `site.data.members` by `id`. If found, it renders a link to
`member.website` (or plain name if no website); if not found, it renders the string as-is. This
means authors who are lab members should be referenced **by their `members.yml` id**, not by
full name, to get auto-linking — everyone else (external co-authors) is written as a plain name
string in the same `authors` list.

**Homepage highlights**: `index.html` concatenates `site.projects` and `site.publications`,
filters to `onhomepage: true`, sorts by `date`, and renders each as a badge using `image`
(falling back to `thumbnail`) and `blurb` (falling back to `title`). A `date` in the future
renders a "Coming Soon!" overlay instead of a link (see the `pub.date > site.time` /
`pub.date < site.time` checks) — this is how not-yet-published papers/projects can be teased.
Items dated within the last 90 days (and not in the future) automatically get a "new paper!" /
"new project!" badge, computed at build time; front-matter `highlight_badge: '<text>'` overrides
the text, `highlight_badge: false` suppresses it.
The "Coming Soon" behaviour depends on `future: true` in `_config.yml`; without it Jekyll silently drops future-dated
collection entries from the build.

**PDFs**: papers are self-hosted in `pdfs/` and referenced from front matter as
`pdf: '/pdfs/<File_Name>.pdf'` (not linked out to the publisher).

**Images**: member photos go in `images/members/` (square 400×400 JPEG, `<id>.jpg`;
`dummy.png` is the placeholder for people who don't want a photo shown); publication figures in
`images/pubs/` (a cropped paper figure, 700px wide, used for both `image` and `thumbnail`);
project images in `images/projects/` (original + `<name>_thumb.jpg`, 400px wide).

**Publications page** groups papers under year headings (`<h2 class="pub-year" id="y2025">`)
derived from `date`, newest first.

**Get Involved page** (`join/index.html`, URL `/join/`, nav item GET INVOLVED): the student path
goes through the "Read First" Google Doc (`_config.yml` → `join.expectations_url`), which contains
the application form; **don't link the application form directly anywhere on the site** — the
user wants students to find it in the doc. The homepage has a matching "Want to collaborate with
us?" box with a SURA/QSIURP note linking `/join/#sura-qsiurp`. Styles in `_sass/_join.scss`.

**Navbar**: between 768px and 1199px the menu drops to its own line below the logo (see the
`max-width: 1199px` blocks in `style.scss`); otherwise the ~400px logo covers the first menu
items. Keep this in mind when adding or renaming nav items.

## Adding content (the common tasks)

- **New lab member**: see `.claude/skills/add-member/SKILL.md` (photo cropping/resizing,
  `members.yml` entry, linking the person to projects and papers).
- **New publication**: this is common enough to have a dedicated runbook — see
  `.claude/skills/add-publication/SKILL.md` for the full step-by-step (extracting metadata from
  the PDF, matching authors to `members.yml`, generating a representative thumbnail, writing the
  front matter, linking to a project). Short version: copy `resources/template.md` (or an
  existing `_publications/*.md` file) into `_publications/<slug>.md`. Copy `bibtex` and
  `citation` verbatim from the ACM DL when the paper is ACM-published, not from Google Scholar
  (for other venues, ask for the BibTeX rather than guessing venue/DOI). `resources/process_bibtex.py`
  can semi-automate this from a BibTeX entry exported from ACM DL (fetches abstract/PDF/citation
  by scraping `dl.acm.org` — fragile, ACM-specific, effectively unmaintained tooling; treat it as
  a starting point, not something to build new features on).
- **New project**: see `.claude/skills/add-project/SKILL.md` (title/funding format, team ids,
  start/end dates, required image + thumbnail, linking papers via `pubs:`).
- **Open position**: entries in `_data/positions.yml`, rendered by `_includes/open_positions.html`
  on `/join/` and the homepage; they expire on their own after `deadline`. See
  `.claude/skills/add-position/SKILL.md`.
- **Ideas not done yet**: `FUTURE_IMPROVEMENTS.md`. Add deferred ideas there, and remove an
  item once it's implemented.

## Layouts/includes worth knowing about

- `_layouts/default.html` — site chrome (nav, footer) wrapping every page.
- `_layouts/project.html` / `_layouts/publication.html` — render `_projects` / `_publications`
  collection entries from front matter (see fields above); `project.html.old` is a stale unused
  file, not part of the active build.
- `_layouts/personal.html` — appears to back individual member pages (not the shared `members/index.html` roster page).
- `members/index.html`, `projects/index.html`, `publications/index.html` — the roster/listing
  pages, grouped and filtered by `status` (members) using Liquid `where`/`sort` filters over
  `site.data.members` / `site.projects` / `site.publications`.
- `_includes/open_positions.html` — open positions (`mode="full"` on `/join/`, `mode="teaser"`
  in the homepage box); includes the client-side expiry script.
- `_sass/*.scss`, compiled together via `style.scss` — one partial per concern
  (`_members`, `_publications`, `_home`, `_highlights`, `_join`, `_svg-icons`, `_variables`, `_reset`).
- Front-end JS dependencies (jQuery, Bootstrap) are vendored via Bower into `bower_components/`
  (`bower.json`) — there is no npm/webpack pipeline.
