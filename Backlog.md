* The portal is to small and hard to collide with (UF)
* Fix layout of HealthUI (UF)
* Already visited levels should remove already killed enemies and collected items
* check randomize

_!!!Add new feature at the top of lists!!!_

# User Feedback
* Allow to enter lorry and drive around (UF)
* Add more items to collect (UF)
* Add overview map (UF)


# Game Design
* Support critical hit => show red hit animation
* Support different damage types. Fire does more damage against mummies. Bat killer sword could kill bats with one hit.
* Add quests like: Bring me an item from the cave.
* Add level completed GUI (display number of killed bats, display number of collected items)
* Add exp to the game to allow player to level up (exp for killing enemies, exp for finding treasure/items, exp for solving quests)
* Add level up (increase hit points, increase size of hit box)
* Add background music
* Add duration to strength potion so it is limited in time
* Add fog of war
* Add pause game
* Add lighting to tilemap
* Add pick up sound for gems
* Already cleared levels should have no enemies and items anymore
* Inflicted Damage should influnce knockback of bats


# Level Design
* Add graphics created by kids to game (christmas tree, bat with crown, flower)
* Add more mine tunnels to cave
* Replace portal with cave entry to cave level
* Add stairs in church to go down to crypt below church (3rd level)
* Display opened doors different from closed doors
* provide 7 levels, playable in any order, some levels need special powers
* create a castle the player must enter
* add a river with bridge
* doors/chests could require more than one key
* doors in buildings could be closed by other keys
* chest could contain traps
* Add secret doors (textures that look like colliding textures, but could be passed)


# Technical
* Is static Die.roll() a good solution?
* Create script to export project to create release artifact
* Replace TextureRect in KeyUI with Sprite to reuse Item.png and delete key textures
* Create separate scene for key_label and key_texture and use it in KeyUI scene
* Add Nodes for houses and add everything below them (backgrounds, bats, door, key, armor)
* Rename KeyEvents to UIEvents
* move player movement to separate class
* Android: Try to connect bluetooth keyboard with tablet and try to play the game with it
* Try GitHub copilot with Godot
* Decrease file size of HealingWellHeal.ogg
* Migrate to Godot 4
* Godot and Intellij: Search for `godot intelliJ`
* Create a list of Godot tips videos and name the tips in contained in the video
* Rename project to Fuchsspiel
* Is it possible to save SpriteFrame Resource as separte file?
* Create one TileSet Resource for all Autotiles of Village
* Fill walls of HouseTileSet with FloorTileSet
* Replace GrassBackground with Tilemap using an Autotile with different priorities for more variaties



# Learning
* [Things about Godot you should know](https://www.youtube.com/watch?v=UqnwfxaMxBU&list=PLIPN1rqO-3eHRuQI_zNbHMGB7Tj8UvM7p)
  * Ruler
  * var2str, str2var
  * is_instance_valid
  * Vector.LEFT, Vector.RIGHT, Vector.UP, Vector.DOWN, Vector.ZERO
  * Search: `godot csv reader/parser`
  * [How to Read CSV Files in Godot Engine - Godot Read CSV Files](https://www.youtube.com/watch?v=iBP6qiRhQT0)
* Read [GDScript Basics](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_basics.html)
* Review Godot code examples  
* learn pixel art
  * [Learn to Create Pixel Art for your Games](https://heartbeast-gamedev-school.teachable.com/courses/enrolled/85113)
  * [Create Stunning Pixel Art Tilesets for Games](https://heartbeast-gamedev-school.teachable.com/courses/enrolled/363109)
  * Draw new monster together with kids
* continue with [1-bit-Godot course](https://heartbeast-gamedev-school.teachable.com/courses/enrolled/640592)

