# Requirements
## Business
* [DONE] Bug: Keys are decreased more than once for an already opened door. (UF)
* [DONE] _Somehow you think there are keys (UF)_
* inform player which key he is missing to perform the action
  * [DONE] opening the door (gold key)
  * [DONE] opening treasure chest (copper key)



## Technical
* [DONE] Clear entanglement between PlayerStats and Stats. Have bats everything of PlayerStats, for example keys




# To-Dos
* add tests for TreasurChest.is_missing_key



# Know-How
[Godot Style Guide Code order](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html#code-order)


# Ideas
* Rename method getDamage => get_damage
* Display opened doors different from closed doors
* Migrate to Godot 4
* Add tests to TreasureChest.can_be_opend
* Remove KeyMaterial script with enum and use it like this: TreasureChest.TreasureState.OPEN
