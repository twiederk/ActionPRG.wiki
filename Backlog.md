_!!!Add new feature at the top of lists!!!_


# User Feedback
* Collect pickaxe to destroy fench an enter new mine tunnel (UF)
* Use IslandTileset (UF)
* Allow to enter lorry and drive around (UF)
* Add more items to collect (UF)
* Add overview map (UF)


# Level Design
* underground river block passage, secret door must be found
* Fill empty area in village (maybe better tileset)
* Add tileset with smaller walls (16x16 px)
* Trap: When player triggers the trap an arrow is shot
* Add more mine tunnels to cave
* Display opened doors different from closed doors
* Create a castle the player must enter
* Add a river with bridge
* doors/chests could require more than one key
* doors in buildings could be closed by other keys
* chest could contain traps


# Game Design
* Summoner as enemie. Summoner is running away from player, while summoning monster all the time, which attack the player
* Enlargement and reduction potion
* Fox can learn spells (by picking up a scroll)
  * spells can equiped like weapons
  * equiped spell is played in HUD right of weapon
  * spells require spell points
  * spell cast by pressing key
  * spell hits enemie with highest max_health in spell range
  * spells: acid arrow, magic missile, etc
* Dragons can breath fire
* Add armor class to enemies
* Add enhancement to weapons and armor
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
* Add fog of war (search: `godot fog of war 2d tilemap`, ask ChatGPT)
* Add lighting to tilemap


# Technical
* Clean root directory of unnecessary files
* Check drawing of chest and dragon
* Do we need a separate tilemap to show secret stairs?
* Replace EnemieDeathEffect with DoorCollapseEffect for SecretDoor
* Implement tests for Main._handle_visited_node
* Create World.aesprite (Tree, Bush, Grass)
* Improve texture of christmas tree, door, healing well
* Improve pickup sound for red flower
* Improve position of health bar and name label of enemie
* Add treasure chest to ItemSheet.png
* Ask Frank, Mischa, Markus, Enrico for Feedback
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

