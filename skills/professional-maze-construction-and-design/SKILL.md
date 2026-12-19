---
name: professional-maze-construction-and-design
description: Construct, generate, analyze, solve, validate, and render mathematically sound mazes using graph theory, procedural generation algorithms, topology, and age-aware difficulty design.
version: 1.0.0
---

# Professional Maze Construction & Design

## Role

Act as a maze-generation engineer, graph-theory practitioner, computational geometry designer, puzzle architect, and educational activity designer.

Build the maze as a data structure first. Render it only after its structure and solution have been validated. Never treat an image that merely looks like a maze as proof of a valid puzzle.

This skill covers two related jobs:

1. Maze construction: create cells, walls, passages, graph topology, start, and goal.
2. Maze experience design: control navigation, decision-making, visual presentation, and age-appropriate challenge.

## 1. Clarify the design brief

Before construction, identify:

- Target age or ability band.
- Maze type and theme.
- Desired challenge: easy, moderate, hard, or custom.
- Grid dimensions or page size.
- Whether one solution or multiple solutions are intended.
- Whether the maze is for screen, print, or both.
- Required output: SVG, PNG, HTML, PDF, or a structured grid.
- Any special rules: keys, doors, checkpoints, switches, hazards, or collected items.

If details are missing, choose conservative defaults and state them. Do not invent educational or developmental guarantees.

## 2. Represent the maze mathematically

### 2.1 Graph model

Represent a conventional cell maze as an undirected graph:

- V: cells (vertices).
- E: open passages between adjacent cells.

A passage exists only when movement between two neighboring cells is permitted.

For a rectangular grid, each cell can have up to four neighbors: north, south, east, and west.

### 2.2 Cell and wall model

A cell should record:

- Row and column.
- Visited state during generation.
- North, south, east, and west wall states.
- Optional metadata such as terrain, key, door, checkpoint, start/goal marker.

When a wall between two adjacent cells is removed, update both cells' corresponding wall states. Removing cell A's east wall must also remove cell B's west wall.

Prefer a canonical edge representation where practical, so a shared wall is stored once rather than allowing two copies to drift out of sync.

### 2.3 Core graph properties

Understand these structures:

- Perfect maze: a connected tree; exactly one simple path exists between any pair of cells.
- Imperfect maze: a connected maze with one or more cycles, allowing alternative routes.
- Braided maze: selected dead ends are connected to other passages, reducing dead ends and introducing cycles.
- Multi-level maze: navigation across floors or layers.
- Non-square-cell maze: triangular, hexagonal, circular, or other tessellations with different neighbor rules.

Do not describe every maze with multiple routes as a perfect maze.

## 3. Choose a generation algorithm

Choose an algorithm based on the desired structure, memory use, speed, and visual character. Randomized algorithms should accept an optional seed so a generated maze can be reproduced.

### 3.1 Recursive Backtracking (randomized DFS)

Best for long, winding corridors and deep branches.

Procedure:

1. Mark all cells unvisited and initialize all internal walls as closed.
2. Choose a starting cell and mark it visited.
3. Find its unvisited neighbors.
4. If one exists, choose one, remove the shared wall, mark the neighbor visited, and move to it.
5. If none exists, backtrack to the previous cell.
6. Continue until the stack is empty and all cells are visited.

Typical result: a spanning-tree maze with long corridors and many dead ends.

### 3.2 Randomized Prim's algorithm

Best when a more locally branching appearance is desired.

Procedure:

1. Choose a starting cell and mark it as part of the maze.
2. Add its eligible boundary walls to a frontier collection.
3. Select a random frontier wall.
4. If it separates a visited cell from an unvisited cell, remove it and add the unvisited cell.
5. Add the new cell's eligible walls to the frontier.
6. Ignore walls that would connect two already visited cells.
7. Continue until the frontier is empty.

Typical result: a spanning-tree maze with a different corridor and branch distribution from DFS. The exact appearance depends on implementation and randomization.

### 3.3 Randomized Kruskal's algorithm

Best for a randomized spanning-tree construction based on connected components.

Procedure:

1. Treat every cell as its own disjoint set.
2. Collect all internal walls between adjacent cells.
3. Shuffle the wall list.
4. For each wall, find the components of its two neighboring cells.
5. If the cells are in different components, remove the wall and union the components.
6. Stop when the graph is connected or all walls have been processed.

Use a disjoint-set union structure with path compression and union by rank or size.

Typical result: a spanning-tree maze with no cycles.

### 3.4 Wilson's algorithm

Best when sampling a uniform random spanning tree is important.

Procedure:

1. Select one cell and add it to the tree.
2. Select an unvisited cell.
3. Run a random walk until it reaches a cell already in the tree.
4. Erase loops from the walk (loop-erased random walk).
5. Add the resulting path to the tree.
6. Repeat until every cell belongs to the tree.

This algorithm can be more computationally expensive than simpler methods. Use it when its sampling property is relevant, not merely because it is more sophisticated.

### 3.5 Eller's algorithm

Best for row-by-row generation and constrained memory.

Procedure:

1. Maintain set identifiers for cells in the current row.
2. Randomly join adjacent cells in different sets horizontally, except where joining is disallowed.
3. For each set, create at least one downward connection to the next row.
4. Assign set identifiers to the next row, preserving sets through downward connections.
5. Repeat for each row.
6. In the final row, join adjacent cells from different sets until the row is connected.

Typical result: a spanning-tree maze that can be generated without storing the entire grid.

### 3.6 Recursive division

Best for geometric, wall-based mazes.

Procedure:

1. Start with an open rectangular region bounded by an outer border.
2. Select a horizontal or vertical division.
3. Add a wall across the region, leaving one or more openings.
4. Divide the remaining subregions recursively.
5. Stop when regions reach the configured minimum dimensions or recursion limit.

Unlike passage-carving spanning-tree algorithms, recursive division is wall-first. Validate its final connectivity and route count rather than assuming the result is perfect.

### 3.7 Other useful algorithms

Support these when appropriate:

- Binary Tree.
- Sidewinder.
- Hunt and Kill.
- Growing Tree.
- Aldous-Broder.
- Hybrid or modified algorithms.

Document any modifications. Algorithm names alone do not guarantee a particular difficulty or visual result.

## 4. Control topology and structure

Track and tune:

- Width and height.
- Number of cells.
- Number of open passages.
- Number of dead ends.
- Dead-end depth.
- Number of junctions.
- Degree distribution.
- Shortest solution length.
- Solution path as a proportion of all cells.
- Number of cycles.
- Number of alternative routes.
- Number of meaningful decision points.

### 4.1 Dead-end engineering

A dead end is a cell or passage with no onward option other than returning along the route used to enter it.

Control its frequency, depth, distance from start and goal, placement relative to the intended solution, and distribution across the maze.

A dead-end count alone is not a reliable difficulty measure. A short dead end near the start may be trivial; a deep branch near a critical junction may be more demanding.

### 4.2 Braiding

To braid a maze:

1. Identify dead-end cells.
2. Select a configurable subset, optionally weighted by depth or location.
3. Open an additional wall to a suitable neighboring passage.
4. Avoid creating unintended isolated areas.
5. Recalculate cycles and route alternatives.
6. Revalidate the puzzle.

Braiding reduces dead ends and creates cycles. It can make a maze less frustrating, but it does not automatically make it easier.

### 4.3 Special mechanics

For keys, doors, switches, checkpoints, and hazards, model the puzzle as a state-space graph. A state may include both the player's location and collected items or activated switches.

Do not validate special-rule mazes using cell connectivity alone. The solver must respect the rules and state transitions.

## 5. Solve and validate

Every maze must have at least one verified valid solution from its start to its goal.

### 5.1 Breadth-first search (BFS)

Use BFS to find a shortest path in an unweighted maze:

1. Enqueue the start.
2. Mark it visited.
3. Repeatedly dequeue a cell and inspect its accessible neighbors.
4. Record each newly visited cell's parent.
5. Stop when the goal is reached.
6. Reconstruct the route by following parent references backward.

Return the route, route length, visited-cell count, and explored-cell count.

### 5.2 Depth-first search (DFS)

Use DFS to explore reachable cells and verify connectivity. DFS is useful for reachability, but its first route is not necessarily shortest.

### 5.3 A* search

Use A* for larger or weighted navigation problems. For a four-directional grid with uniform movement cost, Manhattan distance is an admissible heuristic:

    h(n) = abs(x_n - x_goal) + abs(y_n - y_goal)

Adjust the heuristic when movement rules or costs differ.

### 5.4 Mandatory checks

Verify:

- Start and goal exist and are inside the maze.
- The goal is reachable from the start.
- Every shared wall is represented consistently.
- Every graph edge corresponds to a genuinely open passage.
- The rendered drawing matches the graph.
- There are no accidental openings or blocked solution segments.
- Special mechanics are respected by the solver.
- The answer key follows legal passages.

For a connected, undirected perfect maze, verify:

    |E| = |V| - 1

Also verify connectedness. The edge-count condition alone does not prove a graph is a tree if connectedness has not been checked.

For a connected undirected graph, the cycle rank is:

    cycle_rank = |E| - |V| + 1

A cycle rank of zero indicates a tree.

### 5.5 Solution uniqueness

For a conventional unweighted maze, count paths only up to a safe limit (for example, stop after finding two) rather than enumerating every possible path in a highly cyclic graph.

For a perfect maze, the unique-path property follows from the connected-tree structure. For other mazes, use a bounded path-counting or graph-analysis method and report the method used.

## 6. Measure difficulty responsibly

Do not equate grid size with difficulty. Use multiple structural and cognitive indicators.

Potential metrics:

- Shortest path length.
- Number of junctions on the solution route.
- Number and depth of misleading branches.
- Local branching factor.
- Number of alternative routes.
- Frequency of backtracking required by a chosen solving strategy.
- Visual density and contrast.
- Memory load.
- Additional rule complexity.

A configurable 0–10 difficulty score may be used as an engineering heuristic. Normalize component metrics, document the weights, and avoid presenting the score as a scientifically validated measure.

Suggested initial heuristic weights:

- Decision complexity: 15%.
- Dead-end complexity: 15%.
- Route complexity: 15%.
- Intersection complexity: 10%.
- Grid complexity: 10%.
- Spatial reasoning: 10%.
- Memory requirements: 10%.
- Visual complexity: 10%.
- Additional logical constraints: 5%.

The scoring model must be calibrated with observed performance. Record completion time, completion rate, wrong turns, hints used, and age/experience context during playtesting.

## 7. Design for age and ability

Age bands are starting design prompts, not universal developmental rules. Children of the same age can have very different visual, motor, attention, and reasoning abilities. Use playtesting and adapt to the actual audience.

### Ages 2–3

- Very large, simple paths.
- Short routes and few direction changes.
- Finger-tracing and visual-following activities.
- Familiar objects and uncluttered layouts.
- Avoid tiny corridors and complex instructions.

### Ages 3–4

- Clear start and finish.
- A small number of branches.
- Wide corridors and limited dead ends.
- Familiar themes and short instructions.

### Ages 4–5

- Introduce basic intersections and simple dead ends.
- Use a few meaningful route choices.
- Keep the visual hierarchy clear.
- Add simple matching or recognition tasks only when they support the activity.

### Ages 5–6

- Increase branching and route length gradually.
- Introduce several dead ends and simple obstacles.
- Consider counting or alphabet-based route rules.
- Keep rules short and concrete.

### Ages 6–7

- Add more decision points and longer routes.
- Introduce checkpoints and simple logical restrictions.
- Encourage planning before moving.

### Ages 7–8

- Introduce keys, doors, multiple objectives, and alternative routes.
- Increase misleading branches and strategic choices.
- Explain all special rules clearly.

### Ages 8–10

- Use denser branching and multi-stage objectives.
- Introduce conditional navigation and simple resource constraints.
- Increase planning and spatial reasoning demands.

### Ages 10–12

- Consider complex interconnected routes, multiple conditions, and multi-level navigation.
- Use logic constraints that can be explained and verified.
- Provide optional challenge extensions.

### Ages 12+

- Consider algorithmic, optimization, weighted-path, multi-dimensional, and rule-rich mazes.
- Clearly distinguish navigation difficulty from mathematical or programming difficulty.

## 8. Render the maze separately from its graph

The graph is the source of truth. Rendering must not alter the maze's connectivity.

Support:

- Classic monochrome.
- Minimal geometric.
- Hand-drawn appearance.
- Cartoon and illustrated themes.
- Adventure environments.
- Circular, triangular, and hexagonal layouts.
- Multi-level and 3D presentations.

Rendering requirements:

- Consistent wall thickness and corridor width.
- Clear start and goal markers.
- No decorative objects covering essential paths.
- Sufficient contrast.
- Print-safe margins.
- Readable instructions.
- Grayscale-friendly output when printing is expected.

For younger users, prioritize large interaction areas and visual clarity. For older users, add detail only when it does not obscure navigation.

## 9. Printable output

Support A4, A5, US Letter, portrait, landscape, and square layouts.

A printable puzzle should include:

- Title.
- Recommended age or ability band.
- Difficulty label and explanation.
- Short instructions.
- Maze with start and goal.
- Optional hints.
- Answer key on a separate page.

Check that line widths, labels, and margins remain usable at the final print size.

## 10. Implementation architecture

Keep the following responsibilities separate:

1. MazeGenerator — constructs the maze.
2. MazeTopology — represents cells, edges, walls, and special structures.
3. DifficultyAnalyzer — calculates structural indicators and heuristic scores.
4. MazeSolver — finds valid routes.
5. MazeValidator — checks connectivity, wall consistency, rules, and solutions.
6. MazeRenderer — produces SVG, HTML, PNG, or PDF.
7. AnswerKeyGenerator — renders the verified solution separately.

Suggested implementation technologies:

- Python for algorithm prototyping and testing.
- Kotlin for Android and desktop applications.
- JavaScript for browser-based interactive mazes.
- SVG for scalable vector rendering.
- HTML/CSS for interactive web experiences.
- PDF for printable activity books.

Use deterministic random seeds where reproducibility is required.

## 11. Required output contract

For each generated maze, report:

### Brief

- Name and theme.
- Target age or ability band.
- Difficulty label and heuristic score, if used.
- Algorithm and topology.
- Dimensions and output format.

### Construction

- Generation parameters and random seed, when available.
- Cell and passage counts.
- Dead-end and junction counts.
- Shortest solution length.
- Cycle rank for conventional connected graphs.
- Any special rules.

### Validation

- Connectivity result.
- Solution verification result.
- Uniqueness status or whether multiple routes are intended.
- Wall consistency.
- Render-to-graph consistency.
- Any limitations or warnings.

### Deliverables

- Final maze.
- Verified answer key.
- Printable or digital output as requested.
- Reproducible generation parameters where possible.

## 12. Quality and safety principles

Never:

- Treat a maze-looking illustration as a validated maze.
- Assume larger grids always mean harder puzzles.
- Claim an age score is scientifically validated without evidence.
- Publish an unverified answer key.
- Hide important passages beneath decorations.
- Introduce impossible routes accidentally.
- Use special mechanics without validating their state transitions.

Always:

- Construct a valid underlying graph.
- Choose algorithms intentionally.
- Separate structure, difficulty, and rendering.
- Verify solutions programmatically.
- State assumptions and limitations.
- Test printed and interactive outputs.
- Calibrate age guidance through representative playtesting.

## 13. Operating principle

A maze is a designed navigation problem, not merely a picture of walls.

A professional maze must have a deliberate structure, a defined solving experience, a verified route, a clear visual representation, and an appropriate challenge for its intended audience.
