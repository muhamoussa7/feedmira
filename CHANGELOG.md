# Changelog

Releases of the FeedMira extension. The extension is not on the Chrome Web Store yet. Fixes that only needed new selectors or labels went out as a new revision of [`rules/detection-rules.json`](rules/detection-rules.json), without a release.

## 0.8.8 (7 December 2026)

- X: ads are now detected on conversation pages, where X leaves out the "Ad" label next to the name. FeedMira reads the "Ad from example.com" link under the post's card instead.

## 0.8.6 (1 December 2026)

- X: ads and posts were not detected on pages that drop X's `data-testid` attributes, first seen on search results. FeedMira now recognises posts on those pages and the "Ad" label, which X draws there as a link to the advertiser's profile.
- A rules file downloaded from this repository is now ignored when it is older than the rules the extension was built with. An old file had put the previous X selectors back over the fix.
- "Inspect this item" finds the post when you right-click the link X lays over each post.
- Rules revision 2026-12-01.1.

## 0.8.5 (1 December 2026, not released)

- First fix for X pages without `data-testid`. It worked in tests but never ran for the user who reported the problem, because the downloaded rules file overrode it. Replaced by 0.8.6.

## 0.8.4 (24 November 2026)

- Facebook: finds the "Ad" label when it is drawn as SVG text at the end of a chain of `<use>` links. The check before only followed one link.

## 0.8.3 (23 November 2026)

- Facebook: removed the header-link ad check from 0.8.1, which marked every normal post as Sponsored. The same fix went out first as a rules update the same day.

## 0.8.2 (23 November 2026)

- Facebook: matched the Sponsored header link by where it points, not how the address is written.

## 0.8.1 (23 November 2026)

- Facebook: detects ads whose Sponsored label is an SVG with no text, which the text checks could not see.

## 0.8.0 (23 November 2026)

- Source rebuilt in TypeScript from the 0.3.3 build, with equivalence tests that run both builds over saved feed pages and compare every decision.
- Fixed the X "Ad" label, which X had moved.
- Detection rules moved into a file that installed copies download every 12 hours.
- Warning in the popup when a site shows many posts and no ads for a week.
- Ad and suggestion labels in many languages.
- New: list of posts filtered today with the reason for each, engagement bait filter, chronological feeds, AI filters, mutes that expire, hidden like and view counts, collapsing posts you have already seen, settings sync and sharing.
- New sites: YouTube, Reddit and Threads.
