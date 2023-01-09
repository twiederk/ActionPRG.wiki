# User Feedback
* Add more items to collect (UF)
* Add names to bats (see [Making a Health Bar in 5 Minutes](https://www.youtube.com/watch?v=Ih5YKdUiK2E) and [Using Our Knowledge to Make Character Health](https://www.youtube.com/watch?v=ixz32TyZI64)) (UF)


# Game
* Clear entanglement between PlayerStats and Stats. Have bats everything of PlayerStats, for example keys
* inform player somehow which key he is missing to perform the action (play animation when key is missing (rotating key))
  * opening the door (gold key)
  * opening treasure chest (copper key)
* Play sound when item (weapon, armour, ...) Is picked up
* Display weapon and armour in HUD
* Replace PlayerHurtSound and KeyPickedSound scene with one scene which can play different sounds (maybe using the Global Signal Bus pattern)
* Treasure chest should hold array of content which is distributed around the chest when opened
* Add Nodes for houses and add everything below them (backgrounds, bats, door, key, armor)
* add game over to the game
* add level completed GUI (display number of killed bats, display number of collected items)
* add restart of game
* add exp to the game to allow player to level up (exp for killing enemies, exp for finding treasure/items, exp for solving quests)
* add level up (increase hit points, increase size of hit box)
* add sound to open a door
* provide 7 levels, playable in any order, some levels need special powers
* move player movement to separate class


# Learning
* Learn Gut mocking ([Doubles](https://github.com/bitwes/Gut/wiki/Doubles), [Stubbing](https://github.com/bitwes/Gut/wiki/Stubbing))
* Watch videos of [GUT: Butch Teaches Typing](https://www.youtube.com/@butchteachestyping6796)
  * [Gut: Mocking Input and Double Jumping](https://www.youtube.com/watch?v=cRKppa9R7ZQ)
* [Things about Godot you should know](https://www.youtube.com/watch?v=UqnwfxaMxBU&list=PLIPN1rqO-3eHRuQI_zNbHMGB7Tj8UvM7p)
* Read about Tweens
* Read GDScript Basics
* Review Godot code examples  
* learn pixel art
  * [Learn to Create Pixel Art for your Games](https://heartbeast-gamedev-school.teachable.com/courses/enrolled/85113)
  * [Create Stunning Pixel Art Tilesets for Games](https://heartbeast-gamedev-school.teachable.com/courses/enrolled/363109)
* continue with [1-bit-Godot course](https://heartbeast-gamedev-school.teachable.com/courses/enrolled/640592)

