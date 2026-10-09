# 1. Optimality and Quality of Heuristics

The efficiency, runtime complexity, and memory requirements of heuristic search algorithms such as $A^\*$ depend heavily on the quality of the heuristic function employed. While admissibility guarantees that $A^\*$ will find an optimal solution, the choice of heuristic dictates how effectively the search space is pruned and how rapidly the search frontier contracts toward the goal state.

## 1.1 Role of Heuristics in $A^\*$ Search

### 1.1.1 Evaluation Function and Search Guidance

In $A^\*$ search, the node evaluation function $f(n)$ determines the priority of node expansion within the frontier queue. The function combines the known exact cost to reach node $n$ from the start state with an estimated cost to reach the goal state:

$$f(n) = g(n) + h(n)$$

where:
* $g(n)$ represents the exact path cost incurred from the initial start state $n_0$ to node $n$.
* $h(n)$ denotes the heuristic cost-to-go estimate from node $n$ to the nearest goal state $n_g$.

The heuristic function $h(n)$ acts as a search guidance mechanism, providing domain-specific estimates that direct the algorithm toward promising paths. A node $n$ is expanded during $A^*$ search only when its evaluated $f(n)$ value is minimal among all unexpanded nodes in the frontier.

### 1.1.2 Admissibility and Optimality Guarantees

To guarantee that $A^\*$ search returns an optimal (lowest-cost) path, the heuristic function $h(n)$ must be **admissible**. 

A heuristic $h(n)$ is defined as admissible if it never overestimates the true minimal cost to reach the goal state from node $n$. Mathematically, for every state $n$ in the search space:

$$h(n) \le h^*(n)$$

where $h^*(n)$ represents the true, optimal cost-to-go from node $n$ to the goal. Additionally, for any goal state $n_g$, an admissible heuristic satisfies $h(n_g) = 0$.

Under an admissible heuristic, $A^\*$ is guaranteed to yield an optimal solution path $C^\*$.

## 1.2 Heuristic Domination

### 1.2.1 Mathematical Definition of Domination

When choosing between multiple admissible heuristics for a given problem, the concept of **domination** provides a formal basis for comparison.

Given two admissible heuristics $h_1(n)$ and $h_2(n)$, heuristic $h_2$ **dominates** heuristic $h_1$ if and only if:

1. For all states $n$ in the search space, $h_2(n) \ge h_1(n)$.
2. For at least one state $n$, $h_2(n) > h_1(n)$ (ensuring that $h_1$ and $h_2$ are not identically equal).

Mathematically, domination establishes a partial ordering over the space of admissible heuristic functions. If both $h_1(n)$ and $h_2(n)$ are admissible and $h_2(n)$ dominates $h_1(n)$, then $h_2(n)$ is tighter (closer to $h^\*(n) $) and remains strictly admissible.

### 1.2.2 Impact on Node Expansions and Memory Frontiers

The primary theoretical and practical advantage of a dominating heuristic lies in node expansion savings and memory reduction:

An $A^\*$ implementation utilizing a dominating heuristic $h_2(n)$ will expand **no more nodes** than an $A^\*$ implementation utilizing $h_1(n)$.

The intuition behind this theorem follows directly from the definition of the evaluation function $f(n) = g(n) + h(n)$:
* A larger, more accurate heuristic value $h_2(n)$ increases the total objective value $f(n)$ for non-optimal or off-path nodes.
* Higher $f(n)$ values delay or completely eliminate the expansion of nodes that lie further from the optimal goal path.
* Consequently, a dominating heuristic narrows the search frontier earlier, consumes significantly less memory for open node storage, and shrinks the total explored search tree.

### 1.2.3 Case Study: Misplaced Tiles vs. Manhattan Distance in the 8-Tile Puzzle

Consider the 8-tile puzzle domain, consisting of a $3 \times 3$ grid with 8 numbered tiles and one blank space.

We evaluate two classic handcrafted heuristics:

1. **Misplaced Tiles ($h_1$)**: The count of non-blank tiles currently not residing in their target goal positions.
2. **Manhattan Distance ($h_2$)**: The sum of horizontal and vertical grid distances (taxicab distance) for each tile from its current position to its goal position.

Let $\overrightarrow{p}_i = (x_i, y_i)^T$ denote the current grid coordinates of tile $i$, and let $\overrightarrow{p}_i^{\text{goal}} = (x_i^{\text{goal}}, y_i^{\text{goal}})^T$ denote its target goal coordinates.

The two heuristics are expressed mathematically as:

$$h_1(n) = \sum\limits_{i=1}^{8} \mathbb{I}\left( \overrightarrow{p}_i(n) \ne \overrightarrow{p}_i^{\text{goal}} \right)$$

$$h_2(n) = \sum\limits_{i=1}^{8} \left( \left| x_i(n) - x_i^{\text{goal}} \right| + \left| y_i(n) - y_i^{\text{goal}} \right| \right)$$

For any single tile $i$ that is misplaced ($\overrightarrow{p}_i(n) \ne \overrightarrow{p}_i^{\text{goal}}$), moving tile $i$ to its goal position requires at least $1$ grid move, but in general requires $\left| x_i(n) - x_i^{\text{goal}} \right| + \left| y_i(n) - y_i^{\text{goal}} \right| \ge 1$ moves.

Thus, for every individual state $n$:

$$\begin{alignat*}{4}
&& h_2(n) &= \sum\limits_{i=1}^{8} \left( \left| x_i(n) - x_i^{\text{goal}} \right| + \left| y_i(n) - y_i^{\text{goal}} \right| \right) && \\
&& &\ge \sum\limits_{i=1}^{8} \mathbb{I}\left( \overrightarrow{p}_i(n) \ne \overrightarrow{p}_i^{\text{goal}} \right) && \text{Since grid move count } \ge 1 \text{ for each misplaced tile} \\
&& &= h_1(n) && \\
\end{alignat*}$$

Because $h_2(n) \ge h_1(n)$ across all states $n$ and strictly exceeds $h_1(n)$ whenever any tile is more than one step away from its goal, **Manhattan Distance ($h_2$) strictly dominates Misplaced Tiles ($h_1$)**. In practice, $A^\*$ guided by Manhattan Distance expands dramatically fewer nodes than $A^*$ guided by Misplaced Tiles.

## 1.3 Performance Metrics and Design Trade-Offs

### 1.3.1 Effective Branching Factor ($b^\*$)

To quantify the efficiency gain provided by a heuristic function, AI researchers use the **Effective Branching Factor ($b^\*$)**.

If an $A^\*$ search expands a total of $N$ nodes to find a goal state located at depth $d$, the effective branching factor $b^*$ is defined as the branching factor that a uniform tree of depth $d$ would require to contain $N + 1$ total nodes.

The mathematical relation governing $b^*$ is given by the geometric series:

$$N + 1 = 1 + b^\* + (b^\*)^2 + \dots + (b^\*)^d = \sum\limits_{k=0}^{d} (b^\*)^k$$

If $d$ is large, this relation can be approximated using the closed-form sum of a geometric series:

$$\begin{alignat*}{4}
&& N + 1 &= \sum\limits_{k=0}^{d} (b^\*)^k && \\
&& &= \dfrac{(b^\*)^{d+1} - 1}{b^\* - 1} && \text{Applying geometric sum formula } \sum\limits_{k=0}^{d} r^k = \dfrac{r^{d+1}-1}{r-1} \\
\end{alignat*}$$

For an unguided brute-force search on a domain like the 8-tile puzzle, the physical branching factor is $b \approx 10$.
* A weak heuristic (such as Misplaced Tiles) may reduce the effective branching factor to $b^\* \approx 6$.
* A strong, dominating heuristic (such as Manhattan Distance or pattern databases) can reduce $b^\*$ down to $2$ or even $1.5$.

Because total expanded nodes scale exponentially with depth ($O((b^\*)^d) $), even a modest reduction in $b^*$ results in **exponential time and memory savings** during search.

### 1.3.2 Computational Cost vs. Expansion Savings Trade-Off

Although a dominating heuristic minimizes the number of node expansions, computing a more informed heuristic function at each node often requires additional CPU cycles and memory.

This yields a fundamental design trade-off in intelligent search:

$$\text{Total Search Time} = \underbrace{N}_{\text{Total Nodes Expanded}} \times \quad \underbrace{T_{\text{eval}}}_{\text{Time to Compute } h(n) \text{ Per Node}}$$

1. **Weak Heuristics**: Have small $T_{\text{eval}}$, but result in large $N$, leading to high overall runtime and potential memory exhaustion.
2. **Complex Dominating Heuristics**: Drastically reduce $N$, but require higher $T_{\text{eval}}$ per node.

A heuristic is effective in practice only if the time saved by avoiding node expansions outweighs the time spent calculating the heuristic value.

## 1.4 Bounded Suboptimality with Weighted $A^*$ Search

### 1.4.1 Evaluation Function for Weighted $A^*$ Search

In many practical AI applications (such as real-time robotics or large-scale routing), finding a strictly optimal path is less critical than finding a near-optimal path quickly. 

**Weighted $A^*$ Search** modifies the standard $A^*$ evaluation function by introducing a weight parameter $w > 1$ that inflates the heuristic term:

$$f_w(n) = g(n) + w \cdot h(n), \quad \text{where } w > 1$$

By amplifying the influence of $h(n)$, Weighted $A^*$ prioritizes goal-directed exploration, causing the algorithm to behave more like a greedy best-first search and significantly accelerating convergence to a goal state.

### 1.4.2 Bounded Suboptimality Guarantee ($w$-optimality)

Because $w > 1$, $f_w(n)$ overestimates the true minimum cost, forfeiting strict admissibility. However, Weighted $A^\*$ provides a mathematically proven **bounded suboptimality guarantee**:

If $h(n)$ is an admissible heuristic and $C^\*$ is the optimal solution path cost, the cost $C$ of the path found by Weighted $A^\*$ is bounded by:

$$C \le w \cdot C^\*$$

This property is known as $w$-optimality (or bounded suboptimality). It guarantees that the solution returned will be no worse than $w$ times the optimal cost.

### 1.4.3 Magnification Effects of Heuristic Quality

Weighted $A^\*$ magnifies both the strengths and weaknesses of the underlying heuristic function:

* **High-Quality Heuristic**: Provides accurate cost estimates close to $h^\*(n)$. When paired with Weighted $A^\*$, even a small weight $w$ (e.g., $w = 1.2$) yields massive runtime speedups while keeping the solution cost $C$ extremely close to $C^\*$.
* **Low-Quality Heuristic**: Poor guidance requires a large weight $w$ to see meaningful expansion reductions, which drastically increases the bound $w \cdot C^\*$ and risks severe solution degradation.

Thus, strong heuristic quality remains essential even when strict optimality is relaxed.
