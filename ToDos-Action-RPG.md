# Requirements
## Business
* Add a new Monster
* Add graphics created by kids to game (christmas tree, bat with crown, flower)
* [DONE] Remove background music (UF)
* [DONE] Add pause game
* [DONE] Fix Restart game



## Technical
* Fill walls of HouseTileSet with FloorTileSet
* [DONE] Add pick up sound for gems



# To-Dos

|Resource Property|Scene Property       | Type    |Bat         | Wyvern   |
|-----------------|---------------------|---------|------------|----------|
|texture          |$Sprite.texture      | Texture | 80 x 16    | 240 x 48 |
|flying_altitude  |$Sprite.position     | Vector2 | (0, -12)   | (0, -24) |
|shadow_sprite    |$ShadowSprite.texture| Texture | Small      | Large    |
|hitbox_position  | use flying_altitude | Vector2 | (0, -14)   | (3, -19) |
|hitbox_radius    | use texture_size    | float   | r: 4       | r: 15    |
|hurtbox_position | use flying_altitude | Vector2 | (0, -13)   | (3, -19) | 
|hurtbox_size     | use texture_size    |         | r: 7, h: 6 | r: 15, h 6|
|collision_position | use texture_size  | Vector2 | (0, 0)     | (0, 0) |
|collision_radius | use texture_size    | float   | r: 4,12    | r: 10 |
|health_bar_rect  | use flying_altitude + texture_size | Vector2 | (-9, -27) | (-9, -50) |
|name_label_position | use flying_altitude + texture_size | Vector 2 | (-50, -38) | (-50, -60) |
|soft_collision_position | use texture_size | Vector 2 | (0, 0) | (0, 0) |
|soft_collision_radius | use texture_size | float | r: 5 | r: 10 | 

* [Learn to Create Pixel Art for your Games](https://heartbeast-gamedev-school.teachable.com/courses/enrolled/85113)
  * Exercise draw base shapes
  * Exercise draw tree
  * Exercise create palette
* Draw new monster together with kids




# Know-How
1. Draw basic shapes in black to create silhouette of creature
1. Carve out basic shapes to get more details
1. Use negative space to check proportions of image
1. Create color palette
   1. Use only a few color, maybe three
   1. Create lighter, normal and darker color for each color
1. Draw colors on the silhouette
1. (Draw the hightlights where the light hits the creature)

* Color palette
  * Use Hue to get warmer and cooler color
  * Use Saturation to get brighter or more grey colors
  * Use Value to get ligher ord darker colors

* Flying bird animation
  * Lesson [Bonus Lecture: Layers and a Flying Animation in Aseprite](https://heartbeast-gamedev-school.teachable.com/courses/85113/lectures/1230163)
    * Animation starts at 15:30
  * Layers
    * Close Wing
    * Close Claw
    * Head
    * Tail
    * Base
    * Far Wing
  * Press Shift to extend selection
  * Add pixels to the new layers, so the creature doesn't break by moving parts around, mostly on the Base layer
  * Flip wings
    * Close Wing, same with Far Wing which flips the creature back again
      * Select wing
      * Cut (Ctrl + X)
      * Sprite -> Rotate Canvas -> Flip Horizontally
      * Paste (Ctrl + Y)
      * Rotate wing by 180°
      * Move wing in proper position



# Ideas
* Publish release at Github
* Ask Frank, Mischa, Markus, Enrico for Feedback
* Add load and save game
* Trap: When player triggers the trap an arrow is shot
* Structure images in Assests/Graphics directory (ask chatGPT)