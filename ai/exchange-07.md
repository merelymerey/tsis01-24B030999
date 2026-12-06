---
id: 7
date: 2026-12-06
tool: Claude Code (Anthropic CLI, terminal)
model: Claude Opus 5.5
stage: implementation
---
## Prompt summary

On the deadline day, with the course's submission guide published, the author asked the agent to finish TSIS #01 in the required format: move the existing project into the `tsis01-<StudentID>` template, satisfy the website rules for the automated check, and produce the submission package.

Recording notes: the author's message attached three local paths (the assignment slides, the submission guide and the empty course template) and the Microsoft Forms link of the assignment. The form link is replaced by `[MS Forms link]` below because it carries a personal submission identifier. The agent asked the author four questions during the session (group, manual testing, teacher checkpoints, who uploads to the host); the answers are summarised under "Complete response".

## Exact prompt

````text
[MS Forms link]
  /Users/admin/Downloads/Lesson\ 14\ -\ Software\ Engineering\ -\ TSIS\ 01\ \(3\).pdf  /Users/admin/Downloads/TSIS\ \#01\ Submission\ Guide\ 1.pdf /Users/admin/Downloads/tsis01-StudentID lets compete this tsis
````

## Complete response

The agent's work in this exchange was carried out as tool calls (shell commands, file edits, browser checks); its messages to the author were:

1. A status line: the deadline is tonight; the existing personal-site work is being migrated into the required `tsis01-24B030999` structure, then the new site markers, documents and submission files are added.
2. Questions to the author, with the answers given:
   - Group for the form: **Tue, 13 - 16**.
   - Did a manual test with another person happen? **Not yet, done now**; later: **test done, no issues**.
   - Which teacher checkpoints took place? **All five, no comments.**
   - Who uploads to InfinityFree? **The author** (the agent prepared `tsis01-site-upload.zip`).
3. Progress notes while working: "Converted the six AI exchanges to the template format", "Diagram re-rendered. Writing the design doc", "Testing doc written; now deployment, reflection and checkpoints docs", "Live site still not updated — continuing with the submission files".
4. The final report to the author (summary of what was done and what remains for the author: upload, form).

What the agent did, in order (each step is a commit in the repository):

- Cloned the existing repository with its history, renamed the build sources to `site/` and made the build write into `src/`, so that `src/` is exactly what is uploaded to `htdocs` (commit "Restructure for the course template").
- Added `data-testid="lang-kk|lang-ru|lang-en"` to the language links and `data-section` blocks (`intro`, `education`, `subjects`, `activities`, `projects`, `plans`, `contact`, `privacy`) in `build.py`, plus three tests (AC-16). 63 tests pass.
- Converted the six saved prompt/response pairs into `ai/exchange-01.md` to `ai/exchange-06.md` with the required front matter, and moved the initial prompt and first output into `docs/evidence/`.
- Rewrote the documents into the template's file names and headings; added FR-13, US-10, AC-16; generated `requirements.csv` and `tests.csv`; wrote `05_ai_review.md` with the required decision table, `06_deployment.md`, a new reflection and `08_checkpoints.md`.
- Wrote `README.md`, `AGENTS.md`, `LICENSES.md` and `submission.json`; created the public GitHub repository and pushed.
- Ran hosted checks with Playwright (form validation, 404, protected files, security headers, certificate) and saved the output.
- Built `01_Report.pdf` and `03_AI_Evidence.pdf` from the Markdown and CSV sources, updated the presentation, wrote `02_Source.txt` and `04_Demo.txt`, and tagged `v1.0`.

## Output used

All of it: the restructured repository, markers and tests, documents, CSV files, submission files and the `v1.0` tag.

## Problems found

- The first marker tests used helper methods that the test harness does not have (`item.value`, `doc.iter()`); they failed and were corrected in the same step.
- On the home page the projects band and the project list would both have carried `data-section="projects"`; the band marker was limited to education and activities.
- PlantUML could not find Graphviz on this computer, and its first render replaced the component diagram with an error image; it was re-rendered with the built-in Smetana layout.
- The author's first upload did not replace the files on the host (the live pages still had no markers), because they were made in an InfinityFree login that does not own the site. The agent traced the creating account from the browser history; the author then gave the FTP password and the agent uploaded `src/` over FTP. Four files failed over FTPS (error 451) and were left empty on the host; they were re-uploaded over plain passive FTP and every public file was compared by SHA-1 over HTTPS.
- Port 80 of the host could not be reached from this network, so the HTTP-to-HTTPS redirect was not re-tested; the 2026-11-27 result is used and this is stated.

## Changes made

See the commit history from "Restructure for the course template" to the `v1.0` tag.

## Verification sources

`python3 -m unittest discover tests -v` (63 OK, `docs/evidence/unittest-local-2026-12-06.txt`); Playwright checks on `https://merey.freedev.app` (`docs/evidence/hosted-checks-2026-12-06.txt`, `docs/evidence/hosted-markers-2026-12-06.txt`); `openssl s_client` for the certificate; the submission guide's file list compared with the repository tree.
