# Requirements
## Business
* [DONE] Start with 6 hit points. Add 2 or 3 hit points per level. (UF)
* [DONE] The swipe in the attack animation should be in the color of the sword!!! (UF)




## Technical
* [DONE] Projectile should read frame_coords from RangedWeaponResource
* [DONE] Removed fireballs from game which leave the screen
* [DONE] Flip fireball depending on moving direction
* [DONE] Remove direction from Projectile
* Add RangedAttackDetectionArea to start ranged attack



# To-Dos
* Added test to seek_player
  * when player is in PlayerDetectionZone => EnemieState.CHASE
  * when player is in RangedWeaponDetectionZone => EnemieState.SHOOT
* when player leaves PlayerDetectionZone and player has no ranged_weapon => EnemieState.IDLE
* when player leaves PlayerDetectionZone and player has ranged_weapon => EnemieState.SHOOT
* when player leaves RangedWeaponDetecionZone => EnemieState.IDLE
* rename PlayerDetectionZone with ChaseDetectionZone
* replace RangedWeaponDetectionZone scene by PlayerDetectionZone scene



# Know-How
* [Perfect Autotile in Godot 4 Every Single Tile!](https://www.youtube.com/watch?v=7OvJYkH9-r0)
* [Godot 4 - Tiled Dungeon Environment From Scratch](https://www.youtube.com/watch?v=VjuyfBaryu8)


# Ideas

