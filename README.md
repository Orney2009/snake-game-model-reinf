# Snake Game Q-Learning (Small Grid)

A minimal reinforcement learning demo where an agent learns to play Snake using **Q-learning**.

The project uses:
- `pygame` for visualization
- `numpy` for the Q-table

The game runs on a **5x5 grid** and trains for **50 episodes** by default.

## How it works

- **State**: snake head position `(x, y)`
- **Actions**: up, down, left, right
- **Reward**:
	- `+10` when food is eaten
	- `-100` on collision (wall or self)
	- `-1` for each normal step
- **Learning update**: classic Q-learning update rule with:
	- `alpha = 0.1`
	- `gamma = 0.9`
	- `epsilon = 0.2`

## Requirements

- Python 3.8+
- `pygame`
- `numpy`

## Installation

```bash
python3 -m venv venv
source venv/bin/activate
pip install pygame numpy
```

## Run

```bash
python3 demo.py
```

During execution:
- A game window appears and updates each step.
- Episode rewards are printed in the terminal.
- Close the window to stop early.

## Project structure

```text
.
├── demo.py
└── README.md
```

## Notes

- This is an educational, minimal implementation.
- The current state representation is simple (head position only), so learning quality is limited.
- You can experiment by changing `GRID_SIZE`, `num_episodes`, `epsilon`, or `FPS` in `demo.py`.
