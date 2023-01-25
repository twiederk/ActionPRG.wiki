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
* Display Shadow
* Use editable children and duplicate
  * pro: see proper texture
  * con: edit children
* Use Resource and code
  * pro: no edit children
  * con: wrong texture
* Wyvern must fly above the ground (expand sprite) or use a hovering_size (fly_height) and remove ground from bats?
* changed for Wyvern
  * Sprite: Position
  * Shadow Sprite: Large Shadow
  * Hitbox - Collision Shape: Size and Position
  * Hurtbox - Collision Shape: Size and Position
  * Collision Shape: Size
  * SoftCollision - Collision Shape: Size
  * HealthBar: Position
  * NameLabel: Position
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