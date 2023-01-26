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
* Check EnemieResource vs bat.gd
* Set texture of Giant Bat, Blue Bat and Blue Dragon
* Structure files in Enemies folder
* Place Wyvern to chest in church


|Resource Property|Scene Property       | Type    |Bat         | Wyvern   | Formula    |
|-----------------|---------------------|---------|------------|----------|------------|
|texture          |$Sprite.texture      | Texture | 80 x 16    | 240 x 48 | = texture  |
|shadow           |$ShadowSprite.texture| Texture | Small      | Large    | = shadow   |
|center           |$Sprite.position     | Vector2 | (0, -12)   | (3, -19) | = center   |
|hitbox_position  |$Hitbox.set_position | Vector2 | (0, -12)   | (3, -19) | = center   |
|hitbox_radius    |$Hitbox.set_radius   | float   | r: 12      | r: 19    | = abs(center.y) |
|hurtbox_position |$Hurtbox.set_position| Vector2 | (0, -12)   | (3, -19) | = center   |
|hurtbox_size     |$Hurtbox.set_radius  | Vector2 | r: 12      | r: 19    | = abs(center.y) |
|collision_radius |$Collision.shape.radius| float   | r: 5       | r: 10    | = abs(center.y / 2) |
|health_bar_rect  |$HealthBar.set_position| Vector2 | (-9, -27) | (-9, -50) |
|name_label_position | $NameLabel_set_position | Vector 2 | (-50, -38) | (-50, -60) |
|soft_collision_radius | $SoftCollision.set_radius | float | r: 5 | r: 10 | 






# Know-How



# Ideas
* Publish release at Github
* Ask Frank, Mischa, Markus, Enrico for Feedback
* Add load and save game
* Trap: When player triggers the trap an arrow is shot
* Structure images in Assests/Graphics directory (ask chatGPT)
* [Learn to Create Pixel Art for your Games](https://heartbeast-gamedev-school.teachable.com/courses/enrolled/85113)
  * Exercise draw base shapes
  * Exercise draw tree
  * Exercise create palette
* Draw new monster together with kids