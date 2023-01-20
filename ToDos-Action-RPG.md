# Requirements
## Business
* [DONE] Switch from village to cave level
* [DONE] Add cave level
* Add quit button to GameStartUI



## Technical
* [DONE] Find better solution for Item._ready: var player = get_node("/root/Main/Village/YSort/Player")



# To-Dos
* Improve tests for heal(), total_heal() and hurt() to check for emitted signals
* Replace portal with cave entry to cave level



# Know-How
* [Godot TileMap Autotile Tutorial](https://www.youtube.com/watch?v=ZNExTqswbCY)
* [Godot 3.2 Tutorial - Autotiles (2x2 and 3x3 Minimal)](https://www.youtube.com/watch?v=ZDghWCd_1k8)
* [Godot Tutorial: How do I structure my project scenes? Main scene + global autoload](https://www.youtube.com/watch?v=a0UQ-t-vuzY)
* [Autotiling in Godot 3.0](https://michagamedev.wordpress.com/2018/02/24/181/)
* [New Tileset Editor in Godot 3.1: Preview and Tutorial](https://www.youtube.com/watch?v=F6VerW98gEc)
* 2x2 = 15 tiles
* 3x3 (minimal) = 47 tiles
* 3x3 = 256 tiles (needed for diagonals)



# Ideas
* Add stairs in church to go down to crypt below church (2nd level)
* Replace PlayerStats._key_copper, _key_gold variables with array or dictionary
* SwordHitBox should not contain knockback_vector and get_damage. Also replace knockback_factor with some kind of weight from EnemieResource when knockback_vector is refactored.
* Allow bats to attack player on bridge in cave
  * compare collision layer with healing well
  * remove collision from tiles and add add static body instead (see on of the first videos of Action RPG)
* Switch back from cave to village
* Add more mine tunnels to cave
