# Requirements
## Business
* add HUD (upper right corner)
  * display picked up keys on 
  * inform player somehow which key he is missing to perform the action
    * opening the door (gold key)
    * opening treasure chest (copper key)



## Technical
* [DONE] Check if bats can pick up potions, armor, weapon
* [DONE] Store stats of bats and giant bats in Resource
* Replace Weapon._onready() by a Teen created by the treasure chest



# To-Dos
* Extract in separate method: `PlayerStats.key_copper == true and treasure_state == TreasureState.CLOSE:`
* Find better solution of delay of pick up of sword. The property pickable should not be part of Weapon
  * disable collision sphere
  * enabled collision sphere with tween_deferred 
* Extract Tween operaton in separate method
* Fix bug with add_child by using deferred_call
* Move key and chest back to original positions in game




# Know-How



# Ideas
* Replace PlayerHurtSound and KeyPickedSound scene with one scene which can play different sounds (maybe using the Global Signal Bus pattern)
* Treasure chest should hold array of content which is distributed around the chest when opened