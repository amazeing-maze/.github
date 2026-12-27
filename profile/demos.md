# Demo videos

[![Amazeing playlist on YouTube](https://img.shields.io/badge/YouTube-playlist-FF0000.svg?logo=youtube)](https://www.youtube.com/playlist?list=PLAtJDz_t_XOM)

## Most viewed

The six most viewed, as of 27 December 2026. Select a picture to play its video.

| A* learns the maze first | Four guesses, one maze |
|:---:|:---:|
| [![A* with landmarks has reached the goal, the searched cells lit up](https://img.youtube.com/vi/2kg8dJSwa5A/mq3.jpg)](https://www.youtube.com/shorts/2kg8dJSwa5A) | [![Four panels show A* on the same maze, two already at the goal and two still searching](https://img.youtube.com/vi/PFZzRdzuWtk/mqdefault.jpg)](https://www.youtube.com/watch?v=PFZzRdzuWtk) |
| Measures the maze from far-apart cells, so its guess knows the walls. | A* runs four times, each with another way to guess the distance left. |
| Hexagon · 0:15 · [how it works](https://github.com/amazeing-maze/amazeing/blob/HEAD/docs/reference/algorithms.md#heuristics) | Octagon-square · 0:51 · [how it works](https://github.com/amazeing-maze/amazeing/blob/HEAD/docs/reference/algorithms.md#heuristics) |

| DFS from five starts | DFS on hexagons |
|:---:|:---:|
| [![Green paths grow from several places in one grid](https://img.youtube.com/vi/fL93bHyf6-M/mqdefault.jpg)](https://www.youtube.com/watch?v=fL93bHyf6-M) | [![A red path winds through a grid of hexagons](https://img.youtube.com/vi/twafvSeVQOs/mqdefault.jpg)](https://www.youtube.com/watch?v=twafvSeVQOs) |
| Five paths take turns and share out the grid. | One path runs until it is stuck, with six ways out of a cell. |
| Square · 1:38 · [how it works](https://github.com/amazeing-maze/amazeing/blob/HEAD/docs/reference/algorithms.md#dfs) | Hexagon · 0:23 · [how it works](https://github.com/amazeing-maze/amazeing/blob/HEAD/docs/reference/algorithms.md#dfs) |

| A* with Manhattan | A* with Octile |
|:---:|:---:|
| [![A* with the manhattan guess halfway across a square maze](https://img.youtube.com/vi/LkxyikxTX6Y/mqdefault.jpg)](https://www.youtube.com/watch?v=LkxyikxTX6Y) | [![A* with the octile guess halfway across a hexagon maze](https://img.youtube.com/vi/MRt7X6JGDuo/mqdefault.jpg)](https://www.youtube.com/watch?v=MRt7X6JGDuo) |
| Counts rows and columns to the goal, as if no wall stood there. | Guesses the steps, with diagonal moves allowed. |
| Square · 0:22 · [how it works](https://github.com/amazeing-maze/amazeing/blob/HEAD/docs/reference/algorithms.md#heuristics) | Hexagon · 0:53 · [how it works](https://github.com/amazeing-maze/amazeing/blob/HEAD/docs/reference/algorithms.md#heuristics) |

## Try them

These open the browser app on a maze of the same kind, not the one filmed.

- [A square maze for A*](https://amazeing-maze.github.io/amazeing/app/#code=square;41x61;dfs;seed=42;start=0,0&solve=a-star): on **Solve**, change **Heuristic** and compare **Visited**.
- [A hexagon maze for A*](https://amazeing-maze.github.io/amazeing/app/#code=hexagon;31x41;dfs;seed=42;start=0,0&solve=a-star): the same, with six ways out of a cell.
- [A maze with five starts](https://amazeing-maze.github.io/amazeing/app/#code=square;41x61;dfs;seed=42;start=6,6/6,54/18,18/30,12/36,42): on **Build**, click **Watch**.

All but the first two videos are from 2025, so the app in them looks different.
