# schedule-config

Term configuration read by the Schedule iOS app: the term start date, the
published exam schedule pages, and an optional notice. Editing `config.json`
updates every installed copy of the app on its next launch, with no app update.

- `termStart`: first day of the term (`yyyy-MM-dd`); attendance counts from it.
- `examSheets`: one entry per published exam page. `id` must be unique; `kind`
  is `Midterm` or `Final`; `url` is the page's `index_files/sheet001.htm`;
  `until` (optional) is the last day the page is read.
- `notice`: `null`, or `{ "id": "...", "message": "..." }` shown on the home
  screen. Change the `id` to show a new message to students who closed the old one.

Check the file is valid JSON before committing: a broken file is ignored and the
app keeps its last good copy.
