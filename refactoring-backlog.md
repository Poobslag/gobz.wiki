# Refactoring backlog
* TestDungeonDirector and TestDungeonGenerator should use seeded RNG.
* Find a better option for global seeded/predictable RNG (autoload singleton, dependency injection, etc)
* Refactor BattleWatchPanel.play_next() -- it's becoming a real blob
* Two places had the same 'morale threshold logic' which meant we had to fix the same bug twice
* If the "heal penalty" from get_heal_stats() is not used, we can simplify the design as it doesn't need a dictionary.
* HomeBaseRecruitRow generates a bunch of recruits just to throw them away
* Split out some folders for stuff like "home base party screen" or "dungeon data" or whatever. Anywhere where stuff seems too flat.
* PlayerData has fields which refer to the PlayerData autoload singleton -- but we rely on non-singleton versions of PlayerData in some places. We should resolve this dissonance somehow (or I guess, acknowledge it)
* There is a race condition with threaded saves in PlayerSave, which we may be able to work around -- for example, by converting the PlayerData a little piece at a time or something like that to avoid dropped frames?
* Let's benchmark some of our floating point code with and without 'Big' to see if we should consider a different design. We could experiment with fewer Big initializations in ArmySummary.from_gobs().