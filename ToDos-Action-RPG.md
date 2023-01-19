# Requirements
## Business
* Add quit button to GameStartUI
* Add stairs in church to go down to crypt below church (2nd level)
  * black background
  * dungeon tileset



## Technical
* Find better solution for Item._ready: var player = get_node("/root/Main/World/YSort/Player")
* Replace PlayerStats._key_copper, _key_gold variables with array or dictionary
* SwordHitBox should not contain knockback_vector and get_damage. Also replace knockback_factor with some kind of weight from EnemieResource when knockback_vector is refactored.



# To-Dos
* Search: godot tilemap bitmask
* 2x2 = 15 tiles
* 3x3 (minimal) = 47 tiles
* 3x3 = 256 tiles (needed for diagonals)
* Create a Cave scene
* Add tilemap node
* Add tileset
* Save tileset separately




# Know-How
* [Godot TileMap Autotile Tutorial](https://www.youtube.com/watch?v=ZNExTqswbCY)
* [Godot 3.2 Tutorial - Autotiles (2x2 and 3x3 Minimal)](https://www.youtube.com/watch?v=ZDghWCd_1k8)
* [Godot Tutorial: How do I structure my project scenes? Main scene + global autoload](https://www.youtube.com/watch?v=a0UQ-t-vuzY)
* [Autotiling in Godot 3.0](https://michagamedev.wordpress.com/2018/02/24/181/)
* [New Tileset Editor in Godot 3.1: Preview and Tutorial](https://www.youtube.com/watch?v=F6VerW98gEc)

# Ideas

