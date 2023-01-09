# Requirements
## Business
* [DONE] Add display of keys in HUD



## Technical
* [DONE] Check if bats can pick up potions, armor, weapon
* [DONE] Store stats of bats and giant bats in Resource
* [DONE] Replace AnimationPlayer in Weapon witch by a tween created by the treasure chest



# To-Dos



# Know-How



# Ideas
* Replace PlayerHurtSound and KeyPickedSound scene with one scene which can play different sounds (maybe using the Global Signal Bus pattern)
* Treasure chest should hold array of content which is distributed around the chest when opened
* Clear entanglement between PlayerStats and Stats. Have bats everything of PlayerStats, for example keys
* inform player somehow which key he is missing to perform the action (play animation when key is missing (rotating key))
  * opening the door (gold key)
  * opening treasure chest (copper key)
