# 1. Introduction to Search Problems

## 1.1 Definition and Core Concepts of a Search Problem

### 1.1.1 Goal-Based Agents and Systematic Exploration
In Artificial Intelligence, search is the systematic process of exploring possible sequences of choices to navigate from an initial state to a desired goal state. Rather than acting blindly or attempting haphazard trial-and-error, an intelligent agent formulates its task as a search problem to identify the most efficient sequence of actions before executing them.

Key real-world applications of search problems introduced in the course include:
* Grocery Shopping: Identifying the shortest, most efficient walking path through store aisles to collect required items while avoiding unnecessary aisles.
* Route Planning: Computing optimal navigational routes in apps like Google Maps based on distance, travel time, or fuel consumption.
* Game Playing: Determining legal tactical moves in games like chess to reach a winning board configuration.
* Maze Solving: Navigating an agent from a starting entry point through passages to an exit.

### 1.1.2 The 5 Core Components of a Search Problem
A search problem is formally specified by five foundational components:

1. Initial State ($s_0$): The starting condition or position where the agent begins its search.
   * Example (Maze): The entry location of the agent.
   * Example (Chess): The standard opening board configuration.
   * Example (Route Planning): The agent's current geographical location.

2. Actions / Successor Function ($Actions(s)$ ): The set of all legal moves or decisions available to the agent when in a given state $s$.
   * Example (Maze): Legal directional steps such as $Actions(s) \in \{\text{Up}, \text{Down}, \text{Left}, \text{Right}\}$.
   * Example (Chess): Moving a pawn, capturing a piece, or castling according to rules.
   * Example (Route Planning): Choosing which road to take or which direction to turn at an intersection.

3. Transition Model ($Result(s, a)$ ): A deterministic function that maps state $s$ and action $a$ to the resulting state $s'$.

   * Example (Maze): If the agent is at coordinates $(x, y)$ and takes action $\text{Right}$, the transition model yields state $(x+1, y)$.
   * Example (Chess): Board layout resulting from executing a selected legal move.

4. Goal Test Function ($IsGoal(s)$ ): A boolean function that evaluates whether a given state $s$ satisfies the problem's objective, indicating when the search process should terminate.
   * Example (Maze): Checking whether the current position equals the exit coordinates.
   * Example (Puzzle): Evaluating whether the current tile configuration matches the target solved pattern.
   * Example (Route Planning): Checking whether all required destination towns have been visited.

5. Path Cost Function ($C(p)$ ): A numeric scoring function that assigns a cumulative cost to a sequence of actions or state transitions along path $p$, allowing the agent to evaluate and compare alternative solutions to find the optimal route.
   * Example (Maze): Total physical distance or step count to reach the exit.
   * Example (Chess): Total number of moves required to achieve checkmate.
   * Example (Route Planning): Distance traveled, time spent, or energy/fuel consumed.

### 1.1.3 State Space and Problem Domain
The Initial State, Actions, and Transition Model together implicitly define the state space of a search problem. 

The state space represents the complete universe of all valid states or configurations that an agent can potentially occupy during search. The precise features included in a state definition depend strictly on the problem formulation:
* Maze: Set of all valid physical coordinates $(x, y)$ inside the maze grid.
* Chess: Set of all legal, reachable piece configurations on the $8 \times 8$ board.
* Route Planning: The agent's position on the road network, target destinations, and history of route segments traveled.

## 1.2 Concrete Example: Road Trip Route-Finding Problem

### 1.2.1 Problem Formulation using the 5-Tuple
To illustrate how a real-world scenario is formulated as a formal search problem, consider planning a road trip to visit a specific set of towns efficiently without wasting fuel or sitting in traffic.

The road trip search problem is structured as follows:
* Initial State ($s_0$): The starting location of the vehicle.
* Actions ($Actions(s)$ ): The choice of road segments available at the current intersection.
* Transition Model ($Result(s, a)$ ): The updated geographical position and travel state after driving down the chosen road.
* Goal Test ($IsGoal(s)$ ): Evaluating whether the vehicle has successfully visited all target towns on the itinerary.
* Path Cost Function ($C(p)$ ): Total cumulative distance traveled, driving time, or fuel consumed.

### 1.2.2 Path Cost Optimization and Resource Trade-offs
Let path $p$ be defined as a sequence of states and actions:
$$p = (s_0, a_1, s_1, a_2, s_2, \dots, a_k, s_k)$$

where $c(s_{i-1}, a_i, s_i)$ denotes the step cost of taking action $a_i$ from state $s_{i-1}$ to state $s_i$. 

The multi-step derivation for the total path cost $C(p)$ is expressed as:

$$\begin{alignat*}{4}
&& C(p) &= \sum\limits_{i=1}^{k} c(s_{i-1}, a_i, s_i) && \text{Definition of cumulative path cost as sum of step costs} \\
&& &= c(s_0, a_1, s_1) + c(s_1, a_2, s_2) + \dots + c(s_{k-1}, a_k, s_k) && \text{Explicit summation over all } k \text{ transitions} \\
\end{alignat*}$$

Depending on user or domain requirements, the step cost function $c(s_{i-1}, a_i, s_i)$ can prioritize different resource metrics:
* Distance-based cost: $c(s_{i-1}, a_i, s_i) = \text{miles or kilometers driven}$.
* Time-based cost: $c(s_{i-1}, a_i, s_i) = \text{travel duration accounting for traffic delays}$.
* Energy-based cost: $c(s_{i-1}, a_i, s_i) = \text{gallons of gasoline or kWh of electricity consumed}$.


# 2. Toy Problem Search Examples

Toy problems are simplified, concise, and well-defined abstractions of real-world search problems. They serve as essential benchmark environments for designing, testing, analyzing, and comparing search algorithms.

2.1 Vacuum World Problem

The Vacuum World is a discrete benchmark problem consisting of a fixed number of locations (typically 2 locations: $A$ and $B$) and a vacuum cleaner agent.

2.1.1 Environment States, Actions, and Transition Dynamics

1. State Definition:
An environment state $s$ must fully capture all relevant features of the physical configuration. In a 2-location Vacuum World, the state is specified by a tuple $(l, d_A, d_B)$, where:
- $l \in \{A, B\}$ denotes the current location of the vacuum agent.
- $d_A \in \{0, 1\}$ represents dirt status at location $A$ ($0 = \text{clean}$, $1 = \text{dirty}$).
- $d_B \in \{0, 1\}$ represents dirt status at location $B$ ($0 = \text{clean}$, $1 = \text{dirty}$).

2. State Space Cardinality:
The total number of distinct environment states $N_s$ is calculated by multiplying the number of possible values for each state variable:
$$N_s = |L| \times |D_A| \times |D_B| = 2 \times 2 \times 2 = 8$$

3. Action Space $Actions(s)$:
At any given state $s$, the agent can select from a discrete set of deterministic primitive actions:
$$Actions(s) = \{\text{Left}, \text{Right}, \text{Suck}\}$$

4. Transition Dynamics $Result(s, a)$:
The deterministic transition function $Result: S \times A \to S$ updates the state:
- Action $\text{Suck}$ sets the dirt variable of the current location to $0$:
$$Result((A, 1, d_B), \text{Suck}) = (A, 0, d_B)$$
- Action $\text{Right}$ moves the agent location to $B$ (if at $A$):
$$Result((A, d_A, d_B), \text{Right}) = (B, d_A, d_B)$$
- Boundary condition: If the agent attempts to move beyond boundary (e.g., $\text{Left}$ while at $A$), state remains unchanged:
$$Result((A, d_A, d_B), \text{Left}) = (A, d_A, d_B)$$

2.1.2 Goal Test and Optimal Path Objectives

1. Goal Test Function $IsGoal(s)$:
The goal test checks whether all locations are clean:

$$IsGoal((l, d_A, d_B)) = \begin{cases} \text{True} & \text{if } d_A = 0 \text{ and } d_B = 0 \\
                                        \text{False} & \text{otherwise}
                          \end{cases}$$

2. Path Cost Function $C(p)$:
Each individual action step carries a step cost $c(s, a, s')$. Assuming a uniform step cost model where $c(s, a, s') = 1$ for every action $a \in Actions(s)$, the total path cost $C(p)$ for a sequence of transitions $p = (s_0, a_1, s_1, a_2, \dots, a_k, s_k)$ is expressed as:

$$C(p) = \sum\limits_{i=1}^{k} c(s_{i-1}, a_i, s_i) = \sum\limits_{i=1}^{k} 1 = k$$

An optimal path $p^*$ minimizes $C(p)$ from the initial state $s_0$ to any state satisfying $IsGoal(s_k)$.

2.2 The 8-Puzzle (N-Puzzle)

The 8-Puzzle is a classic sliding-block puzzle played on a $3 \times 3$ grid containing 8 numbered tiles (1 through 8) and one blank space (represented by 0).

2.2.1 State Representation and Move Operations

1. State Representation:
A state $s$ is represented as a $3 \times 3$ matrix or a flattened $9$-element vector $\overrightarrow{s} = (t_0, t_1, t_2, t_3, t_4, t_5, t_6, t_7, t_8)$, where $t_i \in \{0, 1, 2, 3, 4, 5, 6, 7, 8\}$ without repetition.

2. Action Space:
Instead of modeling individual tile movements, the problem is formulated by tracking the sliding movement of the blank space itself. The action set is:
$$Actions(s) \subseteq \{\text{Up}, \text{Down}, \text{Left}, \text{Right}\}$$

3. Action Constraints:
The valid action set $Actions(s)$ depends on the grid coordinates $(r, c)$ of the blank tile $0$, where $r \in \{0, 1, 2\}$ and $c \in \{0, 1, 2\}$:
- $\text{Up}$ is valid if $r > 0$.
- $\text{Down}$ is valid if $r < 2$.
- $\text{Left}$ is valid if $c > 0$.
- $\text{Right}$ is valid if $c < 2$.

2.2.2 Branching Factor and Search Space Complexity

1. Total State Space Size:
The number of permutations of 9 distinct elements on a grid is $9! = 362,880$. However, due to parity constraints on inversions, the reachable state space is divided into two disjoint disconnected graph components of equal size. Thus, the total reachable state space size $N_{\text{reachable}}$ is:

$$\begin{alignat*}{4}
&& N_{\text{reachable}} &= \dfrac{9!}{2} && \text{Due to parity constraint on inversions} \\
&& &= \dfrac{362,880}{2} && \text{Evaluate factorial value} \\
&& &= 181,440 && \text{Total reachable states} \\
\end{alignat*}$$

2. Average Branching Factor $b$:
Depending on the position of the blank tile:
- Corner positions (4 locations): $2$ valid actions.
- Edge positions (4 locations): $3$ valid actions.
- Center position (1 location): $4$ valid actions.

The average branching factor $b$ is computed as the weighted expectation:

$$\begin{alignat*}{4}
&& b &= \dfrac{4 \cdot 2 + 4 \cdot 3 + 1 \cdot 4}{9} && \text{Sum weighted valid actions over grid positions} \\
&& &= \dfrac{8 + 12 + 4}{9} && \text{Simplify numerator} \\
&& &= \dfrac{24}{9} = \dfrac{8}{3} \approx 2.67 && \text{Exact fraction and decimal approximation} \\
\end{alignat*}$$

For an $N$-puzzle on a $K \times K$ grid where $N = K^2 - 1$, the state space grows factorially as $\dfrac{(K^2)!}{2}$. For the 15-puzzle ($4 \times 4$ grid), the reachable state space size is $\dfrac{16!}{2} \approx 1.04 \times 10^{13}$.

2.3 The 8-Queens Problem

The 8-Queens problem requires placing 8 chess queens on an $8 \times 8$ chessboard such that no two queens attack each other (i.e., no two queens share the same row, column, or diagonal).

2.3.1 Incremental Formulation vs. Complete-State Formulation

Search problems can be formulated under two distinct paradigmatic approaches:

1. Incremental Formulation:
- Initial State: An empty $8 \times 8$ board (0 queens placed).
- Operators/Actions: Add a single queen to any empty square on the board.
- Step-by-step growth: Each state expansion increases the number of placed queens by 1 until 8 queens are placed.

2. Complete-State Formulation:
- Initial State: All 8 queens are already placed on the board (e.g., one in each column or chosen randomly).
- Operators/Actions: Move an existing queen to another square within its column or row to reduce attack conflicts.
- Search Style: Fits local search algorithms (e.g., Hill Climbing, Simulated Annealing).

2.3.2 Search Space Sizing and Constraint Satisfaction

1. Naive Incremental State Space Size:
Placing 8 queens sequentially on 64 available squares without structural constraints yields a state space of size:
$$\prod\limits_{i=0}^{7} (64 - i) = \dfrac{64!}{(64 - 8)!} = \dfrac{64!}{56!} \approx 1.78 \times 10^{14} \text{ states}$$

2. Constrained Formulation (One Queen Per Column):
By incorporating the constraint that the $k$-th queen must be placed in the $k$-th column, each queen has 8 candidate rows in its designated column. The total state space size reduces dramatically:
$$N_{\text{col\_constrained}} = 8^8 = 16,777,216 \text{ states}$$

3. Permutation Formulation (One Queen Per Row & Column):
Assigning queen positions as a permutation vector $\overrightarrow{q} = (r_1, r_2, \dots, r_8)$ where $r_i \in \{1, 2, \dots, 8\}$ represents the row position in column $i$ (with no row repeated) reduces the state space further to:
$$N_{\text{permutation}} = 8! = 40,320 \text{ states}$$

This demonstrates how clever state abstraction and domain constraints drastically contract the effective search space.

2.4 Route-Finding and Navigation Problems

Route-finding problems model navigation tasks where an agent must find a path from a start location to a target location across a geographical or topological network.

2.4.1 Map Representation as a Weighted Graph

1. Topological Mapping:
The environment is formalized as a directed or undirected weighted graph $G = (V, E, w)$, where:
- $V = \{s_1, s_2, \dots, s_n\}$ is the set of vertices (representing cities, intersections, or landmarks).
- $E \subseteq V \times V$ is the set of edges (representing direct roads or connections).
- $w: E \to \mathbb{R}^+$ is a positive cost function mapping each edge $(s_i, s_j)$ to its non-negative step cost.

2. State Representation:
A search state $s \in V$ corresponds directly to a single vertex in the graph representing the agent's current location.

2.4.2 Path Cost and Step Cost Definitions

1. Step Cost $c(s, a, s')$:
The step cost $c(s, a, s')$ defines the cost incurred by applying action $a$ to transition from state $s$ to adjacent state $s'$:
$$c(s, a, s') = w(s, s')$$
Common physical metrics for step cost include geographical distance (in kilometers/miles), estimated travel time, or energy consumption.

2. Total Path Cost $C(p)$:
Given a sequence of vertices $p = (s_0, s_1, s_2, \dots, s_k)$ connected by valid edges, the cumulative path cost function $C(p)$ is computed using explicit summation:
$$C(p) = \sum\limits_{i=1}^{k} c(s_{i-1}, a_i, s_i) = \sum\limits_{i=1}^{k} w(s_{i-1}, s_i)$$

3. Monotonicity of Path Cost:
Since step costs are strictly positive ($w(s_i, s_j) > 0$), path cost is strictly monotonically non-decreasing with path length $k$:
$$C((s_0, \dots, s_k, s_{k+1})) = C((s_0, \dots, s_k)) + w(s_k, s_{k+1}) > C((s_0, \dots, s_k))$$
This property guarantees that extending a path cannot decrease its total cost, forming a cornerstone for optimal search algorithms like Uniform Cost Search and $A^*$ Search.
