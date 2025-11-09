# Pathfinding Algorithm Visualizer

A Pygame-based **pathfinding algorithm visualization tool** that demonstrates how different search algorithms explore and find paths in a grid.  
User can set start and end nodes, add barriers, select heuristic or depth limit, and visualize 8 different searching algorithms.

## Preview

<p align="center">
  <img src="https://i.imgur.com/AcTG7d4.png" alt="Demo" width="600">
</p>


## Features

- **Interactive Grid:** Left click to place start, end, and barriers, right click to erase a grid spot.  
- **Multiple Algorithms:**
  - Breadth-First Search (BFS)
  - Depth-First Search (DFS)
  - A* Search
  - Greedy Search
  - Uniform Cost Search (UCS)
  - Depth-Limited Search (DLS)
  - Iterative Deepening DFS (IDDFS)
  - Iterative Deepening A* (IDA*)
- **Heuristic Selection:** From a dropdown menu, choose between Manhattan or Euclidean for heuristic-based algorithms.
- **Real-time (Pretty) Visualization:** Watch open, closed, and path nodes update live.
- **Clear:** Reset the grid to start over by just pressing a key.


## Installation

### 1. Clone the repository
```bash
git clone https://github.com/iuliamitisor/algorithm-pretty-visualization.git
cd algorithm-pretty-visualization
```
### 2. Install dependencies
```bash
pip install pygame
```
Note: virtual environment creation beforehand is recommended.

### 3. Run the main script
```bach
python main.py
```


