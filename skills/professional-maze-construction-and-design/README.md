# Professional Maze Construction & Design

**Skill ID:** professional-maze-construction-and-design  
**Version:** 1.0.0  
**Primary file:** [SKILL.md](SKILL.md)

## Purpose

This skill instructs an AI agent to construct and validate mazes as mathematical navigation systems before rendering them as visual puzzles.

It covers:

- Grid, cell, wall, passage, and graph representation.
- Recursive Backtracking (DFS), Randomized Prim, Randomized Kruskal, Wilson, Eller, and Recursive Division.
- Perfect, imperfect, braided, and multi-level maze topology.
- Dead-end, branching, intersection, route, and cycle analysis.
- BFS, DFS, and A* solving.
- Structural validation and solution verification.
- Age-aware visual and cognitive challenge design.
- SVG, HTML, PNG, and printable PDF output planning.

## When to use

Use this skill when an agent needs to:

- Generate a new maze from specified constraints.
- Explain or implement a maze-generation algorithm.
- Modify a maze's topology or difficulty.
- Verify whether a maze is solvable.
- Produce a solution path or answer key.
- Design a maze activity for a target age or ability band.
- Render a validated maze for print or digital use.

## Recommended workflow

1. Define the target audience and puzzle requirements.
2. Select a topology and generation algorithm.
3. Build the graph and wall representation.
4. Place start, goal, and any special mechanics.
5. Analyze structural complexity.
6. Solve and validate the maze.
7. Render from the validated graph.
8. Verify the rendered result and generate the answer key.

## Example prompt

> Create a printable A4 maze for children aged 6–7. Use randomized DFS, create a medium challenge with several meaningful dead ends, include a clear start and finish, validate the route, and provide a separate answer key.

## Important limitations

- Age bands and difficulty scores are initial design heuristics, not clinical or educational diagnoses.
- Actual difficulty depends on the child, familiarity, visual presentation, instructions, and solving context.
- A maze must be validated against its underlying graph; image inspection alone is insufficient.
- Special mechanics such as keys and doors require state-aware solving and validation.

## Directory conventions

Keep the operational agent instructions in SKILL.md. Add future supporting material in subdirectories only when needed:

    professional-maze-construction-and-design/
    ├── README.md
    ├── SKILL.md
    ├── references/
    ├── examples/
    └── scripts/

Do not add empty directories merely as placeholders.
