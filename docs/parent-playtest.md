# Parent playable access — required behavior

The parent must be able to enter the **same playable client** as Trent, not a screenshot or imitation.

## Modes
- **Parent sandbox:** isolated test profile, tasks, coins, avatar, furniture, cats, and progress. Never modifies Trent's records.
- **Parent observe:** read Trent's actual state, with clear indication that this is live data. No silent modifications.
- **Student:** own progress, tasks and house.

## Acceptance tests
1. Parent signs in and selects Enter game → Sandbox.
2. Parent can move avatar by keyboard and touch.
3. Parent sees both cats and their hunger/litter visual states.
4. Parent completes feeding, litter, laundry; visual state and saved progress update.
5. Parent reloads and sandbox changes persist.
6. Parent can reset only sandbox progress.
7. Parent can enter Observe and verify Trent's real progress without overwriting it.
8. Student cannot access parent dashboard or sandbox.
9. No credentials or private records are committed to the public repository.

## Current status
The initial index.html is a standalone, unsaved 2D prototype. Authentication, parent modes, 3D art, and live database sync remain unimplemented. Do not represent the current prototype as the accepted game.
