# Hulusport Aviator asset audit

This audit covers assets inside the Aviator game iframe launched from the [Hulusport Aviator page](https://hulusport.com/play/crash-aviator-spribe-games/aviator) in Chrome. The iframe served game resources from `games.phoenixbet.io`. The directory contains seven original Inter WOFF2 files and their [SIL Open Font License](assets/fonts.gstatic.com/s/inter/OFL.txt).

## Inventory

- [inventory.csv](inventory.csv) lists 171 source references, their types, collection status, and any saved paths and SHA-256 hashes.
- [observations.csv](observations.csv) records 2,508 source-to-state mappings. [states.csv](states.csv) records the trigger for each state or source check.
- [assets](assets/) preserves the original host, path, and filenames for all seven Inter subsets. The game loaded Inter, and its Google Fonts stylesheet declared these subsets. The browser observations confirmed Inter faces loaded, and the stylesheet supplied the full set of variant URLs. [Upstream Inter license](https://github.com/google/fonts/blob/main/ofl/inter/OFL.txt)

| Status | References | Meaning |
| --- | ---: | --- |
| Collected | 7 | Inter font binaries with confirmed redistribution terms |
| Permission review | 132 | Game artwork, media, inline artwork, or supporting code observed in the browser |
| Reference only, permission review | 31 | Literal game-bundle references with no observed runtime request or markup use |
| Reference | 1 | Google Fonts stylesheet that declared the Inter font files |

## Coverage

- Desktop game launch, passive rounds and fly-away results, All Bets, Previous, Top, expanded multiplier history, and the game settings menu.
- Provably Fair Game information, Provably Fair Settings, How To Play, Game Rules, and Game Limits. The audit left the client seed untouched.
- Sound, music, and animation controls were exercised and restored. The game requested `bg_music.mp3` and `sprite_audio.mp3`. The capture does not establish which individual cues the sprite played.
- The iPhone SE preset measured 375 by 667 CSS pixels at the page and 375 by 623 inside the game iframe. The repeat included the live game, tutorial, and chat toggle. The mobile capture added state mappings for resources already identified on desktop or in the bundles.
- The game requests included `loading-logo.png`, four plane SVG frames, and canvas backgrounds. The rules dialog exposed three rule illustrations. Bundle inspection added references for chat coin and rain icon density variants, among other files.

Chrome's Network panel kept its log through navigation during the walkthrough. Resource Timing, live markup, computed CSS, and static references in the game JS and CSS supplied the inventory. The second desktop pass and the mobile pass repeated the principal screens. A network entry may persist in later state snapshots, and an entry records the request rather than a confirmed response for every file. URL aliases are preserved as separate references. Inline SVGs have geometry fingerprints for identification without storing the artwork or assuming byte identity. The inventory excludes account data, chat content, launch credentials, and resources outside the game.

## Coverage limits

Hulusport's signed-out Aviator page led to sign-in. The Hulusport game launched with ETB betting controls, and no demo control was found there. The [official Spribe demo](https://spribe.co/games/aviator) prompted for age confirmation. No stakes were placed. Bet submission, cash-out, settlement, rewards, and wager-triggered audio or animations remain unverified.

The audit did not inspect account-specific bet history, post to chat, claim free bets, or force a connection error. No in-game language or visual-theme selector surfaced in the inspected menu. Static references such as `chat/img/coin-icon@3x.png` and `chat/img/rain-icon@3x.png` do not establish which interaction would load them. Game-provider artwork, audio, and supporting bundles remain pending permission review.
