# Requirements
## Business
* Add exp to the game to allow player to level up (exp for killing enemies)
* Add level up (increase hit points, increase strength)



## Technical
* [DONE] Implement tests for Main._handle_visited_node



# To-Dos
* export project to create release artifact
* use TDD for XP system
* Implement PlayerEvents with signal enemie_killed to send experience points to PlayerStats
* XP table

| Level | XP   | Bonus                   |
|------:|-----:|:------------------------|
| 1     |    0 |                         |
| 2     |  100 | +5 health               |
| 3     |  300 | +5 health, +1 strength  |
| 4     |  600 | +5 health               |
| 5     | 1000 | +5 health, +1 strength  |


* set XP for enemies

| Enemie       | XP  |
|:-------------|----:|
| Blue Bat     |  10 |
| Purple Bat   |  20 |
| Giant Bat    |  50 |
| Dragon brown | 100 |
| Dragono blue | 100 |

* display XP
* implement level up
* player starts with 10 hit points



# Know-How



# Ideas
* LevelStats should use Global Signal Channel (LevelEvents) to reduce coupling
* Add more attributes to stats (dexterity, wisdom, ...)
* Animate level up
* Display progress bar for XP
* Add exp for finding treasure/items, exp for solving quests
* Add level up increase size of hit box

