# Cash's Flight Plans & Adventures — website

The website for the children's book by Toiresa Frazier. GitHub Pages hosts it for free and publishes changes automatically about a minute after each commit.

## How to make common edits (all in the GitHub website)

Open a file, click the **pencil icon** to edit it, then click **Commit changes**.

| To change… | Edit this file |
|---|---|
| Amazon link, Google Analytics ID, review/testimonial, cover & background image | `_config.yml` |
| Book description | `about-the-book.md` |
| Cash's story | `cashs-story.md` |
| Author bio | `about-the-author.md` |
| Site colors | the top of `assets/css/style.css` |

### Add a photo
1. Open the `assets/images` folder → **Add file → Upload files** → commit.
2. Use it in a page or post with: `![Description of photo](/assets/images/your-photo.jpg)`

Tip: use simple file names with no spaces (e.g. `cash-at-the-lake.jpg`). Photos under ~500 KB load fastest.

### Add a new adventure post
1. Open the `_posts` folder → **Add file → Create new file**.
2. Name it `YYYY-MM-DD-short-title.md`, e.g. `2026-12-15-first-flight.md`.
3. Paste this at the top, then write the post below it:

```
---
title: "My post title"
image: /assets/images/a-photo-for-the-card.jpg
---

Write the post here. Leave a blank line between paragraphs.
```

To remove a post, open it and use the **…** menu → **Delete file**.

### Text formatting cheat sheet
- `**bold**` → **bold**, `*italic*` → *italic*
- `## Heading` for a section heading
- `[link text](https://example.com)` for a link
- `> quote` for a highlighted quote

## Google Analytics
Put your GA4 Measurement ID (`G-XXXXXXXXXX`) in `google_analytics` in `_config.yml`. Every "Buy on Amazon" click is also recorded as a `buy_on_amazon_click` event, which you can mark as a key event (conversion) in Google Analytics and import into Google Ads.
