# Evidence index

All probes refer to the [Aviator route](https://hulusport.com/play/crash-aviator-spribe-games/aviator) and its game frame at `https://games.phoenixbet.io/aviator/`. The signed launch query was discarded. Chrome DevTools and macOS accessibility observations are transcribed below with only control labels, booleans, public resource names and viewport metadata retained. No account, seed, chat or player values are needed.

| Record | Coverage | Method |
|---|---|---|
| [Layouts](#layouts) | G01, G13, G19, G22 | Page and frame viewport APIs, relative positions and scroll test |
| [Controls](#controls) | G02–G11, G14, G15, G20–G21, L01–L09 | Chrome accessibility controls and DOM interaction probes |
| [Requests](#requests) | G01, G06, G07, G13, G22, G23 | Resource Timing, frame source and markup inspection |
| [Original state snapshots](reconciliation.md) | G01–G18, F01 | Independent check of the first audit |
| [Per-source evidence](../observations.csv) | Source and state pairs | Original initiator types plus follow-up evidence |
| [State guide](../guide.md) | Reproduction steps and asset links | Navigate by state or asset ID |

**Capture availability applies to every entry.** Rights to reproduce the game interface, video, effects and audio were unconfirmed. No game screenshots, recordings, extracted frames, audio clips or pixel-level reproductions were saved. There are no media timestamps. The Inter license covers the font files. It does not establish capture permission for a screen. Earlier snapshots lack independently verified browser zoom and full viewport metadata. The current records use CSS pixels. Browser zoom was not independently measured. Visual viewport scale is a separate reading.

## Layouts

Chrome on macOS, signed-in game, English control labels, default game appearance as found. Device toolbar presets emulate viewports. The frame reported a device pixel ratio of 2, visual viewport scale 1 and reduced-motion preference false in all three samples. Each had one canvas and two visible Auto tab controls. The relative position test compared the Top button rectangle with the canvas. Overflow compares document scroll height with frame height.

| Probe | Page CSS px | Frame CSS px | Top relative to canvas | Frame vertical overflow |
|---|---|---|---|---|
| D, desktop G01/G22 | 1308 × 997 | 1308 × 953 | Left | No |
| T, iPad Mini G19 | 768 × 1024 | 768 × 980 | Below | Yes |
| P, iPhone SE G13 | 375 × 667 | 375 × 623 | Below | Yes |

Pass one used the existing game, desktop controls, T, P, then T again. Pass two disabled emulation, reloaded the requested route and repeated the D controls. The initial D accessibility tree exposed a fly-away result, previous multipliers, All Bets, Previous, Top, the fairness control and paired Bet/Auto tabs. The Chrome window reported audio playing. The frame used ETB stake controls.

## Controls

The following are compact probe results. Native Chrome actions covered Top, Game Rules, Escape, Tab and an outside All Bets activation. Other repeated decisions used the visible controls’ DOM click methods in the selected frame. Each DOM checkpoint followed two animation frames. A successful click does not by itself prove completion of an async operation.

| Probe | Start and input | Returned observation |
|---|---|---|
| C1 D/T/P | All Bets → Top → Previous → All Bets | Top exposed Day, Month, Year. Previous and All Bets removed those filters. All Bets remained accessible on return. |
| C2 D/T | Top → X, Win, Rounds, each with Day, Month, Year | All nine control pairs were available and activated. On D after reload, selecting Win, Rounds, X in sequence and Month, Year, Day for each changed the clicked button markup in all nine trials. Row order and data correctness were not tested. |
| C3 D/T | Header menu → same trigger again | Sound label present then absent. On D, activating All Bets outside also removed Sound. Visible menu order was Sound, Music, Animation, Free Bets, My Bet History, Game Limits, How To Play, Game Rules, Provably Fair Settings, Home. |
| C4 D/T | Open menu anew for each of the six entries between Animation and Home | Sound absent and × present for each choice. After ×, both were absent. No account values were retained. On P the tutorial and rules both exposed ×. |
| C5 D/P | Provably Fair Game → × | Close button absent → present → absent. Repeated on desktop after reload. |
| C6 D | Game Rules → native Escape → Tab | × remained after Escape. Tab focused a button. The focused button was not × at the inspection checkpoint. Closing with × removed it. Focus return and trapping remain unverified. |
| C7 D/T/P | Menu → each of Sound, Music and Animation → same switch again | Each switch's class or descendant markup changed on the first activation and matched its initial value on the second. Clicking label text alone did not demonstrate a state change. Original on/off values and audible effects were not established. |
| C8 D | Repeat dialogs after reload, then close | Final checks returned × absent, Sound absent, All Bets present. |

## Requests

- **R1** D after the leaderboard and menu sequence recorded `/aviator/assets/avatars/av-10.png`. P recorded `av-26.png` under the same prefix. D after reload recorded `av-26.png` and later `av-69.png`. These are cumulative observations of rotating public artwork. Attribution to specific players or clicks is unavailable.
- **R2** D after reload showed `www.youtube.com/embed/PZejs3XDCSY` in both How To Play and Game Rules. The other four menu dialogs exposed no YouTube frame. Embedded playback and internal media requests remain unverified.
- **R3** Before reload, the desktop resource list included `bg_music.mp3`, `sprite_audio.mp3`, `loading-logo.png`, plane frames 0–3, `bg-sun.svg` and `blur.svg`. The repeated desktop list after opening the dialogs included the same files plus `provaby-icon.svg`, `pf-schema.svg`, `step-icon.svg`, `fairness-icon.svg`, `right-red-arrow.svg`, `rules-01.png` through `rules-03.png`, `ticket-icon.svg`, `history.svg`, `client-icon.svg`, `server-icon.svg` and `copy-icon.svg`. These follow-up matches use basenames against the original game inventory. The root-path aliases remain unresolved.
- **R4** Reopening Free Bets, My Bet History, Game Rules, How To Play and Provably Fair Settings yielded no new non-avatar game SVG, PNG or MP3 request starting in the two-frame sample for each. The settings panel had visible client and server icon images. A cache hit or later fetch can evade this sample. Direct inspection found zero top-level game-frame audio/video elements and zero manifest links at the desktop checkpoint. The Inter font check returned true. These checks cannot distinguish an individual sound cue or prove that every font subset loaded.
