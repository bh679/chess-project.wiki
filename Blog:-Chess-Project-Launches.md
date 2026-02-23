[[Home]] · [[Development-Blog]] · Chess Project Launches

# Chess Project Launches: Board, AI, Timers, and Game History in 3 Days

[Chess](https://brennan.games/chess/) | [GitHub](https://github.com/bh679/chess-client)

## A Full Chess App From Initial Commit to Playable in a Weekend

The Chess project went from first commit to a fully playable chess app in three days (Feb 14-16). 74 commits, 5 merged PRs, and a working client-server architecture with AI opponents, time controls, game history, and a server-side database.

## Interactive Board With Drag-and-Drop and Click-to-Move

![Chess board with pieces](https://brennan.games/chess/images/chess-board.png)

The core board shipped with full move validation, drag-and-drop, click-to-move, and touch support. Check, checkmate, and stalemate detection. Pawn promotion with a modal dialog. The board renders responsively across desktop and mobile.

- [[Feature:-Chess-Board|Chess Board]] — interactive board with all input methods
- [[Feature:-Game-Rules-Engine|Game Rules Engine]] — complete move validation
- [[Feature:-Piece-Promotion|Piece Promotion]] — modal promotion dialog
- [[Feature:-Chess960|Chess960]] — Fischer Random Chess with randomized back rank

## Stockfish AI With Configurable ELO and Time-Aware Decisions

AI opponents via Stockfish WASM engine with configurable ELO per side. Time-aware move decisions adjust depth based on remaining clock time. Bullet game timeouts fixed with dynamic AI delay and auto-disable animations.

- [[Feature:-AI-Opponents|AI Opponents]] — Stockfish WASM with ELO configuration
- Capture animations with sprite effects
- Combat animations toggle for performance

## Time Controls, Game History, and Server-Side SQLite

![Game history browser](https://brennan.games/chess/images/game-history.png)

Preset and custom time controls with increment support. Game history browser with My Games / Public tabs. The database migrated from client-side to server-side SQLite REST API with local-first persistence and background server sync.

- [[Feature:-Time-Controls|Time Controls]] — presets and custom with increment
- [[Feature:-Game-Browser|Game Browser]] — browse and filter game history
- [[Feature:-Local-Storage|Local Storage]] — local-first with server sync
- Favicon added (white queen SVG)

## Coming Up: Analysis Tools and Multiplayer

The foundation is set. Next week brings board analysis with Stockfish, arrow overlays, an evaluation bar, live multiplayer via WebSocket, and a complete frontend redesign.

---
**Try the latest:** [brennan.games/chess](https://brennan.games/chess/)
Share this with chess enthusiasts and developers interested in building browser-based board games.
