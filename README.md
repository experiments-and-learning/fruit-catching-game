# Fruit Catching Game

[![Type](https://img.shields.io/badge/Type-Workshop_Project-darkblue)](https://github.com/experiments-and-learning/fruit-catching-game)
[![Status](https://img.shields.io/badge/Status-Archived-lightgrey)](https://github.com/experiments-and-learning/fruit-catching-game)
[![Stack](https://img.shields.io/badge/Stack-Python%20%7C%20Pygame-informational)](https://github.com/experiments-and-learning/fruit-catching-game)

A Pygame arcade game where the player controls a basket to catch falling fruits. Fruits spawn at randomised positions and speeds. All game visuals are custom-designed assets.

---

## How It Works

1. Fruits (apple, banana, grape, lemon, strawberry, watermelon) spawn at the top of the screen at random horizontal positions and fall at varying speeds
2. The player moves the basket left and right to catch them
3. Catching a fruit adds to the score; missing one deducts a life
4. The game ends when all lives are lost
5. A game-over screen displays the final score

---

## Directory Structure

    fruit-catching-game/
    ├── assets/
    │   ├── apple.jpg
    │   ├── assets.txt       ← asset manifest
    │   ├── banana.jpg
    │   ├── basket.jpg
    │   ├── cloud.jpg
    │   ├── grape.jpg
    │   ├── lemon.jpg
    │   ├── strawberry.jpg
    │   └── watermelon.jpg
    ├── fruit_catching-game.py
    ├── LICENSE.txt
    └── README.md

---

## Prerequisites

- Python 3.8+
- Pygame

---

## Setup and Run

    # 1. Clone the repository
    git clone https://github.com/experiments-and-learning/fruit-catching-game.git
    cd fruit-catching-game

    # 2. Install Pygame
    pip install pygame

    # 3. Run the game
    python fruit_catching-game.py

---

## Controls

| Key | Action |
|---|---|
| ← Left arrow | Move basket left |
| → Right arrow | Move basket right |
| Close window | Quit |

---

## License

MIT License
