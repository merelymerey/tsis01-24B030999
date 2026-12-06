---
id: 6
date: 2026-11-27
tool: Claude Code (Anthropic CLI, terminal)
model: Claude Fable 5.2
stage: refactoring
---
## Prompt summary

Remove duplication: generate the PHP config from content, placeholders for limits, build validation, dead code

Recording notes: Prompt: the "Exact prompt" section below. The agent's complete final report follows, unedited.

## Exact prompt

````text
Refactor `/Users/admin/personal-site` to remove the duplication and fragility listed below without changing what visitors see or how the form behaves. The defects from `ai/04-debugging-prompt.md` are already fixed; do not undo them.

## Context to read

`AGENTS.md` (the rule "every visible string lives in `content/<lang>.json`" is the reason for this step), `docs/03-design.md`, `build.py`, `src/contact.php`, `src/assets/js/main.js`, `src/assets/css/style.css`, `content/*.json`, `tests/test_site.py`, and review findings 3, 13, 17, 18, 19 and 21 in `ai/03-review-response.md`.

## Changes

1. **Single source for server texts and limits (finding 3, 13).** `src/contact.php` hard-codes its localised result-page strings, the GitHub URL, the language list and the five length limits. Move the strings into `content/<lang>.json` under a new `result` key (same keys in all three files), and have `build.py` write a generated `dist/contact.config.php` that returns one PHP array with the texts, limits, languages and GitHub URL taken from `content/*.json` and `shared.json`. `contact.php` loads it with `require __DIR__ . '/contact.config.php'`. Generate PHP string literals safely: single-quoted, with backslash and single quote escaped. Deny direct web access to `contact.config.php` in `src/htaccess/root.htaccess`. The external link on the result page must follow the project convention (`target="_blank"`, `rel="noopener noreferrer"`, new-tab note from content).
2. **Hints that cannot drift (finding 3).** The hint and validation strings repeat the numeric limits in prose. Replace the numbers with `{min}` and `{max}` placeholders in the content files and substitute them from `shared.json` in `build.py` (and from the config in PHP).
3. **Validation limits rendered once (finding 18).** Remove `data-min` / `data-max`; read `minLength` / `maxLength` in `main.js`.
4. **Build validation and atomic output (finding 17).** Before rendering, check that every subject, project, page id and status in `shared.json` has matching content keys in all three languages and that no content subject or project is missing from `shared.json`; fail with a clear `BuildError` message. Build into a temporary directory and replace `dist/` only on success.
5. **Asterisk (finding 19).** Take the required-field marker from one place so the note and the marker cannot disagree.
6. **Dead code (finding 21).** Remove CSS classes without rules or rules without elements, the duplicate colour declaration, and unused function parameters.

## Rules

- Behaviour-preserving: apart from the generated config file, the placeholders being filled in, and removed unused attributes and classes, the built HTML must be the same as before. Diff `dist/` before and after and explain every difference in the report.
- Update tests that read the old PHP constants so they check the generated config instead; add a test that the config exists, contains the limits from `shared.json` and all `result` keys for the three languages, and is denied by `.htaccess`. The suite must pass.
- Update the repository map in `AGENTS.md` and the architecture section of `docs/03-design.md` for the generated file.
- PHP cannot be run here: re-read every PHP line you touch and state that you did.
- Do not commit.

## Report back

What changed per item, the `dist/` diff summary, test count and result, and anything unverified.
````

## Complete response

The refactoring from `ai/05-refactoring-prompt.md` is done in `/Users/admin/personal-site`, nothing committed. The suite passes: 60 tests, OK (57 before, 3 added). PHP is not installed here, so `contact.php` and the generated config were never executed.

## What changed per item

**1. Single source for server texts and limits (findings 3, 13)**
- `build.py` now writes `dist/contact.config.php`: one returned array with `langs`, `default_lang`, `github_url`, `limits` (the five ints) and `texts` per language.
- `src/contact.php` loads it with `define('CONFIG', require __DIR__ . '/contact.config.php');`. The `TEXT` table, `LANGS`, `DEFAULT_LANG`, `GITHUB_URL` and the five limit constants are gone; `RATE_SECONDS`, `MAX_BODY_BYTES` and `MAX_STORE_BYTES` stay.
- PHP string literals are single-quoted with backslash and quote escaped (`php_string` in `build.py`).
- `src/htaccess/root.htaccess` denies the file with a `<Files "contact.config.php">` block (Apache 2.4 and 2.2 forms).
- The result-page GitHub link now has `target="_blank"`, `rel="noopener noreferrer"` and the hidden new-tab note from `a11y.new_tab`.
- **Deviation:** the new top-level `result` key holds only five strings (`title_ok`, `title_fail`, `invalid`, `method`, `back`). The other three server texts were already identical to `contact.form.success`, `error_rate` and `error`, so the config takes them from there instead of copying them into `result`.
- I checked by script that every moved string equals the old PHP literal.

**2. Hints that cannot drift**
- Hint and validation strings use `{min}` / `{max}`, filled in `build.py` from `shared.json`.
- `result.invalid` names all five limits, so it uses `{name_min}`, `{name_max}`, `{contact_max}`, `{message_min}`, `{message_max}`; PHP fills these from the config (`fill_limits`).
- An unknown placeholder fails the build.

**3. Limits rendered once (finding 18)**
- `data-min` / `data-max` are removed; `main.js` reads `field.minLength` / `field.maxLength` (treating -1 as absent).

**4. Build validation and atomic output (finding 17)**
- `validate_shared` and `validate_ids` check pages, subjects, statuses and projects against all three languages, and the reverse for subjects and projects. They also check that the limits are positive ints.
- The build goes into a `.dist-new-*` directory next to `dist/` and is swapped in only on success; `.gitignore` covers leftovers.
- On a scratch copy, eight broken inputs each gave a one-line `Build failed: …` message, and a mid-build failure (missing assets directory) left `dist/` untouched with no leftover directory.

**5. Asterisk (finding 19)**
- The marker is `form.required_marker` in `content/shared.json`; `required_note` uses `{marker}`, and the label marks render the same value.

**6. Dead code (finding 21)**
- Removed classes without rules: `hero-text`, `subject-body`, `status-in-progress`, `icon-menu`, `project-link`.
- Removed the `.button[disabled]` selector (no such element exists).
- Removed unused parameters: `lang` from `render_education` and `render_projects`, `shared` and `lang` from `render_activities`, `css_class` from `external_link`. The `RENDERERS` dict became `render_page()`.
- **Not removed:** the "duplicate" colour in `.card .badge`. The finding is wrong: without it `.card p` (muted) overrides `.badge`, and the badge would change colour. I left a comment saying so.
- `privacy` now has a rule from the defect fixes, so it stays.

**Docs:** the `AGENTS.md` repository map and conventions, and the architecture section of `docs/03-design.md`, describe the generated file and the placeholders.

## `dist/` diff
- **New:** `contact.config.php`.
- **17 HTML files:** `index.html` and `404.html` are byte-identical. The 15 language pages differ only by the five removed classes and, on the contact pages, the removed `data-min` / `data-max`. I confirmed this by stripping exactly those from the old build and comparing: 0 files differ. Filled placeholders give the same text as before.
- **`contact.php`, `main.js`, `.htaccess`:** the source changes above.
- **`style.css`:** one selector removed, one comment added.
- **Result page (PHP, not in the static diff):** the GitHub link gains `target="_blank"` and the new-tab note; the texts are otherwise the same.

## Tests
- Tests that read the old PHP constants now parse the generated config with a small parser in the test file.
- Three new tests: the config (exists, limits, all `result` keys for three languages, denied by `.htaccess`), PHP string escaping round-trip, and the result-page link convention. Existing tests were extended for the marker, the absence of `data-min` / `data-max`, and no numbers in hint strings.
- Six deliberate regressions on a scratch copy each failed the expected test.

## Unverified or left alone
- **PHP:** I re-read every touched line of `src/contact.php` (header comment, `define('CONFIG', …)`, `fill_limits`, `respond`, language selection, the limit checks) and the generated config. `define` with an array needs PHP 7.0 or newer; the file already needed 7.1.
- **Hosting:** whether InfinityFree allows `<Files>` in `.htaccess` is untested; it is the same directive class as the existing `<FilesMatch>`.
- **Browser:** `main.js` passes `node --check` only; `minLength` / `maxLength` were not exercised in a browser.
- **Kazakh suffixes:** "{min}-ден" and "{min}-нан" follow vowel harmony for the current numbers (2, 10). A changed limit may need the suffix edited by hand.
- **Rate period:** "30 seconds" and "half a minute" in the privacy and rate texts are still prose beside `RATE_SECONDS`; this was outside the listed limits. The existing test still ties the privacy text to the constant.
- **Other docs:** `README.md` and `docs/diagrams/component.puml` do not mention the generated config; they were not in scope.

## Output used

Generated `contact.config.php`, `{min}`/`{max}` placeholders, atomic build, 60 tests

## Problems found

The agent correctly refused one requested removal (the "duplicate" colour)

## Changes made

Kept the rule with a comment

## Verification sources

Byte-level diff of `dist/` before and after; test suite
