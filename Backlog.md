# Game
* show in Discord channel of Heartbeast
* **open chest**
  * replace closed chest with open chest
  * display items which are in the chest
  * add animation of items which jump out of the chest
* **add HUD (upper right corner)**
  * display picked up keys on 
  * inform player somehow which key he is missing to perform the action
    * opening the door (gold key)
    * opening treasure chest (copper key)
* **arrange items differently in world**
  * replace sword with copper key
  * the sword is in the chest
* **add game over to the game**
  * add restart of game
* **add different final enemy (boss) to each level**
  * put monster in first room of house
  * each boss guards an magic item with special power for the player
  * scale 1.5, damage 2, hit points 2+
* **add exp to the game to allow player to level up**
  * exp for killing enemies
  * exp for finding treasure/items
  * exp for solving quests
  * level up
    * increase hit points
    * increase size of hit box
* add sound to pick up a key
* add sound to open a door
* add furniture to house of fox
* add player two
* provide 7 levels, playable in any order, some levels need special powers


### Technical
* move player movement to separate class
* Use World and UI node
  * Node "Main" ([main.gd](http://main.gd/))
    * Node/Spatial "World" ([game_world.gd](http://game_world.gd/))
    * Control "GUI" ([gui.gd](http://gui.gd/))


# Learning
* learn Gut mocking ([Doubles](https://github.com/bitwes/Gut/wiki/Doubles), [Stubbing](https://github.com/bitwes/Gut/wiki/Stubbing))
* learn pixel art
  * [Learn to Create Pixel Art for your Games](https://heartbeast-gamedev-school.teachable.com/courses/enrolled/85113)
  * [Create Stunning Pixel Art Tilesets for Games](https://heartbeast-gamedev-school.teachable.com/courses/enrolled/363109)
* continue with [1-bit-Godot course](https://heartbeast-gamedev-school.teachable.com/courses/enrolled/640592)
  

