# Fit Board: how this repo works

Live site: https://albierrto.github.io/fit-board/ (GitHub Pages from `main`, repo root). A push to `main` deploys in about a minute.

The whole site is one file, `index.html`. Edit it directly. There is no build step.

`gifts.html` is a separate Christmas gift list Bort shares (https://albierrto.github.io/fit-board/gifts.html). It lists every buyable piece that appears in a look. Never edit it by hand: after any change to the catalog or looks, run `node tools/build-gifts.js` to rebuild it. The page layout lives in `tools/gifts.template.html`, and the top picks and the pieces left off (too close to what he owns) are listed at the top of `tools/build-gifts.js`. When he adds clothes to his closet, check that list again.

## Where things live in index.html

- **Pattern defs.** A hidden `<svg width="0" height="0">` near the top. Custom prints and knits are `<pattern id="x-...">`. An id that starts with `x-` is used as is. The built-in textures (`cord`, `plaid`, `check`, `rib`, `twill`, `herring`) get light and dark variants automatically. For a new loud print or knit, add a new `x-` pattern and keep it small and simple.
- **`const PR={...}`** is the catalog. Every piece has a key. Examples:
  - New, in-store piece:
    `key:{cat:'top'|'layer'|'bottom'|'shoes', name:'...', brand:'...', store:'...', price:24.99, fit:'oversized', url:'https://...', checked:'Nov 26', draw:{...}}`
  - Secondhand piece: add `used:true` and set `store` to where it is listed (`'eBay'`, `'Depop'`, `'Grailed'`, `'Poshmark'`, ...). The price is landed (item plus shipping).
  - `checked:'Mon D'` is the date stock was last confirmed. The shop button shows it. Older pieces without one fall back to `STOCK_DATE`.
  - `size:'36 waist'` sets the size note on the button. The default is XL.
  - `mine:true` marks pieces he owns. Never remove those.
- **Draw options.**
  - Tops (`draw.t`): `tee`, `ls`, `henley`, `knithen`, `crew`, `vneck`, `polo`, `qzip`, `hoodie`, `camp`, `shirt`. A top with `layerOk:true` can also go under a jacket. A `shirt` top can also be used as an open `layer` in a look.
  - Layers (`draw.t`): `shirt`, `overshirt`, `cordzip`, `cardigan`, `vest` (sleeves of the top still show), `bomber`, `harr`, `leather`, `coat`, `duffle`, `worker`, `barn` (takes `collar`), `dzip`, `bedford`, `furcoat`.
  - Pants (`draw.fit`): `straight`, `loose`, `wide`, `track`, `barrel`. Pants options: `crease:true`, `cargo:true`, `tie:true`, `sheen:true`, and `stripe:'#hex'` (wide and loose fits only).
  - Shoes: `draw.s` set to `'boot'` or `'loafer'`, or left out for a sneaker. Shoes also take `sole`.
  - Common to all: `c` (main color), `tex` (texture or pattern id), `rib` (cuff and hem color), `dot` (button color).
- **Looks.**
  - `CLOSET_LOOKS`: looks made only from clothes he owns.
  - `NEW_LOOKS`: looks that need something new. Put the newest at the top.
  - `LOOKS_BASE`: older classics.
  - Shape: `{name, added:'YYYY-MM-DD', layer?, top, bottom, shoes, tags:[...], why}`.
  - Tags: `zany`, `cool`, `deal`, `closet`, `everyday`, `date`, `going-out`, `smart`, `cold`, `chill`.
  - `added` takes the run's UTC date and time, like `'2026-11-26T17:40'`. Give every look in one run the same stamp. A plain date also works, but then several runs on the same day can't be told apart.
  - A look added in the last 21 days shows a "New find" chip. It appears under Wear, "New ideas", and under Ideas, "New finds". Both lists put the newest first: by `added`, then by position in `NEW_LOOKS`.
  - Looks that share the newest stamp get a "Just added" chip. The Wear tab also shows a banner with a "See them" button that jumps straight to them.
- **`const HUNT=[...]`**: saved secondhand searches shown under Ideas, Zany. Shape: `{name, what, range, url}`. Searches should be sorted cheapest first and filtered to his size where the site allows it.
- **UI code** is below `/* ================= Fit Board UI`. You usually don't need to touch it.
- **Build tab** (added Dec 26, Bort's request): he taps any pieces he owns and the rest of the fit gets filled in. It needs no upkeep: it reads `PR` for what he owns and learns pairings from every look on the board, so new closet pieces and looks feed it automatically. Two things to know:
  - A custom `x-` pattern counts as loud unless it is listed in `QUIET_TEX` (plain textures) or `MILD_TEX` (small patterns). When he gets a new piece with a quiet pattern, add it there. Two loud pieces never go in one fit.
  - Put a color word in every `mine:true` name (like "brown sweater"), because the short reason under each fit uses it. `tools/check.js` tests a fit for every piece he owns.
- **Wear tab filters:** a Show row (What I own, New ideas, Everything) and an occasion row (Any, Everyday, Date night, Going out, Cozy, Zany). New ideas lists the fresh looks (added in the last 21 days) that still need a piece. The Show choice is remembered per device.

## Rules (from Bort)

- **Stock first.** Never put a piece on the board unless it is in stock in his size, checked that day:
  - Tops and jackets: XL.
  - Pants: XL, or a 36 waist for tailored pants.
  - Shoes: US men's 11.5 (Dec 5). The one shoe gap is a rugged brown lace-up boot: moc-toe work boot, suede chukka or desert boot, or a classic suede hiking boot. Skip tactical or sneaker-sole boots. His dark brown Chelsea boots already cover the dressier slot.
  - Secondhand listings must be live, Buy It Now (not an auction), and tagged XL. For vintage, check measurements: about 24 to 27 inches pit to pit.
- **Re-check every run.** Re-check every purchasable piece that appears in a look:
  - Sold out or listing ended: remove the piece and every look that uses it, or swap in a verified replacement.
  - If a store can't be checked this run, leave its pieces alone. Remove any piece whose `checked` date is more than 14 days old.
- **Cheap matters.**
  - Best: one new piece plus his own clothes, under about $60.
  - Something genuinely special can go up to about $100.
  - Two-piece combos: keep the total under about $120.
- **Not jeans-heavy.** No "Jonah Hill fit".
- **No em dashes anywhere.** Casual, plain wording in each `why`.
- **No body descriptions** on the page or in this repo (no height, weight or build words). `tools/check.js` fails if it finds them.
- **Shop widely.** Don't lean on one store. ASOS already carries a lot of the board.
- **Never act on accounts.** Never buy anything, sign in, add to a cart, message a seller, or make an offer.

## Checking stock (methods that worked)

Use the built-in browser on Bort's computer (`mcp__remote-devices__Claude_Browser__*`). Run scripts with `javascript_tool` from a tab on the store's own site.

- **eBay**
  - Fetch `/itm/ID` from an ebay.com tab. Live listings contain "Buy It Now" or "Add to cart".
  - For multi-size listings, `"menuItemMap"` gives `outOfStock` per size and `"variationsMap"` gives the price.
  - Searches: `/sch/i.html?_nkw=...&LH_BIN=1&_sop=15`, then parse `li.s-card` or `li.s-item`.
  - Look at the photos before adding anything: the `computer` zoom action on the image area.
- **ASOS**
  - Fetch `/us/prd/ID` from an asos.com tab.
  - Match `"variantId":(\d+),"size":"([^"]+)"`, then `"id":VID,"isInStock":(true|false)`.
  - The price is `"current":{"value":X` next to that variant id.
- **H&M:** size buttons have aria-labels like "Size XL: Out of stock".
- **Old Navy and Gap**
  - On the product page: `input[name^="buybox-sizeDimension"]` with data-testid `pdp-dimension-instock` or `pdp-dimension-outofstock`.
  - The search API at `https://api.gap.com/commerce/search/products/v2/cc?brand=on&market=us&...` works from an oldnavy tab.
- **Shopify stores** (many indie brands): `/products/<handle>.js` returns variants with `available` true or false. Untested here, but standard.
- **Anything else:** read the size picker. Disabled, crossed-out, "sold out" or "notify me" means no. If you can't tell for sure, don't add it.
- **Target:** search pages render, but product pages never show the size picker, and its stock API is off limits. Skip it until that changes.
- **Vinted:** fetch `/catalog?search_text=...&catalog[]=5` from a vinted.com tab and parse the `a[href*="/items/"]` titles (they include size and price). As of Nov 27, fetching `/items/ID` from a vinted.com tab works too: look for `is_closed` and `can_buy` (a 404 means it is gone). Add about $7 for shipping.
- **Depop:** read size and price from the product page text. Most good finds turn out to be M or L, so check before adding.
- **Shopify brands** (Todd Snyder and others): `/collections/sale/products.json` and `/products/<handle>.js` both work.

## Test and ship

```
node tools/check.js /tmp/fitboard-shots   # must print OK
```

Look at the screenshots, especially `phone_ideas_new.png`. Make sure the new drawings read as the real piece.

Then commit and push:

```
git add -A && git commit -m "..." && git push origin main
```

To confirm the Pages build:

1. Find the run: `gh api repos/Albierrto/fit-board/actions/runs --jq '.workflow_runs[0] | {id,head_sha,status,conclusion}'`
2. Wait on it: `gh run watch <id> --repo Albierrto/fit-board`
3. curl the live site and grep for a new look name.

Log what you added and removed in `FINDS_LOG.md`. Write style learnings in `STYLEBOOK.md`.
