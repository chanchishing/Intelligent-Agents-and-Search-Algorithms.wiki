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

### 1.2.3. Admissibility Property ($h(n) \le h^*(n) $)

A heuristic function $h(n)$ is defined as **admissible** if it never overestimates the true minimal cost required to reach a goal state from node $n$.

1. **Formal Mathematical Definition**:
   Let $h^*(n)$ denote the true optimal path cost from node $n$ to $n_{\text{goal}}$. A heuristic $h(n)$ is admissible if and only if:

   $$\forall n \in S, \quad 0 \le h(n) \le h^*(n)$$

2. **Intuition**:
   * An admissible heuristic acts as an **optimistic lower bound** on the remaining path cost.
   * Because $h(n)$ is always lower bound optimistic ($h(n) \le h^*(n) $), search algorithms relying on admissible heuristics (such as $A^\*$ Tree Search) will never prematurely discard or bypass a true optimal path in favor of an apparently cheaper suboptimal one.
   * *Example*: Straight-line Euclidean distance $h\_{\text{Euclidean}}(n)$ between two spatial coordinates is strictly admissible for physical road navigation because no physical driving path can be shorter than a straight line. Thus, $h\_{\text{Euclidean}}(n) \le h^*(n)$ holds universally.

### 1.2.4. Consistency (Monotonicity) Property & Triangle Inequality ($h(n) \le c(n, n') + h(n') $)

A heuristic function $h(n)$ is defined as **consistent** (or **monotone**) if its estimates satisfy a local form of the **triangle inequality** across every edge in the state space graph.

1. **Formal Mathematical Definition**:
   For every node $n$ and every successor $n'$ generated by taking an action $a$ with step cost $c(n, n')$, consistency requires:

   $$h(n) \le c(n, n') + h(n')$$

2. **Triangle Inequality Intuition**:
   * In geometric terms, the estimated distance from $n$ directly to $n_{\text{goal}}$ ($h(n) $) cannot exceed the cost of taking a step to an intermediate neighbor $n'$ ($c(n, n') $) plus the estimated distance from $n'$ to $n_{\text{goal}}$ ($h(n') $).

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
   * **Elimination of Node Reopening**: When an $A^\*$ Graph Search algorithm uses a consistent heuristic, the first time $A^\*$ selects and expands a node $n$ from the open list, the accumulated path cost $g(n)$ is guaranteed to be the true minimal optimal cost to $n$.
   * As a result, once a node is placed on the **closed list** (explored set), $A^\*$ will never discover a shorter path to it later. Node reopening is completely eliminated, optimizing memory and execution efficiency.

# 2. Greedy Best-First Search

## 2.1. Algorithm Mechanics and Evaluation Strategy

### 2.1.1. Objective Function $f(n) = h(n)$
Greedy Best-First Search is an informed search strategy that evaluates nodes using solely a heuristic estimate of the remaining cost from node $n$ to the closest goal state. Its evaluation function $f(n)$ is defined as:

$$f(n) = h(n)$$

where $h(n): S \to \mathbb{R}_{\ge 0}$ estimates the cost of the optimal path from node $n$ to a goal.

Unlike Uniform-Cost Search, which minimizes accumulated past path cost $g(n)$, Greedy Best-First Search sets $g(n) \equiv 0$ within its selection metric. The algorithm operates under a "myopic" or "greedy" policy: at every expansion step, it selects the node that appears closest to the goal state, regardless of the effort or path cost required to reach node $n$ from the start state.

### 2.1.2. Frontier Management and Pure Heuristic Selection
Greedy Best-First Search can be formulated in two distinct algorithmic variants depending on how candidate states are tracked: **Tree Search** (which maintains only an Open List) and **Graph Search** (which maintains both an Open List and a Closed List). The standard operational protocol for the **Graph Search** variant relies on two primary data structures:

* **Open List (Frontier)**: A priority queue ordered strictly in ascending order of heuristic values $h(n)$. The node at the head of the queue possesses the smallest $h(n)$ value.
* **Closed List (Explored Set)**: A hash set storing state identifiers of previously expanded nodes to prevent cyclic re-expansions in graph search.

The operational expansion loop for Graph Search proceeds as follows:
1. **Selection**: Pop node $n$ with the minimal $h(n)$ from the Open List.
2. **Goal Test**: Evaluate whether $n$ satisfies the goal condition ($h(n) = 0$). If true, terminate and reconstruct the solution trajectory.
3. **Exploration**: Insert $n$ into the Closed List.
4. **Successor Generation**: For each child node $n'$ generated by valid actions at node $n$:
   * If $n'$ is neither in the Closed List nor already in the Open List, calculate $h(n')$ and insert $n'$ into the Open List.
   * If $n'$ is already in the Open List, retain the existing entry (since $h(n')$ is state-dependent and invariant to path cost).

## 2.2. Step-by-Step Simple Graph Execution Trace (Mermaid Diagrams)

### 2.2.1. Standard Node Color Scheme Legend
To track node state transitions throughout the execution trace, the following visual color convention is utilized across all Mermaid diagrams:

* **Active / Currently Expanded Node**: Yellow
* **Expanded Node (Closed List)**: Light Blue
* **Frontier Node (Open List)**: Orange
* **Goal Node**: Green

### 2.2.2. Step-by-Step Traversal Trace on a Simplified State Graph
Consider a search graph with Start state $S$, intermediate nodes $A, B, C$, and Goal state $G$. The heuristic values $h(n)$ and actual edge costs $c(n, n')$ are specified as follows:
* $h(S) = 10$
* $h(A) = 3$, $c(S, A) = 5$
* $h(B) = 8$, $c(S, B) = 1$
* $h(C) = 2$, $c(A, C) = 6$
* $h(G) = 0$, $c(A, G) = 10$, $c(B, G) = 2$

#### Step 0: Initialization
Node $S$ is expanded (Active). Successors $A$ and $B$ are generated and inserted into the Open List (Frontier).

```mermaid
graph TD
    classDef active fill:#fff2cc,stroke:#d6b656,stroke-width:2px;
    classDef frontier fill:#ffe6cc,stroke:#d79b00,stroke-width:2px;
    classDef unvisited fill:#ffffff,stroke:#333333,stroke-width:1px;

    S["S (h=10)"]:::active
    A["A (h=3)"]:::frontier
    B["B (h=8)"]:::frontier
    C["C (h=2)"]:::unvisited
    G["G (h=0)"]:::unvisited

    S -- "c=5" --> A
    S -- "c=1" --> B
    A -- "c=6" --> C
    A -- "c=10" --> G
    B -- "c=2" --> G
```

* **Open List**: $[A(h=3), B(h=8)]$
* **Closed List**: $\{S\}$

#### Step 1: Expansion of Node A
Node $A$ is selected from the Open List because $h(A) = 3 < h(B) = 8$. $A$ becomes Active, and its parent $S$ transitions to Expanded (Closed List). Successors $C$ and $G$ are added to the Open List.

```mermaid
graph TD
    classDef expanded fill:#dae8fc,stroke:#6c8ebf,stroke-width:2px;
    classDef active fill:#fff2cc,stroke:#d6b656,stroke-width:2px;
    classDef frontier fill:#ffe6cc,stroke:#d79b00,stroke-width:2px;
    classDef goal fill:#d5e8d4,stroke:#82b366,stroke-width:2px;

    S["S (h=10)"]:::expanded
    A["A (h=3)"]:::active
    B["B (h=8)"]:::frontier
    C["C (h=2)"]:::frontier
    G["G (h=0)"]:::frontier

    S -- "c=5" --> A
    S -- "c=1" --> B
    A -- "c=6" --> C
    A -- "c=10" --> G
    B -- "c=2" --> G
```

* **Open List**: $[G(h=0), C(h=2), B(h=8)]$
* **Closed List**: $\{S, A\}$

#### Step 2: Goal Selection and Termination
Node $G$ is selected from the Open List because $h(G) = 0$. $G$ is identified as the goal state, terminating the search.

```mermaid
graph TD
    classDef expanded fill:#dae8fc,stroke:#6c8ebf,stroke-width:2px;
    classDef frontier fill:#ffe6cc,stroke:#d79b00,stroke-width:2px;
    classDef goal fill:#d5e8d4,stroke:#82b366,stroke-width:2px;

    S["S (h=10)"]:::expanded
    A["A (h=3)"]:::expanded
    B["B (h=8)"]:::frontier
    C["C (h=2)"]:::frontier
    G["G (h=0)"]:::goal

    S -- "c=5" --> A
    S -- "c=1" --> B
    A -- "c=6" --> C
    A -- "c=10" --> G
    B -- "c=2" --> G
```

* **Returned Path**: $S \to A \to G$
* **Total Path Cost**: $g(G) = c(S, A) + c(A, G) = 5 + 10 = 15$

### 2.2.3. Failure Analysis: Suboptimal Trajectories & Local Optima Traps
The trace above highlights the core vulnerability of Greedy Best-First Search:
1. **Suboptimality**: The algorithm chose path $S \to A \to G$ with a cost of $15$ because $h(A) = 3$ appeared more promising than $h(B) = 8$. However, the optimal path is $S \to B \to G$ with a total cost of $c(S, B) + c(B, G) = 1 + 2 = 3$.
2. **Local Optima Traps**: If $h(n)$ provides inaccurate guidance (e.g., in a maze with a dead-end wall that physically points toward the target location), Greedy Best-First Search blindly follows decreasing $h(n)$ values into dead-ends.
3. **Absence of Cost-Based Backtracking**: Because $g(n)$ is ignored, accumulated travel expenses cannot force the algorithm to re-evaluate alternative branches until all lower- $h(n)$ paths are fully exhausted.

## 2.3. Theoretical Properties and Performance

### 2.3.1. Completeness in Finite Search Spaces
The completeness of Greedy Best-First Search depends critically on whether the Tree Search or Graph Search formulation is employed:
* **Tree Search Formulation (No Closed List)**: Incomplete. In state spaces whose underlying state graph contains cycles or infinite paths, Greedy Best-First Tree Search can enter infinite loops. Because it lacks a Closed List to track visited states, cyclic paths in the state graph unroll into infinite branches in the search tree (e.g., oscillating endlessly between states $A$ and $B$ if $h(A)$ and $h(B)$ remain lower than alternative frontier nodes).
* **Graph Search Formulation (With Closed List)**: Complete in finite state spaces. By maintaining a Closed List (Explored Set) of previously expanded state identifiers, duplicate state expansions are detected and pruned. This guarantees that the algorithm will not loop endlessly on cycles and will eventually examine all reachable states if a solution exists.

### 2.3.2. Time and Space Complexity ($O(b^m)$ Worst-Case vs. Best-Case Linear)
Let $b$ denote the maximum branching factor and $m$ denote the maximum depth of the state space:

* **Worst-Case Time Complexity**: $O(b^m)$. If the heuristic function is misleading, the search expands the entire search tree down to maximum depth $m$.
* **Worst-Case Space Complexity**: $O(b^m)$. All generated nodes must reside in memory within the Open List or Closed List.
* **Best-Case Complexity**: $O(b \cdot d)$, where $d$ is the depth of the optimal path. With an accurate heuristic, the search proceeds directly along the goal path, expanding $O(d)$ nodes with $b$ successors per level.

### 2.3.3. Sensitivity to Heuristic Quality and Relation to Beam Search
* **Sensitivity**: Search efficiency is entirely dependent on heuristic quality. Minor errors in relative heuristic rankings can cause exponential increases in node expansions.
* **Relation to Beam Search**: Beam Search is a memory-constrained variant of Greedy Best-First Search. Instead of retaining all generated nodes in the Open List, Beam Search restricts the Open List capacity to a fixed number $k$ (the "beam width"). Successors exceeding rank $k$ are permanently discarded, trading completeness for strict $O(k \cdot b)$ memory bounds.

