# INDEX.md

File index for CG Scope. Written 2026-10-23.

**This repository does not use the numbered `01-correspondence` scheme.** It is a
shipping Chrome extension with a build script, a published Web Store listing and
a layout that `build.ps1` depends on: `$ShippingPaths` is `manifest.json`, `src`
and `icons`, and the package step refuses if anything else appears in the zip.
Imposing a second organising scheme on top would mean two places for every kind
of file, which is the failure this project has logged four times. The folders
below are the real ones, and the filing rules in `CLAUDE.md` map incoming files
onto them.

Nothing is ever deleted. Superseded items stay where they are and are marked in
the notes.

---

## Folders

| Folder | Holds | In git | Ships in the package |
|---|---|---|---|
| *(root)* | `manifest.json`, `build.ps1`, and the four standing documents | yes | `manifest.json` only |
| `src/` | extension source: popup, shared runtime, the five tools, the service worker | yes | **yes** |
| `icons/` | the four extension icons, 16 to 128 | yes | **yes** |
| `docs/` | audit, traps, releasing procedure, store listing, disclosures, roadmap | yes | no |
| `site/` | the landing page served at `scope.connectedgeek.net` | yes | no |
| `test/` | the hostile page used for the cold-path pass | yes | no |
| `tools/` | the git hook, the message-contract test, a PNG utility | yes | no |
| `promo/` | Web Store graphic assets: two tiles and five screenshots | yes | no |
| `dist/` | built packages and their hashes | **no**, gitignored | no |
| `Claude outputs/` | superseded deliverables from working sessions | **no**, gitignored | no |

## Root files

| File | Date | Size | What it is |
|---|---|---|---|
| `CLAUDE.md` | 2026-10-04 | 62,840 | The document that matters. Invariants, permissions table, versioning rules, trust boundaries, defect log, outstanding items, filing rules. Read first in any session. |
| `docs/ROADMAP.md` | 2026-10-04 | 16,710 | The plan after the first submission. Five phases, each item naming what proves it. **Untracked since 2026-09-15.** |
| `INDEX.md` | 2026-10-23 | this file | File index and folder map. |
| `README.md` | 2026-09-14 | 2,226 | Public-facing repository readme. |
| `LESSONS-LEARNED.md` | 2026-09-13 | 11,392 | Carried forward from the Connected Geek Diagnostic Tool. |
| `manifest.json` | 2026-09-15 | 784 | Manifest V3. **Holds the only version literal in the repository.** Currently 1.0.0. |
| `build.ps1` | 2026-09-15 | 80,535 | `check`, `selftest`, `version`, `package`. 83 selftest cases. |
| `.gitattributes` | 2026-09-13 | 1,083 | LF everywhere, so byte comparison stays meaningful. |
| `.gitignore` | 2026-09-14 | 887 | Covers `dist/` and `Claude outputs/`. |

---

## File log

Date is the file's last modification on disk. Source is the working session that
produced it unless stated otherwise.

### `src/` — ships in the package

| Date | File | Size | Note |
|---|---|---|---|
| 2026-09-13 | `src/popup/popup.css` | 2,927 | Popup styling. |
| 2026-09-13 | `src/popup/popup.html` | 1,257 | Popup markup. No inline handlers; the MV3 CSP forbids them. |
| 2026-09-14 | `src/popup/popup.js` | 6,448 | Launcher. Guards double-clicks per audit H5. |
| 2026-09-13 | `src/shared/messages.js` | 4,670 | The message contract. Frozen accept list; an accepted type with no validator is refused. |
| 2026-09-13 | `src/shared/overlay.js` | 16,108 | Closed shadow root, top layer via the Popover API. |
| 2026-09-13 | `src/shared/pages.js` | 4,266 | Tab classification; says why a page is unusable. |
| 2026-09-13 | `src/shared/panel.js` | 14,743 | Shared panel chrome used by every tool. |
| 2026-09-14 | `src/tools/colorpicker.js` | 19,359 | Still carries private `.val`, `.btn`, `.tip` copies that `panel.js` now provides. Roadmap 4.5. |
| 2026-09-14 | `src/tools/images.js` | 28,820 | Grid, format chips, selection, copy and download. |
| 2026-09-13 | `src/tools/inspector.js` | 26,002 | Element inspection; caps the page scan at six thousand elements and says so. |
| 2026-09-14 | `src/tools/page.js` | 17,496 | Page report. **Carries four of the six Phase 1 defects.** |
| 2026-09-13 | `src/tools/ruler.js` | 13,676 | Drag to measure. |
| 2026-09-14 | `src/worker.js` | 8,674 | Service worker. Exists only because content scripts cannot call `chrome.downloads`. |

### `icons/` — ships in the package

| Date | File | Size | Note |
|---|---|---|---|
| 2026-09-13 | `icons/icon16.png` | 670 | |
| 2026-09-13 | `icons/icon32.png` | 1,470 | |
| 2026-09-13 | `icons/icon48.png` | 2,344 | |
| 2026-09-13 | `icons/icon128.png` | 6,039 | Also the Web Store listing icon. Upload this file, do not make a second one. |

### `docs/`

| Date | File | Size | Note |
|---|---|---|---|
| 2026-09-14 | `docs/AUDIT-2026-09-14.md` | 14,436 | Pre-publication audit. Nine blockers, six High, two refuted. |
| 2026-09-13 | `docs/CHROME-EXTENSION-TRAPS.md` | 15,842 | Carried forward. Section 9 owes the clean-profile and DOM-rewrite cases. |
| 2026-09-13 | `docs/PENDING-DISCLOSURES.md` | 3,775 | Must be empty before publishing. The package step enforces it. |
| 2026-09-14 | `docs/RELEASING.md` | 14,114 | Part A unpacked, Part B the public Web Store path. **B7 has never run.** |
| 2026-10-04 | `docs/ROADMAP.md` | 16,710 | Five phases. Untracked. |
| 2026-09-15 | `docs/STORE-LISTING.md` | 14,439 | Every dashboard field as text, the submission record, the account record. |

### `site/`

| Date | File | Size | Note |
|---|---|---|---|
| 2026-10-04 | `site/index.html` | 29,402 | The landing page. **Deployed by hand into GHL; this file is not what is served.** Verify the served bytes, never this copy. |

### `test/` and `tools/`

| Date | File | Size | Note |
|---|---|---|---|
| 2026-09-13 | `test/hostile.html` | 11,502 | Produces the remaining unverified conditions deliberately. Outstanding item 10. |
| 2026-09-14 | `tools/hooks/pre-commit` | 2,805 | Runs `build.ps1 check` and refuses the commit on non-zero. Enable with `git config core.hooksPath tools/hooks`. |
| 2026-09-13 | `tools/messages.test.mjs` | 4,209 | 21 assertions over the message contract. |
| 2026-09-13 | `tools/png-strip.mjs` | 3,263 | PNG utility. |

### `promo/` — Web Store graphic assets

| Date | File | Size | Note |
|---|---|---|---|
| 2026-09-14 | `promo/cg-scope-promo-440x280.png` | 18,066 | Small promo tile. Required by the listing. |
| 2026-09-14 | `promo/cg-scope-marquee-1400x560.png` | 62,821 | Marquee tile. Optional. |
| 2026-09-15 | `promo/screenshots/01-ruler.png` | 612,132 | **The approved ruler shot.** 705x367 box around the lead paragraphs, all four edges enclosed, no site banner. |
| 2026-09-15 | `promo/screenshots/02-inspector.png` | 506,819 | Inspector frozen on the page title; box model, typography and both colour rows filled. |
| 2026-09-15 | `promo/screenshots/03-images.png` | 768,261 | 113 images; chips reading PNG 27 / JPG 80 / SVG 5 / WEBP 1. |
| 2026-09-15 | `promo/screenshots/04-page-report.png` | 617,773 | 16,616 elements, 2.25 MB HTML, 609.7 KB measured over 86 resources. |
| 2026-09-15 | `promo/screenshots/05-color-picker.png` | 593,514 | `#3366CC` sampled, twelve chips in Recent, copy-on-sample on. |

All five are exactly 1280x800. **These are the files to upload.** See the warning
below about the copies in `Claude outputs/`.

### `dist/` — gitignored, not backed up by git

| Date | File | Size | Note |
|---|---|---|---|
| 2026-09-15 | `dist/cg-scope-1.0.0.zip` | 68,949 | **The artifact submitted to and published on the Web Store.** 18 files. SHA-256 recorded in `RELEASES.txt`. A rollback means resubmitting this exact file. |
| 2026-09-14 | `dist/cg-scope-0.10.0.zip` | 66,148 | Superseded. |
| 2026-09-13 | `dist/cg-scope-0.8.0.zip` | 53,015 | Superseded. |
| 2026-09-13 | `dist/cg-scope-0.7.0.zip` | 51,307 | Superseded. |
| 2026-09-15 | `dist/RELEASES.txt` | 654 | Name, size and SHA-256 of every package built. |

Because `dist/` is gitignored, nothing but this disk holds the published
artifact. Roadmap item 0.3 asks for a copy somewhere else and it has not been done.

### `Claude outputs/` — gitignored, superseded, do not use

| Date | File | Size | Note |
|---|---|---|---|
| 2026-09-15 | `Claude outputs/01-ruler.png` | 485,823 | **REJECTED SHOT. Reviewed 2026-10-23.** Dominated by a Wikimedia fundraising banner, and the measured box is clipped at the right edge so it reads as a highlight rather than a rectangle. Superseded by `promo/screenshots/01-ruler.png`. Kept, not deleted. |
| 2026-09-15 | `Claude outputs/02-inspector.png` | 501,049 | Pre-transfer copy of the approved shot; same picture, different PNG encoding. |
| 2026-09-15 | `Claude outputs/03-images.png` | 762,491 | As above. |
| 2026-09-15 | `Claude outputs/04-page-report.png` | 612,003 | As above. |
| 2026-09-15 | `Claude outputs/05-color-picker.png` | 587,744 | As above. |
| 2026-09-14 | `Claude outputs/cg-scope-landing-page.html` | 27,991 | Superseded landing page. Predates the permissions correction and the live store link. |
| 2026-10-04 | `Claude outputs/index.html` | 29,402 | Same size as `site/index.html`; believed identical, not byte-compared. Use `site/index.html`. |

**This folder is a hazard, not an archive.** Four of its five screenshots are the
same pictures as the approved set, and the fifth is a shot that was rejected for
cause. The names give no indication which is which. The `.gitignore` entry for
it exists because a previous session swept the folder into a commit.

---

## Index check

Run after any filing. Every file on disk outside `.git` must appear above.

```
cd C:\ClaudeCode\cg-scope
Get-ChildItem -Recurse -File -Exclude .git |
  Where-Object { $_.FullName -notmatch '\\\.git\\' } |
  ForEach-Object { $_.FullName.Substring((Get-Location).Path.Length + 1) } |
  ForEach-Object { if (-not (Select-String -Path INDEX.md -SimpleMatch $_ -Quiet)) { "MISSING: $_" } }
```

2026-10-23: 54 files on disk, 54 in this index, missing = 0.
