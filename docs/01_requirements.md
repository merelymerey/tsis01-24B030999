# T1. Requirements baseline and Agile plan

Project: trilingual personal website of Merey Bakhytzhan (KBTU, Software Engineering).
Baseline written on 2026-11-24 to 2026-11-27, before any code was generated; changes after that are listed in the change log at the end.
Machine-readable copy: `docs/requirements.csv` (13 FR, 8 NFR, 10 US, 16 AC, three iterations).

## Target audience

(1) The course teacher assessing TSIS #01. (2) Recruiters and internship coordinators in Kazakhstan who read Kazakh, Russian or English. (3) Classmates and project collaborators.

## User goals

Find out in under a minute who the author is, what they study, what they have built, and how to reach them, in the visitor's preferred language and on any device.

## Scope

A static, public, three-language (Kazakh, Russian, English) personal site with five content pages per language, a contact form, a privacy statement and a 404 page, hosted on InfinityFree over HTTPS.

## Constraints

Free InfinityFree hosting and subdomain only (PHP available, no Python/Node on the server, no outgoing e-mail on the free plan). No paid tools, hosts, domains or subscriptions. Truthful content only. No private identifiers, home address, phone number, grades or documents. Individual work. Deadline 2026-12-06 23:59.

## Risks

| ID | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R-01 | Kazakh or Russian text is mistranslated or left in English | Medium | High | Key-parity test across the three content files; author reviews every string before launch |
| R-02 | Oversharing personal data | Medium | High | Content inventory with public / private / omitted classification (T2) |
| R-03 | AI-generated text contains fabricated claims | Medium | High | Every claim checked against facts supplied by the author; unverifiable items removed |
| R-04 | InfinityFree limitations break the site (anti-bot cookie check, no mail, downtime) | Medium | Medium | Static pages; form degrades gracefully; limitations recorded in `04_Demo.txt` |
| R-05 | Contact form abused for spam or injection | Medium | Medium | Server-side validation, honeypot, length limits, rate limit, storage outside public access |
| R-06 | Layout breaks on small screens | Low | High | Mobile-first CSS, tests at 360, 768 and 1280 px |
| R-07 | Secrets committed to the public repository | Low | High | No secrets needed by design; secret scan before every push |
| R-08 | Loss of source files | Low | High | Git history on GitHub plus tagged release archive |

## Exclusions

No authentication or restricted area (see design decision DD-3). No blog, CMS, comments, analytics, advertising, cookies or third-party scripts. No photograph of the author or of other identifiable people. No fourth language.

## Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | The home page shows the author's name, role, a short introduction and a clearly visible language selector. | Must |
| FR-02 | The education page presents KBTU, the major and year of study, and the previous high school. | Must |
| FR-03 | The education page presents a learning portfolio: selected subjects with accurate descriptions and their status (completed / in progress). | Must |
| FR-04 | The activities page presents interests, achievements and extracurricular activities. | Must |
| FR-05 | The projects page presents projects as evidence of skills, with external links only where they are safe to publish. | Must |
| FR-06 | The activities page presents future study and career plans. | Must |
| FR-07 | The contact page provides professional links and a contact form with client-side and server-side validation. | Must |
| FR-08 | The contact page contains a short privacy statement. | Must |
| FR-09 | Every page offers a Kazakh / Russian / English switch that opens the same page in the chosen language and remembers the choice. | Must |
| FR-10 | Every content page (the 15 language pages) has the same primary navigation, with the current page marked, and a skip-to-content link. | Must |
| FR-11 | The root URL sends the visitor to a language version (saved choice, then browser language, then English) and offers manual links when JavaScript is off. | Should |
| FR-12 | Unknown URLs show a 404 page with links back to each language's home page. | Should |
| FR-13 | Every language page exposes the course's automated-check markers: `data-testid` `lang-kk`/`lang-ru`/`lang-en` on the language controls and `data-section` blocks `intro`, `education`, `subjects`, `activities`, `projects`, `plans`, `contact`, `privacy`. (Added in iteration 3.) | Must |

## Non-functional requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Responsiveness | All pages are usable from 320 px to 1920 px wide with no horizontal scrolling. |
| NFR-02 | Usability | Any content page is reachable from any other in one click on wide screens and in two taps (menu, link) below 760 px; language can be switched in one click at every width. |
| NFR-03 | Accessibility | Pages meet WCAG 2.1 AA for the checks we run: landmarks, one `h1`, labelled controls, alternative text, visible focus, keyboard operation, contrast of at least 4.5:1, reduced-motion support. |
| NFR-04 | Privacy | The site's own code sets no cookies and makes no analytics or third-party requests (the host adds one technical cookie, disclosed in the privacy statement). No private identifiers, phone number, address, grades or documents are published. |
| NFR-05 | Security | Served over HTTPS. All form input validated on the server. No secrets in the repository. Stored messages are not web-accessible. |
| NFR-06 | Performance | Each page transfers under 300 KB uncompressed (HTML + CSS + JS + images) and uses no framework or web font download. |
| NFR-07 | Maintainability | Content lives in per-language JSON files separate from templates and styles; one build command produces the site; automated checks run with one command. |
| NFR-08 | Internationalisation | UTF-8 everywhere; correct `lang` attribute, title and description per language; the three content files have identical keys. |

## User stories and acceptance criteria

**US-01** As a visitor, I want to land on an introduction in my language so that I immediately know whose site this is.
- **AC-01** Given I open the root URL, When the page loads, Then I am shown a home page with the author's name, role and introduction, and a visible language selector.

**US-02** As a multilingual visitor, I want to switch language anywhere so that I never lose my place.
- **AC-02** Given I am on any page in one language, When I choose another language, Then the same page opens in that language.
- **AC-03** Given a page in language X, When it is rendered, Then its `lang` attribute, title and meta description are in language X and Kazakh/Cyrillic letters display correctly.

**US-03** As a teacher or recruiter, I want to see the author's education and coursework so that I can judge their background.
- **AC-04** Given the site in any language, When I open the education page, Then I see KBTU, the major, the year of study and the previous school.
- **AC-05** Given the site in any language, When I open the education page, Then I see the subject list with a description and status for each subject.

**US-04** As a recruiter, I want to see real projects so that I can verify skills.
- **AC-06** Given I open the projects page, When I follow a project link, Then it opens a working HTTPS page in a new tab and the site itself stays open.

**US-05** As a mobile visitor, I want the site to fit my phone so that I can read it comfortably.
- **AC-07** Given a 360 px wide screen, When I open any page, Then there is no horizontal scroll and navigation works through a menu button.
- **AC-08** Given a 1280 px wide screen, When I open any page, Then navigation is shown inline and content uses the wider layout.

**US-06** As a visitor, I want to send a message without exposing or needing the author's personal contacts.
- **AC-09** Given the contact form is empty or invalid, When I submit, Then I see validation messages in the page language and focus moves to the first invalid field.
- **AC-10** Given valid input, When I submit, Then I see a confirmation in the page language.
- **AC-11** Given the server cannot store the message, When I submit, Then I see an error in the page language that points to the alternative contact link, and nothing is lost silently.

**US-07** As a keyboard or screen-reader user, I want accessible navigation so that I can use the whole site.
- **AC-12** Given any content page, When I use only the keyboard, Then I can reach a skip link first, every interactive element has a visible focus, and the menu can be opened and closed.
- **AC-13** Given any content page, When it is inspected with an accessibility checker or screen reader, Then it has landmarks, exactly one `h1`, labelled form controls and alternative text for meaningful images.

**US-08** As a privacy-conscious visitor, I want to know what happens to my data.
- **AC-14** Given the contact page in any language, When I read the privacy section, Then a privacy statement explains what is collected and why, and the site sets no cookies and makes no third-party requests.

**US-09** As a visitor who mistypes an address, I want to get back on track.
- **AC-15** Given an unknown URL on the site, When I open it, Then a 404 page offers links to the home page in each language.

**US-10** As the course's automated browser check, I want stable markers so that I can verify language switching and content blocks without knowing the design. (Added in iteration 3.)
- **AC-16** Given any language page, When the check clicks `data-testid="lang-ru"`, Then the same page opens and `<html lang>` is `ru`; and across each language's pages all eight `data-section` blocks are present.

## Backlog and iterations

### Prioritised backlog

| # | Item | Stories | Priority | Iteration |
|---|---|---|---|---|
| B-01 | Content inventory and privacy classification | US-08 | Must | 1 |
| B-02 | Sitemap, wireframes, UML, architecture | all | Must | 1 |
| B-03 | Build pipeline: JSON content to static pages | US-01, US-02 | Must | 1 |
| B-04 | Five pages in three languages with navigation and language switch | US-01 to US-05 | Must | 1 |
| B-05 | Responsive layout and menu | US-05 | Must | 1 |
| B-06 | Contact form with validation and storage | US-06 | Must | 2 |
| B-07 | Accessibility pass | US-07 | Must | 2 |
| B-08 | Automated checks and traceability table | all | Must | 2 |
| B-09 | Agentic code review and corrections | all | Must | 2 |
| B-10 | Deployment to InfinityFree, hosted tests, release tag | all | Must | 2 |
| B-11 | 404 page and root language detection | US-09, US-01 | Should | 2 |
| B-12 | Animations with reduced-motion fallback | US-01 | Could | 2 |
| B-13 | Restructure the repository to the course template; add `data-testid` / `data-section` markers; machine-readable requirements and tests | US-02, US-10 | Must | 3 |

### Iterations

| Iteration | Dates | Goal | Outcome |
|---|---|---|---|
| 1 | 2026-11-24 to 2026-11-27 | Requirements, content decisions, design, first generated version | Requirements, privacy review, design and UML committed; first version generated (tag `v0-first-output`) |
| 2 | 2026-11-27 | Quality: tests, agentic review, fixes, refactoring, redesign, deployment | 60 automated tests, 12 review defects fixed, landing-page redesign, site live at `https://merey.freedev.app` (previous tag `v1.0.0`) |
| 3 | 2026-12-06 | Course submission format | Repository moved to the `tsis01-24B030999` template layout; FR-13 / US-10 / AC-16 added for the automated-check markers; `requirements.csv` and `tests.csv`; 63 tests; final tag `v1.0` |

What changed after each teacher checkpoint is recorded in `docs/08_checkpoints.md`.

## Change log of this baseline

| Date | Change | Reason |
|---|---|---|
| 2026-11-27 | FR-10 and AC-13 narrowed from "every page" to "every content page" | Code review finding 14: the language gateway, 404 page and form result page are deliberately minimal single-purpose pages |
| 2026-11-27 | NFR-02 reworded to allow two taps on small screens | Code review finding 15: the collapsed mobile menu makes "one click" untrue below 760 px |
| 2026-11-27 | NFR-06 budget raised from 150 KB to 300 KB | The author asked for a photograph of the university building; one compressed WebP image is now part of the home and education pages |
| 2026-11-27 | Exclusion "no real photograph" narrowed to "no photograph of the author or of other people" | Same request; the building photograph is freely licensed and credited |
| 2026-11-27 | NFR-04 and the privacy statement now name the host's `__test` cookie | Hosted test H-09 found that InfinityFree sets it on every visitor; saying "no cookies" would have been untrue |
| 2026-12-06 | FR-13, US-10 and AC-16 added; AC wording normalised to Given / When / Then | The submission guide published the markers the course's automated browser check reads |
