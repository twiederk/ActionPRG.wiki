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
* [DONE] Replace AnimationPlayer in Weapon witch by a tween created by the treasure chest



# To-Dos
* how to create HUD (see [Action RPG - Player Hearts UI](https://www.youtube.com/watch?v=7A4EPIr-6Sc&list=PL9FzW-m48fn2SlrW0KoLT4n5egNdX-W9a&index=18) and [Resource Based Inventory (P2 Item Stacking)](https://www.youtube.com/watch?v=l28ui3KfeS0))
* increase number of keys when picked up
* decrease number keys when door opened
* display animation when key is missing (rotating key)

# Know-How



# Ideas
* Replace PlayerHurtSound and KeyPickedSound scene with one scene which can play different sounds (maybe using the Global Signal Bus pattern)
* Treasure chest should hold array of content which is distributed around the chest when opened
* Clear entanglement between PlayerStats and Stats. Have bats everything of PlayerStats, for example keys