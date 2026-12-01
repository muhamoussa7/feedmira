# FeedMira: filter Facebook, LinkedIn, Instagram, X, YouTube, Reddit and Threads

FeedMira is a Chrome extension that cleans up social media feeds. It hides ads, "suggested for you" posts, reels, engagement bait and posts that match your own keywords or rules, on Facebook, LinkedIn, Instagram and X, and optionally on YouTube, Reddit and Threads. Everything runs in the browser. The only feature that can send post text off the device is AI filtering, which is off until you choose a provider.

The source code is private. This repository holds the project overview, the privacy policy and the detection rules file that installed copies of the extension download.

## The problem

Feeds mix posts from people you follow with ads, suggestions, reels and posts other people liked or commented on. Each platform offers some controls, but they are scattered, they reset, and none of them hide ads. Ad blockers built for websites miss most of it, because a sponsored post on these sites is built from the same markup as a normal post. The only difference is a small "Sponsored" or "Promoted" label, and the sites change how they draw that label to defeat blockers.

## What it does

- Hides or collapses ads, promoted posts, suggested posts, people and group suggestions, reels, stories and polls, per platform. It also hides posts that only appear because someone you follow reacted, commented or reposted.
- Recognises ad and suggestion labels in many languages, including Arabic, French, Spanish, German, Japanese and Korean.
- Filters by keyword (whole word, contains or regular expression), by account, and by custom rules that combine conditions such as text, author, links, post type, image count and hashtag count.
- Can classify images (memes, selfies, text images, food, pets) from their alt text, or from their pixels if you allow it.
- Filters engagement bait with local rules: "Agree?" and "Comment YES" endings, one-sentence-per-line posts, stock openers like "I'm thrilled to announce", and walls of hashtags.
- Opens each feed in chronological order if you ask it to: Following on X and Instagram, Most Recent on Facebook, Recent on LinkedIn.
- Shows a counter of what it filtered on the page. Each entry says why it was filtered, and has a button to always show that author and a link to the filter that matched.
- Keeps a list of what it filtered today, viewable from the toolbar popup.
- Optional AI filters: describe what you don't want to see in plain words, such as "posts about crypto trading", and Chrome's built-in model or your own Anthropic or OpenAI-compatible key decides. Off by default, with a daily limit.
- Mutes that end after 1, 7 or 30 days, switches that hide like, view and follower counts, and an option to collapse posts you have already seen.
- On YouTube, hides Shorts, sponsored and already-watched videos. On Reddit, promoted and recommended posts and muted communities. On Threads, suggestions, reposts and quote posts.
- Optional settings sync through your Chrome account, and filters you can share as a file or a short code.

## Product decisions

### Collapse by default, so nothing disappears without a trace

Filtered posts are collapsed to a one-line bar with the reason by default, instead of being removed. People trust a filter more when they can see what it caught, and a wrong hide is easy to spot and undo. Hiding completely and blurring are both one setting away.

### Every filtered post explains itself

The most common reason people uninstall a filter is a post that vanished for no clear reason. Every filtered post records what matched: which keyword, rule, post type or account. The "Why?" button shows it and links to that setting, and "Always show this author" fixes a false positive in one click.

### Detection rules are data, not code

The sites change their markup often, and a filter that relies on page structure breaks when they do. FeedMira keeps its page selectors and its ad label words in a rules file. When a site changes, a fixed rules file is published in this repository, and installed copies pick it up within 12 hours without a store release. The extension reads only data from that file. It checks every selector and word before using it, and keeps the last good file if a download fails.

### Notice when detection breaks before users do

The extension counts how many posts it checks and how many ads it finds on each site. If a site shows 120 to 150 posts in a week (depending on the site) and no ad is found, the popup says detection may be broken and offers a plain-text report to paste into a bug report. People who really see no ads, such as X Premium+ or Meta ad-free subscribers, can turn the warning off.

### Engagement bait without a model

The bait filter is a set of scored signals, not a language model, so it is free, instant and private. It was tuned on 34 bait posts and 45 normal ones, including hard cases such as real job announcements and technical posts that end with a genuine question. At the default setting it catches 82% of the bait and flags none of the normal posts.

## What broke and what changed because of it

Feeds change their markup without notice, so most of the work after launch is noticing a break, fixing it and making the next one cheaper. Three cases so far:

**X moved its "Ad" label (before 0.8.0).** A user found it, not me, and the only fix was a new build that each person had to reload by hand. That led to two changes in 0.8.0: detection rules became a file that installed copies download on their own, and the popup now warns when a site shows plenty of posts and no ads for a week.

**Facebook drew "Sponsored" as an image (0.8.1 to 0.8.4).** The label had no text, so every text check missed it. The first fix keyed on the label's link, and normal posts turned out to use the same kind of link, so every post was marked Sponsored. The rules file let me pull that check within hours, without a release. The lasting fix follows the SVG to the text it finally draws. Since then each ad fix is tested against a normal post from the same page, not only against the ad.

**X dropped its test attributes (0.8.5 and 0.8.6).** On search results X stopped adding the `data-testid` attributes FeedMira relied on, so no post was recognised. The fix worked in tests, but the user still saw ads: the published rules file was older and put the old selectors back. The extension now ignores a downloaded rules file older than its own, and the rules file is published together with each release.

The full list is in [CHANGELOG.md](CHANGELOG.md).

## How it is built

- Chrome Manifest V3, written in TypeScript and bundled with esbuild.
- One adapter per platform finds posts and reads their text, author, links and post type. A shared filter decides what to do with each post.
- Unit tests run with Vitest and jsdom. Equivalence tests run two builds side by side over saved feed pages and compare every decision.

## Privacy

See [PRIVACY.md](PRIVACY.md).

## Detection rules

[`rules/detection-rules.json`](rules/detection-rules.json) is the rules file the extension downloads. Each change to it is a fix for a site that changed its markup.
