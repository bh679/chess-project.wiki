[[Home]] · [[Development-Blog]] · From Zero to Live Multiplayer in a Week

# From Zero to Live Multiplayer in a Week

[Chess](https://brennan.games/chess/) | [GitHub](https://github.com/bh679/chess-client)

## 20+ PRs Merged in the Opening Week

The first week of the Chess project delivered live WebSocket multiplayer, full game analysis, a complete frontend redesign, and an automated dev pipeline. 20+ pull requests landed across chess-client and chess-api.

## Live Multiplayer With WebSocket Rooms and Matchmaking

The chess-api got a full WebSocket server handling real-time game rooms, FIFO quick-match queues per time control, and support for an "any" time control that matches players regardless of preference. The client wired it all together with a quick follow-up fix for missing timers.

- [Online Multiplayer](/bh679/chess-project/wiki/Feature:-Online-Multiplayer) — real-time game rooms via WebSocket
- [Matchmaking](/bh679/chess-project/wiki/Feature:-Matchmaking) — FIFO queues per time control
- Apache proxy fix for `/ws` path binding

## Full Game Analysis With Stockfish and Arrow Overlays

![Board analysis with arrow overlays](https://brennan.games/chess/images/analysis-arrows.png)

Post-game analysis runs Stockfish to classify moves by centipawn loss. Arrow overlays show engine best moves during replay, and the evaluation bar displays live scores.

- [Board Analysis](/bh679/chess-project/wiki/Feature:-Board-Analysis) — centipawn loss classification
- [Arrow Overlay](/bh679/chess-project/wiki/Feature:-Arrow-Overlay) — SVG arrows for engine best moves
- [Eval Bar](/bh679/chess-project/wiki/Feature:-Eval-Bar) — centipawn and mate scores
- [Live Move Review](/bh679/chess-project/wiki/Feature:-Live-Move-Review) — real-time analysis during play

## Frontend Redesign With Settings Bottom Sheet and Piece Art

A new layout replaced the old UI: settings bottom sheet, unified board area, multiple piece art styles, and a post-game summary screen showing accuracy stats and move classifications.

- [Settings Bottom Sheet](/bh679/chess-project/wiki/Feature:-Settings-Bottom-Sheet) — redesigned settings UI
- [Post-Game Summary](/bh679/chess-project/wiki/Feature:-Post-Game-Summary) — accuracy stats and move classifications
- [New Game Menu](/bh679/chess-project/wiki/Feature:-New-Game-Menu) — wizard flow with "Friendly" button

## Premoves, URL Routing, and Selectable Engines

![Premove queue in action](https://brennan.games/chess/images/premoves.png)

- [Premoves](/bh679/chess-project/wiki/Feature:-Premoves) — queue moves during opponent's turn
- [URL Routing](/bh679/chess-project/wiki/Feature:-URL-Routing) — path-based navigation with `.htaccess` SPA catch-all
- [Engine Selection](/bh679/chess-project/wiki/Feature:-Engine-Selection) — click-on-name dropdown to switch Stockfish variants

## Automated Dev Pipeline: Blogging Agent and Auto-Deploy

A [Blogging Agent](/bh679/chess-project/wiki/Feature:-Blogging-Agent) posts weekly updates, an auto-deploy endpoint lets agents push to production with a single curl, and CI enforces version bumps on every PR.

## 25 of 41 Board Items Done — User Accounts Up Next

The project board sits at 25 done out of 41 items. User Account System is at "Ready for Testing" with the highest score of any incomplete feature. The Roadmap Agent and Dev Agent are actively being built.

---
**Try the latest:** [brennan.games/chess](https://brennan.games/chess/)
Share this with chess developers and anyone building real-time multiplayer web apps.
