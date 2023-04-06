# Requirements
## Business



## Technical
* Migrate to Godot 4



# To-Dos
* Can't enter crypt via stairs
* Sprite of opened chest is not visible
* Enemie doesn't blick when hit (Shader?)
* Fix font of giant bats
* Connect signal of secret door in Crypt
* Connect signal of fence door in Cave
* PauseGameUI can't be opened by pressing ESC
* Fix debugger warnings appearing while playing
* Replace different item scenes from TreasureChest script
  * Delete different item scenes (see const KeyScene = preload and create_node())
* Delete difference item scripts, but retain Key script
* Move enum in Key script to KeyResource script and delete Key script
* Cave
  * fix two tiles with larger size
  * fix earth terrain where it is 2 tiles wide
* Crypt
  * fix secret passage
* Village
  * fix coast of river
* Update signals
* Fix display of hit points (hearts)
* Fix tests
* Fix collision shapes of enemies
  * DragonBlue
  * DragonBrown
* Replace all scripts which inherit from Item directly with Item and delete them afterwards
  * Crystals (9x)


## Tests
* 108 automatic tests
* Test GameStartUI, GameOverUI, GamePauseUI
* Test save and load game

### Walktrough test
* Click Start in GameStartMenu
* Pickup Silver Key
* Get hurt by bat
* Kill bat
* Pickup Gold Key
* Kill two bats before door
* Open door with Gold Key
* Kill two bats before healing potion => level up
* Pickup healing potion
* Kill all bats in house of Hildegard => level up
* Open chest and pick up sword, armor and Gold key
* Go to church
* Enter crypt
* Open secret door
* Pick up sword and armor in secret chamber
* Kill all bats in church
* Open chest and pick up gems
* Kill bats in front of cave entry
* Kill bats in cave
* Kill brown dragon 
* Pick up crystals
* Pick up bronze key
* Open fence gate
* Pick up gold key
* Kill bats before cave exit
* Leave cave to island
* Open door of wizard tower
* Kill all bats
* Try to open chest => display animation of missing key
* Go back to cave
* Kill blue dragon
* Pick up rubin sword and armor
* Pick up crystals
* Attack to show animation of rubin sword
* Leave cave
* Attack to show animation of rubin sword again



# Know-How



# Ideas
* Replace separate Godot 3 TileMaps with one Godot 4 TileMaps using layers


