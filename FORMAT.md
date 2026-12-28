# Manicule's Markdown files

With the helper installed, Manicule keeps your library in a folder on your computer as plain Markdown files: one file per bookmark, keyed by a permanent id. You, a sync app or an AI tool can read these files. This page describes [the library folder](#the-library-folder) and [every field](#every-field) Manicule stores per page.

Earlier versions kept one Markdown file per address (format version 1); Manicule no longer writes or reads those files, and Import refuses the old backup zip and Manicule files that hold them. Their description is in this page's history.

## The library folder

The library folder holds the master copy: one file per bookmark, keyed by a permanent id rather than by address. The code that writes and reads it is `encodeLibraryFile`, `readLibraryFile`, `encodeLibraryMarker` and `readLibraryMarker` in `packages/core/src/library-file.ts`; this section and that code must agree.

### Layout

| Path | Holds |
| --- | --- |
| `.manicule/library.md` | The library marker: front matter with `manicule_library`, the compatibility floor (`1`–`5`). Floor 1 has no `cutover`; floors 2–5 carry the same `cutover` identity. Explicit creation in Settings starts at floor 2 with the creator’s reserved cutover. See [join and writer authority](../ARCHITECTURE.md#join-and-writer-authority) for upgrade rules. |
| `<readable part>-<id>.md` | One bookmark. The readable part comes from the title when Manicule first tries to write the file. A retry keeps that name even if the title has changed. The name is only a label: the bookmark is the `id` in the front matter. |
| `.manicule/folders/<id>.md` | One folder. |
| `.manicule/deletes/<id>.md` | A delete record: what stays of a bookmark or folder you emptied from the Trash. A terminal remembered-page purge also uses this path, at floor 4. |
| `.manicule/settings/settings.md` | Floor 2: `settings`, with the reserved id `settings`. |
| `.manicule/smart-collections/<key>.md`, `.manicule/search-providers/<key>.md` | Floor 2: `smart-collection` or `search-provider`, with the lowercase SHA-256 of the UTF-8 envelope id as `<key>`. |
| `.manicule/remembered-pages/<id>.md` | Floor 4: `remembered-page`, with the exact permanent id in the name. |
| `.manicule/machines/<writer>.md` | Floor 2: `machine`, with the exact writer in the name. |
| `.manicule/stacks/<id>.md` | Floor 5: `stack` at record version 2, with the exact stack id in the name. |
| `.manicule/activity/<key>.md` | Floor 3: `activity-entry`, with lowercase SHA-256 of the UTF-8 JSON pair `[origin, id]` as `<key>`. Activity has a separate listing; it does not count toward the tree listing limit. |
| `.manicule/notes/<writer>.json` | Floor 3 or later: one v2 verification manifest per Activity writer. These controls carry separately sequenced parts (kind, target, slot, stamp or revision digest, optional context digest, value digest and creation time) and confirmations, not note text or change groups. Optional `tasks` carries Continue references after a checked mirror pass, newest per target (at most 256). Each binds a writer operation number and interaction time to a permanent ID. An unfinished scroll includes the position stamp and address revision. Opening a stack or member includes the SHA-256 of compact JSON pairs `[member ID, address stamp key]` in displayed order and, for one member, its ID. No titles, addresses or text travel in a reference. Parts, confirmations and references share a 1,000-entry, 384 KiB and 30-day limit. |
| `.manicule/checks/<writer>.json` | Floor 3 or later: one v1 round-trip check per participating Activity writer, at most 32 writers and 4 KiB per file. Each file holds an invitation, challenge or reply with scoped identities, nonces, generation, issue time and the fixed deadline 24 hours after invitation. Not a record or delivery confirmation. |

Tree files stay version 1 without a rewrite when the floor is raised. A bookmark is written at version 3 only when its file carries `readingPosition`; it keeps its existing path. Version 2 and 3 files must match their kind’s path and have a checked digest. A version 3 bookmark file whose digest does not match is a hand edit, as at version 1. Writing a version-3 bookmark requires an exact checked marker at floor 3 or later. For both bookmarks and Remembered pages, publishing a new or changed reading position requires a live local helper enrollment for the checked marker. Ordinary edits can carry the unchanged position and stamp of the exact canonical record without enrollment. The helper reports conflicting marker siblings without treating them as records. A recognized Syncthing suffix is accepted for record reads and hash-checked conflict removal, not for writes.

The Settings `seed` binds the designated writer to the original floor-2 marker hash, even when no theme was chosen. The `theme` field holds one stamped pair: `choice`, and the complete theme palette only for `imported`. An explicit reset is `{"choice":"desktop"}`. The designated profile’s `listSeed` maps each initial list file path to its checked field and delete stamps (an empty map covers an empty seed). Each stored list entry has its own record; a shipped smart collection’s default record uses the reserved `0.0.seed` stamp. A shipped search provider override or Use it is one atomic value. Order and built-in sort fields are separate from list entry files; see [shared list settings](PRD.md#88-settings-synced-and-machine-decision-100). The canonical Settings fields `rememberedSeed` and `rememberedActive` bind the designated writer to the original floor-4 marker hash, including in a floor-5 library. The durations `rememberedExpiryDays` and `readLaterLapseDays` each store a positive integer in days or `never`. See [join and writer authority](../ARCHITECTURE.md#join-and-writer-authority) for activation and write rules.

A checked Remembered body uses record version 2, or version 3 with a reading position. A terminal receipt uses record version 3, names `target_kind: remembered-page`, carries a purge covering its delete, and has no tree parent chain. A terminal receipt for a combined page carries `coveredSources` as checked at confirmation. It bars those ids even before their bodies arrive, not other ids at the same address. A promoted source’s receipt keeps `promotedTo` so copy cleanup waits for the paired bookmark even if the retirement body has not arrived. The helper compares the marker, canonical Settings and receipt hashes at cleanup; ambiguous copies are kept. Other disabled record kinds, their delete records and their conflict copies stay held without being applied or cleaned up.

Activity records contain the six stamped fields `origin`, `createdAt` (milliseconds since the Unix epoch), `sequence`, `summary`, `targets` (permanent ids) and `status` (`applied`, `undone` or `redone`). A status change advances the counter without changing creation time or references. The 30-day window uses creation time, even if a copy arrives late. Undo, Redo and browser node ids stay in the local Activity database. Only a helper session holding the origin's local enrollment may publish or remove its canonical files. If the saved claim is refused, an explicit rejoin enrolls a new origin for future entries without rewriting rows from the previous origin. Only a different checked helper installation causes local copied inverses to be discarded on rejoin. Activity continuations are independent of tree files and saved-copy continuations.

Each shared stack uses its permanent id as its file name. A stamped `member:<page-id>` field stores a position key, or `null` for a removed member. A pointer to a page that has not arrived is still a member in the file. A declined offer does not write a stack file. Deleting a stack file by hand does not delete the stack: the next pass that lists the whole folder writes the missing file back.

The library listing ignores the helper's staging files for the marker, records and saved copies; they are neither records nor evidence that a sync delivery is underway. Join and its Trash step stop on an incomplete snapshot. If a record cannot be read, Manicule names the path so you can restore a readable copy rather than wait for syncing.

A bookmark in the Trash keeps its file: the delete is a stamped entry in it (`deleted`). Delete a bookmark through Manicule: a file you delete by hand is not a delete, and Manicule writes it back the next time it writes that bookmark. A recognized Syncthing conflict copy can supply a second version of the same permanent id; see [conflict handling](PRD.md#86-sync-and-conflicts).

### Stamps

Every field carries the stamp of its last write, written as `<time>.<counter>.<writer>`: the time in milliseconds since 1970 (UTC), a counter, and the id of the browser profile that wrote it. For an ordinary field the higher stamp wins; time first, then the counter, then the writer id. For `type`, compare the `typeChosen` stamps first. For `facts`, compare the `url` stamps first: the same facts stamp at another address revision can be a different write.

### Tree front matter

| Key | Type | Meaning |
| --- | --- | --- |
| `manicule_library` | number, required | Tree envelope version, `1`, independent of the marker floor. |
| `kind` | `bookmark`, `folder` or `delete`, required | What the file holds. |
| `id` | string, required | The permanent id. Bookmark names are labels; folder and delete filenames must match the id. |
| `fields` | list of maps, required | One entry per field, sorted by name. Each entry has `name`, `stamp`, and the value as one of `value`, `json` or `body`. |
| `name` | string | Inside a `fields` entry: the field's name. Fields Manicule does not know are kept with their stamps and merged like the others. |
| `stamp` | stamp | The stamp of the field's last write; inside `deleted`, of the delete; inside `purges`, of the purge. |
| `value` | value | Inside a `fields` entry: the value, on its line or as a map below it. |
| `json` | string | Inside a `fields` entry: the value as JSON, for a value the plain form cannot hold (a list of maps, an empty map). |
| `body` | `true` | Inside the `note` field's entry: the note is the body, below the front matter. |
| `deleted` | map | Only when the bookmark or folder is deleted: the delete's `stamp`, `seen` (a list of `name` and `stamp`: the stamp of each field the delete had seen; an edit the delete had not seen keeps the bookmark; the name `deleted` is no field: its stamp is that of the last delete a restore or an edit had undone before this one) and `live_twins`. A new delete keeps what the deletes before it had seen. Compare `seen` stamps for `url` and `facts` as one pair, address first: an older address’s facts are covered, but their stamp cannot cover a correction at the newer address. |
| `live_twins` | list of ids | Inside `deleted`: the bookmarks with the same address still live when this one was deleted or, for a copy removed in Duplicates that leaves none of those, the page's copies at other spellings. Of several deletes, only those made since the last undone one count, and only the ids they all name. |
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

Page text and image copies sit beside the bookmark files, each written once and never changed. A copy's name starts from the page's address: a readable slug of the normalized URL without its scheme (accents removed, lower case, every run of characters other than `a`–`z` and `0`–`9` made `-`, at most 60 characters, `bookmark` when empty), `-` and the first 10 hex digits of the FNV-1a 64-bit hash of the normalized URL's UTF-8 bytes. Then `.text.<hash>.md` for page text (at most 1,000,000 bytes), `.image.<hash>.<ext>` for an image copy or screenshot (`png`, `jpg`, `webp` or `gif`, at most 10 MB), or `.full.<hash>.mhtml` for a full copy (at most 30,000,000 bytes), where `<hash>` is the first 16 hex digits of the file's SHA-256. The `copies` field names the current text and image copy, and `fullCopy` the full copy. The code is `sidecarFileName` and `copyFileName` in `packages/core/src/copy-state.ts`.

### Editing by hand

Every hand edit is shown in **Sync conflicts**, never taken in: a file whose bytes do not match its `digest` is shown beside the library's values, where you keep the file's text or the library's. If you change only a discovery’s value and its stamp still matches the library’s, Manicule writes its own value back without asking. Until you choose, Manicule does not write over that file. To clear a field, keep its entry and `stamp` and set its value to `null`: an entry you delete counts as cleared only when the file shows that its writer had the value held in the library, and otherwise that value stays. If no field left in the file has a readable `stamp`, every entry you deleted counts as cleared, except its kind, place, position, reading position and discoveries, which stay. Manicule treats malformed or unclosed front matter as unreadable and leaves the file alone until it can be read. Incomplete intake cannot establish absence or move or release an existing checked path claim; an incomplete join snapshot is refused.

If a field has the wrong type or holds a number too large to save, or you change a bookmark into a folder or vice versa, **Sync conflicts** names the field and leaves the choice open. Nothing from the edit is saved. Fix the file (for example, quote a numeric tag as `"2024"`) or keep the library’s version. If the file is in the wrong place for the version you chose, correct it or wait for the library’s version to arrive.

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
2. **Adding a field never changes the version.** Adding an ordinary field or a value to a list of values is not a format change. The non-reviving `readingPosition` is an exception: a bookmark carrying it uses format 3, so a format-2 reader cannot mistake it for an owner edit if bytes arrive before the marker. Bookmark files without it keep format 1.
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
| `created` | time | When the record was first created, or the bookmark’s original added date kept on import or deletion if earlier. | built |
| `updated` | time | When a field you set last changed. | built |
| `restoreKeys` | list of maps | Where a deleted bookmark was, so Restore puts it back. | built |
| `linkCheck` | map | The last broken-link check: `status` (`ok`, `redirect`, `blocked`, `broken`, `unreachable`, `timeout` or `local`), `httpStatus` (a number or `null`) and `checkedAt` (time). `redirect` with no `httpStatus`: the checker did not follow the redirect; `blocked`: the site refused the checker (401, 403 or 429); `local`: an address on the local network, not checked. A check does not change `updated`. | built |
| `type` | `article`, `video`, `image` or `link` | The media type (decision 244); more values may be added. A record without it gets its type from the address alone. When two versions of a record merge, the higher `typeChosen` stamp decides first (a version without the field counts as lowest): that version's `type` is kept, or none when it has none. Only under equal `typeChosen` stamps does the higher `type` stamp win. | built |
| `typeChosen` | `true` or `null` | `true`: the user chose the type, so detection never changes it. `null`: the choice was taken back, for example by undoing a first choice. Detection does not write this field. An older file can hold `false`, which reads as not chosen. | built |
| `facts` | map | Typed facts saved with the page; a write that changes `url` without setting them writes `null`. The latest address revision keeps its own facts, even `null` or absence. Only within that revision does the higher facts stamp win. Article: `author`, `site`, `published` (time), `word_count`. Video: `channel`, `duration` (seconds), `uploaded` (time), `chapters` (list of `{ at, title }`, `at` in seconds), `position` (seconds watched). Image: `width`, `height`, `source_page`, `image_url`, `colors` (list of `#rrggbb`). | built |
| `pageText` | time | When the current page text was taken; absent when there is none. | built |
| `imageCopy` | time | When the current image copy or screenshot was taken. | built |
| `copies` | map | Per kind (`text`, `image`), which copy file is current: a `reference` (`file`, `taken`, `stated`) and a `cleared` time; a reference stated up to `cleared` no longer counts ([Copy files](#copy-files)). | built |
| `fullCopy` | map or `deleted` | The full copy kept of the page: `file` (its name, see [Copy files](#copy-files)), `taken` (the capture time) and `bytes` (its size, 1 to 30,000,000), and no other key. The word `deleted` tells each browser to remove this page’s full copies, including earlier ones. A later Keep replaces it. A value of any other shape names no copy and stays as it is. `has:copy` reads it. An export, a scheduled backup and the backup before an upgrade keep this field and leave the file out; the backup before an upgrade does so without a message. | built (066-full-copies) |
| `later` | time | Marked Read later, at this time; absent when not marked. With `dropped` also set, `later` decides: marked when it is after `dropped`, else dropped. | built |
| `upNext` | number | Place in Up next, 1 first; absent when not in Up next. Readers tolerate gaps and ties, ordering by place, then `later`, then normalized URL. | built |
| `dropped` | time | When the read-later mark lapsed unread (Dropped from queue); cleared when marked again. | built |
| `read` | time | When the page was last marked read. | built |
| `readingPosition` | `{ addressRevision: { time, counter, writer }, value: number }`; value 0 to 1 | Bookmark article progress at the exact stamped address revision. A newer revision wins before field stamps are compared. It neither revives Trash nor marks a page Read. A video's place is `facts.position`. | built (bookmarks from floor 3; remembered pages at floor 4) |
| `due` | time | When it is due. Set reminder writes `due`; Done removes it. There is no separate snooze field: `is:snoozed` is a `due` in the future. The value is the start of the chosen day in local time, as a UTC time. | built |
| `remembered` | boolean on a shared remembered-page record; time or a boolean carried over on promotion on bookmark records | Shared Remembered eligibility. Its stamp starts or restarts the shared clock after an owner action. | built |
| `lastUse` | `{ at: number, revision: Stamp }` | Shared remembered-page use in milliseconds. Only the exact address revision counts, and the latest eligible use wins. A closed local day contributes at most one automatic-use write per writer and permanent id. It cannot revive a deleted page. | built |
| `rememberedOrigin` | `{ writer, epoch, revision: Stamp, preJoin: boolean }` | Origin record-store writer and join epoch of a checked Remembered source, bound to its address revision. The epoch contains no local path. | built |
| `combinedInto`, `combinedAt`, `retiredFromTrash` | id, `[sourceRevision, survivorRevision]`, boolean | Non-terminal retirement on the source's own body, with its `deleted` mark. Its original content stays in that body, separate from the survivor. | built |
| `rememberedSource:<id>` | `[sourceRevision, survivorRevision, fieldStamps]` | Survivor's checked association with the source and the versions seen when it was combined. A combined forget records seen source stamps in `deleted.seen`. | built |
| `coveredSources` | list of permanent ids | Terminal Remembered receipt only: exact associated ids named by the confirmed purge. | built |
| `promotedTo` | bookmark permanent id or null on a remembered page; bookmark id on a terminal receipt | The retirement names the destination by id; Undo clears the retirement. No address match supplies this proof. | built |
| `promotionSeen` | source field stamps on a retired remembered page | Keeps the promotion’s observed edits separate from a concurrent Forget’s. | built |
| `promotionSource` | remembered permanent id on a bookmark | Pairs the destination with the checked retirement. | built |
| `lastUsed` | time | When a remembered page was last used by an explicit action (Remember, re-Remember, restore, a note or tag edit). Opens and visits never write it; the expiry date on a machine is the latest of this field, `updated` and local last use, plus the expiry period (decision 405). | built |
| `purposePage` | `true` / absent | A purpose page: a remembered page made by Read later or Set reminder on an unsaved page, on the short clock (decision 608). | built (204-purpose-pages-and-overdue) |
| `ai` | map | AI metadata with its own `schema` version ([PRD §8.2](PRD.md#82-records-and-fields)). | reserved (010-ai) |
| `note` | Markdown | The note, written as the file's body. | built |
| `highlights` | list | Highlights and clips. | reserved (065-highlights) |

Not stored per page, on purpose: **stacks** (each has its own [library record](#the-library-folder)), **opens and other usage** (per computer, in the browser only), embeddings and the search index (rebuilt on each computer), and Chrome's ids. Taking a copy writes `pageText`, `imageCopy`, `copies`, `fullCopy` and `facts` without changing `updated`, as a link check does; the other fields change `updated` like any edit.
