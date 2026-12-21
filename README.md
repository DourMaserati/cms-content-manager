# cms-content-manager
CMS Network YouTube and SoundCloud Content Importer (CMS Content Manager 3.5)

**On a phone or any browser: CMS Admin → Content → Open Content Manager** (https://creativemindzsociety.com/admin/#content). Admin also runs scans in the background: start one, close the app, come back to review and send.
The Manager now lives in CMS Admin → Content (creativemindzsociety.com/admin/#content), locked behind the Admin passcode. `Content.html` here is its source; `index.html` only forwards the old GitHub Pages address to Admin. The live copy is `public/manager/index.html` in Cms-site: copy `Content.html` there (as `index.html`) after changing it.

## Saved on your device as you work (new in 3.5)
Your workspace (videos, shows, assignments, sources) is saved on this device as you work: after every source of a scan, and a moment after any change. Nothing is uploaded, and a YouTube API key is never saved. If the app closes, open it again and tap **Restore it**. If a scan was cut off, tap **Resume scan** to continue from the source where it stopped. If you start something new while a saved workspace is waiting, it asks first.

Export and backup files are now built once and written compactly when they're large, so saving a big scan uses far less memory. (On phones, a big scan saved as pretty-printed JSON was copied in memory several times, which could close the app.)

## One menu, progress bars (new in 3.4)
The **What do you want to do?** menu at the top opens one tool at a time: Check for new episodes, Add videos by link, Scan playlists or channels, Catalogs & backups, or Find new music (SoundCloud → CMS Radio). The last tool you used opens next time. A job keeps running if you switch tools, and its menu entry says "running". The Review and Shows panels appear once there are videos to review.

Every long job shows a progress bar under its status line: percent done, which source it's on (for example "Source 6 of 283") and about how much time is left.

## SoundCloud → CMS Radio (new in 3.3)
Switch to **SoundCloud → CMS Radio** at the top. List the SoundCloud artists and playlists you follow (saved on the device), set the look-back, and press **Check for new music**. It reads them through SoundCloud's official embedded player (no key, nothing to sign in to), reads every CMS Radio station's playlist from the site's `radio.json`, and lists only tracks that aren't on a station yet, newest first, with a suggested station (R&B/soul → the R&B station, everything else → the first station). Change a station or pick **Skip** (skipped tracks never come back on this device).
Then **Copy list** (grouped by station, with links) or **Export list** (`cms-radio-add-<date>.json`, shared from a phone). The tracks still have to be added to each station's playlist on the cms-radio SoundCloud account, by hand (open the track, **Add to playlist**) or by Malik in a browser signed in to that account: SoundCloud's player only plays one track after another by itself inside a SoundCloud playlist, so CMS Radio stations must stay SoundCloud playlists (an iPhone would stop after every song otherwise).

## No API key needed (new in 3.2)
Leave the API key empty and everything still works, through the CMS site's own `/api/yt-feed` and `/api/yt-video` (Cms-site `worker/index.js`; browsers aren't allowed to read YouTube's feeds directly) and the official YouTube player:
- **Check every show on the site** reads each show's channel or playlist feed: its **15 newest uploads**, with upload dates. A busy channel with more than 15 uploads inside the look-back window is flagged on its card ("only its 15 newest uploads were checked"): check those every few days, or use a key to look further back.
- **Add videos by link**: paste YouTube links (watch, youtu.be, shorts, live, embed), pick the show (or "Not sure yet"), and they're added with title, running time and upload date. If YouTube doesn't give the date, the date you pick is used (it decides the season for shows split by year). Videos already on CMS TV, non-embeddable, private, live or upcoming ones are skipped with the reason. They go in the same update file; "Not sure yet" ones go under `needsShow` as "Added by link".
- **Scan** (More tools) without a key lists up to about 200 videos of each playlist or channel through the YouTube player and reads each one (about a second per video). Livestream filtering needs a key.
- With a key, everything works exactly as in 3.1.

## On a phone
One column, big buttons, a bar at the bottom with the count and **Export update file**. On phones the export opens the share sheet, so you can send the update file in Messages, AirDrop it, or save it to Files. Whoever updates the site runs `python3 tools/apply_update.py <file> [placements.json]`, then `merge_master.py` and `build_live.py` in Cms-site.

## Scan
Paste **any number of playlists, channels or @handles, one per line**, then press **Scan**.
- **Playlist and channel info** shows, for each source: title, creator, start date, description, number of videos, how many were added, total runtime, upload date range, subscribers and channel views (channels only), and every skipped video with the reason (private or deleted, not public, embedding turned off, still processing, live or upcoming, too short, content-type filter, or already in an earlier source). **Copy info as text** puts all of it on your clipboard.
- **Make each playlist or channel its own show** (on by default) creates one show per source, named after the playlist or channel, with its videos assigned. **Export every show** downloads one catalog file per show.
- **Keep each playlist's own order** (on by default) keeps the playlist's running order instead of sorting oldest first. Channel uploads are always oldest first.
- A video that appears in more than one source is kept in the first one only.

## Check the site for new episodes (new in 3.0)
Press **Check every show on the site** (with or without an API key, see above). The page reads CMS TV's current catalog (`/tv.json` and `/tv/runtime.json` on the site), looks at every show's channel or playlist, and keeps only videos that were uploaded or added within **Look back (days)** and aren't on the site yet.
- Each new video is matched to its show. A channel with one show on the site goes to that show; a channel with several (REVOLT, Druski, It Is What It Is) is matched by the show's name in the video title, best match first. Anything it can't match shows under **View → Unassigned videos** so you can assign it to a show or remove it.
- Nicknames: a show's name also matches with any run of 3+ words shortened to initials, so "BEST OF IIWII" finds Best of It Is What It Is and "COTS" finds Check Out the Stat. For other nicknames, add a `"match"` list to that show in the site's `public/tv.json`, e.g. `"match": ["reality of wrestling platinum"]`. An entry written as `/pattern/` is tested against the lowercased title (letters and numbers only, single spaces). Test a pattern before adding it: "S9 EP" style patterns are shared by several Come And Talk 2 Me shows and would misfile them.
- Several new uploads with the same title on the same day (a livestream saved in pieces) are all kept as episodes, numbered "(Part 1 of 4)" and so on in upload order.
- Shows whose seasons play straight from a YouTube playlist (ROW, Lil Ron Ron, The It Girls and others) update themselves on the site, so the check skips them.
- Clips much shorter than a show's existing episodes (under half its shortest one) and YouTube Shorts are skipped. Without runtime.json, **Minimum minutes** is used instead.
- Channels whose shows on the site are only movies or playlist-played are skipped unless you tick that box.
- **Export update file** downloads one `cms-tv-update-YYYY-MM-DD.json`: `shows` holds each show's new episodes only (marked `"update": true` with the site's show id, seasons labelled the way that show already labels them), and `needsShow` holds the unmatched ones. Add these episodes to the show's existing catalog in Cms-site `tools/master_catalogs`, then run `merge_master.py` and `build_live.py`. Never drop an update file in place of a full catalog.
- If the page can't read the site (the browser blocks it when the site doesn't allow cross-site reads), open **Can't reach the site?** and load `public/tv.json` (and `public/tv/runtime.json`) from the Cms-site repo.
- The date of the last check is kept in this browser so you know how many days to look back. The API key is still never saved.

## Catalog format
Same `schemaVersion: 1` format as before, so the site's `tools/merge_master.py` and `tools/import_catalog.py` read it unchanged. New fields: show `description`, `creator` and `playlistId`; episode `tags`, `viewCount`, `likeCount`, `commentCount`, `playlistId`, `playlistTitle` and `playlistPosition`. Workspace backups also save the source info (`workspaceSources`).

Public, processed, embeddable videos only. Review content rights before publication.

## 3.6: Send to CMS TV
After a scan, **Send to CMS TV** puts the selected videos (or the active show) straight on the site: enter the admin passcode once per visit (never saved), pick the category, send. The site applies the CMS rules (20 minutes or longer, no Shorts, nothing already on CMS), adds to the show if it's already on CMS, rebuilds the schedule and publishes in about 5 minutes; the status line says when it's live.
