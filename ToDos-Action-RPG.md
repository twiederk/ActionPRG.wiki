# Requirements
## Business
* [DONE] Display HealthBar only at GiantBat (UF)
* [DONE] Bug: HealthBar overlays NameLabel of GiantBat (UF)
* [DONE] Bug: KeyUI is not totally visible to the right
* [DONE] Play sound to open a door or a chest
* [DONE] Play sound when door or chest missing a key
* Play sound when item (weapon, armour, ...) is picked up



## Technical
* Use Scene inheritance for items



# To-Dos
* Derive Key scene from Item scene
* Remove KeyPickedSoundPlayer
* Move all Items to World/Items dir
* Add sound for picking up armor, weapon and potion
  * sound should be the same for each item category
* Rename KeyEvents to UIEvents
* Rename AudioEvents.picked_up to play_sound
* Move _pickable from Weapon to Item
* Use only one pick_up method for all kinds of items (see Weapon and Key)
  * pass the complete resource as argument
* Missing sound when sword is picked up



# Know-How



# Ideas
* When stats of the player changes who should be informed? Player or PlayerStats