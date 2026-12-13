# Cafe 56, Bristol

Website for **Cafe 56**, an independent bakery and matcha bar at 56 Colston Street, Bristol BS1 5AZ, at the top of Christmas Steps. Instagram: [@bristol__cafe56](https://www.instagram.com/bristol__cafe56/).

Live site: https://sachinbedekar.github.io/cafe56/

Designed and built by The White Chalk Media.

## What is on the site

- Full-screen opening film of a latte being poured, with animated CAFE 56 title and a scrolling ticker
- "Pick your flavour": swipe (or use the arrows, dots or list) and the whole scene recolours around a hero drink, with a giant word behind it and ingredients floating around it
- Kinetic type section ("Good things go into every cup") with outlined scrolling text
- "Today at 56": a tap-through story viewer with photos and video
- "Three rituals": the matcha whisk, the coffee pour and the cheesecake being cut, all playing
- "Scroll to slice": a pinned scene where scrolling cuts the matcha Basque cheesecake frame by frame
- 3D carousel of bakes from the product shoot, with add-to-bag
- Every reel from the @bristol__cafe56 Instagram profile, with filters; on this site each reel plays inside the page
- Animated build-your-matcha stage (iced glass or hot cup that re-pours on every choice)
- Celebration cake designer, order-ahead bag with collection times (concept checkout)
- Instagram quotes, matcha club stamp card, menu with photos, walking route with real Bristol photos
- Reveal-on-scroll and parallax animation throughout, and a phone layout with a fixed bottom bar

## Files

```
index.html  the whole site (HTML, CSS and JavaScript in one file)
img/        photos at full resolution
vid/        2K-upscaled clips at 1920px for larger screens and 960px (-m) for phones, with poster frames
seq/        64 frames for the scroll-to-slice scene
```

No build step. GitHub Pages serves it from the main branch.

## Connecting the live Instagram feed

The site ships with every reel on the profile as of 13 December 2026. To show every post and keep it updating, create a free feed at [behold.so](https://behold.so) signed in with the Cafe 56 Instagram account, then add this inside the `<head>` of `index.html`:

```html
<script>window.C56_IG_FEED_URL = "https://feeds.behold.so/YOUR-FEED-ID";</script>
```

## Before launch

- Product, interior and storefront images and the clips are AI-generated stand-ins. Replace them with the cafe's own shoot (same file names).
- Prices, matcha flavours, opening hours and cake notice period are samples to confirm with Cafe 56.
- Connect the order bag to a payment provider (Square, Stripe or SumUp) for real orders.
- Location photos are from Unsplash (free licence): Clifton Suspension Bridge by Nathan Riley, Harbourside by Mikey Harris, street art by Annie Spratt, Bristol Cathedral by V2F.
