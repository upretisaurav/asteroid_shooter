# Asteroid Game

A classic asteroid shooter game built with Python and Pygame. Control a spaceship to destroy asteroids while avoiding collisions in this fast-paced arcade-style game.

## Features

- **Player-controlled spaceship** with rotation and movement controls
- **Asteroid field** that continuously spawns asteroids from screen edges
- **Shooting mechanics** with cooldown system
- **Collision detection** between player, asteroids, and shots
- **Asteroid splitting** - larger asteroids break into smaller pieces when hit
- **Game state logging** for debugging and analysis

## Requirements

- Python 3.9+
- Pygame 2.6.1

## Installation

1. Clone this repository:

```sh
git clone <repository-url>
cd astroid-game-boot-dev
```

2. Install dependencies:

```sh
pip install pygame==2.6.1
```

## How to Play

Run the game with:

```sh
python main.py
```

### Controls

- **W** - Move forward
- **S** - Move backward
- **A** - Rotate left
- **D** - Rotate right
- **SPACE** - Shoot

### Objective

Destroy asteroids by shooting them before they collide with your ship. Larger asteroids split into smaller ones when hit. The game ends when an asteroid hits your ship.

## Project Structure

- `main.py` - Main game loop and initialization
- `player.py` - Player ship class with movement and shooting
- `asteroid.py` - Asteroid class with splitting mechanics
- `asteroid_field.py` - Manages asteroid spawning
- `shot.py` - Projectile class
- `circleshape.py` - Base class for circular game objects
- `constants.py` - Game configuration constants
- `logger.py` - Game state and event logging system

## Future Enhancements

- [ ] Add a scoring system
- [ ] Implement multiple lives and respawning
- [ ] Add an explosion effect for the asteroids
- [ ] Add acceleration to the player movement
- [ ] Make the objects wrap around the screen instead of disappearing
- [ ] Add a background image
- [ ] Create different weapon types
- [ ] Make the asteroids lumpy instead of perfectly round
- [ ] Make the ship have a triangular hit box instead of a circular one
- [ ] Add a shield power-up
- [ ] Add a speed power-up
- [ ] Add bombs that can be dropped

## License

This project is open source and available under the MIT License.
