# Group Cellular Automata Lab (GCAL)

**Vahid Dabbaghian — Version 1.3**

[Launch the interactive laboratory](https://6680778vahid.github.io/group-cellular-automata/)

This browser-based research tool constructs cellular automaton matrices from lexicographically ordered finite permutation groups. It explores how local group-valued update rules produce global geometric patterns, Latin squares, pandiagonal Latin squares, and periodic orbits.

## Try an experiment

1. Choose a group (elementary abelian, cyclic, symmetric, dihedral, or custom permutation generators).
2. Choose a neighborhood size and number of left neighbors. Named variables map from left to right; the explicit `g[offset]` notation is also supported.
3. Enter a group-word update rule, such as `a*b*c^-1` for a three-element neighborhood or `a*b*c*d*e^-1` for five elements. Use `id` for the identity.
4. Generate the automaton. Inspect the matrix, Latin and pandiagonal properties, and orbit period. Export the image (PNG), matrix (CSV), or group ranks (CSV).

The default experiment uses (C₃)⁵, order 243, with the update rule abc⁻¹. For a larger experiment, try p = 5 and k = 5. The current app supports group order and row count up to 4,096 (subject to browser memory).

All computations run locally in the browser. No server or dependencies are needed; you can also download `index.html` and open it offline. Only run trusted, terminating code in the advanced JavaScript rule mode.

## Research reference

Dabbaghian, V., & Wu, T. (2015). Constructing Pandiagonal Latin Squares from Linear Cellular Automaton on Elementary Abelian Groups. *Journal of Combinatorial Designs*, 23(5), 216–228. [https://doi.org/10.1002/jcd.21414](https://doi.org/10.1002/jcd.21414).

Theorem 3.10 establishes pandiagonality for elementary abelian p-groups under the specified conditions on the λ-shifted update function. The application tests other groups and rules computationally rather than assuming these properties.

## Feedback

Researchers and students are welcome to report reproducible experiments, suggestions or bugs through GitHub Issues. Include the group, neighborhood, rule and number of rows.
