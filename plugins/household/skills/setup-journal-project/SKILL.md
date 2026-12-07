---
name: setup-journal-project
description: Set up or upgrade a Google Drive journal sheet in its topic folder and print the project instructions that keep it.
disable-model-invocation: true
license: MIT
---

# Setup Journal Project

Set up one journal in the user's personal Google Drive, then print the
[project instructions](assets/project-instructions.template.md) with verified
values substituted.

A journal is a Google Sheet of dated rows inside a folder named for its
topic. Photos for the journal live in Apple Photos through
`photo-journaling`. This repository does not include that skill. A `Photos`
folder already in Drive is legacy: leave it where it is.

## Contract

A new journal:

```text
<Topic>/
└── <Topic> Journal    (Google Sheet)
```

`<Topic>` is the project name with a trailing word "Journal" removed when
the name ends with it. The sheet name keeps `Journal`. The folder name is
the topic.

An existing journal is whatever folder or sheet ID was supplied. Keep that
folder's name and the sheet's name, including a folder already named with
the topic plus Journal. A `Photos` subfolder that is already there stays.
This skill does not rename that folder, and it does not create, fill, move,
or trash `Photos`.

The `Entries` tab has a header row and these columns, in this order. `Date`
is a date-typed cell and `Time` is a time-typed cell. A text cell that only
displays a date or time fails the contract.

| Column | Content |
| --- | --- |
| `Date` | The event date. |
| `Time` | The event time, or blank when the time is unknown. |
| `Name` | A title with the date left out. |
| `Caption` | The entry. |
| `Author` | Who wrote the entry. |

Rows stay ordered by `Date` descending. Extra columns, including `Photos`
and `Photo links` on a journal set up earlier, and extra tabs stay in
place. A new journal has no extra columns and no second tab.

## Requirements

Google Drive tools that can open a folder or file by ID, list a known
folder, create a folder and a spreadsheet, and read a file's parents.
Google Sheets tools that can write a header, write date-typed and
time-typed cells, and read a cell's type back.

## 1. Resolve

Collect the topic, its canonical goal, and the default author.

Choose the journal in this order. Stop at the first hit:

1. A supplied folder ID, or a supplied Sheet ID or URL. Open that ID. When
   the ID is a sheet, the journal folder is that sheet's parent. A journal
   saved in bot settings is found this way, including one whose folder is
   named `<Topic> Journal` and which contains `Photos/`.
2. The `README` document at the Drive root. In `## Areas`, take the line
   whose home is the topic and open the folder ID in its link.
3. A listing of the Drive root (not a name search). Use the child folder
   whose name is exactly the topic.

Create `<Topic>/` at the Drive root during Apply only when all three miss.
Never search Drive by name. Never choose a folder named `<Topic> Journal`
unless its ID was supplied.

Inside the chosen folder, use a supplied Sheet ID when one was given.
Otherwise use the folder's only spreadsheet. When several spreadsheets are
in the folder, ask which one is the journal. When the folder has none,
create the sheet during Apply.

Read the folder, the Sheet, the `Entries` header, and the type of `Date`
and `Time` cells, following pagination. When a `Photos` folder is already
present, or the sheet already has `Photos` and `Photo links` columns, read
those too.

Resolve is complete when one existing journal is open by ID, or the topic
and the Drive root are chosen for a folder that Apply will create.

## 2. Apply

When the journal already satisfies the contract, leave it as it is.

For a journal that does not exist yet:

- Create `<Topic>/` at the Drive root when Resolve found no folder.
- When this run created that folder and a root `README` already exists,
  add one `## Areas` line in place: `<Topic>: the <topic> journal sheet.`
  plus the folder link. Keep the README's ID. When the root has no README,
  leave it missing.
- Create a Sheet named `<Topic> Journal` inside the folder.
- Name the first tab `Entries` and write the header row from the contract.
- Format the `Date` column as a date and the `Time` column as a time.
- Leave the Sheet with zero data rows.
- The folder holds the Sheet only.

For a journal that exists and misses part of the contract, repair it in
place. Keep the folder name, the Sheet, and every row's identity, title,
date, time, caption, and author. Leave a legacy `Photos` folder and its
files where they are. Leave `Photos` and `Photo links` columns that already
exist; do not add those columns to a sheet that lacks them. When both
those columns and a legacy `Photos` folder exist, fill a row whose count or
links are blank from files already in that folder named with the row's date
and title, plus an optional `-n` before the extension. Set `Photos` to that
count and `Photo links` to those files' Drive URLs in filename order. Leave
a row whose links already name those files. Rewrite a text `Date` or `Time` as a date or time value for
the same calendar day and clock time. Ask the user before changing a row's
author, date, or title.

Refetch before and after writes. Reconcile row count, header order, and
the types of `Date` and `Time`. Write the Sheet in place. A Drive write
that is refused is reported once and not retried.

Apply is complete when a read-back matches the contract.

## 3. Print the instructions

Render [the template](assets/project-instructions.template.md). Replace every
placeholder with values read back from Drive: the folder name and link, the
Sheet name and link, the goal, and the default author. When the user gave a
goal or author that Drive does not store, use what the user gave. Verify no
placeholder remains.

Print the result inside a Markdown fence longer than any fence it contains.
When this run created a folder and the root has no README, say that the new
folder is not linked from a README.

The run is complete when the journal matches the contract on read-back and
the printed instructions contain no placeholders.
