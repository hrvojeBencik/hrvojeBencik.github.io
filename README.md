# hrvojebencik.github.io

Source of [hrvojebencik.github.io](https://hrvojebencik.github.io/): landing pages, privacy policies and
support pages for my mobile games, plus the files the games and ad networks read at runtime.
Static HTML and CSS, no build step, served by GitHub Pages.

## Games

| Game | Page | Source |
|---|---|---|
| Prism Loop: one-tap colour sort puzzle | [/prism-loop/](https://hrvojebencik.github.io/prism-loop/) | [prism-loop](https://github.com/hrvojeBencik/prism-loop) (Godot 4) |
| Mine Crawler: infinite minesweeper roguelike | [/mine-crawler/](https://hrvojebencik.github.io/mine-crawler/) | [mine_crawler](https://github.com/hrvojeBencik/mine_crawler) (Flutter) |
| Echo Path: sonar maze | [/echo-path/](https://hrvojebencik.github.io/echo-path/) | |
| Orbit Drift: gravity sling | [/orbit-drift/](https://hrvojebencik.github.io/orbit-drift/) | |

Game folders hold the landing page and, where the game needs them here, `privacy/` (linked from the game
and both stores) and `support/` (the App Store support URL). Mine Crawler's legal pages live in
[mine-crawler-legal](https://github.com/hrvojeBencik/mine-crawler-legal).

## Files read at runtime

- **`/games.json`**: the cross-promotion feed. Every game fetches it at launch and shows the list under
  Settings › More games and on the win screen, so a new game appears in the older ones without an app update.
  Add an entry (`id`, `name`, `tagline`, `icon`, `ios`, `android`) once a game is live. Store links must
  point at apps.apple.com or play.google.com, and icons at this site (256 px PNG).
- **`/app-ads.txt`**: AdMob seller verification. It must stay at the domain root.
