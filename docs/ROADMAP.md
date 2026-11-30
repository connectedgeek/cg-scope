# CG Scope roadmap

Written 2026-09-15, the day 1.0.0 went into review.

This is the plan for what happens after the first submission. It is not a wish
list. Every item names **what proves it**, because `CLAUDE.md` Outstanding says
an item without that is a wish, and the same rule applies here.

Three things constrain everything below and should be read before any of it:

1. **There are no hot fixes.** Every correction waits on review. That is the
   cost of publishing publicly, recorded at the top of `RELEASING.md` Part B,
   and it means a batch of small fixes is worth more than a trickle of them.
2. **The single purpose sentence is the binding constraint, not the feature
   list.** Every feature below is evaluated first on whether it widens that
   sentence. A feature that requires broadening it is refused, not negotiated.
3. **Nothing here executes the extension.** `check` says so in its own output.
   Phase 2 exists because that is the largest untested surface in the project
   and no amount of guard work substitutes for it.

---

## Status check, 2026-10-04

Nineteen days on, re-read against the repository rather than from memory. What
that found:

- **No commits since 2026-09-15.** HEAD is `cf9a1ed`, everything pushed, the
  manifest still reads 1.0.0.
- **This file was never committed.** It sat untracked for nineteen days: not in
  git, not pushed, not backed up anywhere. Committed 2026-10-04.
- **1.0.0 passed review and is live**, at
  `https://chromewebstore.google.com/detail/cg-scope/dfpomlgaiakahanfcnmhollkibnifpkg`.
  Verified by navigating the bare item ID and watching it redirect to the
  canonical slug URL with the title "CG Scope - Chrome Web Store".
- **The landing page was false the whole time.** While the extension was
  installable, `scope.connectedgeek.net` told every visitor "Coming to the Chrome
  Web Store". Corrected 2026-10-04. The `EDIT:` marker that should have caught
  it was a note to a human, which is not a mechanism.
- **B7 never ran.** The one step that verifies what users actually receive, as
  opposed to what the build intended, has not happened and the extension has
  been public for days.

**The lesson is 4.1 and 4.2, not Phase 0.** Phase 0 assumed someone would be
watching when review finished. Nobody was, the page stayed wrong, and no guard
could see it because the page is deployed by hand into GHL. The deployment check
and the revision marker were filed as process debt behind three phases of
feature work; they should have been in front of them.

---

## Where the project actually is

| | |
|---|---|
| Version | 1.0.0, submitted 2026-09-15. Review outcome unverified as of 2026-10-04 |
| Item ID | `dfpomlgaiakahanfcnmhollkibnifpkg` |
| Repository | `github.com/connectedgeek/cg-scope`, public |
| Landing page | `scope.connectedgeek.net`, hand-deployed in GHL |
| Tools | Ruler, Inspector, Color picker, Images, Page report |
| Permissions | `activeTab`, `scripting`, `storage`, `downloads` |
| Guards | version, bump, permission, zero-network, syntax, disclosure, package entries |
| Tests | 83 selftest cases, 21 message-contract assertions |
| Tool behaviour tests | **none** |
| Lint | **none** |

---

## Phase 0. Get 1.0.0 live, and prove what users receive

In flight. Nothing else starts until this closes.

**0.1 Confirm the item is staged rather than auto-publishing.**
Proved by: the three-dot menu on the item offering no **Defer publish action**,
because the option is already taken.

**0.2 Turn on the dashboard notification toggles and save.**
All four were off at submission. A staged item expires 30 days after passing
review and reverts to a draft. With notifications off, the way that is
discovered is by remembering to check.
Proved by: Settings showing the toggles on after a page reload, not after
clicking them.

**0.3 Preserve `dist/cg-scope-1.0.0.zip` and its hash.**
`dist/` is gitignored, so nothing but a person preserves it. A rollback means
resubmitting that exact artifact and waiting on another review.
Proved by: the file existing somewhere that is not the working tree, and its
SHA-256 matching the line in `dist/RELEASES.txt`.

**0.4 Work `RELEASING.md` B7 before publishing, not after.**
Install from the public listing on a clean profile, confirm the version, confirm
the install warning reads exactly "Manage your downloads", run all five tools
from that installed copy.
Proved by: doing it on a profile that has never had the unpacked copy loaded. A
profile that has is not a clean profile, and this project has already been
caught once by a result that depended on session state.

**0.5 Replace the `EDIT:` marker in `site/index.html`.**
The Add to Chrome button currently states that the listing does not exist. That
becomes false on approval.
Proved by: fetching `https://scope.connectedgeek.net/` and finding the store URL
for `dfpomlgaiakahanfcnmhollkibnifpkg` in the served bytes. Not by looking at the
repository copy, which is a different thing from what GHL serves.

**0.6 Add one line to the Connected Geek company privacy policy naming CG
Scope and pointing at `scope.connectedgeek.net/#privacy`.**
The company policy currently does not mention the extension at all, so the two
documents do not acknowledge each other.
Proved by: the sentence being present on the published policy page.

---

## Phase 1. The numbers that are wrong

Target **1.1.0**. These are not enhancements. They are defects the audit found,
assessed as High rather than blocking, and knowingly shipped in 1.0.0. Every one
of them makes the extension state something untrue.

This phase has priority over every feature below it. A tool whose job is to
measure a page, and which reports a wrong measurement confidently, is worse than
one that does not exist.

**1.1 Page report claims completeness it cannot know.**
If the page has called `performance.clearResourceTimings()`, which analytics
bundles do routinely, the report states a total of zero and adds "every resource
reported a size, so the total above is complete".
Fix: detect an empty or truncated buffer and say the total is unavailable.
Proved by: a fixture page that clears resource timings, on which the report
refuses to state a total rather than stating zero.

**1.2 "HTML source" is not measured in bytes.**
It is `outerHTML.length`, a UTF-16 code-unit count of the live DOM, labelled and
formatted as bytes. Wrong by roughly three times on CJK text, and unrelated to
what the server sent on any client-rendered site.
Fix: either measure it correctly, or relabel it to what it is and say so.
Proved by: a page with CJK content where the figure and the label agree.

**1.3 Two tools disagree about undecoded images.**
`images.js` correctly prints "size unknown". `page.js` prints "0 x 0" for the
same image.
Fix: `page.js` adopts the `images.js` behaviour.
Proved by: a fixture with an image that has not decoded, where both tools say
the same thing.

**1.4 Oversize flagging ignores `devicePixelRatio`.**
On a 3x display, correctly served images are all flagged oversized.
Proved by: the same page inspected at DPR 1 and DPR 3 producing the same
verdicts.

**1.5 Byte arithmetic mixes `transferSize` with body sizes.**
Deferred from the audit deliberately. The totals are approximations presented as
figures.
Proved by: a page whose real transfer sizes are known, where the report agrees
with the network panel.

**1.6 CSS background images are not counted.**
The Images tool reads `document.images` only. A reference tool reported 13
images on a page where this finds 9 unique. Nine plus four CSS backgrounds is
exactly 13, which is suggestive and is not evidence.
This one has a design decision inside it: counting CSS backgrounds means walking
computed styles across the page, which is the expensive scan the Inspector
already caps at six thousand elements. Decide the cap before writing the code.
Proved by: a fixture page with a known number of CSS background images, on which
the count matches, and a measurement of what the scan costs on a large page.

---

## Phase 2. The untested surface

Target **1.2.0**, and this is the item with the largest gap between what the
project claims and what it can demonstrate.

`check` prints, truthfully, that what the five tools do on a real page is tested
by nothing here or anywhere. Eighty-three selftest cases prove the guards work.
They prove nothing about whether the Ruler measures correctly.

**2.1 Drive the extension in a real browser.**
Playwright can launch Chromium with an unpacked extension loaded and interact
with the page the tools inject into. That makes it possible to assert what the
panel actually says, rather than what the source suggests it would say.
First cases, in order of what would have caught a real defect:
- Ruler: drag a box of known dimensions, assert the panel reports them.
- Inspector: point at an element with known computed styles, assert the values.
- Images: a fixture with a known image count and formats, assert the count line
  and the chips.
- Page report: a fixture of known weight, assert the total.
- Every tool: inject twice, assert one overlay rather than two.
Proved by: breaking one tool on purpose and watching the suite go red before
trusting it green. Invariant 3 applies to tests as much as to guards.

**2.2 Run the guards in a clean session, automatically.**
The 2026-09-15 packaging defect happened because a step succeeded once in a
session that had already loaded an assembly. A GitHub Actions Windows runner
executing `build.ps1 selftest` and `build.ps1 check` on every push gives the
fresh-shell property by construction, and it would have caught that defect on
the commit that introduced it rather than three weeks later at package time.
It also removes the standing problem that there is no PowerShell parser
available to the assistant, so every `build.ps1` edit currently reaches the
machine unverified.
Proved by: pushing a commit with a deliberate syntax error in `build.ps1` and
watching the run fail.

**2.3 Add a linter, or decide not to and say why.**
`check` lists "no lint (no linter configured)" under what PASS does not mean.
Either that line stops being true or it stays and is defended.
Proved by: either a lint step in `check`, or a paragraph in `CLAUDE.md`
explaining the decision.

---

## Phase 3. Features, each weighed against the single purpose

Nothing in this phase starts before Phase 1 closes. Each item states its
permission cost, because the permission surface is the thing a reviewer counts.

**3.1 Keyboard shortcuts to open a tool.**
The `commands` API opens a tool without the popup. Costs no new permission and
does not touch the single purpose sentence, which is why it is first.
Proved by: the shortcut opening the tool on a page where the popup also works,
and the manifest permission count staying at four.

**3.2 The panel is dark only.**
It ignores `prefers-color-scheme` while the landing page has a carefully
reasoned light palette with recorded contrast ratios. The two do not look like
one product.
Proved by: the panel rendering correctly in both schemes, with contrast ratios
recorded the way `site/index.html` records them.

**3.3 An options page for the color picker's settings.**
Those two settings are currently only reachable from inside the tool. This costs
no new permission; `storage` already covers it.
Proved by: changing a setting on the options page and seeing the tool honour it
without a reload.

**3.4 Export what a tool found.**
Copy already exists everywhere. A save-to-file path for the Inspector's colour
and font inventory and for the Page report would use the `downloads` permission
that is already declared and justified.
Weigh this carefully. "Take what you find with you" is already the weak phrase
in the single purpose sentence, and `STORE-LISTING.md` says not to answer a
reviewer by broadening it. Adding export surface strengthens a reviewer's case
that this is two products.
Proved by: a written argument that the sentence still covers it, before any code.

**3.5 Localisation.**
The store supports localised listings, and `_locales` would allow it. Low value
until the extension has users who need it.
Proved by: install numbers from a non-English locale justifying the work.

---

## Phase 4. Process debt

These do not ship in any version. They make the other phases cheaper or safer.

**4.1 A deployment check for the landing page.**
`site/index.html` is pasted into a GHL page, so a correct file in the repository
and a stale page on the host are indistinguishable to every guard. This is
already written into `CLAUDE.md` Outstanding with the command that checks it,
but the command is run by a person remembering to run it.
Proved by: something that fails when the served page does not contain the
current revision marker.

**4.2 A revision marker in the landing page.**
Related to 4.1 and cheaper. A comment bumped whenever `site/index.html` changes
turns "is it deployed" into an exact string match rather than hunting for a
phrase and hoping it is distinctive.
Proved by: the marker in the served bytes matching the repository.

**4.3 The promotional video.**
Google's listing documentation lists it among the assets you must provide, while
the dashboard accepted the submission without one. Thirty seconds of the five
tools on one page, recorded while the extension is already loaded.
Proved by: the YouTube URL in the dashboard field.

**4.4 Search Console verification for `connectedgeek.net`.**
Unlocks the verified publisher badge, which puts the official URL under the
listing title instead of a bare "Offered by". For an extension whose pitch is
that you can check who made it, that badge is worth a DNS record.
Proved by: the Official URL dropdown on the Store listing tab offering
`connectedgeek.net` and it being selected.

**4.5 Remove the duplication left in deliberately.**
The colour picker still has private copies of `.val`, `.btn` and `.tip` that
`panel.js` now provides as `.cgp-*`, and the Page report still has an Images tab
overlapping the Images tool. Both were left so that a failure would have one
cause rather than two. That reason has expired.
Proved by: the tools behaving identically after removal, which needs Phase 2 to
be meaningful.

---

## Not doing, and why

Recorded so they are not raised again.

**Zipping downloaded images.** Investigated properly and impossible without
changing what this extension is. Retrieving the bytes to zip them is a network
request, which invariant 11 and the zero-network guard forbid and which would
require host permissions. Canvas throws `SecurityError` cross-origin and would
re-encode anyway. The downloads API cannot suppress the chooser.

**Responsive preview.** Dropped rather than deferred. Chrome's own device mode
covers it.

**Any backend, account, analytics or telemetry.** The absence of networking code
is the extension's entire argument, enforced by a guard on every commit and
stated on the landing page. Adding any of it is a different product.

**Broadening the single purpose sentence to fit a feature.** If a feature does
not fit the sentence, the feature is wrong, not the sentence. `CLAUDE.md`
records the fallback if a reviewer pushes on the current wording: Download comes
out of the published build and stays in the unpacked one.

---

## Versioning and release shape

`manifest.json` holds the only version literal and the bump guard enforces that
it increases whenever a shipping file changes. `$ShippingPaths` is
`manifest.json`, `src` and `icons`; `build.ps1`, `docs/`, `site/`, `test/`,
`tools/` and `promo/` are outside it, so changing those is not a new version.

Because there are no hot fixes, releases should be batches rather than a trickle:

- **1.1.0** Phase 1 in full. Six corrections, one review.
- **1.2.0** Phase 2, which changes no shipping file and may therefore not need a
  version at all. That is the point of it.
- **1.3.0** onward, Phase 3 items individually, each with the single-purpose
  argument written before the code.

A patch release is for a defect found in the wild that cannot wait for the next
batch. Everything else waits.

---

## What would change this plan

- **A rejection.** The notice names a policy, and that text drives the next
  version rather than anything above.
- **Phase 2 finding that a tool is wrong.** Tool behaviour is currently
  untested, so Phase 1's list of known-wrong numbers is a list of the ones
  found by reading. It is not a list of all of them, and nobody should treat it
  as one.
- **Users.** There are none yet. Everything above is what the author thinks
  matters, which is the weakest kind of prioritisation available and should be
  replaced by evidence as soon as any exists.

---

## Log

- **2026-10-23.** Project-folder pass. `INDEX.md` written at the root: folder
  map, 54 files logged, index check clean. The numbered `/pf` scheme was
  deliberately not applied, for the reasons recorded under "Filing and index" in
  `CLAUDE.md`. Screenshot review found `Claude outputs/01-ruler.png` is the
  rejected shot, banner-dominated with the measured box clipped, sitting beside
  the approved one under an identical name; marked in `INDEX.md` rather than
  deleted. Still uncommitted from 2026-10-04: `CLAUDE.md`, `site/index.html`,
  and `docs/ROADMAP.md` which remains untracked after 38 days, because a stale
  `.git/index.lock` has been blocking every git write since that session.
  Phase 0 items 0.2, 0.3 and 0.4 remain undone and B7 has still never run.
