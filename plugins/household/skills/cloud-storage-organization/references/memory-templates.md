# Templates

Create each missing document at the storage root, in the storage's native editable document format where it has one. Keep every `##` heading, which the skill uses to find each section. Neither document names an assistant.

## README

```markdown
# README

What lives where in this storage. Anyone filing a file, person or tool, follows
this page. Edit Areas and Rules freely; Learned lines are suggestions from past
filing and can be edited, confirmed, or deleted. Answer questions after "Answer:".

## Areas

## Rules

## Learned

## Questions

## Needs a person
```

An Areas line names one home, says what it holds, and links to it:

```markdown
- Medical: health records for everyone in the household, one subfolder per person. https://drive.google.com/drive/folders/<id>
- Inbox: anything new or unsorted. https://drive.google.com/drive/folders/<id>
- Archive: old copies, duplicates, and retired folders. https://drive.google.com/drive/folders/<id>
- Food: the food journal sheet and food notes. https://drive.google.com/drive/folders/<id>
- Food photos (legacy): old journal photos, kept until confirmed in the photo library. Do not file here. https://drive.google.com/drive/folders/<id>
```

A Rules line is plain language:

```markdown
- Receipts and invoices go in Finance, in a subfolder per year.
- Never touch anything in Family Photos.
```

A Learned line names its rank, the rule, and the evidence:

```markdown
- [trial 1/3] PDFs named "Invoice …" → Finance (evidence: 14 of 15 invoices already there)
- [confirmed] Screenshots → Images, renamed "YYYY-MM-DD Screenshot" (evidence: answered question, 2026-10-21)
```

A question names its files, its best guess, and an empty answer line. Keep each field a nested bullet: converting Markdown into a native document merges plain continuation lines into one paragraph. Open questions come first, then a `Queued:` line and the rest.

```markdown
1. Where should these 4 loose spreadsheets named "Budget …" go?
   - Best guess: Finance
   - Files: Budget 2025.xlsx, Budget 2026.xlsx, Budget Q3.xlsx, Budget draft.xlsx
   - Answer:
```

A Needs a person line links the file and says what to do:

```markdown
- 2026-10-21 | could not trash, other people can edit it | Old notes (duplicate) | <link> | trash by hand
- 2026-10-21 | looks like a secret | backup codes.txt | <link> | move into a password manager, then trash
```

## Filing log

```markdown
# Filing log

Every move, rename, and trash made while filing. Lines older than 30 days are removed.

## Changes
```

Each line records one action. Separate fields with ` | `, and mark a line the user undid with `reversed` at the end:

```markdown
- 2026-10-21T00:05Z | 1AbC… | PDFs named "Invoice …" | Inbox → Finance | Invoice 0412.pdf → 2026-04-12 Invoice.pdf
- 2026-10-21T00:05Z | 1XyZ… | Exact duplicates | Inbox → Archive | Notes.pdf → Notes.pdf
- 2026-10-14T00:05Z | 1QrS… | Screenshots | / → Images | IMG_1.png → 2026-10-14 Screenshot.png | reversed
```
