# StreamDraft

A browser extension that downloads videos from the page you are on. Firefox is the primary browser, Chrome is secondary. It runs entirely in the browser: no helper program, no server, no telemetry.

## Status

Version 0.x, usable but not finished (see Limitations). It finds direct video and audio files (mp4, webm, mp3 and similar), HLS and DASH streams, and downloads them from the popup, the in-page button or the right-click entry. Streams are joined into one MP4 (or an `.m4a` for "Audio only") in the browser. Protected (DRM) streams are listed as protected and are not downloaded. An experimental recorder of the page's own player is built in and is off by default (Options). What works and what does not: `docs/status.md`, and Limitations below.

## Installing

Every release is on the [Releases page](https://github.com/shaulk80/StreamDraft/releases). Download only from there. `SHA256SUMS.txt` lists the hash of each file; to check one in PowerShell: `Get-FileHash -Algorithm SHA256 .\streamdraft-<version>-firefox.xpi` and compare.

### Firefox (primary)

**Android is not supported.** The `.xpi` can be installed in Firefox for Android and videos are listed, but downloading them fails with "The browser could not start the download." Use StreamDraft on a desktop computer.

1. Open the Releases page in Firefox and click `streamdraft-<version>-firefox.xpi`.
2. Firefox asks to add the extension and lists its permissions. Choose **Add**.
3. If Firefox saves the file instead of asking, open `about:addons`, click the gear, choose **Install Add-on From File...** and pick the downloaded `.xpi`.

The `.xpi` is signed by Mozilla as a self-distributed (unlisted) add-on. It is not listed on addons.mozilla.org, so there is no store page. Releases marked as pre-release (such as `0.0.1`) are not signed and install only in Firefox Developer Edition, Nightly or ESR with `xpinstall.signatures.required` set to false.

**Updates.** Firefox checks for a newer signed version about once a day and installs it, as for any add-on; to check now, open `about:addons`, click the gear and choose **Check for Updates**. It is Firefox, not the extension, that asks `https://shaulk80.github.io/StreamDraft/updates.json` and then downloads the `.xpi` from GitHub; the extension itself still contacts only the sites you download from. Turn this off per add-on in `about:addons` (the extension's page, "Automatic Updates").

### Chrome (secondary)

There is no Chrome store listing and no automatic update.

1. Download `streamdraft-<version>-chrome.zip` from the Releases page and unzip it into a folder you keep, such as `C:\Tools\StreamDraft`.
2. Open `chrome://extensions`, turn on **Developer mode** and choose **Load unpacked**, then pick that folder.
3. Chrome reminds you at startup that a developer-mode extension is loaded.

**Updates.** Download the newer zip, unzip it into the same folder (replace the files), then click the reload arrow on the extension's card in `chrome://extensions`. Keeping the folder keeps the extension's settings.

## Privacy

StreamDraft collects no data. It has no server, no account, no analytics and no crash reports, and the Firefox manifest says so (`data_collection_permissions: none`).

- **What it looks at.** The headers of the requests a page makes (to find videos), the page's `<video>` and `<audio>` elements, and the page's address and title (for the list and the file name). Only when the experimental player capture is on for a site, it also reads the video the page plays and a variable of the page's own scripts that holds the player data.
- **What it keeps.** Found videos are kept per tab until the browser closes. The title and progress of each download are kept in the extension's local storage, so the popup can show them. Your settings are kept in the browser's extension storage (`storage.sync`): if you turned on sync in your browser, the browser may sync them with your browser account, as it does for other extensions; StreamDraft itself sends them nowhere. While a stream is being joined, its parts are written to the extension's private browser storage and removed when the job ends, fails or is cancelled; whatever a crashed browser leaves behind is removed the next time the browser starts.
- **What goes over the network.** Requests for the video, its playlist and its segments, to the sites that host them, with the cookies your browser would send to them. Nothing else. Firefox's own check for a newer version is described under Installing.
- **Where files go.** Into your browser's downloads folder, like any other download.

## Permissions

What the extension asks for, and why. Firefox shows the first line as "Access your data for all websites" when you install.

| Permission | Why |
|---|---|
| Access to all websites | It has to see which video files a page loads, on any site, to list them, and to put the download button on videos on any page. You cannot know in advance which site you will want it on, so it cannot wait for a click. |
| `webRequest` | To watch the headers (content type, size) of the requests a page makes. It only observes: it never blocks, redirects or changes a request. |
| `downloads` | To save the finished file in your downloads folder. |
| `storage` | To keep your settings and the list of videos found on each tab. |
| `contextMenus` | For the "Download video" entry of the right-click menu. Switch it off in Options. |
| `scripting` | For the experimental player capture only: while it is on, the extension adds a script to the sites you listed. |
| `offscreen` (Chrome only) | Chrome has no page in the background to join a stream in, so the extension opens a hidden one. |

The reasoning for the first two is in `docs/decisions/0002-detection-permissions.md`.

## Building

Needs Node.js 26, pnpm 12 (`npm install -g pnpm`) and Firefox (the smoke test starts it headless).

```powershell
.\scripts\build.ps1
```

This installs dependencies, checks licenses, typechecks, lints, runs the tests, packages Firefox and Chrome builds into `dist\packages`, writes `SHA256SUMS.txt` and smoke-tests the packages.

To try a build by hand (load it in Firefox or Chrome, test pages, checklists), see `docs/manual-testing.md`.

## Limitations

What StreamDraft does not do, so you do not have to find out by trying.

- **Protected (DRM) streams** are listed as protected and never downloaded.
- **Live streams and DASH with several periods** (for example with ads) are listed with a message and not downloaded.
- **The page's `Referer` is not sent (#21).** A host that checks the `Referer` header refuses the manifest read (the card says the playlist could not be loaded) and direct-file downloads; such sites cannot be downloaded from. Cookies are sent. It is planned separately and needs its own decision.
- **The in-page button** appears only on a video whose own address is a recognisable media file: none for `blob:` addresses, for videos inside iframes or in fullscreen. The popup still lists what the network observer saw.
- **Cancel** works while the parts are fetched; the last step (joining the parts and handing the file to the browser) cannot be stopped.
- **An error is shown in the popup.** The in-page button and the right-click entry do not report a failure that happens later; open the popup. Firefox closes the popup when the browser loses focus, so a "Try again" button is gone after you switch tabs: download again from the card.
- **Long videos** were tested with a generated 4.5 GB stream in both browsers (memory stays flat, storage is empty afterwards, a full disk is reported in plain words). They were not tested with a real video of an hour or more.
- **Player capture** (experimental, off by default) records what the page plays, so a recording starts at page load, the video has to play through while the tab stays open, quality stops at what H.264 offers (up to 1080p on YouTube), and the recording is lost when the page is left or reloaded.
- **Access to all sites** is required for detection (see Permissions).
- **Chrome:** no store listing and no automatic update (see Installing). The right-click entry is checked by hand in Firefox only.

Known issues are filed as [GitHub issues](https://github.com/shaulk80/StreamDraft/issues); fixes are deferred until real-life use shows which ones matter. Details of the gaps: `docs/manual-testing.md`, section 5.

## Legal

Download only what you have the right to download. StreamDraft does not circumvent DRM or access controls. You are responsible for following the terms of the sites you use and the copyright law that applies to you.

## License

Apache-2.0, see `LICENSE`.
