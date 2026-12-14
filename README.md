# Tim the Plant Man website

A static Jekyll site hosted free on GitHub Pages. No server, no database.

## Add a new blog post

1. Make a new file in `_posts/` named `YYYY-MM-DD-your-post-slug.md` (copy an existing post as a starting point).
2. Fill in the top section (the "front matter") between the `---` lines:
   - `title`: the heading on the page
   - `seo_title`: the title Google shows (under 60 characters)
   - `description`: the Google snippet (under 155 characters); also the card summary
   - `permalink`: `/blogs/garden-guides/your-post-slug` or `/blogs/plant-spotlights/your-post-slug`. **No slash at the end**, so the address matches Shopify later. Never change it once published.
   - `blog`: `garden-guides` or `plant-spotlights`
   - `topic` / `topic_label`: one of the tabs listed in `_config.yml`
   - `image` / `hero`: already point to the post's own photo folder (see "Photos" below), plus `image_alt`
   - `read_time`: minutes
   - `faqs`: question and answer pairs (shown on the page and sent to Google as FAQ data)
3. Write the post below the second `---` in Markdown (`## Heading`, `**bold**`, `- list`).
4. Commit it. GitHub rebuilds the site in a minute or two.

## Summary box

To put a section in the soft beige summary box (used for "At a glance" in plant spotlights and "My top 5 at a glance" in list posts), wrap it like this:

```
<div class="summary" markdown="1">

## At a glance

- **Position:** ...

</div>
```

Keep the blank lines inside the box, or the Markdown won't format.

## Photos

Every post has its own folder: `assets/images/blogs/<blog>/<post-slug>/`. Drop photos in and they appear automatically. Until then the site shows a neutral placeholder.

| File | Used for | Shape | Size |
|---|---|---|---|
| `featured.jpg` (required) | Home page card, Facebook/social preview, top of the post if there's no hero | Portrait 4:5 | 1600 x 2000 px |
| `hero.jpg` (optional) | Wide photo across the top of the post | Landscape 3:2 | 2400 x 1600 px |
| anything else, e.g. `step-1.jpg` | Photos inside the post | Landscape 3:2 or portrait 4:5 | 1600 px on the long side |

To add a photo inside a post, put this line where you want it in the Markdown:
`![What's in the photo, for Google and screen readers](/assets/images/blogs/garden-guides/hedges-privacy-screens-redlands/step-1.jpg)`

Keep each file under about 300 KB: export as JPG at around 80% quality. File names must be lowercase with hyphens, no spaces.

## Publishing a post

Posts with `published: false` near the top are hidden from the site. Once a post's `featured.jpg` is in its photo folder, delete that line (or ask Claude) and it goes live.

## Settings

Socials, email, Klaviyo keys, the Google Analytics ID and the filter tabs are in `_config.yml`.

## Moving to Shopify later

Post addresses already match Shopify's blog format (`/blogs/<blog>/<post>`). Create Shopify blogs called "Garden Guides" and "Plant Spotlights", keep each post's handle the same as its slug, then point the domain at Shopify. In Shopify, redirect `/feed.xml` to `/blogs/garden-guides.atom`.
