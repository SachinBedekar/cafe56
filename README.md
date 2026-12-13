# Cafe 56, Bristol

Concept website for **Cafe 56**, an independent bakery and matcha bar at 56 Colston Street, Bristol BS1 5AZ, at the top of Christmas Steps. Instagram: [@bristol__cafe56](https://www.instagram.com/bristol__cafe56/).

Designed and built by The White Chalk Media.

## Two design directions

| Version | Folder | Live link (once Pages is on) |
|---|---|---|
| Steps edition, main site (light cream, story viewer, phone bottom bar) | `/` | https://sachinbedekar.github.io/cafe56/ |
| Cinematic (dark plum, full-screen video) | `/cinematic/` | https://sachinbedekar.github.io/cafe56/cinematic/ |

Both share the photos in `img/` and the clips in `vid/`.

## What is on the site

- Full-screen latte film in the opening scene
- "Today at 56": a tap-through story viewer (photos and video)
- "Three rituals": a reel of three video clips
- 3D carousel of bakes from the product shoot
- Every reel from the @bristol__cafe56 Instagram profile, with filters (from the counter, matcha, creator reviews). On the live site each reel plays inside the page through Instagram's own embed.
- Build-your-matcha mixer and a celebration cake designer
- Order-ahead bag with collection times (concept checkout)
- Instagram quotes and a matcha club stamp card
- Printed-style menu card, walk-from-our-door guide with real Bristol photos, visit details
- Phone layout with a fixed bottom bar

### Video behaviour

Every video plays by itself, muted and looping, starting with the opening banner: the latte film, the three reel clips, the matcha bar background and the video slides in "Today at 56". Each one plays while it is on screen and pauses when scrolled away, to save battery on phones. Hovering a clip zooms it slightly, and tapping a reel clip pauses or resumes it.

## Files

```
index.html            main site, Steps edition (HTML, CSS and JavaScript in one file)
cinematic/index.html  cinematic version
steps/index.html      redirect from the old /steps/ link
img/           product, interior and location photos
vid/           video clips and their poster frames
```

No build step: any static host works.

## Publish with GitHub Pages

1. Open the repo on GitHub, then **Settings > Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
3. After a minute the site is live at `https://sachinbedekar.github.io/cafe56/`.

## Connecting the live Instagram feed

The site ships with every reel on the profile as of 13 December 2026. To show every post (photos and carousels too) and keep it updating by itself:

1. Create a free feed at [behold.so](https://behold.so) (or any service that returns Instagram posts as JSON), signed in with the Cafe 56 Instagram account.
2. Add this line inside the `<head>` of `index.html`, with your feed URL:

```html
<script>window.C56_IG_FEED_URL = "https://feeds.behold.so/YOUR-FEED-ID";</script>
```

The grid then loads the latest posts live from Instagram.

## Before launch

- Product, interior and storefront images are AI-generated stand-ins. Replace them with the cafe's own shoot (same file names in `img/`).
- Prices, matcha flavours, opening hours and cake notice period are samples to confirm with Cafe 56.
- Connect the order bag to a payment provider (Square, Stripe or SumUp) for real orders.
- Location photos are from Unsplash (free licence): Clifton Suspension Bridge by Nathan Riley, Harbourside by Mikey Harris, street art by Annie Spratt, Bristol Cathedral by V2F.
