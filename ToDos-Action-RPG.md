# Requirements
## Business
* [DONE] Switch from village to cave level
* Add entry to cave (2nd level)
  * black background
  * cave level (tilemap, tileset, bats, treasure)
* Add quit button to GameStartUI



## Technical
* Find better solution for Item._ready: var player = get_node("/root/Main/World/YSort/Player")
* Replace PlayerStats._key_copper, _key_gold variables with array or dictionary
* SwordHitBox should not contain knockback_vector and get_damage. Also replace knockback_factor with some kind of weight from EnemieResource when knockback_vector is refactored.



# To-Dos
* Read [Autotiling in Godot 3.0](https://michagamedev.wordpress.com/2018/02/24/181/)
* Create Autotile for Wall
* Design Cave scene
  * Mockup
  * Walls
  * Bats
  * Treasure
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

