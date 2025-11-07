# TSP - Lab2 (brief description)

- I implemented two greedy functions for population generation and two versions of an evolutionary algorithm to solve the circular path problem (TSP).
- Both solutions are based on an evolutionary algorithm characterized by:
  `POPULATION_SIZE`: total number of individuals  
  `OFFSPRING_SIZE`: number of children per generation  
  `MUTATION_RATE`: probability of applying mutations to individuals instead of crossover
- For each algorithm I wrote a mutation function and a crossover function.

## Solution 1
### greedy_individual
- Nearest neighbour: starting from a given city, choose the closest unvisited city; a different starting city is used for each individual in `define_population`.
- Produces a closed circuit by appending the start city at the end.

### mutate
- The mutation has two modes: inversion mutation or insert mutation. Two random indices in the circuit are chosen; in the first mode the subsequence between them is reversed, in the second the city at the second index is moved next to the one at the first index.

### crossover
- The two parent circuits are reordered to start from city 0 to make them easier to compare.
- The child is built taking segments from the first parent up to a certain index, segments from the second parent up to a second index, or randomly chosen cities if the corresponding ones are already used; finally remaining cities from the first parent are added if available.
- The circular vector is then reordered so that the starting city matches the first parent's start to preserve diversity.

## Solution 2
### greedy_individual_2 (outward / return)
- Build two explicit legs (outward and return).
- Initialize with a start city and the city farthest from it.
- For each unvisited city evaluate all possible insertion positions in both the outward and the return leg and choose the insertion that minimizes the total tour cost.
- Keeps the outward/return structure explicit, consistent with deciding whether to visit a city on the outward trip or on the return.
- This solution was conceived for problems with asymmetric distance matrices to exploit that property.

### mutate_2
- Moves a city from the outward leg to the return leg or vice versa, placing it where it minimizes the leg cost.

### crossover_2
- Works similarly to the crossover in Solution 1.

## Comment
- I tested both solutions on GN problems and observed they perform similarly on small instances, but on larger problems the first solution is significantly more efficient.