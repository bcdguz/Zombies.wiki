This project will be implemented with the following technologies:
* Vanilla JavaScript: This will contain the main game logic
* Canvas: This will be used for animation and 2D graphics

General Structure:
* game.js
    * Contains all the logic for running the game
* board.js
    * Contains the main canvas stage
    * The actual playable portion of the app
    * Map constraints
* player.js
    * Player movement/shooting logic
    * Collision events and health
* zombie.js
    * Zombie movement/logic
    * Collision events
* bullet.js
    * Bullet logic
* level.js
    * Structure of levels
    * Spawning zombies
    * Increasing difficulty level by level