# User Feedback
* Add more items to collect (UF)
* Continue level at path (UF)
* Add treasure chest protected by two giant bats (UF)
* Add treasure chest containin blue diamont (UF)


# Game Design
* add start screen
* add game over to the game
* add level completed GUI (display number of killed bats, display number of collected items)
* add restart of game
* create new HP system. Bat 5 HP. Knife: 1-4 damage, Sword: 1-6 damage, Longword: 1-8 damage, one heart stands for 10 hp
* add exp to the game to allow player to level up (exp for killing enemies, exp for finding treasure/items, exp for solving quests)
* add level up (increase hit points, increase size of hit box)
* Add background music
* Add duration to strength potion so it is limited in time
* Add fog of war


# Level Design
* Display opened doors different from closed doors
* provide 7 levels, playable in any order, some levels need special powers
* create a castle the player must enter
* add a river with bridge
* doors/chests could require more than one key
* doors in buildings could be closed by other keys
* chest could contain traps
* Add secret doors (textures that look like colliding textures, but could be passed)



# Technical
* Create script to export project to create release artifact
* Create icon for release artifact (see [Changing application icon for Windows](https://docs.godotengine.org/en/stable/tutorials/export/changing_application_icon_for_windows.html))
* Add own icon to release artifact
* Is the class GiantBat required?
* SwordHitBox should not contain knockback_vector and get_damage. Also replace knockback_factor with some kind of weight from EnemieResource when knockback_vector is refactored.
* Find better solution for Item._ready: var player = get_node("/root/Main/World/YSort/Player")
* PlayerStats should not be an Autoload, because it is hard to test and can't be set as a type. PlayerStats is a domain Object and easy to test
* Replace TextureRect in KeyUI with Sprite to reuse Item.png and delete key textures
* Create separate scene for key_label and key_texture and use it in KeyUI scene
* Treasure chest should hold array of content which is distributed around the chest when opened
* Add Nodes for houses and add everything below them (backgrounds, bats, door, key, armor)
* Rename KeyEvents to UIEvents
* move player movement to separate class
* Android: Try to connect bluetooth keyboard with tablet and try to play the game with it
* Try GitHub copilot with Godot
* Decrease file size of HealingWellHeal.ogg
* Migrate to Godot 4



# Learning
* Learn Gut mocking ([Doubles](https://github.com/bitwes/Gut/wiki/Doubles), [Stubbing](https://github.com/bitwes/Gut/wiki/Stubbing))
* Watch videos of [GUT: Butch Teaches Typing](https://www.youtube.com/@butchteachestyping6796)
  * [Gut: Mocking Input and Double Jumping](https://www.youtube.com/watch?v=cRKppa9R7ZQ)
  * [VSCode GUT Extension](https://www.youtube.com/watch?v=pqcA8A52CMs)
* [Things about Godot you should know](https://www.youtube.com/watch?v=UqnwfxaMxBU&list=PLIPN1rqO-3eHRuQI_zNbHMGB7Tj8UvM7p)
  * Ruler
  * var2str, str2var
  * is_instance_valid
  * Vector.LEFT, Vector.RIGHT, Vector.UP, Vector.DOWN, Vector.ZERO
* Read GDScript Basics
* Review Godot code examples  
* learn pixel art
  * [Learn to Create Pixel Art for your Games](https://heartbeast-gamedev-school.teachable.com/courses/enrolled/85113)
  * [Create Stunning Pixel Art Tilesets for Games](https://heartbeast-gamedev-school.teachable.com/courses/enrolled/363109)
* continue with [1-bit-Godot course](https://heartbeast-gamedev-school.teachable.com/courses/enrolled/640592)

