# cms-content-manager
CMS Network YouTube Content Importer (CMS Content Manager 3.0)

Open `index.html` in a browser (`Content.html` is an identical copy) and enter a YouTube Data API key. The key is never saved.

## Scan
Paste **any number of playlists, channels or @handles, one per line**, then press **Scan**.
- **Playlist and channel info** shows, for each source: title, creator, start date, description, number of videos, how many were added, total runtime, upload date range, subscribers and channel views (channels only), and every skipped video with the reason (private or deleted, not public, embedding turned off, still processing, live or upcoming, too short, content-type filter, or already in an earlier source). **Copy info as text** puts all of it on your clipboard.
- **Make each playlist or channel its own show** (on by default) creates one show per source, named after the playlist or channel, with its videos assigned. **Export every show** downloads one catalog file per show.
- **Keep each playlist's own order** (on by default) keeps the playlist's running order instead of sorting oldest first. Channel uploads are always oldest first.
- A video that appears in more than one source is kept in the first one only.

## Check the site for new episodes (new in 3.0)
Enter the API key, then press **Check every show on the site**. The page reads CMS TV's current catalog (`/tv.json` and `/tv/runtime.json` on the site), looks at every show's channel or playlist, and keeps only videos that were uploaded or added within **Look back (days)** and aren't on the site yet.
- Each new video is matched to its show. A channel with one show on the site goes to that show; a channel with several (REVOLT, Druski, It Is What It Is) is matched by the show's name in the video title, longest name first. Anything it can't match shows under **View → Unassigned videos** so you can assign it to a show or remove it.
- Clips much shorter than a show's existing episodes (under half its shortest one) and YouTube Shorts are skipped. Without runtime.json, **Minimum minutes** is used instead.
- Channels that only have movies on the site are skipped unless you tick that box.
- **Export update file** downloads one `cms-tv-update-YYYY-MM-DD.json`: `shows` holds each show's new episodes only (marked `"update": true` with the site's show id, seasons labelled the way that show already labels them), and `needsShow` holds the unmatched ones. Add these episodes to the show's existing catalog in Cms-site `tools/master_catalogs`, then run `merge_master.py` and `build_live.py`. Never drop an update file in place of a full catalog.
- If the page can't read the site (the browser blocks it when the site doesn't allow cross-site reads), open **Can't reach the site?** and load `public/tv.json` (and `public/tv/runtime.json`) from the Cms-site repo.
- The date of the last check is kept in this browser so you know how many days to look back. The API key is still never saved.

## Catalog format
Same `schemaVersion: 1` format as before, so the site's `tools/merge_master.py` and `tools/import_catalog.py` read it unchanged. New fields: show `description`, `creator` and `playlistId`; episode `tags`, `viewCount`, `likeCount`, `commentCount`, `playlistId`, `playlistTitle` and `playlistPosition`. Workspace backups also save the source info (`workspaceSources`).

Public, processed, embeddable videos only. Review content rights before publication.
