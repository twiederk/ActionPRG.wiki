* Create a separated derived class for each enemie to replace collision shapes resources
  * Remove all appearance properies of EnemieResource (center, texture, shadow, scale, body_shape, hitbox_shape, hurtbox_shape, soft_shape)
* South wall of secret passage in crypt is missing


# User Feedback
* Gems can't be used for anything. What are the for? (UF)
* Bug: Fix display artifacts in cave (vertical black lines) (UF)
* The colors of the IslandTileset are to bright (UF)
* Why is a fence accross the rails (UF)
* Allow to enter lorry and drive around (UF)
* Add more items to collect (UF)
* Add overview map (UF)



# Level Design
* Attacking the dragons (Dragon and Zyxel) must be more challenging
* Fill empty area in village
* Underground passage in the cave can lead to other side of the small river
* underground river block passage, secret door must be found
* Add tileset with smaller walls (16x16 px)
* Trap: When player triggers the trap an arrow is shot
* Add more mine tunnels to cave
* Create a castle the player must enter
* Add a river with bridge
* doors/chests could require more than one key
* doors in buildings could be closed by other keys
* chest could contain traps


# Game Design
* Allow to save more than one game
* Allow to choose the game to load
* show feedback to player when game is saved
* Add rats to crpyt level
* Add different characters: Fox, Wizard, Barbarian
* Is the roll move of the fox necessary?
* Show/Hide ceiling of buildings
* Complete game by laying in bed
* Dragons of different color should breath different fires (acid, cold)
* Dragons can breath fire in different shapes (cone, line, balls)
* Add shops (armory, weaponary, equipment)
* Add more attributes to stats (dexterity, wisdom, ...)
* Add exp for finding treasure/items, exp for solving quests
* Add level up increase size of hit box
* Summoner as enemie. Summoner is running away from player, while summoning monster all the time, which attack the player
* Enlargement and reduction potion
* Fox can learn spells (by picking up a scroll)
  * spells can equiped like weapons
  * equiped spell is played in HUD right of weapon
  * spells require spell points
  * spell cast by pressing key
  * spell hits enemie with highest max_health in spell range
  * spells: acid arrow, magic missile, etc
* Add armor class to enemies
* Add enhancement to weapons and armor
* Add world map to game where the player can travel between cities, villages, islands other continents, ets (like Britiannia)
* Inflicted Damage should influnce knockback of bats
* Support critical hit => show red hit animation
* Support different damage types. Fire does more damage against mummies. Bat killer sword could kill bats with one hit.
* Boss monster should drop treasure
* Add quests like: Bring me an item from the cave.
* Add duration to strength potion so it is limited in time
* Add fog of war (search: `godot fog of war 2d tilemap`, ask ChatGPT)
  * "Godot Tutorial - How to Make a Fog of War System" by HeartBeast: https://www.youtube.com/watch?v=U6uvnU6MV8E
  * "Godot Engine - Fog of War Tutorial" by Game Development: https://www.youtube.com/watch?v=8Wc6oUEv_7s
  * "Godot 3.2: Fog of War and Line of Sight System" by Minions Art: https://www.youtube.com/watch?v=YfrjKzdvGOQ
  * "Godot 3.2: Fog of War Tutorial" by HeartBeast: https://www.youtube.com/watch?v=q9tZbNtOj5M
* Add lighting to tilemap
* Create concept about world map
  * Which kind of tiles are needed?
  * What scale is needed?
  * How should the player move (tile by tile or free)
  * Check tileset tutorial of Heartbeast


# Technical
* Animate fireball sprite
* Dragon breath only if no obstacle is between the enemie and the player
* Check trees at cave entrance, if the player can get stuck
* Bug: Fix attack through wall
* Create separate scene for key_label and key_texture and use it in KeyUI scene
* Migrate to Godot 4
* Check drawing of chest and dragon
* Replace EnemieDeathEffect with DoorCollapseEffect for SecretDoor
* Create World.aesprite (Tree, Bush, Grass)
* Improve texture of christmas tree, healing well
* Improve pickup sound for red flower
* Improve position of health bar and name label of enemie
* Add treasure chest to ItemSheet.png
* Create script to export project to create release artifact
* Rename KeyEvents to UIEvents
* Do we need a separate tilemap to show secret stairs?
* Do we still need Camera and RemoteTransform2D solution?
* Create a list of Godot tips videos and name the tips in contained in the video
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

