# Requirements
## Business
* Add load and save game ([Saving games](https://docs.godotengine.org/en/stable/tutorials/io/saving_games.html)) (UF)
* [DONE] Bug: swipe of rubin sword is lost after Main.change_level => set texture in _ready()



## Technical
* [DONE] Improve collision of cave corners
* [DONE] Display blink animation longer for missing key



# To-Dos
* Implement save game
  * Store all required data from PlayerStats
    * _keys = [0, 0, 0, 0, 0, 0]
    * _health = _max_health
    * _weapon : WeaponResource = DEFAULT_WEAPON
    * _armor : ArmorResource = DEFAULT_ARMOR
    * _strength: int = 0
    * _experience_points: int = 0
    * _level: int = 1
  * Store all required data from LevelStats
    * var _visited_nodes = {}
    * var _current_level = Village.NAME
  * Store position of player
    * position
* Implement load game
  * Read data for PlayerStats
  * Read data for LevelStats
  * Read position of player
  * Load current scene

	var save_game = File.new()
	save_game.open("user://savegame.save", File.READ)
	var save_game_content = []
	while save_game.get_position() < save_game.get_len():
		var line = save_game.get_line()
		print(line)
		save_game_content.append(line)
	save_game.close()





# Know-How



# Ideas
* Check if enemie shoots in CHASE state

