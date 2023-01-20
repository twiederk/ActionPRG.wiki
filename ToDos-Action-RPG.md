# Requirements
## Business
* Switch back from cave to village (UF)
  * Village is base level where the player can always return to.
  * Village must be hidden instead of unload.
  * Player node must be moved from one level to another. 
* Allow bats to attack player on bridge in cave
  * compare collision layer with healing well
  * remove collision from tiles and add add static body instead (see on of the first videos of Action RPG)



## Technical
* Replace PlayerStats._key_copper, _key_gold variables with array or dictionary
* SwordHitBox should not contain knockback_vector and get_damage. Also replace knockback_factor with some kind of weight from EnemieResource when knockback_vector is refactored.



# To-Dos
* export project to create release
* DoR
* sent Know-How links to OnlineKnowHowList project



# Know-How



# Ideas
* Add stairs in church to go down to crypt below church (2nd level)
* Replace PlayerStats._key_copper, _key_gold variables with array or dictionary
* SwordHitBox should not contain knockback_vector and get_damage. Also replace knockback_factor with some kind of weight from EnemieResource when knockback_vector is refactored.
* Allow bats to attack player on bridge in cave
  * compare collision layer with healing well
  * remove collision from tiles and add add static body instead (see on of the first videos of Action RPG)
* Switch back from cave to village
* Add more mine tunnels to cave
* Draw new monster together with kids
* Replace portal with cave entry to cave level
