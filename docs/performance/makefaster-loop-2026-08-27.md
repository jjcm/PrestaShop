# MakeFaster render-performance loop — 2026-08-27

Automated performance-research session over the storefront homepage of a fresh
develop-branch install (hummingbird theme, demo fixtures), driven by the
[makefaster](https://github.com/jjcm/makefaster) loop skill.

**Verdict: no change was kept.** Every experiment either failed to beat the
measurement noise floor on the north-star metric (LCP) or regressed the warm
path, and was fully reverted. This branch intentionally contains no behavior
change — this report is the deliverable.

## Setup

- Fresh CLI install, production mode (`_PS_MODE_DEV_ = false`), Apache 2.4 +
  mod_php 8.3, MariaDB, demo fixtures, hummingbird theme (repo default).
- Lighthouse 12.8.2, headless Chrome 152, default simulated mobile throttling,
  median of 3 runs per mode. Cold = empty cache, warm = primed cache.
- Noise floor: ~150 ms cold LCP (within-pass spread and cross-pass VM drift),
  ~10 ms warm within a pass.

## Baseline (= final; nothing was kept)

| mode | LCP | TTI | FCP | perf score |
|---|---|---|---|---|
| cold | 5553 ms | 5643 ms | 1805 ms | 78 |
| warm | 748 ms | 749 ms | 736 ms | 100 |

LCP element: the image-slider hero (`modules/ps_imageslider/images/sample-1.jpg`,
234 KB). Cold LCP phase split: 8% TTFB, 52% load delay, 2% load, 38% render
delay. The hero download shares the simulated 1.6 Mbps link with the theme
stylesheet (85 KB gz), the preloaded 125 KB icon font, the 119 KB gz theme
bundle, ten product thumbnails and a 286 KB promo banner.

## Iterations (all reverted, with numbers)

1. **Brotli for text responses** — added a `mod_brotli` block to the generated
   `.htaccess` (`Tools::generateHtaccess`). Bytes shrank (document 14.2→12.4 KB,
   CSS 84.6→76 KB, JS 119.5→114 KB) but cold LCP was unchanged (−1 ms): the page
   is not text-byte-bound. Reverted.
2. **WebP product images by default** — installer default `PS_IMAGE_FORMAT`
   `jpg` → `jpg,webp`; the core pipeline generated WebP variants and the theme
   emitted `<picture>/<source>`. Cold LCP −151 ms (−2.7%, exactly at the noise
   floor); warm LCP **+157 ms** because the document grew 116→125 KB with the
   added source markup, and some quality-80 WebP files were larger than their
   JPEG (e.g. 49.8 KB vs 20.5 KB). Reverted.
3. **HTML whitespace trimming** (extra) — enabled Smarty's `trimwhitespace`
   output filter for the front office. Document 116.3→94.5 KB raw
   (gzip 14.2→12.0 KB), markup intact, but cold LCP unchanged and warm +12 ms:
   per-request filter CPU offset the byte savings. Reverted.

## Why the walk was short on viable rows

Of the 65 imported improvement categories, ~55 target surfaces this repository
does not own on the measured page: the hummingbird theme and the front-office
modules (image slider, banner) are external Composer packages, so their
bundles, fonts, preload hints and demo images are prebuilt artifacts here. The
in-repo server side is already well configured out of the box: runtime gzip for
HTML/CSS/JS, combined + minified + content-hashed theme assets with long TTLs,
native lazy-loading on below-fold images, and `fetchpriority=high` on the hero.

The measurable remaining levers for this page live upstream in the
hummingbird theme and module packages, notably the 125 KB preloaded icon font,
the 286 KB promo banner PNG and the 234 KB hero JPEG.
