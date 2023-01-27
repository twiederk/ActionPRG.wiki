_!!!Add new feature at the top of lists!!!_


# User Feedback
* Allow to enter lorry and drive around (UF)
* Add more items to collect (UF)
* Add overview map (UF)


# Game Design
* Add world map to game where the player can travel between cities, villages, islands other continents, ets (like Britiannia)
* Add load and save game
* Inflicted Damage should influnce knockback of bats
* Support critical hit => show red hit animation
* Support different damage types. Fire does more damage against mummies. Bat killer sword could kill bats with one hit.
* Boss monster should drop treasure
* Add quests like: Bring me an item from the cave.
* Add level completed GUI (display number of killed bats, display number of collected items)
* Add exp to the game to allow player to level up (exp for killing enemies, exp for finding treasure/items, exp for solving quests)
* Add level up (increase hit points, increase size of hit box)
* Add duration to strength potion so it is limited in time
* Add fog of war
* Add lighting to tilemap


# Level Design
* Add secret room to church. The room is visible to the player in the village, but it can only be reached through a underground passage through cave or dungeon.
* Add more and better armor to levels
* Remove the healing well from the village, place a few healing flowers instead.
* Player should pick up crystals in cave (UF)
* Improve texture of christmas tree, door, healing well
* Add brown dragon to game
* Trap: When player triggers the trap an arrow is shot
* Add more mine tunnels to cave
* Add stairs in church to go down to crypt below church (3rd level)
* Display opened doors different from closed doors
* create a castle the player must enter
* add a river with bridge
* doors/chests could require more than one key
* doors in buildings could be closed by other keys
* chest could contain traps
* Add secret doors (textures that look like colliding textures, but could be passed)


# Technical
* Improve pickup sound for red flower
* Improve position of health bar and name label of enemie
* Add treasure chest to ItemSheet.png
* How to add outline with Aesprite (ask ChatGPT)
* Change type of ItemResource.pickup_sfx from String to Resource
* Bug: Play doesn't start after restart from pause menu
* Ask Frank, Mischa, Markus, Enrico for Feedback
* Use village tileset for all tilemaps of village
* Create script to export project to create release artifact
* Replace TextureRect in KeyUI with Sprite to reuse Item.png and delete key textures
* Create separate scene for key_label and key_texture and use it in KeyUI scene
* Add Nodes for houses and add everything below them (backgrounds, bats, door, key, armor)
* Rename KeyEvents to UIEvents
* Move player movement to separate class
* Android: Try to connect bluetooth keyboard with tablet and try to play the game with it
* Try GitHub copilot with Godot
* Decrease file size of HealingWellHeal.ogg
* Migrate to Godot 4
* Godot and Intellij: Search for `godot intelliJ`
* Create a list of Godot tips videos and name the tips in contained in the video
* Replace GrassBackground with Tilemap using an Autotile with different priorities for more variaties
* Do we still need Camera and RemoteTransform2D solution?
* continue with [1-bit-Godot course](https://heartbeast-gamedev-school.teachable.com/courses/enrolled/640592)


# Learning
* [Learn to Create Pixel Art for your Games](https://heartbeast-gamedev-school.teachable.com/courses/enrolled/85113)
  * Exercise draw tree
  * Exercise create palette
* [Create Stunning Pixel Art Tilesets for Games](https://heartbeast-gamedev-school.teachable.com/courses/enrolled/363109)
* [Things about Godot you should know](https://www.youtube.com/watch?v=UqnwfxaMxBU&list=PLIPN1rqO-3eHRuQI_zNbHMGB7Tj8UvM7p)
  * Ruler
  * var2str, str2var
  * is_instance_valid
  * Vector.LEFT, Vector.RIGHT, Vector.UP, Vector.DOWN, Vector.ZERO
  * Search: `godot csv reader/parser`
  * [How to Read CSV Files in Godot Engine - Godot Read CSV Files](https://www.youtube.com/watch?v=iBP6qiRhQT0)

