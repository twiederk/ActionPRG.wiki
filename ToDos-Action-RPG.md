# Requirements
## Business
* [DONE] Start with 6 hit points. Add 2 or 3 hit points per level. (UF)
* [DONE] The swipe in the attack animation should be in the color of the sword!!! (UF)




## Technical
* [DONE] Projectile should read frame_coords from RangedWeaponResource
* [DONE] Removed fireballs from game which leave the screen
* [DONE] Flip fireball depending on moving direction
* [DONE] Remove direction from Projectile
* [DONE] Add RangedAttackDetectionArea to start ranged attack



# To-Dos
* DoD



# Know-How
* [Perfect Autotile in Godot 4 Every Single Tile!](https://www.youtube.com/watch?v=7OvJYkH9-r0)
* [Godot 4 - Tiled Dungeon Environment From Scratch](https://www.youtube.com/watch?v=VjuyfBaryu8)


# Ideas
* Add Position2D to Enemie scene as origin of projectile
* Rotate projectile in direction of velocity
* Animate fireball sprite
* Zycel problem
  * dungeon walls vs dungeon height differences
  * Where are the collision layers set? In tilemap or tileset?
    * Try to add a tilemap with different collision layer to solve the problem

