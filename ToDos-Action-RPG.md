# Requirements
## Business
* Display weapon and armour in HUD
* [DONE] Reduce Knockback of GiantBat



## Technical
* [DONE] UI should be updated in always the same way (UIEvents?). Check HealthUI vs KeyUI
* [DONE] Remove unused sounds (*.wav)
* [DONE] Replace PlayerHurtSound by GlobalAudioStreamPlayer



# To-Dos
* Add weapon to hud to display
  * place weapon sprite properly, sword touches screen at the moment
  * use setget for weapon!?
  
* Add armor to hud to display
  * add to InventoryUI
  * add armor to PlayerStats
* Replace TextureRect in KeyUI with Sprite to reuse Item.png and delete key textures


# Know-How



# Ideas
* SwordHitBox should not contain knockback_vector and get_damage. Also replace knockback_factor with some kind of weight from EnemieResource when knockback_vector is refactored.
* Find better solution for Item._ready: var player = get_node("/root/Main/World/YSort/Player")