# Requirements
+ add healing well
+ fix Godot warnings
+ add class name to all classes
- add DoR
- add DoD
- replace treasure chest with sword+1



# To-Dos
- use TDD to implement healing



# Know-How
- https://www.gdquest.com/




# Backlog
## Game
- check touch control of other action rpgs in Android
- add touch control for Android
  - button for attack
  - button for roll
  - control for movement
    - touch somewhere on the screen and player moves in this direction
- add game over to the game
- Using "randomize() and randi() % numFrames " functions in the _ready() would do it.
  - You can put sprite.frame = rand_range(0, 4) in the _ready() function, so that when a bat spawns in it's starting animation frame is randomized. This makes it so that all the bats aren't in sync with eachother.
- add different final enemy (boss) to each level
- each boss guards an magic item with special power for the player
- provide 7 levels, playable in any order, some levels need special powers
- use animations of enemies in different colors and size (scale) to show different strength of enemies
- display hit effect in red if player is hit
- add water to the game
- add treasure chest
  - chest can only be opened with key
  - bat carries key for treasure chest
- add healing potion
- add explicit types to parameters and return values of GDScripts
- sound
  - add sound to pick up a key
  - add sound to open a door
- add inventory
- Bug: ERROR: emit_signal: Error calling method from signal 'entered_healing_area':    'StaticBody2D(HealingWell.gd)::_on_HealingWell_entered_healing_area': Method not found..
   At: core/object.cpp:1257

## Learning
- implement [Godot step-by-step Your first game](https://docs.godotengine.org/en/stable/getting_started/step_by_step/your_first_game.html)
- read [Godot step-by-step](https://docs.godotengine.org/de/stable/getting_started/step_by_step/index.html) docu
- learn to load different levels to the game
- learn to restart the game
- learn Godot mocking
- learn Godot dependency injection
- ask Gudula about digital painting equipment
- learn one editor for pixel art (asprite)

