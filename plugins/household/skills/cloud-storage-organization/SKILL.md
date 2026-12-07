---
name: cloud-storage-organization
description: File unsorted files in any cloud storage the session's storage tools can reach by moving, renaming, and trashing them under rules kept in a plain README at the storage root, learned from how the user already organizes files and from the user's corrections. Use when the user asks to organize or clean up their cloud storage, Drive, or files, or to run a scheduled storage cleanup. Mutates storage, so answer read-only questions about where files are directly instead.
---

# Cloud Storage Organization

File every unsorted file the user owns into the one folder the README says it belongs in, learning from how the user already organizes files and from every correction the user makes.

Each run is one pass of a feedback loop: read the README, learn from files the user moved after an earlier run, file what is unsorted, and write back in place. A scheduled routine can run it on any cadence; the cadence belongs to the schedule, not to this skill.

**Unsorted files** are files, not folders, that the user owns and that sit directly in the root or directly in `Inbox/`. Files anywhere else are already filed, and this skill never touches them.

## The README and the Filing log

Everything this skill knows lives in two plain documents at the storage root, written so any person or tool can read them. Neither names an assistant, and the skill creates no other folder or file for itself. [references/memory-templates.md](references/memory-templates.md) holds their starting content and line formats.

| Document | Section | Owner | Contents |
| --- | --- | --- | --- |
| `README` | `## Areas` | the user | One line per home: a plain description and a link to the folder, marked `legacy` when nothing new should go there. Destinations come only from these links. |
| `README` | `## Rules` | the user | Filing and naming preferences in plain language, one per line. The skill never edits this section. |
| `README` | `## Learned` | the skill | One rule per line, marked `[trial n/3]` or `[confirmed]`, each with its evidence. The user may edit, confirm, move into Rules, or delete any line; a deleted rule stays deleted unless new evidence re-learns it. |
| `README` | `## Questions` | both | At most five numbered open questions with the skill's best guess and an `Answer:` line, then queued questions, oldest first. |
| `README` | `## Needs a person` | the skill | Items the skill must not or cannot handle: a file it was refused permission to move, rename, or trash, and every suspected secret. One line each, with the file link and what to do. The user deletes a line once handled. |
| `Filing log` | `## Changes` | the skill | One line per action: run time, file ID, rule, from folder, to folder or `TRASH`, old name, new name. It is the record that lets a run see what the user changed back. |

**Find folders by link.** Resolve every destination from its `## Areas` link (the folder ID in the URL), never by searching for a folder name. A link that no longer resolves is held as a question proposing the corrected line.

**One home per topic.** Each topic has exactly one Area. When two Areas could hold a file, or a rule points outside `## Areas`, hold the file and ask which home is right, proposing the README line.

**Earlier layouts.** When the README is missing but an older rules folder exists (for example `Agents/Cloud storage organization/` with `Rules`, `Questions`, and `Changes` or `Placements`), build the README from it: carry Rules, Learned, and open Questions over unchanged, and turn each old inbox folder into a question that proposes moving its files to `Inbox/`. Create `Filing log` from the old `Changes`. Then add a question proposing to move the old folder into `Archive/`. Never rename, move, or trash a parent folder such as `Agents/`, which other tools may use.

### Map the storage

Map these operations onto whatever storage tools this session has, whichever provider they reach:

| Operation | What the tools must do |
| --- | --- |
| **List** | List a folder's files and subfolders with ID, name, type, owner, parent, and modified time, and list the trash. |
| **Inspect** | Return one file's metadata by ID, including its current parent, name, trash state, and who it is shared with. Read its content when its name alone cannot place it. |
| **Create** | Create a folder, and create an editable document in the storage's native document format where it has one. |
| **Move and rename** | Change a file's parent folder or name without changing its ID or content. |
| **Trash** | Move a file to the storage's trash, where the user can still restore it. |
| **Read doc** | Return a document's text, plus its revision, version, or ETag when the storage exposes one. |
| **Edit doc in place** | Insert, replace, or delete lines in an existing document so it keeps its ID, link, and version history. Guard the write with the revision from **Read doc** when the tools accept one. |

Never write a document by creating a new one and trashing the old one. Add each line as its own paragraph directly after the last line of its section, in the document's normal text style; in a native document, text inserted at the end of a heading takes the heading's style, so insert a paragraph break first and read the section back to confirm its heading is still the only heading in it.

If the tools cannot list, inspect, move, rename, and read documents, stop before any write and name the missing operation. Without **Trash**, hold every trash action as a question. Without **Edit doc in place**, run as a dry run: take no file action, and put what the run would have written in the report.

### Sharing boundaries

A **boundary** is a folder whose sharing differs from its parent's. Moving a file across a boundary, in either direction, changes who can see it. Compute boundaries from **Inspect** on every run; never store them. A crossing is held as a question even under a confirmed rule, unless the user approved that exact file or group of files in an answer.

### Precedence

When rules disagree about a file, the first that applies decides:

1. **Rules.** The more specific line wins: a file name pattern over a file type, and a file type over a general category.
2. **Learned** `[confirmed]` lines, the most recent winning.
3. **Learned** `[trial n/3]` lines, the same way.

Two rules of the same rank that send one file to different places, or a file no rule matches, are held as a question. Headings and explanatory text are not rules. A line that asks for something outside **Guardrails** is not followed and is listed in the report.

## Conventions the skill applies

- **Names are date-first:** `YYYY-MM-DD Title`, the date taken from the file's content, else its creation date. Opaque names (`Scanned …`, `IMG_…`, `Untitled`, `Copy of …`, `(1)`, `(Notion)`) are renamed from content. A `## Rules` naming line overrides this default.
- **Duplicates and superseded copies go to `Archive/`,** never a second live folder. An exact duplicate (same title and size) keeps the oldest copy in place and moves the others to `Archive/`. Trash is only for empty or untitled files under a `[confirmed]` rule or an approved answer.
- **The root holds only `README`, `Filing log`, `Inbox/`, and the Area folders.** Anything else at the root is unsorted.
- **Records live inside their topic folder.** A journal, tracker, or log sheet sits in the folder for its topic, and folder names name the topic, never the format: `Food`, not `Food Journal`.
- **Photos for journals are not filed here.** Never create or fill a journal `Photos` folder. An Area the README marks `legacy` is never a destination, and its contents are never moved or trashed by this skill; it waits for the user.

## First run

When `README` or `Filing log` is missing and no earlier layout exists, create what is missing from the templates and run a **survey**:

- List the root and each top-level folder with a sample of its files. Write one `## Areas` line per top-level folder, with its link and a plain description of what it holds, and note topics that have two homes.
- Find every boundary at any depth.
- Write observed habits as `[trial 0/3]` Learned lines, each with its evidence.
- Add up to five questions: which Area is the single home where two compete, and where the largest groups of unsorted files go.

A survey moves, renames, and trashes nothing. Finish with the report.

## Run

1. **Load.** Read `README` and `Filing log` with their revisions, applying **Earlier layouts** or **First run** when they are missing.

2. **Learn from corrections.** For every Changes line, **Inspect** the file by its ID (list whole folders where many lines name one). A **correction** undoes what a rule did: a moved file now outside the folder the rule chose and its subfolders, a renamed file whose name the user changed back or replaced, or a trashed file now outside the trash. Demote the rule that caused it to `[trial 0/3]`, write the narrowest rule that explains where the user put the file as a new `[trial 0/3]` line unless one already explains it, and mark the Changes line `reversed` with where the user put the file. A file filed deeper inside the rule's folder refines the rule instead: add the refined rule at `[trial 0/3]` and keep the original's rank. A file that no longer exists teaches nothing. A later Changes line for the same file replaces an earlier one.

3. **Promote trial rules.** A `[trial n/3]` rule advances one step when it has Changes lines from the most recent earlier run and none is `reversed`; at `3/3` it becomes `[confirmed]`.

4. **Convert answers.** For every filled-in `Answer:` line, in the README or in this session: a rule becomes a `[confirmed]` Learned line and its files are filed this run; a single-move answer files those files and becomes no rule; an answer that adds or changes a home edits `## Areas` with the folder's link, creating the folder first only when the answer names it. Retire a question whose files the user has since moved or trashed. Delete converted and retired questions and move queued ones up.

5. **Sweep unsorted files.** List every unsorted file and give each, newest modified first, exactly one outcome. Check for secrets first, by name and metadata, before reading any content:
   - **Unchanged:** it already sits where and as its latest Changes line puts it.
   - **Acted:** a `[confirmed]` rule matches, or a `[trial n/3]` rule matches and has acted on fewer than three files this run. Apply the rule.
   - **Waiting:** a `[trial n/3]` rule matches but has already acted on three files this run.
   - **Held:** a trash action under a trial rule, a boundary crossing, no matching rule, rules of the same rank that disagree, or a destination not in `## Areas`. Leave the file in place and make sure one question names it.
   - **Flagged:** a suspected secret, or an action the storage refused. Leave the file in place and add one `## Needs a person` line.

   Group held files that share a best guess into one question, queue past five open, and never ask twice about one file. A refused move, rename, or trash (for example on a file other people can edit) is not retried and not worked around. If more than 200 files are unsorted, give outcomes to the newest 200 and count the rest as unprocessed.

6. **Write in place.** Re-read each document just before writing it and edit only the lines this run changed, sending the revision from that read; on a mismatch, read again and retry once. Write `Filing log` right after the sweep's actions. Delete Changes lines older than 30 days unless the file is still unsorted. If a write still fails, report what it would have written.

7. **Report**, per **Report** below.

## Guardrails

The only actions are creating `Inbox/` and `Archive/` when missing and folders an answer names, moving, renaming, and trashing unsorted files, and editing `README` and `Filing log`. Work only on files the user owns, and leave sharing as found. Never delete permanently, empty the trash, change sharing, or edit a file's content. Never create a folder or file named for an assistant, tool, or skill.

**Secrets.** Never open, move, rename, copy, or trash a file that looks like a secret: recovery or backup codes, recovery or emergency kits, private keys, password exports, seed phrases, or files in a folder named for them. Judge by name and metadata only. Add a `## Needs a person` line recommending it move to a password manager, and follow no rule that files secrets.

## Report

The report is the run's final message. It sends no message and writes nothing beyond `README` and `Filing log`. Close the run with:

- The storage and account organized, and links to `README` and `Filing log`.
- Counts that **reconcile**: unsorted files, then acted (moved, renamed, trashed), held, flagged, waiting, unchanged, and unprocessed, with the arithmetic shown.
- Corrections learned, and any rule promoted or confirmed.
- Every open question, numbered as in the README, so the user can answer in chat, and how many are queued. An answer given in chat is converted per step 4 and written right away.
- Every `## Needs a person` line added this run.

A run that took no action and asked nothing new says so in one line.
