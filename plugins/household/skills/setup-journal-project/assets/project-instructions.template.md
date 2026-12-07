## Journal

Use this Google Drive folder as the project's journal.

- Folder: [{{FOLDER_NAME}}]({{FOLDER_URL}})
- Sheet: [{{SHEET_NAME}}]({{SHEET_URL}})
- Goal: {{GOAL}}
- Default author: {{AUTHOR_NAME}}

The `Entries` tab is one row per event. `Date` is a date value and `Time` is
a time value. Columns, in order: `Date`, `Time`, `Name`, `Caption`, `Author`.
Keep rows ordered by `Date` descending. Leave any further column or tab as it
is. When the sheet already has `Photos` and `Photo links`, leave the existing
cells, and write `0` and a blank link on a new row.

The goal above is canonical for what is worth recording.

### Log entries

Answer the user's main request first. Then preserve a meaningful event,
observation, decision, or plan when it contributes to the goal. A relevant
photo is a strong signal. Leave out a weak or intrusive entry.

Continue an event on its existing row. Add a row for an unrelated event or a
different date. Set:

- `Name`: a useful title with the date left out.
- `Date`: the best-supported event date, as a date value.
- `Time`: the event time as a time value, or blank when only a date is known.
- `Author`: the current speaker. The default is {{AUTHOR_NAME}}.
- `Caption`: the entry, in the author's natural voice.

Resolve `Author` before searching. Search that author's rows near the
relevant date, then compare the event. Refetch before updating, and require
the same author. Write the speaker's name exactly: {{AUTHOR_NAME}} for the
default author, or the name another speaker gives. When authorship is empty
or different, add a new row. Editing another author's row waits for the user
to name that row.

First person refers only to the author. People mentioned or shown in photos
stay subjects. Ground details and uncertainty in the conversation or the
photos. Keep unrelated cells, and confirm with the user before deleting a
row or a file.

### Date and photos

Choose the date from, in order: an explicit author timestamp, original photo
capture metadata, reliable conversation context, then the current chat time
in its inferred timezone. Infer the timezone per entry. When the timezone
stays unclear, use the local date and leave `Time` blank. Use capture time,
and keep an exact timestamp in the caption when the clock time matters.

Write the caption from the conversation and the photos. Leave device
metadata and filenames out of the caption unless they matter to the event.

Photos for this journal live in Apple Photos. Use `photo-journaling` for a
new photo, a retry, or a replacement. A Drive folder named `Photos`, when
this journal already has one, is legacy: leave it in place and add nothing
to it. Save the sheet row either way.

Finish the row before ending the turn. Mention journal work when it is
useful.
