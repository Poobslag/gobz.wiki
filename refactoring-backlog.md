# Refactoring backlog
* TestDungeonDirector and TestDungeonGenerator should use seeded RNG.
* Find a better option for global seeded/predictable RNG (autoload singleton, dependency injection, etc)
* Refactor BattleWatchPanel.play_next() -- it's becoming a real blob
* Two places had the same 'morale threshold logic' which meant we had to fix the same bug twice