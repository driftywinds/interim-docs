---
description: Browser uploads, local history, resume, and restricted-upload mode.
---

# Web UI and browser history

The home page creates an upload intent, PUTs the selected file directly to S3
with XHR for progress, then calls the completion endpoint. Canceling aborts the
intent. Upload URLs are short-lived, so a slow upload can fail before completion;
the UI reports that and tells the user to try again.

The home page does not show storage usage, reservations or file counts. It shows
the retention rule, upload availability and a capacity warning when full.

The warning clears when the next status check finds space. Other upload errors
remain visible.

**Cancel** stops queued and active transfers. Files already finalizing continue
until the server responds.

When you select several files, the uploader lists each empty or oversized file
and continues with the eligible files.

The file picker includes a limit hint. Screen readers can identify progress,
Retry and Cancel by filename.

## Multipart uploads in the browser

Canceling while the browser checks an interrupted upload prevents it from
resuming when the check finishes.

When multipart uploads are enabled and a file exceeds the configured threshold,
the browser uploads parts concurrently, retries failed parts independently, and
reports each ETag to interim. Failed tasks show a **Retry** button that queries
the server for completed parts and continues; it does not recreate the upload.

If the server finished an upload but the browser missed the response, retrying
recovers the file link and restores the local delete action without sending
parts again.

Interrupted multipart sessions are stored in `localStorage` under
`interim.multipart.v1` along with the upload token. Select the same file again
to resume from the recorded parts; the interrupted-upload list also offers
**Discard**, which aborts the server-side multipart upload. Session API URLs are
accepted only when they are same-origin HTTP(S) URLs without embedded
credentials; malformed, cross-origin or credential-bearing session records are
discarded.

!!! warning "The upload token is a bearer credential"

    Treat browser storage like the delete token. The multipart resume record
    keeps the upload token in `localStorage`.

## Browser history

Deleting a file also removes its link from the current upload queue.

Completed uploads are stored in `localStorage` under `interim.uploads.v1`,
including the per-file delete token. Only that browser can see the list.
File links and Open/Copy targets in that list are rebuilt from the file ID as
`/f/<encoded-id>`; stored `pageURL` values are ignored and removed on read.
Clearing site data loses the local delete ability, but the file still expires
after the configured `RETENTION` period (or, when
`RETENTION_EXTEND_ON_DOWNLOAD=true`, after `RETENTION` from the last download)
and the admin can delete it.

## Restricted upload mode

After approval, the file picker uses the limit for that hash. A zero override
removes the per-file cap. Storage and provider limits still apply.

When `PUBLIC_UPLOADS_ENABLED=false`, the home page asks for an admin-issued
user hash. It validates the hash with `GET /api/v1/keys/me`, requires
`approved: true`, and stores it in `localStorage` under
`interim.uploadHash.v1`. Future upload intents send it as a bearer token.
Invalid, revoked, or unapproved hashes clear the saved value and reopen the
prompt. The **Forget** button removes it from the browser.

If a temporary error interrupts verification, uploads stay locked. Reload to
retry with the saved hash.

You can forget a saved hash while verification is pending. A late response
cannot unlock uploads again.

The hash is never put in a URL or log line. Anyone with access to that browser
profile can read the stored value, so treat it like a password.

## Download pages

The download page never receives or displays the delete token. Its download
button links to a server endpoint that creates a fresh download link and
redirects to it. Direct object URLs do not exist in the HTML.

The file page and public metadata endpoint share a 120 requests/minute per-IP
limit. A visitor who hits it receives a 429 page asking them to try again
shortly. Download-link requests use a separate shared 120 requests/10 minutes
per-IP budget.

File checksums are disabled by default (`FILE_HASHING_ENABLED=false`): the page
shows no checksum section and makes no storage read for hashing. When enabled,
each live file page shows cached MD5 and SHA-256 checksums when both exist. For
an uncached file of at most 8 MiB, the first page view attempts a checksum read
for at most two seconds and caches both values if it finishes. Larger files are
never read for checksums. If the read fails or times out, the download button
still appears and the page says hashes are unavailable. A later refresh retries
only the eligible bounded read.

The expiry tip uses the file's stored retention rule, including the per-file
snapshot. It reads, for example, “Tip This file is removed automatically 10 days
after the last download.” Files that never expire omit the tip.
The page is written for visitors, not operators: it names the file, its size,
when it expires, and how to download or copy the link. It does not describe the
storage backend, URL signing, or bucket configuration.

## Page views and link requests

Each file page shows a page-view counter and a link-request counter.

- A **page view** is counted only when a live file page is loaded as a browser
  navigation (the browser sends `Sec-Fetch-Mode: navigate` and
  `Sec-Fetch-Dest: document`). Expired/missing pages, crawlers, unfurlers,
  prefetchers and other non-navigation GETs are not counted.
- A **link request** is counted whenever the server issues a download link,
  whether the visitor used the page button or
  `POST /api/v1/files/{id}/download`. The browser then fetches directly from
  storage, so this counts issued links, not completed byte transfers.

Counts are atomic increments on the file row, so concurrent visitors cannot lose
an update. They are per request, so refreshing the page or requesting links
again adds more. The admin table labels them **Page views** and **Link
requests**. File metadata returns `views` and `link_requests`; `downloads` is a
deprecated alias of `link_requests`.

File pages send `X-Robots-Tag: noindex, nofollow` and the matching meta robots
tag; `robots.txt` disallows `/f/`.

## Browser storage keys

| Key | Contents | Treat it like |
| --- | --- | --- |
| `interim.uploads.v1` | Completed uploads, including each file's delete token | A delete credential |
| `interim.multipart.v1` | Interrupted multipart sessions, including the upload token | An upload credential |
| `interim.uploadHash.v1` | The approved user hash in restricted mode | A password |

Clearing site data removes all three. The files themselves stay until their
expiry, and the admin can delete them.

## Design

The UI is deliberately minimal: system sans-serif, no webfonts, no logo image,
native controls, automatic light/dark mode, and monospace filenames.

## Related pages

- [Admin](admin.md) — generating and approving user hashes.
- [API](api.md) — the same flow from scripts.
- [Security model](../operations/security.md) — why anonymous credentials live
  in `localStorage`.
