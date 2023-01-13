# Requirements
## Business
* [DONE] Display HealthBar only at GiantBat (UF)
* [DONE] Bug: HealthBar overlays NameLabel of GiantBat (UF)
* [DONE] Bug: KeyUI is not totally visible to the right
* [DONE] Play sound to open a door or a chest
* [DONE] Play sound when door or chest missing a key
* Play sound when item (weapon, armour, ...) is picked up



## Technical
* [DONE] Use Scene inheritance for items



# To-Dos
* write test for KeyResource.action and WeaponResource.action
* Add sound for picking up armor, weapon and potion
  * sound should be the same for each item category





# Know-How



# Ideas
* When stats of the player changes who should be informed? Player or PlayerStats
* Rename KeyEvents to UIEvents
* PlayerStats should not be an Autoload, because it is hard to test and can't be set as a type. PlayerStats is a domain Object and easy to test
* UI should be updated in always the same way (UIEvents?). Check HealthUI vs KeyUI
* Player should receive signals and update PlayerStats