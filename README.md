# Tropical Market - Wheaton: public post media

Public on purpose: Buffer fetches post images from these raw URLs at publish time.
Only images that are already approved for public posts go here. Nothing private.
Campaign code and plans live in the private campaign repo.

URL pattern: https://raw.githubusercontent.com/markvogt/2026-tropical-market-media-01/main/posts/<file>
Keep each file until its post has published.

## Folders

- `images/`: approved photos (resized to 1600 px) that weekly posts pick from.
- `videos/`: approved videos and Shorts (for YouTube, TikTok and Reels).
- `posts/<week>/`: the exact files each scheduled post uses. Buffer reads these URLs at publish time, so never move or rename a file here before its post has published.

To use a library file in a post, copy it into `posts/<week>/`.

- `images/dishes/`: home-cooked African dishes (batch 1, 2026-11-23). Captions frame them as
  "cooked with ingredients from the store", never as food the store sells ready-made.
- `images/holiday-meals/`: Christmas 2019 home buffet and ham dishes (batch 2). Good for holiday posts ("stock up for your holiday table").
