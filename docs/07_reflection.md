# Reflection (400-600 words)

## From first prompt to launch

My first prompt was one line: read the assignment, ask me questions first, then do everything. The useful part turned out to be "ask me first". The assistant came back with nineteen questions, and answering them forced decisions I had not thought about: whether my student ID should appear in a web address, whether a photo of me was needed, and which projects I could explain in front of the teacher. When it reached my Telegram bot, it did not describe it from imagination; it checked the running bot first. That became the rule for the whole project: nothing goes on the site that cannot be traced to something real.

The first generated version was complete but plain, and my own prompts about it were the weakest of the project. "Make it more beautiful" produced a change I still did not like, and I had to say it several more ways (a landing page, no ornament, another colour, a picture of KBTU) before it matched what I had in mind. The prompts that carried requirement IDs, a repository map and constraints worked on the first attempt. That contrast showed me what context engineering means in practice: the model was rarely the problem, the missing information was.

The last change came from the submission guide. The course checks sites with a script that looks for language buttons and content blocks by fixed markers, and wants a fixed repository layout. Moving the project into that layout and adding the markers took one evening, mostly because the content was already separate from the templates and the tests told me at once what the move had broken.

## What I verified

Sixty-three automated tests pass, and every acceptance criterion maps to at least one of the 22 tests in `tests.csv`. On the live address I checked all fifteen pages, the language switch, layouts from 320 px, the form with Kazakh text, the protected files, the 404 page and the certificate. A friend tested the site on their own phone and found nothing broken. The code review found twenty-three issues in the first version: I checked each one in the code, fixed the real ones with a test first, changed the fix for three, and rejected four, including one finding that was simply wrong and one year-long HSTS header on a host whose certificate I do not control. A picture I had saved from an image search was not used because nobody could say who owned it; a freely licensed photograph with credit replaced it.

## Remaining limitations

The hosting adds an anti-bot cookie and needs JavaScript before any page opens, so the "no cookies" requirement had to be rewritten honestly rather than kept. The free plan cannot send e-mail, so I read messages through the file manager. My Kazakh and Russian texts were drafted with AI and checked by me, not by a translator. One tester on one phone is a smoke test, not a usability study. All subjects in my portfolio are still in progress.

## Next improvement

First, replace the "in progress" list with subjects I have completed, each linked to one real piece of work. Then add a notification for new messages, so the contact form becomes something I actually use, and run a second test session with two people on different phones and browsers.
