# Stereogum Album of the Week — TRMNL Recipe

A TRMNL recipe that displays the latest **Album of the Week** from [Stereogum](https://stereogum.com/category/reviews/album-of-the-week) on your e-ink device. Shows the album cover, artist and album name, reviewer, and publication date.

---

## Installing the Recipe

Once published, find this recipe at `usetrmnl.com/recipes` by searching **Stereogum Album of the Week**.

Click **Install** — no configuration required.

---

## Data Source

**RSS Feed**: `https://stereogum.com/category/reviews/album-of-the-week/feed/`

Updated weekly. The recipe polls once per day to catch new entries promptly.

---

## Layouts

| Layout | Description |
| --- | --- |
| Full Screen | Album art (left) + title, reviewer, and date (right) |
| Half Horizontal | Compact side-by-side — good for playlist use alongside other plugins |

---

## Liquid Variables (from RSS feed)

| Variable | RSS source | Example value |
| --- | --- | --- |
| `title` | `<title>` | `Album Of The Week: Grace Ives Girlfriend` |
| `link` | `<link>` | Full URL to review |
| `pubDate` | `<pubDate>` | RFC 822 timestamp |
| `dc_creator` | `<dc:creator>` | `Tom Breihan` |
| `media_content_url` | `<media:content url="...">` | Album art image URL |
| `enclosure_url` | `<enclosure url="...">` | Fallback image URL |

The templates strip the `"Album Of The Week: "` prefix from the title automatically:

```liquid
{{ title | remove: "Album Of The Week: " | strip }}
```

---

## Recipe Submission Checklist

Before clicking **Publish as Recipe** in the TRMNL dashboard:

- [ ] Plugin tested with live data (Force Refresh shows correct album)
- [ ] Album art displays in both layouts
- [ ] Title strips prefix correctly
- [x] `settings.yml` — author info filled in
- [x] `assets/icon/` — icon.png added
- [ ] `assets/demo/` — add screenshots of both layouts from the plugin editor preview
- [ ] Pass the **Chef linter** (runs automatically when you click Publish)

---

## File Structure

```text
src/
  full.liquid              # Full-screen layout template
  half_horizontal.liquid   # Half-screen horizontal layout template
  shared.liquid            # Shared markup (minimal)
  settings.yml             # Recipe configuration — fill in YOUR_* placeholders
assets/
  icon/                    # Plugin icon for marketplace listing
  demo/                    # Preview screenshots for marketplace listing
.trmnlp.yml                # Local dev config for the trmnlp preview tool
```

---

## Local Development

Preview templates locally using [trmnlp](https://github.com/usetrmnl/trmnlp):

```sh
npx trmnlp
# or: gem install trmnlp && trmnlp
```

Sample data is pre-configured in `.trmnlp.yml`.

---

## Submitting to TRMNL

1. Build and test as a **Private Plugin** in your TRMNL dashboard
2. In plugin settings, click **Publish as Recipe**
3. Chef linter runs — fix any flagged issues
4. TRMNL team reviews (typically 1–2 business days for Public recipes)
5. Alternatively, choose **Unlisted** to skip moderation and get an immediate shareable link
