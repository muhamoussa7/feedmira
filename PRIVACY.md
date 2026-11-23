# FeedMira privacy policy

Last updated: 23 November 2026

FeedMira filters posts in your Facebook, LinkedIn, Instagram, X, YouTube, Reddit and Threads feeds. It does this inside your browser. It has no account, no analytics and no tracking, it runs no server, and it does not sell or share data.

## What stays on your device

- Your settings (keywords, accounts, rules, AI filter descriptions and switches) are saved in your browser's extension storage.
- The list of posts filtered today (reason, author, a short snippet and a link) is kept in browser memory and is deleted when you close the browser.
- Daily counts of posts checked and post types found, used for the detection health warning, are kept for 14 days in extension storage. They contain numbers only, no post content.
- If you turn on "Collapse posts you've already seen", FeedMira stores short hashes of post links or text, not the posts themselves, for up to 7 days.
- If you turn on settings sync, your settings (not your API keys, logs or seen posts) are stored in your Chrome account through Chrome's own sync.

## What leaves your device

- **Detection rules.** About every 12 hours, FeedMira downloads `rules/detection-rules.json` from this GitHub repository. The request carries no cookies and no information about you or your feeds. GitHub sees the request like any other web request, including your IP address.
- **AI filters, only if you turn them on.** AI filters are off by default and send nothing until you choose a provider and save it.
  - With Chrome's built-in model, everything stays on your device.
  - With Anthropic or an OpenAI-compatible service, FeedMira sends the post text (up to 1,200 characters), the author's display name and post type labels (such as ad, repost or poll) to the host you chose. This happens only for posts that no other filter has already handled. No images, links, page addresses or other people's handles are sent. That provider's terms and privacy policy apply.
  - Your API key is stored only in your browser's local extension storage, apart from your settings. It is never included in exports, backups or sync, and it is sent only to the provider it belongs to.
  - Chrome asks for permission for that one host when you save the provider.
  - Answers are cached in browser memory and cleared when you close the browser.
- **Images, only if you turn on pixel analysis.** FeedMira downloads images that the page is already showing, from the platform's own image servers, so it can classify them. These requests carry no cookies. Chrome asks for your permission first.

## Permissions

- `storage`: saves your settings.
- `contextMenus`: adds "FeedMira: inspect this item" and "mute this author for 7 days" to the right-click menu.
- `alarms`: schedules the detection rules download.
- `scripting`: lets FeedMira start on YouTube, Reddit and Threads after you enable them.
- Access to facebook.com, linkedin.com, instagram.com, x.com and twitter.com: needed to filter those pages.
- Optional access, requested only when you use the feature: YouTube, Reddit and Threads; the platforms' image servers (pixel analysis); your chosen AI provider; and an offscreen page for Chrome's built-in model.

## Contact

Open an issue in this repository.
