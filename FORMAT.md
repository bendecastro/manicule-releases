# Manicule's Markdown files

With the helper installed, Manicule keeps your library in a folder on your computer as plain Markdown files: one file per bookmark, keyed by a permanent id. You, a sync app or an AI tool can read these files. This page describes [the library folder](#the-library-folder) and [every field](#every-field) Manicule stores per page.

Earlier versions kept one Markdown file per address (format version 1); Manicule no longer writes or reads those files, and Import refuses the old backup zip and Manicule files that hold them. Their description is in this page's history.

## The library folder

The library folder holds the master copy: one file per bookmark, keyed by a permanent id rather than by address. The code that writes and reads it is `encodeLibraryFile`, `readLibraryFile`, `encodeLibraryMarker` and `readLibraryMarker` in `packages/core/src/library-file.ts`; this section and that code must agree.

### Layout

| Path | Holds |
| --- | --- |
| `.manicule/library.md` | The library marker: front matter with `manicule_library`, the format version (`1`). Manicule reads and writes nothing in a folder without it, and refuses a folder whose marker has a newer version. |
| `<readable part>-<id>.md` | One bookmark. The readable part comes from the title when the file is first written and never changes. The name is only a label: the bookmark is the `id` in the front matter. |
| `.manicule/folders/<id>.md` | One folder. |
| `.manicule/deletes/<id>.md` | A delete record: what stays of a bookmark or folder you emptied from the Trash. Kept for good. |

A bookmark in the Trash keeps its file: the delete is a stamped entry in it (`deleted`). Delete a bookmark through Manicule: a file you delete by hand is not a delete, and Manicule writes it back the next time it writes that bookmark. A sync app's conflict copy names the same `id` as the file it copies and is read as a second version of that bookmark.

### Stamps

Every field carries the stamp of its last write, written as `<time>.<counter>.<writer>`: the time in milliseconds since 1970 (UTC), a counter, and the id of the browser profile that wrote it. For one field the higher stamp wins; time first, then the counter, then the writer id.

### Front matter

| Key | Type | Meaning |
| --- | --- | --- |
| `manicule_library` | number, required | The library format version, `1`. A file with a higher one is not read. |
| `kind` | `bookmark`, `folder` or `delete`, required | What the file holds. |
| `id` | string, required | The permanent id. Identity comes from here, never from the file name. |
| `fields` | list of maps, required | One entry per field, sorted by name. Each entry has `name`, `stamp`, and the value as one of `value`, `json` or `body`. |
| `name` | string | Inside a `fields` entry: the field's name. Fields Manicule does not know are kept with their stamps and merged like the others. |
| `stamp` | stamp | The stamp of the field's last write; inside `deleted`, of the delete; inside `purges`, of the purge. |
| `value` | value | Inside a `fields` entry: the value, on its line or as a map below it. |
| `json` | string | Inside a `fields` entry: the value as JSON, for a value the plain form cannot hold (a list of maps, an empty map). |
| `body` | `true` | Inside the `note` field's entry: the note is the body, below the front matter. |
| `deleted` | map | Only when the bookmark or folder is deleted: the delete's `stamp`, `seen` (a list of `name` and `stamp`: the stamp of each field the delete had seen; an edit the delete had not seen keeps the bookmark) and `live_twins`. |
| `live_twins` | list of ids | Inside `deleted`: the bookmarks with the same address still live when this one was deleted. |
| `purges` | list of maps | Your purges of this delete from the Trash: each `stamp`, and `purged_delete`, the stamp of the delete it purged. |
| `purged_delete` | stamp | Inside a `purges` entry. |
| `settled` | list of strings | The content hashes of hand-edited versions of this file you have already chosen on in Sync conflicts. |
| `parent_chain` | list of maps | Delete records only: the folders from the bookmark's parent up to its root, innermost first, each with `id`, `title` and `position`, so a bookmark edited elsewhere after the purge can be put back in its folders. |
| `title` | string | Inside a `parent_chain` entry: the folder's title. |
| `position` | string | Inside a `parent_chain` entry: the folder's position value. |
| `root` | `bookmarks-bar`, `other` or `mobile` | Delete records only: the root the chain ends at. |
| `digest` | string, required | A digest of the whole file without this line (FNV-1a 64 of its UTF-8 bytes, 16 hex digits). A file whose bytes do not match it is not a version Manicule wrote. |

Fields Manicule writes include `title`, `url`, `note`, `tags` and the read-later fields, and three with a fixed shape:

- `kind`, the record's kind: `bookmark` or `folder`, written once when the bookmark or folder is made.
- `place`, the move field: `parent` (the folder's id, or a root's reserved id `root:bookmarks-bar`, `root:other` or `root:mobile`), `previousParent` (the parent it moved from, or `null` for one made in place) and `previousRole` (the root, `bookmarks-bar`, `other` or `mobile`, that the previous parent sat under). Its stamp is the stamp of the move.
- `position:<stamp>`, the position value: the order key among its siblings, in a field named by the stamp of the move that placed it (as `position:1796032800000.0.A`), so it counts only while that move is the bookmark's current `place`.

A delete record keeps the bookmark's or folder's own `kind`, `title`, `place` and the `position:` field of that place, and no other field, so a folder emptied from the Trash comes back with its title and place when a bookmark inside it is edited elsewhere. It also keeps `deleted`, `purges` and `settled`.

In a bookmark or folder file, the `kind` field names the same kind as the front matter's `kind`.

### Found values and clears

Automatic discoveries (decision 624) use ordinary stamped entries in `fields`: `found.cover`, `found.excerpt`, `found.type`, `found.facts.author`, `found.facts.site`, `found.facts.published`, `found.facts.word_count`, `found.facts.channel`, `found.facts.duration`, `found.facts.uploaded`, `found.text` (one copy reference with `file`, `taken` and `stated`), `found.linkCheck` (status and check time together), and `found.fillInTried` (bulk Fill in attempt: `triedAt` as an ISO timestamp and `outcome` as `filled`, `turnedAway`, `worthRetry`, `seemsGone`, or `nothingToFill`). They do not count as edits for deletion or Sync conflicts. Hand edits to `found.*` are ignored.

Each found entry's value is an envelope naming the address revision it was read at (decision 627): `{"addressRevision":{"time":…,"counter":…,"writer":"…"},"value":…}`, where `value` is the discovery itself (or `null`). The record's current revision is the highest one any found entry carries, or the `url` entry's stamp before any discovery. Found entries merge by address revision first, then by their own stamp, so a discovery read at an old address never replaces one read at the current address. Only discoveries at the current revision are shown or count as filled or tried. A real address change writes a `null` envelope at every found key with the new revision in the same write; a write that keeps the same address keeps the `url` entry's stamp.

Manicule shows saved values first and fills blanks from discoveries, one fact at a time. A stamped `null` is still a blank. An explicit metadata clear (`{"cleared":true}` in a field or within `facts`) hides the discovery even if it arrives later. A text copy clear lives in the owner copy state and similarly hides `found.text`. Only `found.linkCheck` is read for link status; an owner-side `linkCheck` entry is ignored and dropped on the next write.

The Manicule backup file is a different format. It exports the values Manicule shows, without `found.*` entries, metadata clear markers or link checks; copy-state clears still travel. Only under Add's whole-record last-writer-wins and copy-state rules can those exported discoveries become saved values. A discovery alone does not advance `updated`.

### Copy files

Page text and image copies sit beside the bookmark files, each written once and never changed. A copy's name starts from the page's address: a readable slug of the normalized URL without its scheme (accents removed, lower case, every run of characters other than `a`–`z` and `0`–`9` made `-`, at most 60 characters, `bookmark` when empty), `-` and the first 10 hex digits of the FNV-1a 64-bit hash of the normalized URL's UTF-8 bytes. Then `.text.<hash>.md` for page text (at most 1,000,000 bytes) or `.image.<hash>.<ext>` for an image copy or screenshot (`png`, `jpg`, `webp` or `gif`, at most 10 MB), where `<hash>` is the first 16 hex digits of the file's SHA-256. The `copies` field names the current one of each kind. The code is `sidecarFileName` and `copyFileName` in `packages/core/src/copy-state.ts`.

### Editing by hand

Every hand edit is shown in **Sync conflicts**, never taken in: a file whose bytes do not match its `digest` is shown beside the library's values, where you keep the file's text or the library's. Until you choose, Manicule does not write over that file. A file whose front matter does not parse or is not closed (a sync still in progress) is left alone until it can be read; it never deletes anything.

### Library file example

```markdown
---
manicule_library: 1
kind: bookmark
id: b7Kq2xR9
fields:
  - name: kind
    stamp: "1796032800000.0.A"
    value: bookmark
  - name: later
    stamp: "1796033100000.0.B"
    value: 2026-11-30T10:05:00Z
  - name: note
    stamp: "1796032800000.0.A"
    body: true
  - name: place
    stamp: "1796032800000.0.A"
    value:
      parent: fD3m8pLw
      previousParent: root:bookmarks-bar
      previousRole: bookmarks-bar
  - name: position:1796032800000.0.A
    stamp: "1796032800000.0.A"
    value: a0
  - name: tags
    stamp: "1796032800000.0.B"
    value: [postgres, performance]
  - name: title
    stamp: "1796032860000.0.A"
    value: Postgres indexing in practice
  - name: url
    stamp: "1796032800000.0.A"
    value: https://example.com/articles/postgres-indexing
digest: "5d27fc66e25f9c3a"
---

Read the section on partial indexes again.
```

## Fields and compatibility

This section is the one home for every field Manicule will store per page, built or not yet built ([decisions 355–359](decisions/log.md)). A field that is not built yet is **reserved**: its name and meaning are fixed now, and the work item named beside it builds it. A new field takes its row here, or is added here by these rules in the same change that builds it.

Rules:

1. **Names.** A field has one `camelCase` name, its name in the library file's `fields` list. A reserved name is never used for anything else, and a field is never renamed.
2. **Adding a field never changes the version.** Adding a field or a value to a list of values is not a format change.
3. **Every version keeps what it does not know.** A field Manicule does not know (a newer Manicule's, or one of your own) is kept with its stamp and merged like the others.
4. **Reading never needs a field that was added later.** A missing field reads as its empty value (none, `false`, `[]`).
5. **Only Manicule's own fields decide anything.** Unknown fields are shown nowhere in the app; search does not read them.

### Every field

Status: **built** = written today. **reserved (item)** = not written yet; the work item named builds it.

| Field | Type | Meaning | Status |
| --- | --- | --- | --- |
| `url` | string | The address as saved. | built |
| `title` | string | The bookmark's title. | built |
| `tags` | list of strings | The page's tags. | built |
| `favorite` | `true` / `false` | Favorite or not. | built |
| `excerpt` | string or `null` | A short description. | built |
| `cover` | string or `null` | The cover image's address. | built |
| `created` | time | When the record was first created. | built |
| `updated` | time | When a field you set last changed. | built |
| `restoreKeys` | list of maps | Where a deleted bookmark was, so Restore puts it back. | built |
| `linkCheck` | map | The last broken-link check: `status` (`ok`, `redirect`, `blocked`, `broken`, `unreachable`, `timeout` or `local`), `httpStatus` (a number or `null`) and `checkedAt` (time). `redirect` with no `httpStatus`: the checker did not follow the redirect; `blocked`: the site refused the checker (401, 403 or 429); `local`: an address on the local network, not checked. A check does not change `updated`. | built |
| `type` | `article`, `video`, `image` or `link` | The media type (decision 244); more values may be added. A record without it gets its type from the address alone. | built |
| `typeChosen` | `true` / `false` | The user chose the type, so detection never changes it. | built |
| `facts` | map | Typed facts saved with the page. Article: `author`, `site`, `published` (time), `word_count`. Video: `channel`, `duration` (seconds), `uploaded` (time), `chapters` (list of `{ at, title }`, `at` in seconds), `position` (seconds watched). Image: `width`, `height`, `source_page`, `image_url`, `colors` (list of `#rrggbb`). | built |
| `pageText` | time | When the current page text was taken; absent when there is none. | built |
| `imageCopy` | time | When the current image copy or screenshot was taken. | built |
| `copies` | map | Per kind (`text`, `image`), which copy file is current: a `reference` (`file`, `taken`, `stated`) and a `cleared` time; a reference stated up to `cleared` no longer counts ([Copy files](#copy-files)). | built |
| `fullCopy` | time | When the full copy file was last taken; `has:copy` reads it. | reserved (066-full-copies) |
| `later` | time | Marked Read later, at this time; absent when not marked. With `dropped` also set, `later` decides: marked when it is after `dropped`, else dropped. | built |
| `upNext` | number | Place in Up next, 1 first; absent when not in Up next. Readers tolerate gaps and ties, ordering by place, then `later`, then normalized URL. | built |
| `dropped` | time | When the read-later mark lapsed unread (Dropped from queue); cleared when marked again. | built |
| `read` | time | When the page was last marked read. | built |
| `readingPosition` | number from 0 to 1 | How far through the page text the reader was left, to resume there. A video's place is `facts.position`. | reserved (064-read-later) |
| `due` | time | When it is due. Snooze sets a later `due`; Done removes it. There is no separate snooze field: `is:snoozed` is a `due` in the future. Snooze writes the start of the chosen day in local time, as a UTC time. | built |
| `remembered` | time | A remembered page, remembered at this time (decision 405). | built |
| `lastUsed` | time | When a remembered page was last used by an explicit action (Remember, re-Remember, restore, a note or tag edit). Opens and visits never write it; the expiry date on a machine is the latest of this field, `updated` and local last use, plus the expiry period (decision 405). | built |
| `purposePage` | `true` / absent | A purpose page: a remembered page made by Read later or Snooze on an unsaved page, on the short clock (decision 608). | built (204-purpose-pages-and-overdue) |
| `ai` | map | AI metadata with its own `schema` version ([PRD §8.2](PRD.md#82-records-and-fields)). | reserved (010-ai) |
| `note` | Markdown | The note, written as the file's body. | built |
| `highlights` | list | Highlights and clips. | reserved (065-highlights) |

Not stored per page, on purpose: **stacks** (a stack is a folder: a stack is a synced setting, decision 357), **opens and other usage** (per computer, in the browser only), embeddings and the search index (rebuilt on each computer), and Chrome's ids. Taking a copy writes `pageText`, `imageCopy`, `copies`, `fullCopy` and `facts` without changing `updated`, as a link check does; the other fields change `updated` like any edit.
