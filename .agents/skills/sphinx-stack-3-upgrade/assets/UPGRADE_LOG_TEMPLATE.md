<!-- vale off -->

# Sphinx Stack 3.0 upgrade log

Tracking doc for updating this repo's documentation build to Sphinx Stack
3.0. **Not part of the published docs. Not committed to git** — add this
filename to `.gitignore` before writing anything else into it (see the
"Ground rules" section of the `sphinx-stack-3-upgrade` skill). Delete this
file once the upgrade is complete and merged.

## References

- Release notes: https://github.com/canonical/sphinx-stack/releases/tag/<TARGET_TAG>
- Update guide used: [Update the new Sphinx Stack](https://documentation.ubuntu.com/sphinx-stack/latest/how-to/update-sphinx-stack/new-sphinx-stack/) or the [legacy guide](https://documentation.ubuntu.com/sphinx-stack/latest/how-to/update-sphinx-stack/legacy-sphinx-stack/) — record which one applies and why (see skill ground rule 8).
- Theme guide: [Configure the Ulwazi theme](https://documentation.ubuntu.com/sphinx-stack/latest/how-to/switch-to-ulwazi/)
- Upstream reference checkout: `git clone https://github.com/canonical/sphinx-stack.git`, tag `<TARGET_TAG>` (commit `<SHA>`).

## Starting state (findings)

- Current Sphinx Stack generation / theme / dev-dir layout.
- `requirements.txt` contents (verbatim).
- `conf.py` `extensions` list (verbatim).
- `.github/workflows/` inventory.
- Content scan results for breaking-change triggers (see skill ground rule 9):
  `{tabs}`/`{tab}`, `:none:` role, `filtered-toctree`/`toc_filter_exclude`,
  `:input:` on `{terminal}`.
- Any pre-existing custom CSS/templates and what they do.
- Warning count of the current `make html` on `main` (see skill Phase 0).
  If non-zero, list them; they need a separate fix PR before the stack.
- `make vale` error count on `main` (pre-existing; log, don't fix).

## PRs

| PR | Branch | Head commit | Expected CI failures |
| -- | ------ | ----------- | -------------------- |
| CI | | | |
| Layout and config | | | |
| Content cleanup | | | |

## Follow-ups (outside the upgrade PRs)

- [ ] Branch protection: update required check names after the CI PR
      merges (user action).
- [ ] Replace the `sections/feedback.html` override with a config setting
      once ulwazi#185 lands (if the repo overrides it).
- [ ] (content problems found but deliberately not fixed, pre-existing
      vale errors, etc.)

## Breaking changes from the release notes relevant to this repo

- [ ] (one checkbox per relevant item from the release notes, with the
      resolution/decision once addressed)

## Phase plan

- [ ] Phase 0 — Discovery + this tracking doc.
- [ ] Phase 1 — `requirements.txt` + `conf.py` extension list (necessarily
      includes the theme swap).
- [ ] Phase 2/3 — Replace old dev dir with `_dev`, `Makefile` merge,
      `.gitignore` merge.
- [ ] Phase 4 — GitHub Actions workflows + markdown lint tool switch.
- [ ] Phase 5 — Ulwazi theme/`html_context` rework.
- [ ] Phase 6 — Build & verify.
- [ ] Phase 7 — Cleanup; delete this tracking doc once merged.

## Change log

### <DATE> — Phase 0

- ...

(Continue with one dated entry per work session/phase. Record: what was
found, what was decided, why, what was verified, and anything deferred with
an explicit reason. Record dead ends and corrected mistakes too — they are
often the most valuable entries for the next person/agent.)
