# Next

Where things stand and what comes next for the bread page.

## Right now — Katie

- [ ] Merge the pull request "Backup email button works when a send fails".
  1. Open the pull request link.
  2. Click **Merge**.
- [ ] Check your inbox for the test request from "Test (Claude)" sent Nov 16. If it's there, the form reaches you; delete it after. If it's not there (check spam too), the form itself needs a look.

## Questions for Katie

- [ ] "How it's going" shows loaves counted but $0 in all three money tiles. Is the paid column filled in on the Bread Sales sheet?
- [ ] Go-ahead on the Nov 5 list (photos, this-week note, pickup window, footer wording)?
- [ ] Yeast bread ingredients, and prices for sourdough and yeast bread?

## After that

- [ ] Add a small automatic check (the form and button test) that runs on every pull request.
- [ ] Fill in the empty "this week" and "where to find" notes.

## Notes

- Automatic checks run on every pull request: every script and page has no syntax errors, every data file is readable, and every file a page asks for is really here. Run them yourself with `node scripts/check.mjs`.
- Nov 16: page tested in a real browser at phone and desktop size. Covered: the top "Ask for a loaf" link, the form's checks (blank name, blank contact, too-soon day), Send to Kathleen, Copy message, Copy address, Copy a link to this page, the four Good to know questions, and the backup email link after a failed send. Not covered: the floating "Ask for a loaf" button.
- Words and prices live in `content/`, not in `index.html`.
