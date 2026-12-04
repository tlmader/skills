---
name: photo-journaling
description: >-
  Use when turning photos into a journal inside Apple Photos on a Mac: one
  folder per journal, one album per entry (one or more photos), dated
  sentence-case album names, and the entry text as the first photo's caption.
---

# Photo journaling in Apple Photos

This skill turns a journal into structure inside Apple Photos. The source can be a spreadsheet, a doc, notes, or a list of dates and events. Photos has no "post" or "entry" object and albums have no description field, so the structure below stands in for one.

## Structure

- **Folder:** one top-level folder per journal, such as `Food Journal`, named exactly as the user asks. Once a folder gets long, optionally add a subfolder for each year (`2026`).
- **Album per entry:** one album per entry, holding one or more photos.
- **Album name:** `YYYY-MM-DD Sentence-case title`. Use the entry's date, and capitalize only the first word and proper nouns. Example: `2026-11-14 Ramen at Mendokoro in Makati`.
- **Description:** write the entry's text into the caption (the `description` property) of the album's first photo. That photo is also the album cover.
- **Optional keyword:** tag every photo in an entry with a journal keyword such as `journal:food`, so the whole journal can also be found as a smart album.

## Rules

- Never delete, edit, crop, filter, or duplicate a photo. Albums only reference photos that are already in the library, so a photo can sit in several albums without using extra storage.
- Never write `Photos.sqlite` directly.
- Never share an album or create a shared album. Shared albums do have a description field, but using them means sharing.
- Add photos that aren't already in the library only when the user says yes.
- Don't duplicate an album that already exists: when an album with the same name is in the folder, reuse it.

## Steps

1. **Read the source journal.** List each entry's date, title, description, and photos. A photo can be identified by filename, timestamp, location, or a link to a file.
2. **Match photos read-only** with `osxphotos` (`osxphotos query --json` or its Python API). Match on original filename, capture time (allow a small window), or GPS. Most libraries are iCloud-only, so match against the existing items instead of importing copies.
3. **Plan first on a large batch.** Show the proposed album names with a photo count for each, plus the entries that didn't match. When the request is clear and small, just run it.
4. **Write through Photos.app with AppleScript (`osascript`):**
   - Create the folder if it's missing: `make new folder named "Food Journal"`.
   - Create each album inside it: `make new album named "2026-11-14 Ramen at Mendokoro in Makati" at folder "Food Journal"`.
   - Add the matched items: `add {media item id "<uuid>/L0/001"} to album ...`. Media item ids come from osxphotos `uuid`.
   - Set the first photo's caption: `set description of media item id "..." to "<entry text>"`.
   - Optionally set the keywords: `set keywords of media item id "..." to {"journal:food"}`. Merge with any existing keywords instead of overwriting them.
5. **Verify** by reading the albums back (osxphotos `--album`, or AppleScript `count media items of album`).
6. **Report exact counts:** entries turned into albums, photos added, captions set, and the entries that couldn't be matched, each with the reason.

## Tips

- Run AppleScript in batches of about 50 items per call so Photos doesn't time out.
- When an album name collides with another entry on the same date, add a short distinguishing word to the title rather than a number.
- Keep a mapping file (entry to album name to photo uuids) on the box, so later runs can update the journal instead of rebuilding it.
