# StreamDraft: status

Updated: 2026-12-23. Keep this file under 3 KB. History belongs in git, pull requests and the Releases page, not here.

## Now

M0 to M6 are done. `v0.2.0` (2026-11-20, hardening; notes in `RELEASE_NOTES.md`) is the latest release: signed Firefox `.xpi` with automatic updates through GitHub Pages, Chrome zip (manual update), sources zip, checksums. The owner checked the update in Firefox and Chrome and a video download in both (2026-11-20).  
What works: direct files, HLS and DASH streams are found and listed with qualities and "Audio only", joined into one flat MP4 (or `.m4a`) through OPFS with progress and Cancel; protected streams are listed and never downloaded; a 1.1 GB stream downloads with flat memory. The player capture (decision 0009) records a page's video from page load; it is off by default and switchable globally and per site.  
Hand-test results per milestone: `docs/manual/`. Closed milestones: `docs/plan.md`; their full text: `docs/history/`.

## Next

- M6, hardening: tasks 1 to 6 are merged and hand-tested in both browsers (`docs/manual/m6.md`, groups A to E, E passed 2026-11-20). Task 7 (README Limitations section, stale docs fixed, plan closed in `docs/history/plan-M6.md`) is merged (PR #46).
- Long videos: both browsers save a 4.5 GB generated stream with flat memory (Firefox +85 MB, Chrome +936 MB), empty storage afterwards, and report a full disk in plain words. The automated Firefox low-disk cut does not work (#45, `docs/spikes/firefox-low-disk.md`); the hand-test with a real small drive covers it. Not tried: a real hour-long video.
- Next: use `v0.2.0` in real life (a long video, mid-roll ads, real sites) and choose the next milestone from what turns up (`docs/plan.md`, "Next"). No task list yet.

## Open

- Issues: #21 (the page's `Referer` is not sent), #45 (Firefox low-disk smoke check). The flaky Firefox smoke checks (#31, #34) are closed by the M6 close-out pull request: CI stayed green on every `main` run since the fix (PR #38).
- Firefox for Android is not supported (README): the signed `.xpi` installs and videos are listed, but downloads fail (`docs/manual/m6.md`, 2026-12-23). The owner is weighing whether support is worth the effort; no issue filed.
- Mid-roll ads and real DRM pages with the player capture: not tried, to be learned from real use.
- Gaps of M1 and M2 (no overlay in iframes or fullscreen, no button for `blob:` addresses, the extension asks for all-sites access): `docs/manual-testing.md`, section 5.
- Chrome 137 and later ignore `--load-extension`; the Chrome smoke test uses `Extensions.loadUnpacked`. The right-click menu cannot be operated in headless Chrome and is checked in Firefox only.
