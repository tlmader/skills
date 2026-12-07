---
name: uploading-journal-photos
description: Redirect a request to save, upload, retry, or replace a journal entry's photos. Journal photos live in Apple Photos through the photo-journaling skill, and this skill stores nothing in Drive. Use when the user asks to upload journal photos, save photos to a journal, retry a photo upload, or put photos in a Drive Photos folder.
license: MIT
---

# Uploading Journal Photos

Journal photos live in Apple Photos. Hand a new photo, a retry, or a
replacement to `photo-journaling`. This repository does not include that
skill. When it is not installed, say so and stop.

A Drive folder named `Photos` that an older journal already has is legacy.
Leave the folder and the files in it where they are. Leave `Photos` and
`Photo links` cells that already point at those files as they are.

The run is complete when the photos have been handed to `photo-journaling`,
or when that skill is missing and the message says so. Drive is unchanged.
