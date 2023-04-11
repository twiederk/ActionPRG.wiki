# Requirements
## Business



## Technical
* Migrate to Godot 4



# To-Dos
* Fix tests
  * Integration\test_EnemieScene.gd
  * Integration\test_ProjectileScene.gd
  * Unit\test_ArmorResource.gd
  * Unit\test_Die.gd
  * Unit\test_Enemie.gd
  * Unit\test_Enemie_StateTransition.gd
  * Unit\test_ExperienceUI.gd
  * Unit\test_HeartRow.gd
  * Unit\test_Hitbox.gd
  * Unit\test_InventoryUI.gd
  * Unit\test_Item.gd
  * Unit\test_KeyResource.gd
  * Unit\test_LevelStats.gd
  * Unit\test_Main.gd
  * Unit\test_NormalDoor.gd
  * Unit\test_Player.gd
  * Unit\test_PlayerHitbox.gd
  * Unit\test_PlayerStats.gd
  * Unit\test_PotionResource.gd
  * Unit\test_Projectile.gd
  * Unit\test_SecretDoor.gd
  * Unit\test_TreasureChest.gd
  * Unit\test_WeaponResource.gd
* Cave
  * Fireballs of Zyxel are blocked
* Fix debugger warnings appearing while playing
  * LevelStats: The function 'load' has the same name as a built-in function.
  * PlayerStats: The function 'load' has the same name as a built-in function.
* Replace different item scenes from TreasureChest script
  * Delete different item scenes (see const KeyScene = preload and create_node())
* Delete difference item scripts, but retain Key script
* Move enum in Key script to KeyResource script and delete Key script
* Update signals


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


