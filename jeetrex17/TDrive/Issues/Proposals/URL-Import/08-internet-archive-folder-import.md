# Internet Archive Item, Directory and Collection Import

> Status: proposed extension to the unified URL Import design; not implemented.
> Parent proposal: [URL Import master proposal](00-master-proposal.md)
> Scope: Internet Archive item pages, their file listings, directory-style download views, and (as a separately confirmed operation) collections.
> Design principle: preserve the existing resolve → review → acquire → stage → TDrive upload pipeline. This is a provider-specific discovery and selection capability, not a second uploader.

## 1. Motivation

The current proposal includes a direct Internet Archive MP4 URL as an example. That only covers downloading one known file. It does not cover the common workflow where a user opens an Internet Archive item and wants to import the contents of that item, or a selected subfolder, into TDrive.

The desired interaction is:

1. User pastes an Internet Archive item, directory-style, or collection URL into **Import from URL**.
2. TDrive recognizes that the URL represents a browsable container rather than a single file.
3. TDrive resolves the listing and opens an **Import from Internet Archive** preview.
4. The preview explains what will be imported and lets the user select the whole item, a folder, or individual files.
5. User chooses **My TDrive** or a destination inside an existing **shared folder**.
6. User confirms. Selected files are acquired with bounded concurrency, staged privately, and handed to the existing TDrive upload queue.

A direct Internet Archive file URL must continue to use the normal single-file import flow. Do not show the folder prompt for an unambiguous direct file URL.

## 2. URL classes and expected behavior

Treat these as distinct source classes; URL shape alone is not sufficient proof that the resource is accessible or that it represents a folder.

| Source | Example shape | Expected behavior |
|---|---|---|
| Direct archive file | `https://ia...us.archive.org/.../file.mp4` | Existing direct-file flow; no folder prompt |
| Item details page | `https://archive.org/details/{identifier}` | Resolve the item manifest and show the item contents preview |
| Item download view | `https://archive.org/download/{identifier}/` | Resolve the same item manifest; optionally use a path component as the initial folder selection |
| Item file URL | `https://archive.org/download/{identifier}/{path}` | Resolve the containing item and preselect that file/path where the manifest confirms it |
| Collection page | `https://archive.org/details/{collection_identifier}` or another recognized collection context | Show a separate collection-import confirmation and scope selector; never silently treat a collection as one ordinary item |

A collection is a set of archive items, not necessarily one filesystem directory. Its import semantics must remain distinct from importing one item's file tree.

## 3. Provider resolver and manifest discovery

Add an Internet Archive resolver to the resolver registry. Its responsibilities are limited to identifying the archive resource, obtaining metadata/listing information, normalizing entries, and presenting a safe selection model. It does not upload files.

### Item metadata

For a known item identifier, use the Internet Archive metadata endpoint as the primary structured source:

```text
https://archive.org/metadata/{identifier}
```

Treat the returned metadata as untrusted remote input. Parse the file records and relevant item metadata; do not assume every record is downloadable, original, media, or safe to import. Validate actual download URLs and redirects through the same backend egress/SSRF policy used for all URL imports.

Relevant file-record fields may include names, sizes, formats, checksums, MIME/type information and other metadata. Treat every field as optional and version-dependent. The implementation must tolerate absent, malformed or unexpectedly typed fields and report incomplete metadata rather than fabricate values.

### Directory-style listing

The `/download/{identifier}/` view is a directory-like presentation of an item's files, not a guarantee of a native filesystem tree. Prefer the structured item manifest as the authoritative inventory. Where the manifest contains path separators, reconstruct a virtual folder hierarchy from the normalized relative paths. Do not scrape rendered HTML as the primary source when a structured metadata response is available.

If a URL contains a path beneath an item, normalize and validate it against manifest entries before using it as a folder or file preselection. Reject traversal components, absolute paths, encoded separator tricks and paths that escape the item root.

### Collections

Collection discovery is a separate capability. It must resolve the collection's member items using a supported, bounded Archive.org search/metadata mechanism validated during implementation. Do not assume an item's metadata response contains a complete collection listing. Paginate deliberately, expose the number of discovered items and any truncation, and require explicit confirmation before importing multiple items.

The initial implementation may defer collection import while still supporting individual item trees. If collections are enabled, use the same preview/selection model at the item level and make the chosen hierarchy policy visible.

## 4. User experience: folder import prompt

After resolving an item page or directory-style URL, open a dedicated preview dialog rather than immediately queuing every file.

### Example interaction

```text
Import from Internet Archive

Item: {item title}
Identifier: {identifier}

[ ] Select entire item

Files: {count}     Total size: {known total / unknown}
Folders: {count}

▾ Documents
  [ ] book.pdf
  [ ] notes/
      [ ] chapter-01.pdf
      [ ] chapter-02.pdf

▾ Media
  [ ] lecture-01.mp4
  [ ] lecture-02.mp4

▾ Other files
  [ ] metadata / supplementary files (collapsed)

Destination
  (•) My TDrive
  ( ) Shared folder
      [Choose shared folder...]

[Cancel] [Import selected ({count})]
```

This is a behavioral sketch, not a required visual layout. The dialog must make it clear when the size is partial or unknown and must not display a misleading exact total.

### Required selection behavior

- Select the entire item.
- Select/deselect individual files.
- Select/deselect a folder recursively.
- Expand/collapse folders.
- Show file name, type/format, size when known, and warnings where useful.
- Show selected file count and aggregate known size.
- Preserve the original relative folder hierarchy by default.
- Allow the user to choose whether to import only the selected folder's contents or include its descendants; folder selection should be intuitive and explicit.
- Do not automatically import every file in a collection.
- Keep metadata-only, checksum, torrent, thumbnail, derivative and other auxiliary records out of the default selection where reliably identifiable, while allowing an explicit **Show auxiliary files** option. Do not classify solely by extension if that could hide legitimate user files.
- If the resolver cannot confidently classify a record, include it in an **Other / unclassified** group with a visible warning rather than silently discarding it.
- If all files are filtered out, explain why and let the user reveal auxiliary entries.

### Destination selection

The user must be able to choose:

1. **My TDrive** — import into a folder under the user's personal drive.
2. **Shared folder** — choose an existing shared folder and, where supported by TDrive's permission model, a destination subfolder.

Reuse the existing destination picker and permission validation. Do not assume a shared folder is writable merely because it appears in the UI; validate access at confirmation and again at upload time as required by the existing upload contract. If the user lacks write permission, block the import with an actionable explanation.

The selected destination, encryption settings, and folder-creation choices must be captured in the same normalized review/queue model used by other import sources.

## 5. Folder hierarchy and naming

Preserve the archive item's relative directory structure under one user-selected destination root by default.

Example:

```text
Internet Archive item
├── Documents/
│   ├── book.pdf
│   └── notes.txt
└── Media/
    └── lecture.mp4

TDrive destination
└── {chosen destination}/
    ├── Documents/
    │   ├── book.pdf
    │   └── notes.txt
    └── Media/
        └── lecture.mp4
```

Rules:

- Treat manifest paths as untrusted relative paths. Normalize separators and reject absolute paths, dot-dot traversal, control characters where unsafe, and path collisions after normalization.
- Sanitize individual path segments using TDrive's established filename policy.
- Keep display names separate from canonical source paths.
- Resolve duplicate names and case/Unicode normalization collisions deterministically and show conflicts before confirmation.
- Do not flatten all files into one folder unless the user explicitly chooses a flattening option.
- For collection imports, make the top-level item grouping explicit (for example, one subfolder per archive identifier/title); do not merge similarly named files from unrelated items silently.

## 6. Normalized import representation

Represent a container import as a parent request with a manifest and selected child import items. Adapt names and serialization to the actual codebase rather than copying this illustrative schema literally.

```go
type ArchiveImport struct {
    RequestID       string
    Identifier      string
    ItemURL         string
    Title           string
    SelectionRoot   string
    ManifestVersion string
    Entries         []ArchiveEntry
    SelectedEntryIDs []string
    Destination     ImportDestination
    Warnings        []string
}

type ArchiveEntry struct {
    EntryID       string
    RelativePath  string
    Name          string
    Kind          string // file or directory
    SizeBytes     *int64
    Format        string
    MIMEType      string
    DownloadURL   string // transient; do not persist signed/expiring URLs unnecessarily
    Checksum      string
    Selected      bool
    Warnings      []string
}
```

The actual implementation should avoid persisting unnecessary raw URLs or remote metadata. If direct download URLs are derivable from the item identifier and encoded relative path, derive them through a single tested helper and still validate the final URL/redirect chain. Preserve checksums only as untrusted verification inputs; they do not authenticate the archive origin.

## 7. Acquisition and upload behavior

- Create one child transfer per selected file, grouped under one parent archive-import operation.
- Reuse the existing acquisition manager, private staging manager, upload adapter, destination/encryption handling, transfer queue and Activity model.
- Enforce global and per-host concurrency, per-file and aggregate byte limits, timeouts, disk headroom and queue capacity.
- Never download every file into renderer memory or use whole-file base64.
- A file failure must not silently cancel unrelated selected files. Show per-file outcomes and a parent summary.
- Support canceling the entire import and, where practical, an individual file.
- Retry only failed acquisition items under the ordinary URL-import retry rules. Re-fetch/revalidate manifest metadata if the item has changed or the source URL has expired.
- Do not blindly retry uncertain Telegram sends; the existing uploader's outcome classifier remains authoritative.
- Preserve the selected directory tree when creating destination folders. Reuse existing folder-creation APIs and permissions; do not introduce a parallel TDrive folder/upload implementation.
- Report resolving, listing, awaiting selection, queued, acquiring, ready-to-upload, uploading, completed, failed, cancelled and partial-completion states distinctly.

## 8. Consistency, mutation and duplicate handling

Archive item contents can change between preview and acquisition. The design must account for this:

1. Record a manifest fingerprint or a stable snapshot of the selected entry metadata at preview time.
2. Before acquisition, revalidate selected entries and their expected sizes/checksums where available.
3. If an entry disappears, changes materially, or its path maps differently, mark it for attention and ask the user to refresh/reconfirm rather than silently substituting another file.
4. Treat Archive.org checksums as remote-provided integrity hints, not proof of authenticity.
5. Detect likely duplicates within the selected import and against destination entries where supported by TDrive. Make the conflict policy visible (skip, rename, or replace only where the existing product explicitly supports safe replacement).
6. A retry should not create duplicate destination folders or duplicate uploads after an uncertain prior upload. Use existing queue identity/reconciliation behavior.

## 9. Security and abuse controls

All archive requests are remote URL fetches and must inherit the shared URL-import security boundary:

- Allow only approved HTTP/HTTPS destinations.
- Validate DNS resolution and every redirect hop; block loopback, private, link-local, multicast, reserved and cloud metadata addresses unless a narrowly reviewed exception exists.
- Protect against DNS rebinding and redirect-to-private-address attacks.
- Do not trust URL paths, item identifiers, manifest file names, MIME types, sizes or checksums.
- Canonicalize item identifiers and relative paths; reject traversal and ambiguous encodings.
- Apply response, manifest-entry, pagination, item-count, byte, time, disk and concurrency limits.
- Do not follow arbitrary URLs embedded in metadata without passing them through the same SSRF policy.
- Never execute or preview imported content in a privileged context.
- Keep credentials, cookies and sensitive request headers out of logs and persistent Activity state.
- Ensure cancellation reaches metadata requests and all child download operations.

The resolver must not bypass Archive.org access restrictions or attempt authenticated/private access in this initial scope. Authentication/cookie support remains separately deferred.

## 10. Phased delivery recommendation

This capability is best delivered incrementally without delaying basic direct URL import.

| Delivery step | Scope | Acceptance outcome |
|---|---|---|
| IA-A: item manifest resolver | Recognize item details/download URLs; fetch and normalize item manifest | Item resolves into a safe, bounded listing; direct-file behavior unchanged |
| IA-B: item preview and selection | Folder tree, select-all, folder/file selection, size/count, auxiliary-file visibility | User can review and select a subset before any download begins |
| IA-C: destination and hierarchy | My TDrive/shared-folder destination; preserve nested paths | Selected files create the intended structure under a permitted destination |
| IA-D: bounded acquisition | Child transfers, concurrency, progress, cancellation, partial failure and retry | Selected files use existing staging/queue/uploader without a parallel upload path |
| IA-E: collections | Discover collection members and select items/items' folders | Collection import is explicitly scoped and never starts an unbounded bulk import |

IA-A through IA-D should be treated as the minimum useful item-folder capability. IA-E is a later extension because collection membership and total size can be large or paginated. This is a proposed extension; map it to the existing master roadmap only after maintainer review.

## 11. Acceptance and verification matrix

| ID | Scenario | Expected result |
|---|---|---|
| IA-01 | Paste a direct Archive.org media file URL | Existing single-file flow; no folder prompt |
| IA-02 | Paste a valid item `/details/{identifier}` URL | Item manifest resolves and preview opens |
| IA-03 | Paste an item `/download/{identifier}/` URL | Same item preview opens |
| IA-04 | Paste a file path within an item | Item preview opens with that file preselected when it matches the manifest |
| IA-05 | Select entire item | All eligible entries become selected; count and known size update |
| IA-06 | Select one nested folder | Only descendants of that folder are selected |
| IA-07 | Deselect one file after selecting its parent | Only that file is removed from selection |
| IA-08 | Manifest contains metadata/derivative records | Default filters are explained; auxiliary files remain revealable |
| IA-09 | Manifest has missing/invalid sizes | UI shows unknown/partial totals rather than zero or a false exact total |
| IA-10 | Import into My TDrive | Selected files and hierarchy appear under chosen personal destination |
| IA-11 | Import into writable shared folder | Selected files and hierarchy appear under chosen shared destination |
| IA-12 | Shared folder is not writable | Confirmation is blocked with actionable permission feedback |
| IA-13 | Manifest includes traversal or colliding paths | Unsafe entries are rejected or shown as conflicts; no path escapes destination root |
| IA-14 | Archive item changes after preview | Changed/missing entries are reported and reconfirmed |
| IA-15 | One file fails during a multi-file import | Other selected files proceed; parent reports partial completion |
| IA-16 | Cancel parent import | All owned child operations stop safely; no staged file is deleted while in use |
| IA-17 | Large manifest / excessive item count | Bounded pagination/entry limits apply and truncation is explicit |
| IA-18 | Collection URL submitted | Separate collection scope preview/confirmation; no automatic bulk import |
| IA-19 | Manifest contains URL pointing to a private IP | Shared SSRF policy blocks it |
| IA-20 | Re-run after uncertain upload outcome | Existing reconciliation rules prevent blind duplicate sends |

## 12. Open implementation questions

1. Which exact Archive.org search/metadata API and pagination contract should collection discovery use, and what current limits apply?
2. What entry-count, per-file size, aggregate size and manifest response limits are reasonable defaults?
3. Should the first release offer folder creation automatically, or require the destination folder to exist?
4. Which TDrive APIs can create nested destination folders and validate shared-folder write permission?
5. What exact Archive.org file classes should be excluded by default, and how can legitimate files avoid being hidden?
6. Can current upload queue/Activity models represent parent/child imports without disruptive changes?
7. How should overwrite/duplicate behavior map to existing TDrive semantics?

These questions should be answered by inspecting the current upstream code and supported Archive.org behavior during implementation. This document does not claim those APIs or behaviors have been implemented or integration-tested.

## 13. Relationship to the parent proposal

This document extends the existing direct URL and resolver-registry design with a provider-specific container import workflow. It does not change the existing principles:

- One resolver produces normalized reviewable items.
- Acquisition has exactly one owner per file.
- Files are staged privately where required.
- Existing TDrive upload APIs, queue, encryption, destination and Activity remain authoritative.
- SSRF and resource limits apply to every network path.
- Direct file URL behavior remains simple and unchanged.

No TDrive source code, upstream issues, or existing proposal files are modified by this standalone design note.
