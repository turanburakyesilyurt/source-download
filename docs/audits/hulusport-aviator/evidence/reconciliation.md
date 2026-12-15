# Baseline reconciliation

Independent comparison of the original browser exports with the first audit at commit `c4eda59`. Counts here describe that snapshot. See the [follow-up requests](README.md#requests) for additions and the [current inventory](../inventory.csv) for updated statuses.

## 1. Parity & Evidence-Linked Totals

All raw sources, state mappings, evidence strings, and collected binaries reconcile with **zero missing, extra, duplicate, or mismatched rows**.

| Artifact / Input | Expected from Raw Inputs | Recorded in Audit | Delta | Notes |
| --- | ---: | ---: | ---: | --- |
| Unique sources ([inventory.csv](../inventory.csv)) | 171 | 171 | 0 | 164 from desktop+`G16`, 0 mobile-only, 7 from `inter.css` (`F01`) |
| Source-state rows ([observations.csv](../observations.csv)) | 2,508 | 2,508 | 0 | 2,024 desktop runtime + 60 `G16` + 417 mobile + 7 `F01` |
| State IDs ([states.csv](../states.csv)) | 23 | 23 | 0 | Exact match (`F01`, `G01`–`G09`, `G10-*`×3, `G11-*`×3, `G12`–`G18`) |
| Evidence strings (`observations.csv`) | 2,508 | 2,508 | 0 | 100% exact match on sorted ` \| `-joined evidence tokens |
| `inventory.csv` `states` vs `observations.csv` | 171 | 171 | 0 | 100% exact state-set parity per source |
| Collected WOFF2 binaries ([assets/](../assets/)) | 7 (217,956 B) | 7 (217,956 B) | 0 | All 7 files present. byte sizes & SHA-256 match `inventory.csv` |
| License notice ([OFL.txt](../assets/fonts.gstatic.com/s/inter/OFL.txt)) | 4,377 B | 4,377 B | 0 | Byte-identical to `the upstream OFL.txt` |

### Breakdown by Status and Evidence Class (171 Sources)

| `collection_status` | Total | Evidence-Class Subtotals |
| --- | ---: | --- |
| `collected` | 7 | 7 `font` WOFF2 subsets (`F01` only. 35 `@font-face` blocks across weights 400–800 in `inter.css`, 7 unique URLs. no runtime `network:font` entries captured) |
| `reference` | 1 | 1 `font stylesheet` (`fonts.googleapis.com/css2?family=Inter...`. `network:css` across all 21 runtime states) |
| `permission review` | 132 | **100** network-backed (`network:img` / `network:css` / `network:fetch` / `network:link` / `network:script`, including 19 also in `G16`). **16** `inline SVG` (`game DOM geometry fingerprint`, no network URL). **16** runtime DOM/CSS/`srcset` only **without** any `network:*` entry (see below) |
| `reference only, permission review` | 31 | 31 `SVG` literal references in `G16` only (19 `bundle:.../index-DIDaP1hi.css`, 12 `bundle:.../index-DwFiOoS9.js`. 0 runtime observations) |

**16 non-inline `permission review` sources with no `network:*` evidence:**
- **2 avatars** (`av-32.png`, `av-60.png`): `img:src` only in `G03` (no `img:currentSrc` or `network:img`).
- **4 chat density variants**: `chat/img/coin-icon.png` and `chat/img/rain-icon.png` (`img:src | img:srcset`, all 21 runtime states). `chat/img/coin-icon@3x.png` and `chat/img/rain-icon@3x.png` (`img:srcset` only, all 21 runtime states). Only the `@2x` variants (`coin-icon@2x.png`, `rain-icon@2x.png`) recorded `img:currentSrc | img:srcset | network:img` on the 2x capture viewport.
- **10 modal/dialog assets** (`client-icon.svg`, `close-icon.svg`, `copy-icon.svg`, `fairness-icon.svg`, `right-red-arrow.svg`, `rules/rules-01.png`–`03.png`, `rules/step-icon.svg`, `server-icon.svg`): observed via `img:src` or `computed:backgroundImage` in `G06`/`G07`/`G09`/`G12`/`G14` plus `bundle:*` in `G16`, with no `network:*` entry recorded.

## 2. URL Alias Analysis

URLs are kept distinct by exact string in [inventory.csv](../inventory.csv) (no deduplication across path prefixes):

- **8 root-path vs `/aviator/` alias pairs** (`games.phoenixbet.io/assets/<name>` vs `games.phoenixbet.io/aviator/assets/<name>`):
  - All 8 root `/assets/*.svg` URLs come solely from `bundle:/aviator/assets/index-DwFiOoS9.js` in `G16` and are `reference only, permission review`.
  - Their `/aviator/assets/*.svg` counterparts resolve across three groups:
    - **4 persistent runtime CSS icons** (`logo-icon.svg`, `pf-icon.svg`, `remove-control.svg`, `show-more-icon.svg`): `G01`–`G18` + `G16` (`bundle:...css`, `computed:backgroundImage`, `network:css`).
    - **2 modal-triggered runtime icons** (`fairness-icon.svg` in `G07` + `G16` JS&CSS. `close-icon.svg` in `G12` + `G16` CSS).
    - **2 unverified in both paths** (`add-control.svg`, `message-icon.svg`): `G16` only (`/assets/` in JS, `/aviator/assets/` in CSS).
  - Deduplicating these 8 pairs would reduce the 171 total references to **163** distinct asset paths (and the 31 `G16`-only references to **23**), though byte identity between `/assets/*` and `/aviator/assets/*` is unverified because no network fetch occurred for `/assets/*`.
- **Distinct same-basename / variant groups (not confirmed aliases):**
  - `assets/chat/icons/rain-icon.svg` (SVG icon) vs `assets/chat/img/rain-icon{,@2x,@3x}.png` (3 PNG density variants).
  - `assets/message.svg` (runtime header icon) vs `assets/message-icon.svg` (`G16` CSS) and `/assets/message-icon.svg` (`G16` JS).
  - `assets/win-icon.svg` vs `assets/win-icon-copy.svg` (both `G16` CSS only).

## 3. Trigger vs Cumulative Distinctions

The runtime captures combine **instantaneous DOM/computed-style snapshots** (`img:src`, `img:currentSrc`, `img:srcset`, `computed:backgroundImage`, `link:href`, `script:src`, `game DOM geometry fingerprint`) with a **cumulative per-session network/Resource Timing buffer** (`network:*`).

- **Cumulative network baseline:**
  - Desktop session (`G01`→`G12`, capture order puts `G15` between `G04` and `G05`): `network:*` starts at **98** sources in `G01`, stays flat through `G07`, rises to **100** in `G08` when `pf-schema.svg` and `provaby-icon.svg` enter the `network:css` buffer, and stays at **100** through `G12`.
  - Mobile session (`G13`, `G14`, `G17`, `G18`): `network:*` stays flat at **85** sources across all 4 states (a strict subset of desktop. mobile adds 0 new unique sources across all 105 observed).
  - Consequently, `observations.csv` records `network:*`-only rows for previously fetched resources in every subsequent state (`40`–`59` net-only rows per desktop state. `27`–`28` per mobile state).
- **Delayed network persistence vs active trigger (`pf-schema.svg`, `provaby-icon.svg`):** Both are actively triggered in `G02` (`computed:backgroundImage` only, no `network:css`), absent in `G03`–`G07`, and reappear in `G08`–`G12` solely as cumulative `network:css` entries (never again active in DOM/computed CSS). `G08`–`G12` mappings therefore reflect cumulative network persistence, not `G08`–`G12` UI triggers.
- **State-by-state trigger vs cumulative summary (capture order):**

| Session & State | Total Obs | Active (non-`network` only) | `network`-only | Genuine Trigger / Active Delta (excluding rotating bet-feed avatars) |
| --- | ---: | ---: | ---: | --- |
| Desktop `G01` | 117 | 77 | 40 | Baseline launch: 15 inline SVGs, 1 canvas, 1 iframe, core UI/chat/audio/plane/canvas assets + 67 avatars (40 DOM, 27 net-only) |
| Desktop `G02` | 119 | 79 | 40 | **+2 triggered**: `pf-schema.svg`, `provaby-icon.svg` (`computed:backgroundImage`) |
| Desktop `G03` | 120 | 77 | 43 | `G02` modal closed (-2). **+3 avatars** (`av-14.png`, `av-32.png`, `av-60.png`, `img:src` only) from Previous tab feed |
| Desktop `G04` | 117 | 58 | 59 | `G03`-only avatars dropped. 19 avatars drop to `network:img`-only (Top tab shows fewer active rows). 0 new sources |
| Desktop `G15` | 117 | 77 | 40 | Return to All Bets restores 19 avatars to `img:src`. 0 new sources |
| Desktop `G05` | 117 | 77 | 40 | Menu opened. 0 asset/SVG deltas vs `G15` |
| Desktop `G06` | 118 | 78 | 40 | **+1 triggered**: `rules/step-icon.svg` (`computed:backgroundImage`). `iframes` increases `1 -> 2` |
| Desktop `G07` | 123 | 83 | 40 | **+5 triggered**: `fairness-icon.svg` (`img:src`), `right-red-arrow.svg`, `rules/rules-01.png`–`03.png` (`computed:backgroundImage`). `rules/step-icon.svg` switches to `img:src`. `iframes=2` |
| Desktop `G08` | 119 | 77 | 42 | `G06`/`G07` modal assets closed (-6), `iframes` returns `2 -> 1`. `pf-schema.svg` & `provaby-icon.svg` appear as **cumulative** `network:css` (+2). 0 true `G08` assets |
| Desktop `G09` | 123 | 81 | 42 | **+4 triggered**: `#inline-svg-geometry-64aa7363`, `client-icon.svg`, `server-icon.svg` (`img:src`), `copy-icon.svg` (`computed:backgroundImage`) |
| Desktop `G10-*` / `G11-*` (6 states) | 119 ea | 77 ea | 42 ea | All 6 toggle/restore snapshots are **byte-for-byte identical** to `G08`. 0 new audio/animation/UI assets observed |
| Desktop `G12` | 120 | 77 | 43 | **+1 triggered**: `close-icon.svg` (`computed:backgroundImage`). `show-more-icon.svg` leaves active CSS and persists only as cumulative `network:css` |
| Static `G16` | 60 | 60 | 0 | 32 JS + 29 CSS literal refs (1 overlap: `fairness-icon.svg`): 29 already seen in runtime, 31 `G16`-only |
| Mobile `G13` | 104 | 77 | 27 | Mobile baseline: 0 new sources vs desktop. `official.svg` & `ufc.svg` active (`img:src \| img:currentSrc \| network:img`, vs `network:img`-only on desktop). 54 avatars (incl. `av-14.png`) |
| Mobile `G14` | 105 | 78 | 27 | **+1 triggered**: `rules/step-icon.svg` (`computed:backgroundImage`). `iframes` increases `1 -> 2` |
| Mobile `G17` | 104 | 76 | 28 | `step-icon.svg` closed (`iframes=1`). `message.svg` leaves active CSS and persists only as cumulative `network:css` |
| Mobile `G18` | 104 | 76 | 28 | **Identical to `G17`** (`message.svg` remains `network:css`-only, not restored to `computed:backgroundImage`) |
| Static `F01` | 7 | 7 | 0 | 7 Inter WOFF2 subset URLs declared by `inter.css` |
