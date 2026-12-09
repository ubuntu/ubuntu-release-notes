---
name: sphinx-stack-3-upgrade
description: "Upgrades Canonical documentation repositories from the extension-based Sphinx Stack or Starter Pack (canonical_sphinx bundle, Furo theme, docs/.sphinx/ layout) to Sphinx Stack 3.0 (unbundled extensions, Ulwazi theme, docs/_dev/ layout). Covers requirements.txt and conf.py changes, GitHub workflows and pymarkdownlnt, Ulwazi html_context and templates, rerediraffe redirects, PDF fixes, stacked PR structure and final verification. Use when asked to upgrade or migrate to Sphinx Stack 3.0, upgrade the starter pack, replace canonical_sphinx, switch from Furo to Ulwazi, or move docs/.sphinx to docs/_dev. Not for routine docs edits in an already-upgraded repo."
---

<!-- vale off -->

# Sphinx Stack 3.0 upgrade

Procedural knowledge and known gotchas from two completed real-world
upgrades (ubuntu-core-docs PRs #441–#443 and snap-docs PRs #720–#722,
2026-11/12), generalized for reuse on any repo built on the Canonical Sphinx
Stack template. Read this whole file before starting; it front-loads fixes
for problems that otherwise take significant investigation to rediscover
per-repo.

**Version scope:** written against Sphinx Stack tag `3.0` and the package
versions noted inline (as of 2026-12). If the target tag is newer, re-check
every claim that cites a version, issue number or upstream file before
acting on it.

A per-upgrade tracking-doc template lives at
`assets/UPGRADE_LOG_TEMPLATE.md` — copy it into the target repo as the running
log (see "Ground rules" below for how to handle it in git).

## Ground rules (apply throughout)

1. **Diff against the committed upstream ref, never a working tree.** Clone
   `https://github.com/canonical/sphinx-stack` once, check out tag `3.0` (or
   whatever the target version is), and compare with
   `git show <tag>:<path>`, not by reading the clone's files: a local clone
   can carry uncommitted edits.
2. **Never invent comments in shipped config files.** `conf.py`,
   `requirements.txt`, GitHub workflow YAML, `.pymarkdown.json`, etc. may
   only carry comments copied verbatim from upstream, or none at all.
   Rationale and TODOs go in the tracking doc.
3. **Keep the tracking doc untracked by git from the very start.** Create it,
   add its filename to `.gitignore` (or `docs/.gitignore` if that's where
   the repo's own scratch/doc exclusions live) immediately, before writing
   anything into it. It must never appear in commit history or a PR diff;
   removing it afterwards means rewriting commits. Track it only if the
   user explicitly asks.
4. **Commit incrementally, with the user's approval.** At the end of each
   meaningful, buildable step, propose a commit (files and message) and ask
   the user before making it. Don't let multi-phase work pile up as
   uncommitted working-tree changes without raising it; rebuilding clean
   history afterwards is far more work.
5. **Build-verify after every phase that could plausibly break the build**,
   not just at the end. `make html` is cheap and catches regressions while
   their cause is still fresh.
6. **Justify every fix with primary sources from the start:** the
   installed package's README/source, its test suite, upstream's sample
   `conf.py`, PyPI history. Don't infer from indirect evidence.
7. **Real-world precedent from other already-upgraded Canonical repos is a
   legitimate, strong source** for resolving ambiguous style decisions
   (lint rule conflicts, template structure) when official docs are silent
   or only offer a generic recommendation. `canonical/mir` is confirmed
   already on Sphinx Stack 3.0 and is a useful reference point for e.g.
   pymarkdownlnt rule-conflict resolutions. Also check
   `canonical/AI-resources-for-docs`' "Upgrade the Starter Pack" prompt —
   it's community/AI-authored (not official), but documents several known
   rule conflicts directly on point; treat it as a lead to verify, not a
   final answer. That prompt targets the pre-3.0 Starter Pack: use it only
   for its pymarkdownlnt and Vale false-positive notes. Where it conflicts
   with this skill (`update_sp.py`, `.sphinx/version`, `canonical_sphinx`
   loading, `fetch-depth` for `sphinx_last_updated_by_git`, commented-out
   rediraffe config, single squashed commit, `ruff`/`black`), this skill and
   upstream Sphinx Stack 3.0 take precedence.
8. **Determine which official guide applies before starting**: the
   "new/extension-based" update guide applies if `docs/conf.py` already has
   `canonical_sphinx` in `extensions` (this is the common case for repos
   that did a prior Sphinx Stack upgrade at some point); the "legacy" guide
   applies to older repos that never adopted the bundle extension at all.
   Picking the wrong guide wastes significant time.
9. **Scan content for breaking-change triggers before starting**, so the
   true scope is known up front rather than discovered incrementally via
   build failures: `{tabs}`/`{tab}` directives (→ migrate to
   `{tab-set}`/`{tab-item}`), `:none:` role usage, `filtered-toctree`/
   `toc_filter_exclude`, and `:input:` option usage on `{terminal}` blocks.
   **Grep from multiple angles:** a missed `{tabs}` can silently drop
   content from the built HTML.
10. **Ask before running commands or making changes**, unless the user has
    explicitly asked for that specific change. Propose a diff first. Never
    open PRs or push — prepare the branches and the PR text; the user opens
    and pushes. Run everything from the repo root (`make -C docs <target>`,
    `grep ... docs`) rather than `cd docs`, so paths in output and commands
    stay unambiguous.
11. **Change only what the upgrade requires.** Don't improve, reword or
    restructure content along the way, even when it's clearly wrong (e.g. a
    section obviously copy-pasted from another page). Record such findings
    as follow-ups in the tracking doc instead. The same applies to
    pre-existing `make vale` errors: count and log them, don't fix them in
    the upgrade PRs.
12. **Don't rename existing MyST anchors/labels** (`(some-label)=`), even if
    they look inconsistent or a newer naming convention exists. Other repos
    and external sites may link to the generated `#fragment`s, and nothing
    in the build will tell you. A rename was made and then reverted in the
    snap-docs upgrade.
13. **Verify each stacked branch builds on its own**, not just the tip of
    the stack. Use a throwaway worktree
    (`git worktree add /tmp/<name> <branch>`) and run `make html` there.
    A fix that lives in a later branch than the change that needs it will
    make an earlier PR fail CI.

## Recommended phase plan

Each phase should end in a buildable state, with a commit proposed to the
user (see ground rules 4–5).

- **Phase 0 — Discovery.** Clone upstream at the target tag. Determine which
  guide applies (ground rule 8). Scan for content breaking-change triggers
  (ground rule 9). Document current `requirements.txt`/`conf.py` extensions,
  `.github/workflows/` inventory, and any already-customized templates/CSS.
  Create the tracking doc (untracked — ground rule 3).
  **Also run the repo's current `make html` on `main`, before changing
  anything, and count the warnings.** Old Makefiles build with
  `--fail-on-warning`, but Read the Docs often has `fail_on_warning: false`,
  so `main` can carry warnings that nobody has noticed. The 3.0
  `check-removed-urls.yml` workflow builds `main` strictly on every PR, so
  any warning on `main` fails that check on every PR, including all the
  upgrade PRs (see "PR structure and CI expectations" below). If there
  are warnings, plan to fix them first in a small separate PR against
  `main`.
- **Phase 1 — `requirements.txt` + `conf.py` extension list.** This
  necessarily includes switching the theme to Ulwazi in the same phase: the
  old `canonical_sphinx` bundle (which wrapped Furo) doesn't exist in 3.0,
  so there's no theme-neutral way to do the extension swap alone. Deeper
  theme branding/config (`html_context`, CSS, templates) can still wait for
  a later phase. See "Known breaking changes" below for the specific
  package renames/removals and new required config.
- **Phase 2/3 — Replace the old dev directory with `_dev`, merge the
  `Makefile`, merge `.gitignore`.** Can be done together. Re-apply any
  genuine customizations (vale config, wordlists, pa11y config) rather than
  deleting them outright — check each file for real customization vs. a
  stock, never-touched copy before deciding (see "Wordlist merging" below).
  Do a smoke build right after this phase — it's usually the first point at
  which `requirements.txt` is actually installable, so it's the first real
  opportunity to catch Phase 1 omissions.
- **Phase 4 — GitHub Actions workflows + markdown lint tool switch.**
  Diff **every** workflow file against upstream, not just the main CI
  entrypoint. See "Known breaking changes" and "Markdown lint switch"
  below.
- **Phase 5 — Ulwazi theme/branding rework.** `html_context` schema changes
  substantially; old Furo-era template overrides may be silently dead rather
  than erroring. See "Ulwazi `html_context` and templates" below.
- **Phase 6 — Build & verify.** Full sweep: `make html` (zero warnings,
  ideally with `--fail-on-warning` / `fail_on_warning: true` in
  `.readthedocs.yaml`), `make linkcheck`, spelling, inclusive-language
  (woke), style (vale), and PDF if the repo builds one. See "Final
  verification checklist" below.
- **Phase 7 — Cleanup.** Confirm no stray old-layout files remain (diff the
  repo's top-level doc directory listing against upstream's), remove dead
  config blocks left over from removed extensions, resolve any items
  deliberately deferred from earlier phases, check for files outside the
  docs tree (e.g. root `README`) that reference old paths.

Required CI check names change under 3.0 (e.g. a prefixed
"documentation-checks / Spell check" style name becomes a plain
"Documentation / Spelling check" style name) — this needs updating branch
protection rules in the repo's GitHub settings directly. It is not a file
change and cannot be done by editing the repo; flag it for the user to
action separately, in whichever phase workflow changes land.

## PR structure and CI expectations

Both completed upgrades were split into **three stacked PRs**, each
targeting `main` and each containing the previous one's commits:

1. **CI** (`ci/...`): only the `.github/workflows/` files, verbatim from
   upstream. Commit/title style: `ci: update workflows to sphinx stack 3`.
2. **Layout and config** (`layout/...` or `sphinx-stack-3-update`):
   `docs/_dev/`, `Makefile`, `conf.py`, `requirements.txt`,
   `.readthedocs.yaml`, `.gitignore`, `redirects.txt`, template overrides,
   plus the **minimum content fixes needed for this PR to build with zero
   warnings** (ground rule 13). Title style: `many: sphinx stack 3 update`.
3. **Content cleanup** (`content/...` or `docs/cleanup-after-update`):
   markdown-lint fixes, link/anchor/PDF fixes, README and other
   out-of-tree path fixes. Title style:
   `docs: cleanup after sphinx stack 3 update`.

Keep the description of each PR accurate to its own scope (e.g. don't
describe the layout PR as containing "editorial/content changes").

What to expect from CI on each PR, so you can warn the user up front:

- **Path filters.** `automatic-doc-checks.yml` and
  `markdown-style-checks.yml` only trigger on changes under `docs/**`. The
  CI-only PR therefore runs just the CLA check and `check-removed-urls`. If
  the doc checks are required in branch protection, they show as
  "Expected — Waiting for status" there and never resolve; the CI PR needs
  an admin bypass or a branch-protection update to merge.
- **`check-removed-urls.yml` builds twice: the PR merged into `main`
  (`compare`) and plain `main` (`base`), both with `make html`.** `base`
  uses `main`'s old strict Makefile, so any warning on `main` fails this
  check on **every** PR, including the CI PR. Fix it with a small separate
  PR against `main` merged before the stack, or accept the red check and
  merge in order.
- **Markdown lint fails on the layout PR** until the content PR's lint
  fixes land, because the layout PR brings in `pymarkdownlnt` and its
  config. That is expected; say so in the PR description.

Prefer `gh run view` and `gh api repos/<owner>/<repo>/actions/runs/<id>/jobs`
over pasted log URLs (they expire in about ten minutes). Grep logs for
`##[error]`, `make: ***`, `WARNING` and `build finished`.

## Known breaking changes / extension equivalents

These are the specific 3.0 changes that most repos will hit, independent of
any one repo's content:

| Old                                                                                                                                                              | New                                                                                                                                                                                                                                                                                                                                                      | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `canonical_sphinx` bundle extension                                                                                                                              | Unbundled: `ulwazi`, `myst-parser`, `sphinx-design`, `sphinxcontrib-jquery`, `sphinxext-opengraph`, `sphinx-rerediraffe`, `sphinx-config-options`, `sphinx-related-links`, `sphinx-roles`, `sphinx-terminal`, `sphinx-youtube-links`, `packaging`, `sphinxcontrib-svg2pdfconverter[CairoSVG]`, `sphinx-sitemap`, `sphinx-llm`, `sphinx-modern-pdf-style` | All ~14 are defaults now, not optional. Confirm the exact current list against upstream's own reference doc/sample `requirements.txt` at the target tag — don't trust this table blindly for a version newer than 3.0.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Furo theme                                                                                                                                                       | Ulwazi theme                                                                                                                                                                                                                                                                                                                                             | `html_theme = "ulwazi"`. Vanilla-Framework-based, not Furo-based — any CSS using Furo's `--color-*` custom properties will silently break (see cookie-banner note below).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `sphinx-tabs` (`{tabs}`/`{tab}`)                                                                                                                                 | `sphinx-design` (`{tab-set}`/`{tab-item}`)                                                                                                                                                                                                                                                                                                               | Must migrate manually, content-by-content.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `sphinx-contributor-listing`                                                                                                                                     | removed, no replacement                                                                                                                                                                                                                                                                                                                                  | If a template referenced it, that template is likely dead anyway (see Ulwazi section).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `sphinx-filtered-toctree`                                                                                                                                        | removed, no replacement                                                                                                                                                                                                                                                                                                                                  | Confirm no usage before treating as a non-issue.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `sphinx-last-updated-by-git`                                                                                                                                     | removed from defaults                                                                                                                                                                                                                                                                                                                                    | `sphinx-sitemap` handles `lastmod` instead; drop the old extension/package entirely.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `sphinx-reredirects`                                                                                                                                             | `sphinx-rerediraffe`                                                                                                                                                                                                                                                                                                                                     | Rename `sphinxext.rediraffe` → `sphinx_rerediraffe` in `extensions`; config keys become `rediraffe_branch`/`rediraffe_redirects`. Add `rediraffe_dir_only = True` if the repo builds with `-b dirhtml` (strips `/index.html` from redirect destinations) — easy to miss since it's a new key, not a rename. A `redirects = {...}` dict (sphinx-reredirects) with **external** targets moves into `redirects.txt` too: the 3.0 release notes say "Redirects, both internal and external, should be handled with the sphinx-rerediraffe extension". The line format `old-path https://full/url/` works (verified on snap-docs: the generated page redirects to the URL), though no doc shows it. **Inline `# comments` after a redirect line are rejected** by rerediraffe 0.1 ("line N of the redirects is invalid"), even though the Sphinx Stack "Redirect pages" how-to shows them. Put comments on their own line. |
| custom-written `{terminal}` directive with an `:input:` option (from the old, separate `canonical-sphinx-extensions` PyPI package's `canonical.terminal-output`) | `sphinx-terminal`'s own `{terminal}` directive                                                                                                                                                                                                                                                                                                           | **These are two different, independently-written extensions that happen to share a directive name.** This is a real breaking replacement, not a version bump: the new directive has no `:input:` option at all. Content model: the command goes as plain content at the top of the directive body, before a blank line; everything after the blank line is output. Check the actually-installed `sphinx-terminal` README for the exact current syntax (e.g. a `:copy:` flag may also be available) rather than assuming.                                                                                                                                                                                                                               |
| (new) `sphinx_llm`                                                                                                                                               | n/a                                                                                                                                                                                                                                                                                                                                                      | Generates `llms.txt`. Its markdown builder doesn't have renderers for every docutils node type (MyST frontmatter `meta` nodes, some admonition forms) — this is a documented, expected limitation (see the extension's own README/test suite), not a bug to chase. Suppress via `llms_txt_suppress_unknown_node_warnings`, scoped to the specific node types actually seen (e.g. `("meta", "admonition")`) rather than blanket `True`, so a genuinely new unknown-node warning in the future still surfaces. Don't "fix" this by rewriting custom-titled `{admonition}` blocks into plain `{note}`/`{warning}`/etc. — those directives render a fixed generic label with no support for a custom title, so doing so would silently strip real content. |
| (new) `sphinx-modern-pdf-style`                                                                                                                                  | n/a                                                                                                                                                                                                                                                                                                                                                      | If the repo builds PDF output (or ships its own `pdf.css`), set `set_modern_pdf_config = True` to keep PDF generation working — PDF branding/layout is handled via this extension's LaTeX config now, not via a CSS file.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

## Markdown lint switch (`markdownlint` → `pymarkdownlnt`)

Sphinx Stack 3.0's `markdown-style-checks.yml` workflow and `Makefile` switch
from `markdownlint` to `pymarkdownlnt`. Apply the resolutions below without
re-deriving them (source: the "Upgrade the Starter Pack" prompt, section
"pymarkdownlnt: known rule conflicts", commit `4bda8d2`). Editing
`_dev/.pymarkdown.json` is legitimate: the Sphinx Stack how-to "Run
documentation checks" → "Markdown lint check" says to configure rules there.

- **MD022 (`blanks-around-headings`) vs. MyST anchor-glued style.**
  `(label)=\n# Heading` (zero blank lines between anchor and heading) trips
  `lines_above_heading: 1`. Disable the rule:
  `"blanks-around-headings": {"enabled": false}` in `_dev/.pymarkdown.json`.
  Don't reformat the anchors. This also silences genuine MD022 hits; that's
  the accepted trade-off.
- **MD014 (`commands-show-output`).** If `$ ` prompts are a repo-wide
  convention (count fenced blocks starting with `$ `), disable the rule:
  `"commands-show-output": {"enabled": false}`. Otherwise, for a handful
  of hits, including `$VAR/...` placeholders that aren't commands, put
  `<!-- pyml disable-next-line commands-show-output -->` above the fence.
  If the hit is reported inside the block, wrap it in
  `<!-- pyml disable commands-show-output -->` …
  `<!-- pyml enable commands-show-output -->` instead. Never change the
  block's content to satisfy the linter: `\$` shows literally in code. The
  documented `${...}` exception doesn't work in `0.9.35`; check whether the
  pinned version has fixed this.
- Expect a first full-tree `make lint-md` run to also surface a batch of
  **genuine, pre-existing** MD032/MD031 violations (missing blank lines
  around lists/code fences). Fix these as real content bugs.

## Ulwazi `html_context` and templates

- **Old Furo-era template overrides may be silently dead, not erroring.**
  Ulwazi uses `sections/header.html`, `sections/footer.html`, etc., so a
  bare `_templates/header.html` is no longer included, without any error or
  warning. Check `sections/` in the installed theme for the current names.
- **Favicon parity can regress silently when moving from `.sphinx/` to the
  3.0 layout.** A repo can build cleanly while losing the favicon in deployed
  pages. Check for legacy assets such as `docs/.sphinx/_static/favicon.*` and
  migrate them to `docs/_static/`. In `docs/conf.py`, set
  `html_favicon = "_static/favicon.png"` (or the matching extension), and
  ensure `html_static_path` includes `"_static"` when the repo's config does
  not already do so. Verify with a local build by checking generated HTML
  includes a favicon link (`rel="shortcut icon"` or `rel="icon"`), not just
  by relying on a green build.
- **`html_context` keys changed substantially.** Diff every key the repo
  currently sets against both upstream's sample `conf.py` and the installed
  theme's `_configure_html_context()` in `ulwazi/__init__.py`. The sample
  only shows common keys, not all the defaults.
  - Newly required, rendered unconditionally with no `{% if %}` guard:
    `logo_title`, `logo_link_URL`, `logo_img_URL`; unset, they leave an
    empty logo area. Without a product logo, ask the user whether to use
    upstream's Canonical defaults.
  - `license`: footer only renders this section if set; derive the correct
    value from the repo's actual license file, not by guessing.
  - `tag_id` (Google Tag Manager ID): if unset, Ulwazi uses a shared
    default. **If the repo had its own GTM ID (e.g. in a dead template
    override), set it here** or analytics silently go to the shared one.
  - `feedback`: a single flag that bundles _four_ controls together — the
    "give feedback" button, edit-this-page link, view-source link, and the
    light/dark theme toggle. Enabling only some requires overriding
    `sections/feedback.html` (see next bullet).
  - Drop `sequential_nav` and `display_contributors` after confirming by
    grep that the installed theme doesn't use them (Furo-era features).
- **Sidebar depth is capped by the root toctrees' `:maxdepth:`.** Ulwazi
  builds the sidebar without its own `maxdepth`, so Sphinx uses each
  toctree's `:maxdepth:` (Furo didn't). A `:maxdepth: 2` on the root
  `index` hidden toctrees cuts the sidebar at two levels. Remove or raise
  it, then compare sidebar depth with the pre-upgrade site, using
  `make clean html` (incremental builds keep old sidebars):
  `grep -o 'toctree-l[0-9]' _build/<deep/page>/index.html | sort | uniq -c`.
  `localtoc_max_depth` only affects the on-page TOC. This isn't documented
  upstream; record a follow-up to report it.
- **Customizing the feedback button's destination** (e.g. GitHub's
  issue-template chooser, `{github_url}/issues/new/choose`): copy the
  installed Ulwazi version's `sections/feedback.html` verbatim into
  `_templates/sections/feedback.html` and change only the `<a href>` line.
  This keeps the other three controls as theme defaults. Ulwazi's
  troubleshooting page ("Legacy `_templates/header.html` and `footer.html`
  overrides do nothing", ulwazi#204) recommends this approach. Link the
  exact tag in the PR (e.g.
  `https://github.com/canonical/ulwazi/blob/1.0.3/ulwazi/theme/ulwazi/sections/feedback.html`),
  confirm the one-line difference with `git diff --no-index`, and re-diff
  whenever Ulwazi is bumped. Delete any old JS mechanism that targeted
  Furo selectors (e.g. `_static/js/issue-links.js`) after confirming by
  grep that its selector no longer exists. Ulwazi has no setting for the
  link destination yet (as of 1.0.3; check ulwazi#185 first, which
  proposes a URL in `html_context["feedback"]`); record a follow-up to
  switch to it once it lands.
- **Vendored cookie-banner CSS/JS may be stale or actively broken.**
  Upstream's own sample `conf.py` doesn't vendor `cookie-banner.css`/
  `bundle.js` locally — it references Canonical's centrally-hosted copies by
  URL. If a repo has local vendored copies instead, check whether they're
  merely stale (compare against the currently-hosted versions at the exact
  URLs upstream references) or actively broken: CSS using Furo-specific
  custom properties (`--color-code-background`, `--color-link`, etc.) will
  silently fall back to browser defaults under Ulwazi's Vanilla-Framework
  base, since those properties don't exist there. If broken or meaningfully
  stale, adopt upstream's exact pattern (delete the local copies, reference
  the hosted URLs, copy upstream's own file-level comments verbatim) rather
  than patching the local fork — it will just drift again.
- **Check for a locally-referenced but nonexistent `pdf.css`.** A stale
  `html_css_files` entry pointing at a `css/pdf.css` that no longer exists
  anywhere in the repo or in `sphinx-modern-pdf-style`'s own assets is a
  common leftover — PDF styling under 3.0 is handled via LaTeX config
  (`set_modern_pdf_config`), not a CSS file. Remove the dead entry.

## Wordlist / vocabulary merging

Repos upgrading from the old `.sphinx/` layout commonly have **two**
wordlist files (one at the repo's docs root, one inside the old dev
directory). Don't assume which one is "the real, customized one" by file
location alone — check actual content and size; the smaller, more
generic-looking file is sometimes the stock starter-pack copy, never
customized, and the larger, more domain-specific-looking one (wherever it
lives) is the one that's actually load-bearing. Merge as a deduplicated
union rather than picking one and discarding the other — there's no
functional downside to extra accepted vocabulary entries, only to missing
ones (a false style/spelling failure on real content).

## Remote-hosted image pitfalls

- **A literal `%` (e.g. from URL-encoded `%20` in an old local filename
  carried into a remote asset URL) breaks PDF/LaTeX builds.** Sphinx's LaTeX
  writer passes remote image paths through close to verbatim into
  `\includegraphics`-family macros, and `%` is a LaTeX comment character —
  each occurrence truncates its own macro argument mid-paragraph. Symptom:
  `Runaway argument?` errors in the latexmk log, and often page-count
  cross-references never resolving (e.g. "Page X of ??" throughout the
  output, because the build destabilizes before the final pass completes).
  Fix by re-hosting the affected images locally with clean filenames.
- **A Vale rule forbidding remote images (e.g.
  `Canonical.0NN-no-external-images`) may load but never fire.** Check it
  by running vale on a file with a known remote image and looking for the
  rule ID in the output (`vale ls-config` only shows it's registered). If
  it doesn't fire, use grep to find remote images.

## Common content warnings and PDF fixes

Seen on snap-docs; expect similar ones elsewhere. Fix them minimally.

- **"Non-consecutive header level increase; H1 to H3"** (often from a
  `.md.rst` include): fix the heading levels in the source file, nothing
  else.
- **"Lexing literal_block … as "json" resulted in an error"**: code blocks
  labelled `json` that contain `...` or other elisions. Change the
  language to `text`; don't edit the example.
- **Empty link text** (`[](target)`) and link text that renders badly:
  give it explicit text, following the repo's own terminology (e.g.
  snap-docs uses "Snapd" for the daemon).
- **`??` in the PDF** comes from references LaTeX can't resolve:
  - a `{ref}` or link to a page's root (e.g. a glossary pointing at the
    main index): use `{doc}`Title </index>`` instead; it renders the same
    in HTML;
  - hand-written tables of contents that link to `<span id=…>` anchors:
    remove the manual ToC, keep the `<span>` anchors so existing external
    links still work.
- **`Runaway argument?` in the LaTeX log**: see "Remote-hosted image
  pitfalls" above. Re-hosting the image locally under `docs/images/` with a
  clean filename fixed it on snap-docs.
- **`make pdf` with an absolute `DOCS_BUILDDIR`** exits 1 after the PDF has
  been built, because the upstream Makefile prefixes the path with `./`.
  It's an upstream quirk; check the PDF exists, don't patch the Makefile.
- Check `make pdf` output for `??` explicitly
  (`pdftotext <file>.pdf - | grep -c '??'`), not just the exit code.

## `requirements.txt` / venv gotchas

- When replacing a bundle package (like `canonical-sphinx[full]`) with its
  unbundled equivalent package list, it's easy to under-count — packages
  needed only for specific `make` targets (e.g. `sphinx-autobuild` for
  `make run`'s live-reload server, the `vale` Python wrapper for
  `make vale`/`make spelling`/`make woke`) are easy to miss if they aren't
  exercised until a later phase. Diff the full package list against
  upstream's actual `requirements.txt` at the target tag line-by-line, not
  just the `extensions` list in `conf.py`.
- **Verify every new requirements line actually resolves on PyPI** before
  adding it — upstream's own `requirements.txt` can contain a genuine
  typo/bug (a package name that 404s on PyPI). `pip install -r
requirements.txt` resolves the whole file before installing anything, so
  one bad line blocks every package in the file, not just itself. Check
  each new/renamed line with `pip index versions <name>` or the PyPI JSON
  API before trusting a straight copy.
- **A stale `.venv` can mask exactly this kind of omission.** The Sphinx
  Stack `Makefile` only runs `pip install` when the venv is first created,
  not after later `requirements.txt` edits. After any such edit, recreate
  the venv or re-run `pip install` into it. Don't change the Makefile to
  fix this without asking the user.

## GitHub Actions workflows

- Diff **every** file under `.github/workflows/`, not just the main CI
  entrypoint — 3.0 both changes and adds files.
- The 3.0 main CI workflow typically becomes a self-contained matrix job
  (not a reusable-workflow-caller pattern) — if the repo's existing copy
  uses a different pattern, confirm which direction the diff actually goes
  before "fixing" it; don't assume which pattern is newer without checking.
- New files typically appear (e.g. a CLA-check workflow, a check for removed
  URLs) — add these verbatim from upstream.
- **A workflow that exists to test the Sphinx Stack template repo's own
  dependency builds does not belong in downstream consumer repos** — check
  the official update guide's "clean up" section for exactly which files
  are Sphinx-Stack-internal-only and should be deleted, rather than kept
  "just in case."
- Style/vale-specific periodic checks are typically **not** covered by the
  new main CI workflow's reusable logic (which tends to cover spelling/
  inclusive-language/linkcheck only) — keep them as a separate workflow if
  the repo had one, rather than assuming the new main workflow subsumes it.
- Don't blindly delete files flagged as "safe to delete" in a generic
  upstream cleanup list (e.g. a PR template) without first confirming the
  repo's copy isn't genuinely, deliberately customized — the generic list
  assumes an untouched stock copy.
- Keep the upstream workflows verbatim, including what they leave out:
  don't re-add `workflow_dispatch` or other triggers the old workflows had,
  unless the user asks.

## `.readthedocs.yaml` and `conf.py` decisions made in both upgrades

- `.readthedocs.yaml`: set `fail_on_warning: true`, and keep the repo's
  existing customizations (`post_checkout` cancel-build logic, `formats:
  pdf`, commented-out jobs). Before turning it on, make sure the build has
  zero warnings, or RTD builds start failing.
- External redirects from a `redirects = {...}` dict go into
  `docs/redirects.txt` (see the rerediraffe row above).
- Don't add `"https://github.com"` to `linkcheck_ignore` just to make
  linkcheck quieter; GitHub links should still be checked. Handle real
  rate-limit failures individually.
- Upstream's `requirements.txt` at tag `3.0` lists `rst2html`, which 404s on
  PyPI; leave it out (see the `requirements.txt` section). Check whether a
  newer tag has fixed this.

## PR descriptions

- Group files as **verbatim from upstream** (reviewers can skip: workflows,
  `docs/Makefile`, `docs/_dev/*`) or **adapted from upstream** (review:
  `.readthedocs.yaml`, `docs/.gitignore`, `conf.py`, `requirements.txt`,
  `redirects.txt`, template overrides).
- Use lists, not tables, in this format:
  ``- [`path`](link to the file in the PR); upstream: [`sphinx-stack/path`](link to the file at the upstream tag)``.
  The PR-side link can point to the fork at the PR's head commit (stable)
  or to the PR's "Files changed" anchor
  (`/pull/<n>/files#diff-<sha256 of the path>`, always latest).
- State the PR's expected CI failures and why (see "PR structure and CI
  expectations").
- Check anything you cite from other repos via the GitHub API rather than
  recalling it.

## Final verification checklist (Phase 6/7)

Run and confirm clean, in roughly this order:

1. `make html` (ideally with warnings-as-errors on) — zero warnings.
2. `make lint-md` (pymarkdownlnt) — zero errors.
3. `make spelling` (vale) — zero errors. If an open PR already fixes
   spelling under the old tooling, take only its content and wordlist
   changes, not its tooling/config, then re-run `make lint-md` (it may
   revert earlier lint fixes).
4. `make woke` (inclusive language) — zero errors.
5. `make vale` (style) — zero errors.
6. `make linkcheck` — zero _new_ broken links (counts vary with rate
   limiting).
7. If the repo builds PDF: confirm cross-references and page numbers
   resolve, not just the exit code (see "Remote-hosted image pitfalls").
8. Diff the doc tree's top-level file/directory listing against upstream's
   to confirm no stray old-layout files remain.
9. Check for old-path references **outside** the docs tree too (e.g. a
   repo-root `README`).
10. Stop any leftover `make run` server first; it can make later commands
    (especially `make linkcheck`) stall.
11. Re-run the whole checklist on the **final** commit of each branch after
    any late edit, however small. Don't report results from an earlier
    run as current; if something wasn't re-run, say so.
12. Build each stacked branch on its own in a worktree (ground rule 13),
    and remove the worktrees afterwards (`git worktree remove`).
13. After rebasing or squashing, confirm the final tree is unchanged with
    `git diff <old-tip> <new-tip>` (should be empty), and update any commit
    hashes recorded in the tracking doc.

## What's genuinely repo-specific (don't carry over blindly)

Treat these as decisions to make fresh per-repo, not defaults to copy:
whether to keep a local vs. upstream-hosted cookie-banner asset, the exact
`logo_*`/`tag_id`/`license` `html_context` values, which `feedback` behavior
is wanted, which wordlist entries are genuinely in-use vs. generic cruft,
and any PDF/branding asset choices. Repo style rules (e.g. "Snapd" vs
`snapd` in snap-docs) also stay with the repo. The _process_ of finding and
deciding these is reusable; the specific values are not.
