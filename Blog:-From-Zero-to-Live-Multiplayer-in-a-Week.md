[[Home]] · [[Development-Blog]] · From Zero to Live Multiplayer in a Week

# From Zero to Live Multiplayer in a Week

[Chess](https://brennan.games/chess/) | [GitHub](https://github.com/bh679/chess-client)

## 20+ PRs Merged in the Opening Week

The first week of the Chess project delivered live WebSocket multiplayer, full game analysis, a complete frontend redesign, and an automated dev pipeline. 20+ pull requests landed across chess-client and chess-api.

## Live Multiplayer With WebSocket Rooms and Matchmaking

The chess-api got a full WebSocket server handling real-time game rooms, FIFO quick-match queues per time control, and support for an "any" time control that matches players regardless of preference. The client wired it all together with a quick follow-up fix for missing timers.

- [[Feature:-Online-Multiplayer|Online Multiplayer]] — real-time game rooms via WebSocket
- [[Feature:-Matchmaking|Matchmaking]] — FIFO queues per time control
- Apache proxy fix for `/ws` path binding

## Full Game Analysis With Stockfish and Arrow Overlays

![Board analysis with arrow overlays](https://brennan.games/chess/images/analysis-arrows.png)

Post-game analysis runs Stockfish to classify moves by centipawn loss. Arrow overlays show engine best moves during replay, and the evaluation bar displays live scores.

- [[Feature:-Board-Analysis|Board Analysis]] — centipawn loss classification
- [[Feature:-Arrow-Overlay|Arrow Overlay]] — SVG arrows for engine best moves
- [[Feature:-Eval-Bar|Eval Bar]] — centipawn and mate scores
- [[Feature:-Live-Move-Review|Live Move Review]] — real-time analysis during play

## Frontend Redesign With Settings Bottom Sheet and Piece Art

A new layout replaced the old UI: settings bottom sheet, unified board area, multiple piece art styles, and a post-game summary screen showing accuracy stats and move classifications.

- [[Feature:-Settings-Bottom-Sheet|Settings Bottom Sheet]] — redesigned settings UI
- [[Feature:-Post-Game-Summary|Post Game Summary]] — accuracy stats and move classifications
- [[Feature:-New-Game-Menu|New Game Menu]] — wizard flow with "Friendly" button

## Premoves, URL Routing, and Selectable Engines

![Premove queue in action](https://brennan.games/chess/images/premoves.png)

- [[Feature:-Premoves|Premoves]] — queue moves during opponent's turn
- [[Feature:-URL-Routing|URL Routing]] — path-based navigation with `.htaccess` SPA catch-all
- [[Feature:-Engine-Selection|Engine Selection]] — click-on-name dropdown to switch Stockfish variants

## Automated Dev Pipeline: Blogging Agent and Auto-Deploy

A [[Feature:-Blogging-Agent|Blogging Agent]] posts weekly updates, an auto-deploy endpoint lets agents push to production with a single curl, and CI enforces version bumps on every PR.

## 25 of 41 Board Items Done — User Accounts Up Next

The project board sits at 25 done out of 41 items. User Account System is at "Ready for Testing" with the highest score of any incomplete feature. The Roadmap Agent and Dev Agent are actively being built.

---
**Try the latest:** [brennan.games/chess](https://brennan.games/chess/)
Share this with chess developers and anyone building real-time multiplayer web apps.
