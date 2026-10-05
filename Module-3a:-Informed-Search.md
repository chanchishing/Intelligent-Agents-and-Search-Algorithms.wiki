# 1. Introduction to Informed Search

## 1.1. Fundamentals of Informed Search & Heuristic Functions

### 1.1.1. Uninformed vs. Informed Search Paradigms

Search algorithms in Artificial Intelligence are broadly categorized into **uninformed (blind) search** and **informed (heuristic) search** based on whether the algorithm possesses domain-specific knowledge beyond the basic problem definition.

1. **Uninformed Search Paradigms**:
   * Algorithms such as Breadth-First Search (BFS), Depth-First Search (DFS), and Uniform Cost Search (UCS) navigate the state space systematically without any estimation of how far a given state is from the goal.
   * For example, Uniform Cost Search expands frontier nodes strictly in order of accumulated path cost $g(n)$ from the start state $n_{\text{start}}$. While UCS guarantees finding an optimal path, it explores nodes uniformly in all directions (concentric spheres of increasing cost), leading to exponential time and space complexity $O(b^d)$ or $O\left(b^{1 + \left\lfloor \dfrac{C^\*}{\epsilon} \right\rfloor}\right)$, where $b$ is the branching factor, $d$ is the depth, $C^*$ is the optimal path cost, and $\epsilon$ is the minimum action cost.

2. **Informed Search Paradigms**:
   * Informed search algorithms inject domain knowledge into the search process through a **heuristic function** $h(n)$.
   * Instead of exploring state space blindly and uniformly, an informed search agent prioritizes frontier states that appear most promising—specifically those estimated to be closer to a goal state.
   * By leveraging heuristics, informed search dramatically prunes the effective search space, reducing node expansions by orders of magnitude compared to uninformed search.

### 1.1.2. Definition and Role of Heuristic Function $h(n)$

A **heuristic function**, denoted as $h(n)$, is a domain-specific mapping that estimates the cost of the cheapest path from state node $n$ to a goal state $n_{\text{goal}}$:

$$h(n): S \to \mathbb{R}_{\ge 0}$$

where $S$ represents the set of all valid state space nodes.

Key operational characteristics of $h(n)$ include:
* **Quick Computation**: A heuristic must be computationally inexpensive to calculate at runtime; if evaluating $h(n)$ takes as long as searching the state space itself, the efficiency gain is lost.
* **Correlation with True Remaining Cost**: A quality heuristic tracks the actual remaining path cost $h^\*(n)$, where $h^\*(n)$ denotes the true cost of the optimal path from node $n$ to $n\_{\text{goal}}$.
* **Guidance Mechanism**: The value of $h(n)$ acts as a quantitative ranking function to sort candidate nodes in the search frontier (priority queue).

### 1.1.3. Concrete Domain Examples (Route Planning, Chess, 8-Puzzle)

The formulation of $h(n)$ depends directly on the physical or logical structure of the problem domain:

1. **Route Planning & GPS Navigation**:
   * In a road network graph where states represent physical coordinates $\overrightarrow{x}_n = (x_n, y_n)^T$, a common heuristic is the **Euclidean Distance** (straight-line distance) to the destination coordinates $\overrightarrow{x}\_{\text{goal}} = (x\_{\text{goal}}, y\_{\text{goal}})^T$:

     $$h\_{\text{Euclidean}}(n) = \left\| \overrightarrow{x}_n - \overrightarrow{x}\_{\text{goal}} \right\|_2 = \sqrt{(x_n - x\_{\text{goal}})^2 + (y_n - y\_{\text{goal}})^2}$$

   * Alternatively, in grid-based road maps restricted to cardinal movements (North, South, East, West), the **Manhattan Distance** is utilized:

     $$h\_{\text{Manhattan}}(n) = \left\| \overrightarrow{x}_n - \overrightarrow{x}\_{\text{goal}} \right\|_1 = |x_n - x\_{\text{goal}}| + |y_n - y\_{\text{goal}}|$$

2. **Game of Chess**:
   * A heuristic in adversarial board games estimates board favorability and winning potential.
   * In chess, $h(n)$ can measure positional control, such as **center square control** (counting the number of central squares $d4, d5, e4, e5$ controlled by the agent's pieces) or material balance evaluations. A state that controls the center squares receives a lower remaining cost estimate (higher priority) than a peripheral state.

3. **8-Tile Puzzle**:
   * In a $3 \times 3$ sliding tile puzzle, a baseline heuristic is the **Misplaced Tiles Count**, denoted as $h_1(n)$:

     $$h_1(n) = \sum\limits_{i=1}^{8} \mathbb{I}(\text{tile}_i \text{ is not in its goal position})$$

     where $\mathbb{I}(\cdot)$ is the indicator function returning $1$ if true and $0$ if false.
   * A more informative heuristic is the sum of Manhattan distances for all tiles to their respective target grid coordinates, denoted as $h_2(n)$:

     $$h_2(n) = \sum\limits_{i=1}^{8} \left( |x_i - x_{i,\text{goal}}| + |y_i - y_{i,\text{goal}}| \right)$$

## 1.2. Evaluation Functions and Mathematical Properties of Heuristics

### 1.2.1. Structure of Evaluation Function $f(n) = g(n) + h(n)$

In informed search algorithms, candidate nodes are evaluated and sorted in the search frontier using an **evaluation function** (also referred to as an **objective function**), denoted as $f(n)$.

The general structure of $f(n)$ combines past performance with future predictions:

$$f(n) = g(n) + h(n)$$

where:
* $g(n)$ is the **accumulated path cost** incurred to travel from the start state $n_{\text{start}}$ to node $n$.
* $h(n)$ is the **heuristic estimate** of the remaining path cost from node $n$ to $n_{\text{goal}}$.
* $f(n)$ represents the **total estimated cost** of the cheapest path constrained to pass through node $n$ from $n_{\text{start}}$ to $n_{\text{goal}}$.

Comparing search paradigms by objective function structure:
* **Uniform Cost Search (UCS)**: $f(n) = g(n)$ (purely historical cost, no forward estimate).
* **Greedy Best-First Search**: $f(n) = h(n)$ (purely forward heuristic estimate, ignores historical cost).
* **$A^*$ Search Algorithm**: $f(n) = g(n) + h(n)$ (balances historical path cost and forward heuristic estimate).

### 1.2.2. Goal State Evaluation ($h(\text{goal}) = 0$) and Non-Negativity ($h(n) \ge 0$)

To preserve sound search mechanics and mathematical guarantees, any heuristic function $h(n)$ must adhere to two fundamental baseline constraints:

1. **Goal State Boundary Condition**:

   $$h(n_{\text{goal}}) = 0$$

   * **Mathematical & Physical Meaning**: The estimated remaining cost at any goal state must evaluate precisely to zero, as no additional cost is required once the destination is reached. As an agent moves closer to $n_{\text{goal}}$, the heuristic value $h(n)$ monotonically decreases toward $0$.

2. **Non-Negativity Constraint**:

   $$\forall n \in S, \quad h(n) \ge 0$$

   * **Mathematical & Physical Meaning**: Edge costs $c(n, a, n')$ in state space graphs are non-negative ($c(n, a, n') \ge 0$). Consequently, estimated path costs cannot be negative, preventing artificial inflation of node priorities.

### 1.2.3. Admissibility Property ($h(n) \le h^*(n)$)

A heuristic function $h(n)$ is defined as **admissible** if it never overestimates the true minimal cost required to reach a goal state from node $n$.

1. **Formal Mathematical Definition**:
   Let $h^*(n)$ denote the true optimal path cost from node $n$ to $n_{\text{goal}}$. A heuristic $h(n)$ is admissible if and only if:

   $$\forall n \in S, \quad 0 \le h(n) \le h^*(n)$$

2. **Intuition for CS Graduates**:
   * An admissible heuristic acts as an **optimistic lower bound** on the remaining path cost.
   * Because $h(n)$ is always lower bound optimistic ($h(n) \le h^*(n)$), search algorithms relying on admissible heuristics (such as $A^*$ Tree Search) will never prematurely discard or bypass a true optimal path in favor of an apparently cheaper suboptimal one.
   * *Example*: Straight-line Euclidean distance $h_{\text{Euclidean}}(n)$ between two spatial coordinates is strictly admissible for physical road navigation because no physical driving path can be shorter than a straight line. Thus, $h_{\text{Euclidean}}(n) \le h^*(n)$ holds universally.

### 1.2.4. Consistency (Monotonicity) Property & Triangle Inequality ($h(n) \le c(n, n') + h(n')$)

A heuristic function $h(n)$ is defined as **consistent** (or **monotone**) if its estimates satisfy a local form of the **triangle inequality** across every edge in the state space graph.

1. **Formal Mathematical Definition**:
   For every node $n$ and every successor $n'$ generated by taking an action $a$ with step cost $c(n, n')$, consistency requires:

   $$h(n) \le c(n, n') + h(n')$$

2. **Triangle Inequality Intuition**:
   * In geometric terms, the estimated distance from $n$ directly to $n_{\text{goal}}$ ($h(n)$) cannot exceed the cost of taking a step to an intermediate neighbor $n'$ ($c(n, n')$) plus the estimated distance from $n'$ to $n_{\text{goal}}$ ($h(n')$).

3. **Mathematical Proof: Monotonic Non-Decreasing Sequence of $f(n)$**:
   When a heuristic is consistent, the evaluated total cost $f(n)$ along any path is guaranteed to be non-decreasing. We derive this algebraic property below:

$$\begin{alignat*}{4}
&& f(n') &= g(n') + h(n') && \text{By definition of evaluation function } f(n') && \\
&& &= g(n) + c(n, n') + h(n') && \because \text{Accumulated path cost } g(n') = g(n) + c(n, n') && \\
&& &\ge g(n) + h(n) && \because \text{Consistency condition } c(n, n') + h(n') \ge h(n) && \\
&& &= f(n) && \text{By definition of evaluation function } f(n) && \\
\end{alignat*}$$

   * **Algebraic Conclusion**: $f(n') \ge f(n)$ holds for all successor steps.

4. **Impact on Search Execution & Node Reopening**:
   * Consistency is a stronger condition than admissibility (every consistent heuristic with $h(n_{\text{goal}}) = 0$ is guaranteed to be admissible, but not all admissible heuristics are consistent).
   * **Elimination of Node Reopening**: When an $A^*$ Graph Search algorithm uses a consistent heuristic, the first time $A^*$ selects and expands a node $n$ from the open list, the accumulated path cost $g(n)$ is guaranteed to be the true minimal optimal cost to $n$.
   * As a result, once a node is placed on the **closed list** (explored set), $A^*$ will never discover a shorter path to it later. Node reopening is completely eliminated, optimizing memory and execution efficiency.
