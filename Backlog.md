# User Feedback
* Display HealthBar only at GiantBat (UF)
* Bug: HealthBar overlays NameLabel of GiantBat (UF)
* Add more items to collect (UF)


# Game
* Find better solution for area.get_damage
* Bug: KeyUI is not totally visible to the right
* Play sound to open a door
* Play sound when door or chest missing a key
* Play sound when item (weapon, armour, ...) is picked up
* Use Scene inheritance for items
* Create separate scene for key_label and key_texture and use it in KeyUI scene
* Display opened doors different from closed doors
* Add blue bat which moves faster then red bat
* Reduce height of HealthBar
* Reduce Knockback of GiantBat
* Display weapon and armour in HUD
* Replace PlayerHurtSound and KeyPickedSound scene with one scene which can play different sounds (maybe using the Global Signal Bus pattern)
* Treasure chest should hold array of content which is distributed around the chest when opened
* Add Nodes for houses and add everything below them (backgrounds, bats, door, key, armor)
* add game over to the game
* add level completed GUI (display number of killed bats, display number of collected items)
* add restart of game
* create new HP system. Bat 5 HP. Knife: 1-4 damage, Sword: 1-6 damage, Longword: 1-8 damage, Strenght +1 => damage +1, Armor: 1 => damage -1, Red Potion is healing potion, blue potion is strength +1, One hard stands for 10 hp
* add exp to the game to allow player to level up (exp for killing enemies, exp for finding treasure/items, exp for solving quests)
* add level up (increase hit points, increase size of hit box)
* provide 7 levels, playable in any order, some levels need special powers
* move player movement to separate class
* Migrate to Godot 4
* Android: Try to connect bluetooth keyboard with tablet and try to play the game with it
* Try GitHub copilot with Godot

# Learning
* Learn Gut mocking ([Doubles](https://github.com/bitwes/Gut/wiki/Doubles), [Stubbing](https://github.com/bitwes/Gut/wiki/Stubbing))
* Watch videos of [GUT: Butch Teaches Typing](https://www.youtube.com/@butchteachestyping6796)
  * [Gut: Mocking Input and Double Jumping](https://www.youtube.com/watch?v=cRKppa9R7ZQ)
* [Things about Godot you should know](https://www.youtube.com/watch?v=UqnwfxaMxBU&list=PLIPN1rqO-3eHRuQI_zNbHMGB7Tj8UvM7p)
* Read GDScript Basics
* Review Godot code examples  
* learn pixel art
  * [Learn to Create Pixel Art for your Games](https://heartbeast-gamedev-school.teachable.com/courses/enrolled/85113)
  * [Create Stunning Pixel Art Tilesets for Games](https://heartbeast-gamedev-school.teachable.com/courses/enrolled/363109)
* continue with [1-bit-Godot course](https://heartbeast-gamedev-school.teachable.com/courses/enrolled/640592)

