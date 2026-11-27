---
layout: post
title: "FilmField Privacy Policy"
date: 2026-11-27
last_modified_at: 2026-11-27
---

## In one sentence

**FilmField does not collect, transmit, or share any personal information.** There is no account, no telemetry, no analytics, no crash reporting, no advertising, and no third-party SDKs. Everything you play, everything in your library, and every statistic you see lives on your machine and nowhere else.

The only network traffic the app ever generates is fetching movie posters when **you** ask for them — details in Section 2.

## 1. What we do not collect

- Identity data (name, email, phone number)
- Account or login credentials
- Keystrokes or typing history
- Clipboard contents
- The names of the videos you watch, your playback history, or any statistics derived from them
- Crash reports or uploaded diagnostic logs
- Device identifiers, advertising ID, IP address (beyond the unavoidable IP visible to any server you connect to)
- Location data

None of the above is collected, stored remotely, or shared with anyone. FilmField has no server of its own — there is no backend your data could even be sent to.

## 2. The one networking feature: poster lookup

FilmField is a local player, but it offers one optional online feature: finding cover art for your videos. When you trigger a poster search (manually, or via auto-fetch), the app:

1. Parses a search title from the video's file name or its display name in the library (resolution tags, release-group noise, and season markers are stripped first);
2. Sends only that title string as an HTTPS GET query to one of these public APIs:
   - IMDb suggestion API (`v3.sg.media-imdb.com`)
   - TVmaze API (`api.tvmaze.com`)
   - Bangumi API (`api.bgm.tv`)
3. Downloads the poster image you pick and caches it locally.

What this means in practice:

- **The only data that ever leaves your device is the title you search for.** Not your file paths, not your library, not your viewing history, not anything about you.
- Requests use a plain generic user agent (`FilmField/0.10`) with no account, token, or unique identifier attached.
- These services see a standard web request and are governed by their own privacy policies: [IMDb](https://www.imdb.com/privacy), [TVmaze](https://www.tvmaze.com/privacy), [Bangumi](https://bgm.tv/about/privacy). FilmField cannot access, read, or influence what they record.
- If you never use poster search, the app makes **zero** network requests. There is no update check, no phone-home, nothing.
- You can always replace any poster with a local image file instead — no network involved.

## 3. System features the app uses locally

### 1. File system access (read-only for your videos)

The library scanner reads folder contents and video metadata (duration, resolution, codec) to build the poster grid and playback UI. It only reads files you explicitly added as library folders or opened directly. It never writes to your videos, and it never reads files outside the folders you chose — except the subtitle files you place next to them, which are loaded for display only.

### 2. Screenshots

When you take a screenshot, the image is saved to `Pictures\FilmField` (or a folder you configured). This happens only on your explicit action and stays on your disk.

### 3. System appearance settings (read-only)

The app reads your dark / light mode, system accent color, and transparency-related DWM switches, solely to pick its theme and background material. The results are never written anywhere.

### 4. Launch at startup (optional, can be turned off)

When enabled, the app writes a single value named `FilmField` under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, containing the current program path; turning the option off deletes it. **This is the only registry location the app ever writes.**

### 5. Opening external links

Links in the app (project page, third-party notices, and similar) are handed to your default browser when you click them, after which the page is governed by that website's own privacy policy. The app itself makes no requests to those pages.

## 4. Data stored locally

Everything below stays inside your local user profile and is never uploaded:

1. `%APPDATA%\FilmField\settings.json`: playback preferences, UI language, theme, fullscreen mode, shortcuts, and similar options. Preferences only; no personal information.
2. `%APPDATA%\FilmField\libraries.json`: your library folders, custom display names, poster assignments, and **watch history** (file path, timestamps, playback position per item). This is what powers the history page and heatmap — it exists only on your disk.
3. `%APPDATA%\FilmField\posters\`: poster images you searched or assigned, cached so the grid loads offline.
4. `%APPDATA%\FilmField\preview\`: pre-sampled thumbnail frames for progress-bar scrubbing, plus `preview.log` (technical log for the sampling process).
5. `%APPDATA%\FilmField\crash.log`: timestamp and exception stack trace written only if the app itself crashes. It may contain local file paths for troubleshooting. **It is never sent anywhere** — the app has no upload code.
6. The `FilmField` value under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` (exists only if you enabled launch at startup).
7. Screenshots in your Pictures folder (only ones you took).

## 5. Sharing, cross-border transfer, and sale

**None.** FilmField provides, sells, or transfers no information to any third party. The only outbound traffic is the poster-title query described in Section 2, which happens solely at your request and carries no personal data. There is no cross-border transfer of your data of any kind, because your data never leaves your machine.

## 6. Retention and deletion

Because nothing is uploaded, deletion simply means cleaning up local files:

1. Exit FilmField;
2. Turn off "Launch at startup" in settings, or delete the `FilmField` value under the registry `Run` key;
3. Delete the folder `%APPDATA%\FilmField`.

That removes settings, libraries, history, poster cache, thumbnails, and any local logs in one step. Your video files and screenshots are never touched by the uninstaller — they are yours, and deleting them remains your call.

## 7. Children's privacy

FilmField collects no information from anyone, and therefore none from children. The app contains no advertising, in-app purchases, social features, or user-generated content, and it does not filter or rate the content you choose to play — that is entirely your responsibility as the owner of your own library.

## 8. Your rights

Since FilmField stores nothing on any server, your rights to access, correct, export, and delete personal information can all be exercised directly on your own machine — open the folders listed in Section 4 to see everything, and delete them to make it take effect. Watch history lives in a plain JSON file, so you can inspect exactly what is recorded at any time.

## 9. A note about where you download FilmField

FilmField is distributed through [GitHub Releases](https://github.com/DoYouNatureQ/FilmField/releases). GitHub may collect download-related information under its own privacy statement; that data is controlled by GitHub/Microsoft, is not accessible to FilmField, and is outside the app's collection scope. See the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). The app itself never contacts GitHub after you download it.

## 10. Changes to this policy

If a future version introduces any feature that processes data beyond what is described here (for example an optional update check or online metadata scraping), this policy will be updated **before** that feature ships, describing what is collected, why, and how to turn it off, with the change recorded below. **We will not change how data is handled without telling you.**

| Version | Date | Change |
| --- | --- | --- |
| 1.0 | 2026-11-27 | First release, for FilmField 0.10 |

## 11. Contact

- GitHub Issues: <https://github.com/DoYouNatureQ/FilmField/issues>
- Project home: <https://github.com/DoYouNatureQ/FilmField>
