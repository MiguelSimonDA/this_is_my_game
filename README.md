# 🐉 Monster Battle

A simple text-based combat game developed in Python.

In this game, the player must defeat a monster by choosing between attacking and healing. Both the player and the monster have health points (HP), and the battle continues until one of them runs out of health.

This project was created as a practical example to demonstrate how to structure and develop a simple Python game.

## 🎮 Game Features

- **Turn-based combat:** The player and the monster take turns.
- **Attack:** Deal random damage to the monster.
- **Heal:** Recover a random amount of health points.
- **Random damage:** Both attacks and healing actions use random values.
- **Win and lose conditions:** The game ends when either the player or the monster reaches 0 HP.

## 🛠️ Technologies

- Python 3
- Jupyter Notebook
- Random module (Python Standard Library)

## 📂 Project Structure

```text
monster-battle/
│
├── README.md
└── monster_battle.ipynb
```

## 🚀 Getting Started

### 1. Clone the repository

Open your terminal and run:

```bash
git clone <repository-url>
```

### 2. Navigate to the project folder

```bash
cd monster-battle
```

### 3. Open the Jupyter Notebook

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `monster_battle.ipynb` and execute the cells to start playing.

Alternatively, you can open the notebook directly using VS Code.

## 🎯 Learning Objectives

This project demonstrates several fundamental Python programming concepts:

- Variables and data types.
- Dictionaries and data structures.
- Conditional statements (`if`, `elif`, `else`).
- Loops (`while`).
- Functions and code organization.
- User input and output.
- Random number generation.
- Game state management.

## 🎲 How to Play

1. Start the game.
2. Check your current health points and the monster's health points.
3. Choose an action:
   - **1 - Attack:** Deal between 3 and 8 damage to the monster.
   - **2 - Heal:** Recover between 2 and 5 health points.
4. After your turn, the monster attacks you.
5. Keep playing until either you or the monster is defeated!

**Good luck, and may the best fighter win!** ⚔️
