# HANDOFF — IMPACTLab website

State as of 2026-12-22, for an agent picking this up in a new session (possibly started from a
different folder). Not published (excluded in `_config.yml`).

## Where things are

- Repo: `/home/eduardo/Dropbox/cmu_impactlab/cmu-impactlab.github.io-master` (branch `main`,
  pushed to GitHub; GitHub Pages deploys on push). Live site: custom domain in `CNAME`.
- **Read `AGENTS.md` first** (`CLAUDE.md` just imports it): content model, build command,
  conventions.
- Runbooks in `.claude/skills/`: `add-publication`, `add-member`, `add-project`, `add-position`.
  If your session's working directory is not the repo, these skills won't auto-load: open the
  `SKILL.md` files directly and follow them.
- Deferred ideas: `FUTURE_IMPROVEMENTS.md`.

## How the user likes to work

- Don't commit or push unless asked ("commit and push" is the usual cue). Stage only files you
  changed; never the old untracked `.codex`, `index1.html`, `logo.svg`, `favicon.png`,
  `_layouts/project.html.old`.
- Do the task, verify with a build, then report briefly what changed and anything assumed.
  Ask only for genuinely missing facts (e.g. a position deadline, a venue), not for routine
  choices.
- Never guess DOIs, venues or profile URLs: verify via Crossref
  (`curl -s https://api.crossref.org/works/<doi>`), the PDF itself, or ask.
- Link a paper to a project only if it came out of that project; when unsure, ask. (Linking
  multi-robot papers to the past `optimizing_task_scheduling_sporadic_comm` project was wrong and
  got reverted.)
- Friendly, non-formal tone on public pages (Get Involved was rewritten for this). Students must
  discover the application form inside the Read First doc: don't link it from the site.
- Rawan El Ghali (`relghali`) doesn't want her photo shown: keep `image: /images/members/dummy.png`.

## Environment gotchas

- Build/preview via Docker `bretfisher/jekyll:latest` with the `jekyll-bundle` volume, **no
  `--net=host`** (IPv6 broken → Bundler timeouts). `./jekyll_serve.sh` is the user's preview
  script.
- Google Scholar and Springer pages block automated fetches; use Crossref's API for paper
  metadata, and ask the user for profile URLs.
- The auto-mode permission check occasionally errors out on every command for a while; if that
  happens, stop retrying, tell the user, and give them the exact commands to run with `!`.

## Recent work (Nov–Dec 2026, all committed and pushed through `84ebb69`)

- Get Involved page (`/join/`) + homepage "Want to collaborate with us?" box, SURA/QSIURP note,
  "Other Collaborations" (email efeoflus@andrew.cmu.edu), wording covers non-research work.
- **Open positions** feature (`_data/positions.yml`, `_includes/open_positions.html`): auto-expire
  after `deadline` (build time + browser script). Currently posted: two paid AI Education
  Prototype positions (Embedded Systems & Local AI; AI Course Generation), Spring 2027,
  deadline **2027-01-10**, no project link. They vanish on their own after that date.
- DOI field + "DOI" button on publications (15 papers have one); year headings on the
  publications page; automatic 90-day "new paper!/new project!" badges on the homepage.
- Papers added this autumn: MASP-UNet, Thermal Navigability (VCIP 2026), GraphWalker and
  Tesseract Demo (SIGSPATIAL '26), LEAN (DICTA 2026), Team Performance Inference (JIRS 2026).
- Projects added: DalilSENSE, Morshed; EvolvED (`ai_education.md`) retitled "(Non-funded External
  Collaboration)", collaboration with LearnPack.co. New members: mcasagra, yousefh, jhussien,
  relghali, and collaborator asanchez (Alejandro Sánchez). Scholar links for ma1 and yansari.
- Navbar fix for 768–1199px widths; nav item renamed GET INVOLVED.

## Open items

- **GraphWalker SIGSPATIAL DOI** `10.1145/3841645.3843004` still not registered on Crossref
  (checked 2026-12-22, 404). Its `doi:` line is commented out in
  `_publications/graphwalker_deployable_*.md`; uncomment once it resolves.
- After **2027-01-10**, the two posted positions disappear by themselves; delete their entries
  from `_data/positions.yml` (restore the trailing `[]` if the list becomes empty).
- Papers still without a DOI once published: MASP-UNet, Thermal Navigability (VCIP, Dec 2026),
  LEAN (DICTA, Dec 2026), Tesseract Demo, graphwalker (workshop), LeadKAN. Ask the user for DOIs
  or look them up on Crossref; also drop "(to appear)" from their citation/BibTeX then.
- Uncommitted at handoff: `images/members/ma1.png` was modified by the user (not by an agent);
  leave it to them unless asked.
- Ideas the user hasn't decided on: see `FUTURE_IMPROVEMENTS.md` (year jump links, showing
  project periods, hidden `past_collab` members, degree years).
