# Tropical Market - Wheaton: public post media

Public on purpose: Buffer fetches post images from these raw URLs at publish time.
Only images that are already approved for public posts go here. Nothing private.
Campaign code and plans live in the private campaign repo.

URL pattern: https://raw.githubusercontent.com/markvogt/2026-tropical-market-media-01/main/posts/<file>
Keep each file until its post has published.

## Photo library

`library/` holds approved photos (resized to 1600 px) that weekly posts can pick from.
To use one in a post, copy it into `posts/<week>/` or point the plan at `library/...`.

- `library/dishes/`: home-cooked African dishes (batch 1, 2026-11-23). Captions frame them as
  "cooked with ingredients from the store", never as food the store sells ready-made.
- `library/holiday-meals/`: Christmas 2019 home buffet and ham dishes (batch 2). Good for holiday posts ("stock up for your holiday table").
