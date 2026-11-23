# FeedMira privacy policy

Last updated: 23 November 2026

FeedMira filters posts in your Facebook, LinkedIn, Instagram and X feeds. It does this inside your browser.

## What stays on your device

- Your settings (keywords, accounts, rules and switches) are saved in your browser's extension storage.
- The list of posts filtered today (reason, author, a short snippet and a link) is kept in browser memory and is deleted when you close the browser.
- Daily counts of posts checked and post types found, used for the detection health warning, are kept for 14 days in extension storage. They contain numbers only, no post content.

FeedMira has no account, no analytics and no tracking. It does not sell or share any data.

## What leaves your device

- **Detection rules.** About every 12 hours, FeedMira downloads `rules/detection-rules.json` from this GitHub repository. The request carries no cookies and no information about you or your feeds. GitHub sees the request like any other web request, including your IP address.
- **Images, only if you turn on pixel analysis.** FeedMira downloads images that the page is already showing, from the platform's own image servers, so it can classify them. These requests carry no cookies. Chrome asks for your permission before this is turned on.

## Permissions

- `storage`: saves your settings.
- `contextMenus`: adds "FeedMira: inspect this item" to the right-click menu.
- `alarms`: schedules the detection rules download.
- Access to facebook.com, linkedin.com, instagram.com, x.com and twitter.com: needed to filter those pages.
- Access to the platforms' image servers: optional, requested only when you turn on pixel analysis.

## Contact

Open an issue in this repository.
