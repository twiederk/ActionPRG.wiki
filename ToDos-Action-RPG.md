# Requirements
## Business
* treasure chest can only be opened with key
  * add key to house of fox
  * replace closed treasure chest with open treasure chest when chest is opend with key




## Technical
* replace damage of sword with a OOP solution
* test pickup of sword
* [DONE] replace load new()



# To-Dos
* replace damage of sword with a OOP solution

Currently the SwordHitbox (Area2D) has an damage value.
This damage value is increase when the sword is picked up
```
func _on_Sword_picked_up_sword():
    swordHitbox.damage = 2
```
Instead the player should carry a weapon.
This weapon should be changed when the sword is picked up.

Weapon can be a base class (extends Object)
The weapon has a damage value
The weapon can be extended by existing weapons
* WoodSword, IronSword, AdamantSword, MithrilSword, RubinSword, DiamondSword
* BatClaw
Use TDD to implement the feature
Use OPEN/CLOSE to implement the feature

The hp are stored in a class called Stats.
PlayerStats is a singleton which extends Stats.
Bats also use Stats

1. [DONE] Add WoodSword and IronSword using TDD
2. [DONE] Retrieve damage of Weapon in _on_Sword_picked_up_sword()
3. Add weapon to player when sword is picked up, starting with WoodSword
3. Use weapon of player in SwordHitbox
4. Do the same for bats, they use BatClaw as weapon


# Know-How



# Ideas
