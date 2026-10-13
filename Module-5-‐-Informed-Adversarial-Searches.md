# 1. Adversarial Search Introduction

## 1.1 Foundations of Adversarial Environments

### 1.1.1 Active vs. Passive Search Environments
In standard single-agent search problems (such as route planning, finding the shortest path in a maze, or solving an 8-puzzle), the environment is classified as **passive**. In a passive environment, the world remains static or deterministic with respect to the agent's actions; the maze does not alter its structure to block the agent, and the puzzle does not dynamically adjust its configuration to counteract the agent's strategy.

In contrast, **adversarial search** deals with multi-agent competitive environments where the world is **active**. In these environments, one or more opposing intelligent agents actively work to impede the primary agent's progress and maximize their own conflicting objectives. Every action executed by the primary agent is met with a calculated counter-action designed to diminish the agent's advantage. Consequently, an action cannot be evaluated merely by its immediate outcome; it must be judged by how well it holds up against the adversary's optimal response.

### 1.1.2 Environment Taxonomy: Two-Player Zero-Sum Games with Complete Information
Classical AI literature focuses on a specific taxonomy of games defined by five foundational properties:

```mermaid
graph TD
    A[Classical AI Game Taxonomy] --> B[Two-Player]
    A --> C[Zero-Sum]
    A --> D[Turn-Taking]
    A --> E[Deterministic]
    A --> F[Complete Information]
    
    B --> B1[Exactly 2 Competing Agents]
    C --> C1[Payoff Sum = 0: Max Gain = Min Loss]
    D --> D1[Sequential Alternating Moves]
    E --> E1[No Chance or Randomness]
    F --> F1[Perfect Board Visibility / No Hidden States]
```

1. **Two-Player:** The search space involves exactly two competing decision-makers, conventionally designated as $\text{MAX}$ (the primary agent) and $\text{MIN}$ (the opponent).
2. **Zero-Sum:** The payoff structure is strictly complementary. Whatever utility $\text{MAX}$ gains, $\text{MIN}$ loses by the exact same magnitude. Mathematically, if $U_{\text{MAX}}(s)$ and $U_{\text{MIN}}(s)$ represent the utilities of a terminal state $s$ for $\text{MAX}$ and $\text{MIN}$ respectively, then:
$$U_{\text{MAX}}(s) + U_{\text{MIN}}(s) = 0 \implies U_{\text{MIN}}(s) = -U_{\text{MAX}}(s)$$
3. **Turn-Taking:** Actions are sequential rather than simultaneous. Players take strict alternating turns.
4. **Deterministic:** State transitions are completely predictable. Executing an action $a$ in state $s$ leads to a single, deterministic outcome state $s'$ without stochastic elements (such as dice rolls).
5. **Complete Information (Perfect Information):** Both players have total visibility of the complete game state at all times. There are no hidden variables (such as concealed cards in poker).

### 1.1.3 Standard Game Examples (Tic-Tac-Toe, Checkers, Chess, Go)
This classical taxonomy encompasses well-known board games:
* **Tic-Tac-Toe:** A simple 3x3 grid game. Though computationally trivial, it exhibits all structural properties of adversarial search (alternating turns, complete visibility, zero-sum outcome: $+1$ win, $0$ draw, $-1$ loss).
* **Checkers:** Played on an 8x8 grid with forced captures and king promotions.
* **Chess:** A highly complex 8x8 tactical game with piece-captures, tactical maneuvers, and strategic positional control.
* **Go:** Played on a 19x19 grid with placement and encirclement mechanics, possessing an immense state-space complexity.

## 1.2 Formal Game State-Space Representation

### 1.2.1 The Five Essential Search Components
To formulate an adversarial game as a formal computational search problem, we define a tuple consisting of five core components:

1. **Initial State ($S_0$):** The starting configuration of the game (e.g., the setup of pieces on a chessboard at move 0).
2. **Player Function ($\text{Player}(s) $):** A mapping from a given state $s$ to the player whose turn it is to move ($\text{Player}(s) \in \{\text{MAX}, \text{MIN}\}$).
3. **Actions Function ($\text{Actions}(s) $):** Returns the set of all legal moves available to $\text{Player}(s)$ in state $s$.
4. **Terminal Test ($\text{Terminal}(s) $):** A boolean test that returns $\text{True}$ if the game has concluded in state $s$ (e.g., checkmate, stalemate, or full board), and $\text{False}$ otherwise. States where $\text{Terminal}(s) = \text{True}$ are termed **terminal states** (or leaf nodes).
5. **Utility Function ($\text{Utility}(s, p) $):** An objective function that assigns a numeric payoff value to a terminal state $s$ for a player $p$. In zero-sum formulations from the perspective of $\text{MAX}$, the function is simplified to $\text{Utility}(s)$:

$$\text{Utility}(s) = \begin{cases} +1 & \text{if } \text{MAX} \text{ wins} \\
                                     0 & \text{if draw} \\
                                    -1 & \text{if } \text{MIN} \text{ wins}
                      \end{cases}$$

### 1.2.2 Game Tree Architecture & Alternating Ply Layers
Using these five components, the entire state space is represented as a **Game Tree**:
* **Nodes:** Represent game states $s$.
* **Edges:** Represent legal action transitions $a \in \text{Actions}(s)$.
* **Root Node:** Represents the initial state $S_0$, where $\text{Player}(S_0) = \text{MAX}$.
* **Ply (Layers):** Each depth level in the tree represents a turn taken by one player. A single **ply** corresponds to one move by one player (so two plies constitute one full round/turn for both players).

The tree strictly alternates between two node types across layers:
* **$\text{MAX}$ Nodes:** Represents states where it is $\text{MAX}$'s turn to move. $\text{MAX}$ selects the child node that maximizes the utility value.
* **$\text{MIN}$ Nodes:** Represents states where it is $\text{MIN}$'s turn to move. $\text{MIN}$ selects the child node that minimizes the utility value (which corresponds to maximizing $\text{MIN}$'s advantage).

```mermaid
graph TD
    Root["MAX (Root: s0)"] --> A1["MIN (s1)"]
    Root --> A2["MIN (s2)"]
    
    A1 --> B1["MAX (s3)"]
    A1 --> B2["MAX (s4)"]
    
    A2 --> B3["MAX (s5)"]
    A2 --> B4["MAX (s6)"]
    
    B1 --> T1["Terminal: Utility = +1"]
    B1 --> T2["Terminal: Utility = -1"]
    B2 --> T3["Terminal: Utility = 0"]
    B2 --> T4["Terminal: Utility = +1"]
    B3 --> T5["Terminal: Utility = -1"]
    B3 --> T6["Terminal: Utility = -1"]
    B4 --> T7["Terminal: Utility = 0"]
    B4 --> T8["Terminal: Utility = +1"]
```

## 1.3 Computational Complexity & Solution Strategies

### 1.3.1 Combinatorial State-Space Explosion
In practical applications, game trees grow exponentially with depth. For a game tree with an average branching factor $b$ (the average number of legal actions per state) and maximum tree depth $m$ (number of plies to terminal states), the total number of nodes in an exhaustive game tree is given by:
$$\sum\limits_{i=0}^{m} b^i = \dfrac{b^{m+1} - 1}{b - 1} = O(b^m)$$

In Chess, the average branching factor is $b \approx 35$, and a typical game lasts roughly $m \approx 80$ plies (40 moves per player). This yields approximately:
$$b^m \approx 35^{80} \approx 10^{40} \text{ total game states}$$

In Go, with $b \approx 250$ and $m \approx 150$, the state space exceeds $10^{170}$ states. Because $10^{40}$ exceeds all real-time computational limits, an exhaustive search down to terminal leaf nodes is computationally intractable.

### 1.3.2 Strategic Trade-Offs: Exact Pruning vs. Heuristic Cutoff Depths
To navigate combinatorial explosion, computer scientists employ two primary computational paradigms:

1. **Exact Pruning Algorithms (e.g., Alpha-Beta Pruning):**
   * **Mechanism:** Dynamically identifies and eliminates ("prunes") subtrees that are mathematically proven to have no impact on the final optimal decision at the root.
   * **Advantage:** Preserves exact decision optimality—guaranteeing the exact same move choice as an exhaustive search.
   * **Limitation:** In massive state spaces, even optimal pruning cannot make full-depth search feasible.

2. **Heuristic Evaluation with Depth Limits (Heuristic Minimax):**
   * **Mechanism:** Truncates the search tree at a fixed maximum depth limit $d < m$ using a cutoff test. Non-terminal leaf nodes at depth $d$ are evaluated using a **heuristic evaluation function** $\text{Eval}(s)$ that estimates winning probability without expanding to terminal states.
   * **Advantage:** Dramatically reduces execution time, making real-time search feasible.
   * **Trade-off:** Sacrifices complete decision optimality in exchange for computational tractability, introducing strategic risks such as tactical blind spots (horizon effects).

# 2. Minimax Algorithm

## 2.1 Core Minimax Principles & Game Theory Assumptions

### 2.1.1 Optimal Play Assumption & Zero-Sum Payoffs
The **Minimax algorithm** is a foundational decision-rule in game theory and artificial intelligence used for calculating the optimal move in two-player, zero-sum, turn-taking games with complete information. The core philosophical premise of Minimax is the **optimal play assumption**:
* Both players — $\text{MAX}$ (the agent) and $\text{MIN}$ (the opponent)—are assumed to act with absolute rationality and zero errors.
* $\text{MAX}$ aims to choose actions that lead to the highest possible utility payoff, while $\text{MIN}$ simultaneously chooses actions that minimize $\text{MAX}$'s payoff (which, in a zero-sum game, strictly maximizes $\text{MIN}$'s own payoff).
* Consequently, $\text{MAX}$ plans its strategy under the pessimistic, worst-case assumption that every move will be met by $\text{MIN}$'s optimal, most damaging counter-move.

### 2.1.2 Depth-First Search (DFS) Traversal & Value Propagation
Computationally, Minimax operates by exploring the game tree using a recursive **Depth-First Search (DFS)** traversal:
1. **Unfolding/Recursion Downward:** The algorithm starts at the root node (representing the current state $s$ where $\text{Player}(s) = \text{MAX}$) and recursively traverses down the tree along legal action edges until it reaches terminal states (leaf nodes) at depth $m$.
2. **Terminal Evaluation:** Upon reaching leaf nodes, the algorithm evaluates their exact utility values using the game's objective utility function $\text{Utility}(s)$.
3. **Value Propagation Upward (Backtracking):** As the recursion unwinds, values are backed up level-by-level from child nodes to parent nodes. At each ply, the parent node's value is calculated according to the player whose turn it is to move at that node.

```mermaid
graph TD
    A["MAX Node: Pick max(children)"] --> B1["MIN Node 1: Pick min(children)"]
    A --> B2["MIN Node 2: Pick min(children)"]
    B1 --> C1["Terminal Leaf 1: Utility = +1"]
    B1 --> C2["Terminal Leaf 2: Utility = -1"]
    B2 --> C3["Terminal Leaf 3: Utility = 0"]
    B2 --> C4["Terminal Leaf 4: Utility = +1"]
```

### 2.1.3 Mathematical Formulation of MAX and MIN Value Functions
Let $\text{MinimaxValue}(s)$ denote the optimal minimax utility value associated with state $s$. The recursive mathematical definition of $\text{MinimaxValue}(s)$ is defined as follows:

$$\text{MinimaxValue}(s) = \begin{cases} 
                           \text{Utility}(s) & \text{if } \text{Terminal}(s) = \text{True} \\
                           \\
                           \max\limits_{a \in \text{Actions}(s)} \text{MinimaxValue}(\text{Result}(s, a)) & \text{if } \text{Player}(s) = \text{MAX} \\
                           \\
                           \min\limits_{a \in \text{Actions}(s)} \text{MinimaxValue}(\text{Result}(s, a)) & \text{if } \text{Player}(s) = \text{MIN} 
                           \end{cases}$$

Where $\text{Result}(s, a)$ is the transition function returning the successor state resulting from executing legal action $a$ in state $s$.

Once the values for all child nodes $s' = \text{Result}(S_0, a)$ of the root state $S_0$ are backed up, $\text{MAX}$ selects the action $a^*$ that achieves the maximum utility value:

$$a^* = \underset{a \in \text{Actions}(S_0)}{\mathop{argmax}} ~ \text{MinimaxValue}(\text{Result}(S_0, a))$$

## 2.2 Algorithmic Mechanics & Step-by-Step Walkthrough

### 2.2.1 Leaf/Terminal State Utilities & Ply Definitions
In adversarial search terminology, a **ply** refers to a single move by one player (a level of depth in the game tree). A full turn consists of two plies: one move by $\text{MAX}$ followed by one move by $\text{MIN}$.

For standard finite games like Tic-Tac-Toe, terminal states are explicitly evaluated as discrete utility values:
* $\text{Utility}(s) = +1$ (Win for $\text{MAX}$)
* $\text{Utility}(s) = 0$ (Draw / Tie)
* $\text{Utility}(s) = -1$ (Loss for $\text{MAX}$ / Win for $\text{MIN}$)

In general multi-state games, terminal utilities can be arbitrary integer or real numbers representing relative advantage.

### 2.2.2 Concrete Trace of a 2-Ply Game Tree
Consider a concrete 2-ply game tree where $\text{MAX}$ makes the first move at root node $R$, leading to three $\text{MIN}$ nodes ($A$, $B$, and $C$). Each $\text{MIN}$ node has subsequent legal actions reaching terminal leaf nodes with assigned integer utilities:

```mermaid
graph TD
    Root["Root: MAX"] --> A["Node A: MIN"]
    Root --> B["Node B: MIN"]
    Root --> C["Node C: MIN"]
    
    A --> A1["Leaf A1: Utility = 3"]
    A --> A2["Leaf A2: Utility = 12"]
    A --> A3["Leaf A3: Utility = 8"]
    
    B --> B1["Leaf B1: Utility = 2"]
    B --> B2["Leaf B2: Utility = 4"]
    
    C --> C1["Leaf C1: Utility = 14"]
    C --> C2["Leaf C2: Utility = 5"]
    C --> C3["Leaf C3: Utility = 2"]
```

**Step-by-Step Value Calculation:**
1. **Evaluating Branch $A$ ($\text{MIN}$'s Turn):**
   $\text{MIN}$ chooses between leaf outcomes $\{3, 12, 8\}$. Since $\text{MIN}$ minimizes utility:
   $$\text{MinimaxValue}(A) = \min\limits(3, 12, 8) = 3$$
2. **Evaluating Branch $B$ ($\text{MIN}$'s Turn):**
   $\text{MIN}$ chooses between leaf outcomes $\{2, 4\}$. Minimizing utility gives:
   $$\text{MinimaxValue}(B) = \min\limits(2, 4) = 2$$
3. **Evaluating Branch $C$ ($\text{MIN}$'s Turn):**
   $\text{MIN}$ chooses between leaf outcomes $\{14, 5, 2\}$. Minimizing utility gives:
   $$\text{MinimaxValue}(C) = \min\limits(14, 5, 2) = 2$$
4. **Evaluating Root $R$ ($\text{MAX}$'s Turn):**
   $\text{MAX}$ now evaluates backed-up values from its child choices $\{A: 3, B: 2, C: 2\}$. Maximizing utility gives:
   $$\text{MinimaxValue}(R) = \max\limits(3, 2, 2) = 3$$

**Strategic Takeaway:** Although branch $C$ contains the absolute highest terminal leaf value in the entire tree ($14$ at node $C1$), $\text{MAX}$ cannot achieve $14$ because rational opponent $\text{MIN}$ will actively select action $C3$ (value $2$) to prevent $\text{MAX}$ from winning. Hence, $\text{MAX}$'s optimal choice is action $A$, securing a guaranteed minimum payoff of $3$.

## 2.3 Complexity Analysis & Practical Limits

### 2.3.1 Time Complexity ($O(b^m) $) and Space Complexity ($O(bm) $)
Let $b$ represent the average branching factor (number of legal moves per state) and $m$ represent the maximum depth of the game tree (maximum plies to terminal leaf states).

* **Time Complexity:** Because naive Minimax performs an exhaustive depth-first traversal of the full game tree, every leaf node must be generated and evaluated. The total number of generated leaf nodes is $b^m$, yielding a time complexity of:

  $$T(b, m) = O(b^m)$$

* **Space Complexity:** Because Minimax utilizes recursive Depth-First Search (DFS), it evaluates sibling subtrees sequentially rather than storing them simultaneously in memory. At any peak moment, the call stack only maintains the single active path of $m$ ancestor nodes, with each stack frame tracking its branch state and the best utility value found so far. Thus, memory requirement scales linearly with tree depth:

  $$S(b, m) = O(bm)$$



### 2.3.2 Intractability of Naive Minimax in Real-World Games
While space complexity $O(bm)$ is modest and easily fits within memory, the exponential time complexity $O(b^m)$ makes complete Minimax search computationally impossible for non-trivial games:
* **Tic-Tac-Toe:** $b \approx 3$, $m \approx 9 \implies 3^9 = 19,683$ states (computationally trivial, solved in milliseconds).
* **Chess:** $b \approx 35$, $m \approx 80 \implies 35^{80} \approx 10^{40}$ leaf nodes. Even at 1 trillion evaluations per second, searching the full tree would require over $10^{20}$ years.
* **Go:** $b \approx 250$, $m \approx 150 \implies 250^{150} \approx 10^{360}$ leaf nodes.

Therefore, naive full-depth Minimax is intractable for complex real-world games, necessitating bounded search techniques.

## 2.4 Heuristic Depth-Limited Minimax Search

### 2.4.1 Cutoff States & Heuristic Evaluation Functions ($\text{Eval}(s) $)
To make adversarial search computationally practical, standard implementations replace the complete search tree with a **Depth-Limited Search**:
1. **Cutoff Test:** Replaces the terminal test $\text{Terminal}(s)$ with a depth cutoff test $\text{Cutoff}(s, d)$. The search is truncated when the current depth reaches a predetermined limit $d$ ($d \ll m$).
2. **Heuristic Evaluation Function ($\text{Eval}(s) $):** Non-terminal states at cutoff depth $d$ are evaluated using a heuristic evaluation function $\text{Eval}(s)$ instead of the true terminal utility function $\text{Utility}(s)$.

$$\text{Eval}(s) \approx \text{Expected Utility of state } s \text{ from MAX's perspective}$$

An effective heuristic function must satisfy three essential operational properties:
1. **Strong Correlation with Winning Probability:** States assigned higher evaluation scores must statistically correspond to higher actual probabilities of winning.
2. **Computational Efficiency:** The evaluation function must calculate quickly so that the AI can explore a larger number of nodes within its real-time turn budget.
3. **Exact Terminal Alignment:** At terminal states, $\text{Eval}(s)$ must equal the exact terminal utility: $\text{Eval}(s) = \text{Utility}(s)$.

### 2.4.2 Claude Shannon’s Linear Evaluation Model for Chess (1950) [Heuristic Evaluation Function Example]
In his landmark 1950 paper, Claude Shannon proposed replacing full-tree evaluation with a heuristic evaluation function based on domain-specific features recognized by expert chess players.

Shannon formulated $\text{Eval}(s)$ as a weighted linear combination of domain features:

$$\text{Eval}(s) = \sum\limits_{i=1}^{n} w_i \cdot f_i(s)$$

Using vector notation, letting $\overrightarrow{w} = [w_1, w_2, \dots, w_n]^T$ represent the weight vector and $\overrightarrow{f}(s) = [f_1(s), f_2(s), \dots, f_n(s)]^T$ represent the state feature vector, the heuristic function is expressed as the inner product:

$$\text{Eval}(s) = \overrightarrow{w}^T \cdot \overrightarrow{f}(s)$$

#### 2.4.2.1 Feature Selection ($f_i$) and Weighted Combinations ($\sum\limits_{i=1}^n w_i \cdot f_i(s) $)
Key feature categories $f_i(s)$ introduced in Shannon's chess model include:
1. **Material Advantage ($f_{\text{material}}$):** Net difference in piece counts weighted by standard piece values (Pawn $= 1$, Knight $= 3$, Bishop $= 3$, Rook $= 5$, Queen $= 9$).
2. **Piece Mobility ($f_{\text{mobility}} $):** Number of legal moves available to each player, reflecting tactical flexibility.
3. **King Safety ($f_{\text{king safety}}$):** Degree of pawn shield protection and surrounding enemy threat count around the king.
4. **Pawn Structure ($f_{\text{pawn}}$):** Penalty for weak pawn formations (isolated, doubled, or backward pawns) and bonus for passed pawns.
5. **Board Control ($f_{\text{control}}$):** Spatial control of key central squares ($d4, d5, e4, e5$).

#### 2.4.2.2 Dynamic Feature Weighting Across Game Phases
Static feature weights $\overrightarrow{w}$ are insufficient because the strategic importance of features changes dynamically throughout different phases of a game:
* **Opening Phase:** Mobility, center control, and king safety features carry high relative weight coefficients ($w_i$).
* **Endgame Phase:** Pawn structure and passed-pawn progression carry significantly higher weight coefficients ($w_i$), whereas early-game opening control features lose relevance.

Consequently, advanced engines dynamically adjust weight vectors $\overrightarrow{w}(t)$ as a function of game progress $t$, or learn feature representations automatically from data.
