# Interactive Branch-and-Bound Solver

An interactive web app that solves an Integer Programming problem with the Branch-and-Bound algorithm and visualizes the search tree.

## Features
- Displays the objective function and constraints (editable)
- Solves and displays the LP relaxation
- Branch-and-Bound implemented from scratch: branching on the most fractional variable, bounding, and pruning
- Dynamically generated search tree (pending, branched, integer, infeasible, and pruned nodes)
- Step-by-step execution, animated run, instant solve, and a node inspector
- Final results: optimal integer solution, objective value, and number of explored nodes

## Run
Open `index.html` in a browser. No build step or dependencies.

## Files
- `index.html`: the whole application (HTML, CSS, JavaScript)
