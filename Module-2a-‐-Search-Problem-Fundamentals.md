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

2. Actions / Successor Function ($Actions(s) $): The set of all legal moves or decisions available to the agent when in a given state $s$.
   * Example (Maze): Legal directional steps such as $Actions(s) \in \{\text{Up}, \text{Down}, \text{Left}, \text{Right}\}$.
   * Example (Chess): Moving a pawn, capturing a piece, or castling according to rules.
   * Example (Route Planning): Choosing which road to take or which direction to turn at an intersection.

3. Transition Model ($Result(s, a) $): A deterministic function that maps state $s$ and action $a$ to the resulting state $s'$.

   * Example (Maze): If the agent is at coordinates $(x, y)$ and takes action $\text{Right}$, the transition model yields state $(x+1, y)$.
   * Example (Chess): Board layout resulting from executing a selected legal move.

4. Goal Test Function ($IsGoal(s) $): A boolean function that evaluates whether a given state $s$ satisfies the problem's objective, indicating when the search process should terminate.
   * Example (Maze): Checking whether the current position equals the exit coordinates.
   * Example (Puzzle): Evaluating whether the current tile configuration matches the target solved pattern.
   * Example (Route Planning): Checking whether all required destination towns have been visited.

5. Path Cost Function ($C(p) $): A numeric scoring function that assigns a cumulative cost to a sequence of actions or state transitions along path $p$, allowing the agent to evaluate and compare alternative solutions to find the optimal route.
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
* Actions ($Actions(s) $): The choice of road segments available at the current intersection.
* Transition Model ($Result(s, a) $): The updated geographical position and travel state after driving down the chosen road.
* Goal Test ($IsGoal(s) $): Evaluating whether the vehicle has successfully visited all target towns on the itinerary.
* Path Cost Function ($C(p) $): Total cumulative distance traveled, driving time, or fuel consumed.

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

## 2.1 Purpose and Value of Toy Problems in AI

### 2.1.1 Definition and Role of Toy Problems
In Artificial Intelligence, a toy problem is a simplified, abstract problem designed specifically for research, teaching, and algorithm testing. Rather than capturing all the messy, unpredictable details of real-world environments, toy problems strip a domain down to its core mathematical essence.

Key benefits of toy problems include:
* Safe and Controlled Environment: Allows developers to test, debug, and understand search strategies on a small scale.
* Standardized Benchmarking: Provides common, universally understood problem setups to compare algorithm performance fairly.
* Problem Formulation Practice: Offers clear practice in defining states, actions, transition models, goal tests, and path costs.
* Scalability Foundation: Builds foundational insights that directly transfer to complex real-world domains such as robotics, industrial scheduling, and route navigation.

## 2.2 The Vacuum World Problem

### 2.2.1 Environment Setup and State Space Formalization
The Vacuum World consists of a minimal $1 \times 2$ grid featuring two locations: Square A (Left) and Square B (Right). 

The state representation is defined by three state variables:
1. Agent Location: The vacuum cleaner position $\text{Loc} \in \{\text{Square A}, \text{Square B}\}$.
2. Status of Square A: Dirt state $\text{Status}_A \in \{\text{Clean}, \text{Dirty}\}$.
3. Status of Square B: Dirt state $\text{Status}_B \in \{\text{Clean}, \text{Dirty}\}$.

The total discrete state space size $N_{\text{states}}$ is derived as:

$$\begin{alignat*}{4}
&& N_{\text{states}} &= |\text{Loc}| \times |\text{Status}_A| \times |\text{Status}_B| && \text{Cartesian product of independent state dimensions} \\
&& &= 2 \times 2 \times 2 && \text{2 location states } \times 2 \text{ dirt states for Square A } \times 2 \text{ dirt states for Square B} \\
&& &= 8 && \text{Total discrete states in the complete Vacuum World state space} \\
\end{alignat*}$$

### 2.2.2 Formal 5-Tuple Formulation
The Vacuum World search problem is defined as:
* Initial State ($s_0$): Any valid configuration of agent location and dirt status (e.g., Vacuum in Square A, Square A dirty, Square B dirty).
* Actions ($Actions(s) $): $Actions(s) \in \{\text{Left}, \text{Right}, \text{Suck}\}$.
* Transition Model ($Result(s, a) $):
  * Action $\text{Left}$: Moves agent to Square A (no effect if already in Square A).
  * Action $\text{Right}$: Moves agent to Square B (no effect if already in Square B).
  * Action $\text{Suck}$: Changes status of the agent's current square to Clean (no effect if already clean).
* Goal Test ($IsGoal(s) $): Evaluates to True when both Square A and Square B are Clean ($\text{Status}_A = \text{Clean} \land \text{Status}_B = \text{Clean}$). The final position of the vacuum agent is irrelevant.
* Path Cost ($C(p) $): Total number of actions executed in the solution sequence (each action has a step cost of $1$).

### 2.2.3 Environmental Formulations and Advanced AI Concepts
The Vacuum World can be extended to demonstrate key advanced AI paradigms:
* Fully Observable Model: The agent possesses complete state information. Algorithms like $A^*$ search compute the optimal action sequence to clean all squares.
* Partially Observable Model: The agent only senses the dirt status of its current square. This hides global state features and introduces concepts of uncertainty, internal memory, reward optimization, and active sensing.
* Stochastic / Non-Deterministic Dynamics: Introduces environmental randomness where actions may fail or dirt may spontaneously reappear, serving as a testbed for stochastic search and Reinforcement Learning (RL) policies.

## 2.3 The Sliding Eight Tile Puzzle Problem (8-Puzzle)

### 2.3.1 Environment Setup and Mechanics
The Sliding Eight Tile Puzzle (8-Puzzle) consists of a $3 \times 3$ grid containing 8 numbered tiles ($1$ through $8$) and $1$ empty/blank square. A tile adjacent to the blank square can be slid into the empty space.

The problem components are formulated as follows:
* State Representation: Grid position of each numbered tile ($1$ to $8$) and the blank square.
* Initial State ($s_0$): Any valid starting tile arrangement.
* Actions ($Actions(s) $): Sliding an adjacent neighboring tile into the empty square (equivalently, moving the blank space Up, Down, Left, or Right).
* Transition Model ($Result(s, a) $): The resulting $3 \times 3$ board layout after a tile slide.
* Goal Test ($IsGoal(s) $): Checking whether the board matches the target ordered configuration (e.g., tiles in sequence $1$ through $8$ with the blank square in the designated corner).
* Path Cost ($C(p) $): Total number of moves or tile slides executed.

### 2.3.2 State Space Complexity and Heuristic Evaluation
While simple to describe, the state space of the 8-Puzzle is significantly large. 

The mathematical derivation for the reachable state space size $N_{\text{reachable}}$ is given by:

$$\begin{alignat*}{4}
&& N_{\text{total}} &= 9! && \text{Total permutations of 9 distinct grid positions} \\
&& &= 362,880 && \text{Total mathematical board arrangements} \\
&& N_{\text{reachable}} &= \dfrac{N_{\text{total}}}{2} && \text{Parity constraint on sliding tile permutations} \\
&& &= \dfrac{362,880}{2} && \text{Applying } \dfrac{\cdot}{\cdot} \text{ fraction notation} \\
&& &= 181,440 && \text{Reachable state space size (> 180,000 configurations)} \\
\end{alignat*}$$

### 2.3.3 Significance in Artificial Intelligence
The complexity of the 8-Puzzle yields key theoretical insights:
* Intractability of Brute-Force: With over 180,000 reachable states, uninformed brute-force search is inefficient, highlighting the necessity of heuristic-driven search strategies.
* Heuristic Evaluation: Serves as a standard domain to measure heuristic accuracy and evaluate effective branching factors (number of expanded nodes).
* Cross-Domain Transfer: Techniques developed for sliding tile puzzles apply directly to real-world planning, scheduling, and route navigation problems.

