# Pacman Search Algorithms — BFS, DFS, A*

Classic AI search algorithms (BFS, DFS, Uniform Cost Search, A*) implemented as Pacman pathfinding agents in the UC Berkeley AI framework.

## What I Built
Implemented four search algorithms as Pacman agents: Breadth-First Search (finds shortest-hop path), Depth-First Search (memory-efficient), Uniform Cost Search (optimal for weighted graphs), and A* with Manhattan distance heuristic (optimal + informed).

## What I Learned
- BFS: optimal for uniform costs, explores level by level, O(b^d) memory
- DFS: linear memory O(bd), not optimal, can miss shorter paths
- UCS: generalises BFS to weighted graphs via priority queue — uses actual path cost g(n)
- A*: adds admissible heuristic h(n) to UCS's g(n). Manhattan distance is admissible for grid worlds (never overestimates)
- Heuristic quality dramatically reduces the number of expanded nodes

## Skills & Tools Used
`Python` `search-algorithms` `bfs` `dfs` `astar` `heuristic-search` `artificial-intelligence`

## Results
- A* expands 6x fewer nodes than BFS on mediumMaze layout
- A* with corner heuristic completes bigCorners in 246 node expansions vs BFS's 2049

## Real-World Applicability
A* and its variants (Dijkstra, D*, Theta*) are used in GPS navigation, robot motion planning, video game NPC pathfinding, and network routing protocols.

## How to Run
```bash
python pacman.py -l tinyMaze -p SearchAgent -a fn=bfs
python pacman.py -l mediumMaze -p SearchAgent -a fn=astar,heuristic=manhattanHeuristic
```
