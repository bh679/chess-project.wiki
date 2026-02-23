[[Home]] · [[Development-Blog]] · User Accounts Are Live

# User Accounts Are Live: Glicko-2, Friends, and Game History

[Chess](https://brennan.games/chess/) | [GitHub](https://github.com/bh679/chess-client)

## JWT Auth, Glicko-2 Ratings, and a Friends System — Shipped in One Day

One day after the opening-week mega-update, the project shipped its most-requested feature: user accounts. It landed across both repos simultaneously.

## Glicko-2 Rating Engine With Time Control Classification

![User profile with Glicko-2 ratings](https://brennan.games/chess/images/user-profile.png)

A full Glicko-2 implementation per the official paper, including rating deviation, volatility, and the Illinois convergence algorithm. Time controls are classified into bullet/blitz/rapid/classical using the FIDE formula. Provisional ratings apply for the first 15 games, with a 100 rating floor.

- [[Feature:-User-Accounts|User Accounts]] — JWT auth with bcrypt password hashing
- [[Feature:-Ratings|Ratings]] — Glicko-2 engine with time control classification
- New database tables: `users`, `ratings`, `rating_history`, `friendships`, `user_settings`

## Friends System and Game History on Your Profile

Send, accept, and manage friend requests. Your profile page shows your games, ratings, and stats. Previously unlinked anonymous games can be retroactively claimed to your account.

- [[Feature:-Friends|Friends]] — bilateral friendship management
- [[Feature:-Game-History|Game History]] — `/my-games` and batch claim endpoints
- Games are linked to users at creation time via `optionalAuth`

## Auto-Deploy and Blog Pipeline Tuning

![Auto-deploy flow](https://brennan.games/chess/images/auto-deploy.png)

The auto-deploy system was finalised — agents trigger production deployments automatically after pushing to main. The [[Feature:-Blogging-Agent|Blogging Agent]] workflow got Claude Code v2.1.18 pinning, OAuth token fixes, and `max-turns` bumped to 25.

## User Accounts Done — Roadmap Agent Holds Top Score

The User Account System is resolved off the board. 25 of 40 items done. The Roadmap Agent (score 51) and Dev Agent (score 36) remain the active development items. Password Reset Email appeared as a new idea.

---
**Try the latest:** [brennan.games/chess](https://brennan.games/chess/)
Share this with online chess players and anyone building rating systems for competitive games.
