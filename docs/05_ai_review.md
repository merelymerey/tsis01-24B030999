# T7. AI workflow and agentic review

## Vibe-coding platform and record

**Platform:** Claude Code (Anthropic's coding agent, run in the terminal on the author's computer), model Claude Fable 5.2 for exchanges 1 to 6 (2026-11-24 to 2026-11-27) and Claude Opus 5.5 for exchange 7 (2026-12-06, repository restructuring). No paid subscription was bought for the assignment and no other AI tool was used.

| # | File | Stage | Date | Prompt summary |
|---|---|---|---|---|
| 1 | `ai/exchange-01.md` | planning | 2026-11-24 | Read the assignment, ask questions first, then complete every requirement |
| 2 | `ai/exchange-02.md` | implementation | 2026-11-27 | Generate the first version from `AGENTS.md`, requirements, design and a fixed list of facts |
| 3 | `ai/exchange-03.md` | testing | 2026-11-27 | Write a standard-library test suite mapped to AC-01 to AC-15 and the NFRs; mutation-check it |
| 4 | `ai/exchange-04.md` | review | 2026-11-27 | Agentic review of v0 against requirements, security, accessibility and maintainability; read-only |
| 5 | `ai/exchange-05.md` | debugging | 2026-11-27 | Fix 12 verified defects, each with a failing regression test first |
| 6 | `ai/exchange-06.md` | refactoring | 2026-11-27 | Remove duplication: generate the PHP config from content, placeholders for limits, build validation |
| 7 | `ai/exchange-07.md` | implementation | 2026-12-06 | Move the project into the course template, add the automated-check markers, produce the submission package |

Between exchanges 6 and 7 the author asked several times, in free text, to make the site "more beautiful" (as a landing page, without ornament, with another palette and a photo of KBTU). Those short design requests are described in the commit history (`b75f80b` to `3715e3a`) but their exact wording was not saved, so they are not counted as exchanges.

## Context given to the agent

Prompts 2 to 6 were written as context-engineered briefs rather than one-line requests. Each one gave:

- **Repository map and conventions:** `AGENTS.md` (scope, map, commands, content rules, acceptance criteria for any change).
- **Requirements with IDs:** `docs/01_requirements.md` (FR, NFR, AC); the review and fix prompts cite finding numbers and AC IDs.
- **Constraints:** InfinityFree facts (PHP only, no mail, `.htaccess`, HTTPS on the subdomain), no dependencies, no third-party requests, truthful content only, a closed list of facts about the author.
- **Relevant files:** the exact files to read or change, and what must not be undone.
- **Output format:** for the review, a numbered list with severity, axis, file and line, failure scenario and fix, and "only report what you verified".

## Review findings

The review agent (exchange 4) reported 23 findings and 6 unverified hosting assumptions on tag `v0-first-output`. Every finding was opened in the code at the cited line before a decision was made.

| ID | Suggestion | Decision | Reason | Evidence (commit, file, test) |
| --- | --- | --- | --- | --- |
| R-01 | Finding 1: keep the form's `role="status"` region rendered while empty, so results are announced | accepted | `style.css` really had `.form-status:empty { display: none }`; a live region inserted together with its text is often not announced (AC-10, AC-11) | commit `72cc3b9`, `site/assets/css/style.css`, `test_ac10_ac11_status_region_stays_rendered_while_empty` (D-01) |
| R-02 | Finding 7: the language switch's accessible name must contain its visible label | accepted | `build.py` hid `KK` with `aria-hidden`, failing WCAG 2.5.3 | commit `72cc3b9`, `build.py`, `test_nfr03_language_switch_name_starts_with_visible_label` (D-02) |
| R-03 | Finding 9: reject cross-site POSTs by checking `Origin` | accepted | No origin check existed in `contact.php` | commit `72cc3b9`, `site/contact.php`, `test_nfr05_cross_site_posts_are_rejected` (D-05) |
| R-04 | Findings 10, 11: turn off `display_errors`; strip invisible format characters before measuring length | accepted | Neither `display_errors` nor `\p{Cf}` appeared in the file | commit `72cc3b9`, `site/contact.php`, `test_nfr05_php_errors_are_not_displayed`, `test_nfr05_format_characters_are_stripped_before_measuring` (D-06, D-07) |
| R-05 | Findings 3, 13, 17, 18, 19: remove texts and limits typed into PHP; generate them from `content/`; validate build inputs | accepted | 24 strings and 5 limits were duplicated in PHP against the project's own rule | commit `bfebce9`, `build.py`, `src/contact.config.php`, `test_nfr05_generated_form_config` |
| R-06 | Findings 4, 22: gendered Russian name forms; introduction overstated experience | accepted | Oblique-case forms stated a gender the author had not chosen; "I build backend services" went beyond the facts | commit `72cc3b9`, `content/*.json`, `test_nfr08_russian_name_stays_in_the_nominative`, `test_nfr08_reviewed_wording_is_not_reintroduced` (D-11, D-12) |
| R-07 | Finding 2: cap the message file **and** add a global limit of about 20 messages per hour | corrected | The 1 MB cap and "record the rate hit only after a successful store" were implemented. The global counter was left out: one spammer would lock the form for every real visitor, which is worse than the problem; the cap already bounds the damage | commit `72cc3b9`, `site/contact.php`, `test_nfr05_rate_hit_is_recorded_only_after_a_successful_store` (D-04) |
| R-08 | Finding 5: rename the honeypot `website` and answer a tripped honeypot with a fake success | corrected | Renamed to `hp_field`. The fake success was not adopted: a real visitor whose password manager filled the field would be told the message was saved when it was not, breaking AC-11 | commit `72cc3b9`, `test_ac09_honeypot_has_a_neutral_name`, hosted check T-08 (D-03) |
| R-09 | Finding 6: the privacy statement promised more than the code about the address hash; reword it or truncate the hash | corrected | Both sides changed: the code now prunes on every request and renews the salt; the statement says plainly the hash can stay longer when nobody visits | commit `72cc3b9`, `test_ac14_address_hash_statement_matches_the_handler` (D-08) |
| R-10 | Finding 12: add `Strict-Transport-Security` for one year | rejected | The certificate of the free subdomain is issued and renewed by the host, outside the author's control. If it lapses, HSTS removes the browser's "proceed anyway" path for a year. The HTTPS redirect covers the realistic risk for a site with no login | `site/htaccess/root.htaccess` keeps the redirect only; hosting limitations in `docs/06_deployment.md` |
| R-11 | Finding 21 (part): remove the "duplicate" colour on `.card .badge` | rejected | The finding is wrong: `.card p` (0,1,1) beats `.badge` (0,1,0), so without it the badge text turns grey. The refactoring agent reached the same conclusion independently | comment above the rule in `site/assets/css/style.css`; `ai/exchange-06.md` |
| R-12 | Finding 14: add header and footer to the gateway and 404 pages | rejected | These are deliberately minimal single-purpose pages; the requirement was over-stated, so FR-10 and AC-13 were narrowed to the 15 content pages instead | commit `31273f6`, change log in `docs/01_requirements.md` |
| R-13 | Finding 8: a rejected post without JavaScript loses the typed text | rejected (deferred) | The host's own anti-bot check needs JavaScript, so a visitor without JavaScript never reaches the form; recorded as a known limitation | `docs/06_deployment.md`, hosting limitations |
| R-14 | Finding 16: `hreflang` alternates use relative URLs | accepted | Absolute URLs are required by search engines; resolved by setting `site_url` once the subdomain existed | commit `5ebb680`, `content/shared.json` |

Totals: 7 accepted (R-01 to R-06, R-14), 3 corrected (R-07 to R-09), 4 rejected (R-10 to R-13).

## How the findings were verified

- For each finding the cited file and line were opened and the pattern was searched with `grep`; a finding was acted on only if the code really behaved as described.
- Every accepted or corrected fix got a regression test that failed before the fix and passed after it (exchange 5 shows the red-then-green runs).
- PHP was not installed locally, so the server paths were exercised on the host instead: hosted checks T-05 to T-08 and T-13 in `docs/tests.csv`.

## Overall judgement

- **Where the AI was reliable:** consistent structure across 15 pages; mutation-checked tests; real accessibility and security defects found in its own first draft when asked to review along explicit axes.
- **Where it was not:** it could not run PHP, so server code was verified by reading and then on the host; it over-claimed in the biography until given the exact facts; one review finding was simply wrong (R-11); its Kazakh needs a native speaker's check.
- **What the author decided, not the AI:** every accept / correct / reject decision above, the content facts, the design direction, and which hosting risks to accept.
