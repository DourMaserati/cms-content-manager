# cms-content-manager
CMS Network YouTube Content Importer (CMS Content Manager 2.1)

Open `index.html` in a browser (`Content.html` is an identical copy) and enter a YouTube Data API key. The key is never saved.

## Scan
Paste **any number of playlists, channels or @handles, one per line**, then press **Scan**.
- **Playlist and channel info** shows, for each source: title, creator, start date, description, number of videos, how many were added, total runtime, upload date range, subscribers and channel views (channels only), and every skipped video with the reason (private or deleted, not public, embedding turned off, still processing, live or upcoming, too short, content-type filter, or already in an earlier source). **Copy info as text** puts all of it on your clipboard.
- **Make each playlist or channel its own show** (on by default) creates one show per source, named after the playlist or channel, with its videos assigned. **Export every show** downloads one catalog file per show.
- **Keep each playlist's own order** (on by default) keeps the playlist's running order instead of sorting oldest first. Channel uploads are always oldest first.
- A video that appears in more than one source is kept in the first one only.

## Catalog format
Same `schemaVersion: 1` format as before, so the site's `tools/merge_master.py` and `tools/import_catalog.py` read it unchanged. New fields: show `description`, `creator` and `playlistId`; episode `tags`, `viewCount`, `likeCount`, `commentCount`, `playlistId`, `playlistTitle` and `playlistPosition`. Workspace backups also save the source info (`workspaceSources`).

Public, processed, embeddable videos only. Review content rights before publication.
