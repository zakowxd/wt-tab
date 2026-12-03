# Home page

**What it does:** Shows a red header with the site icon and title, a row of
five image tiles (each links to a subpage), and a footer with credits.

**Where it lives:** `index.html`, styles in `style.css`.

**Configuration:** none. Tile images: `apfsds_main_page.png`, `tank_icons.png`,
`mbt_mp.png`, `armor_mp.png`, `wt_nations.png`. Favicon and header icon:
`icon.png`.

**UI:** header 15vh, tiles row 75vh (flex, each tile `flex: 1 0 20%`), footer 10vh.

**Gotchas:**
- Font "ITC Avant Garde Gothic" is loaded from local `.woff2/.woff/.ttf` files
  via `@font-face` in `style.css`. It is a commercial font; check the license
  before public redistribution.
- The `ITCAvantGardeStd-*/style.css` files are not linked by any page.
