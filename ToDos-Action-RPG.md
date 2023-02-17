# Requirements
## Business
* Add load and save game ([Saving games](https://docs.godotengine.org/en/stable/tutorials/io/saving_games.html)) (UF)
* [DONE] Bug: swipe of rubin sword is lost after Main.change_level => set texture in _ready()



## Technical
* [DONE] Improve collision of cave corners
* [DONE] Display blink animation longer for missing key



# To-Dos
	var save_game = File.new()
	save_game.open("user://savegame.save", File.READ)
	var save_game_content = []
	while save_game.get_position() < save_game.get_len():
		var line = save_game.get_line()
		print(line)
		save_game_content.append(line)
	save_game.close()


PlayerStats
* _keys = [0, 0, 0, 0, 0, 0]
* _health = _max_health
* _weapon : WeaponResource = DEFAULT_WEAPON
* _armor : ArmorResource = DEFAULT_ARMOR
* _strength: int = 0
* _experience_points: int = 0
* _level: int = 1
* position

LevelStats
* var _visited_nodes = {}
* var _current_level = Village.NAME



# Know-How



# Ideas
* Check if enemie shoots in CHASE state

