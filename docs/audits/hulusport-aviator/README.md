# Aviator interface and asset audit

[State and asset guide](guide.md) · [Evidence index](evidence/README.md) · [State triggers](states.csv) · [Inventory](inventory.csv) · [Source observations](observations.csv) · [Baseline reconciliation](evidence/reconciliation.md)

The audit covers the game frame launched from [Hulusport Aviator](https://hulusport.com/play/crash-aviator-spribe-games/aviator). Chrome opened a live ETB session. The walkthrough used passive rounds and read-only panels. Hulusport exposed no demo during these checks. The earlier provider demo stopped at age confirmation.

**Four screen groups have 32 verified states or control transitions.** The board has five, results have thirteen including nine ranking combinations, preferences have seven, and help and account dialogs have seven. The fifth group, chat, has two recorded actions whose final panel states remain unverified. Three source checks are counted separately. Verification covers the observed response to an action, not the accuracy of results or settlement data. [Inspection records](evidence/README.md)

## Visual behavior

The paired Bet and Auto tabs and a single game canvas appeared at all three sizes. The results controls moved from the left of the canvas at 1308 × 997 to below it at 768 × 1024 and 375 × 667. The narrower frames had vertical overflow. The layout change falls between 768 and 1308 CSS pixels under these conditions. The game frame was 44 CSS pixels shorter than the page viewport in each sample. These measurements describe the test environment. [Layout readings](evidence/README.md#layouts)

The game declared Inter and the browser font check passed. Seven font subsets are available with their [license](assets/fonts.gstatic.com/s/inter/OFL.txt). Actual glyph fallback and per-subset rendering were not measured. Responsive coin and rain imagery came from image source sets. The 2× versions were selected in the baseline while 1× and 3× appeared in markup. [Font and image evidence](evidence/reconciliation.md) · [Font files](guide.md#f01)

## Flows

| Component | Start → action → result | Evidence |
|---|---|---|
| C01 Flight board | [Launch](guide.md#g01) → observe rounds → fly-away result. Expand multiplier history → [expanded state](guide.md#g12) with a close icon. Reload → [board returns](guide.md#g22). | [Layout](evidence/README.md#layouts) · [Icon change](evidence/reconciliation.md) |
| C02 Results | [All Bets](guide.md#g15) → [Top](guide.md#g04) → select X, Win or Rounds with Day, Month or Year → [nine filter combinations](guide.md#l01). [Previous](guide.md#g03) and [All Bets](guide.md#g15) remove the period controls. | [C1–C2](evidence/README.md#controls) |
| C03 Fairness | [Board](guide.md#g01) → Provably Fair Game → [information](guide.md#g02) → × → [board](guide.md#g01). | [C5](evidence/README.md#controls) |
| C04 Header menu | [Board](guide.md#g01) → menu icon → [open menu](guide.md#g05) → same icon or outside All Bets activation → [closed](guide.md#g15). Home was visible. Leaving the game via Home was not exercised. | [C3 and ordered items](evidence/README.md#controls) |
| C05 Preferences | [Menu](guide.md#g05) → Sound, Music or Animation switch → [Sound](guide.md#g10-sound), [Music](guide.md#g10-music) or [Animation](guide.md#g10-animation) changed → same switch → [Sound](guide.md#g11-sound), [Music](guide.md#g11-music) or [Animation](guide.md#g11-animation) restored. | [C7](evidence/README.md#controls) |
| C06 Account panels | [Menu](guide.md#g05) → [Free Bets](guide.md#g20) or [My Bet History](guide.md#g21) → × → [board](guide.md#g01). The open and close checks retained no account details. | [C4 and C8](evidence/README.md#controls) |
| C07 Help | [Menu](guide.md#g05) → [Limits](guide.md#g08), [How To Play](guide.md#g06), [Rules](guide.md#g07) or [Fairness Settings](guide.md#g09) → × → [board](guide.md#g01). Rules retained its close control after Escape. Tab moved focus to a button. | [C4–C6](evidence/README.md#controls) |
| C08 Phone | [Phone board](guide.md#g13) → [tutorial](guide.md#g14) → × → [board](guide.md#g13). [Chat activation](guide.md#g17) → [repeat](guide.md#g18) had identical resource snapshots. The final panel state is unverified. | [Phone inspection](evidence/README.md#controls) · [Chat comparison](evidence/reconciliation.md) |

## Motion and audio

- **M01** The passive round view presented a multiplier and fly-away result. Requests included a [loading logo](guide.md#a138), four plane frames from [0](guide.md#a147) to [3](guide.md#a150), and canvas backgrounds. The animation switch changed its visible control state. Frame order, timing, interpolation, canvas draw order, interruption and reduced-motion behavior remain unverified. [Layout](evidence/README.md#layouts) · [R3](evidence/README.md#requests)
- **M02** The tutorial and rules each added a nested frame referencing the [same video](guide.md#a175). Its playback, internal assets and timing are unverified. [R2](evidence/README.md#requests)
- **AU01–02** Chrome indicated active audio. Both [background music](guide.md#a162) and the [audio sprite](guide.md#a163) were requested as MP3s. Separate Music and Sound switches changed and reverted. The baseline recorded no additional audio file on toggle. Cue timing, exact audible muting, looping, overlap, duration and reload persistence remain unverified. [C7](evidence/README.md#controls) · [R3–R4](evidence/README.md#requests) · [Baseline](evidence/reconciliation.md)

## Verification and gaps

The [baseline check](evidence/reconciliation.md) reconciled 171 references. The follow-up added [three avatar paths](guide.md#a172) and [one embed](guide.md#a175). The [history](guide.md#a126) and [ticket](guide.md#a164) icons now have cumulative runtime filename evidence. The precise request trigger for each remains unknown. The [inventory](inventory.csv) has 175 entries and [2,536 mappings](observations.csv). Seven files were collected, 138 references await permission review, 29 are bundle-only references awaiting review and one is the font stylesheet. No new binary was authorized. All seven file sizes and SHA-256 hashes were checked. Each source has a status and each mapping resolves to a state.

**Evidence limits.** No permission to reproduce the game interface or audiovisual content was established. The audit therefore uses summary inspection records, with zero screenshots or videos. Pixel specifications, sampled colors, exact keyframes, clips and timestamps are unavailable. [Evidence policy and inspection context](evidence/README.md)

No real-money actions were performed. Wager validation, auto-bet execution, cash-out, settlement, rewards, error recovery, posting, notifications and result-specific effects remain unverified. No game-level theme or language control appeared in the inspected menu. Physical touch, hover and pressed feedback, disabled variants, complete focus traversal, Back dismissal, scroll locking and preference persistence were not verified. The audit excludes the surrounding site.
