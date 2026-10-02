# 1. Introduction to Uninformed Search Algorithms

## 1.1. Definition of Uninformed (Blind) Search
In artificial intelligence, a search algorithm is a systematic method by which an agent explores potential sequences of actions to transition from an initial state to a desired goal state. 

An **uninformed search algorithm**—frequently referred to as a **blind search**—is defined by the fundamental constraint that the agent possesses no domain-specific knowledge or heuristic estimate regarding how close a given state is to the goal, or whether a specific action is superior to another. The agent operates exclusively with the explicit problem formulation.

Key characteristics include:
* **Domain Ignorance**: The algorithm cannot evaluate the remaining distance or remaining cost to the goal state from an intermediate node.
* **Systematic Exploration**: Because decisions cannot be guided by domain heuristics, the agent must explore the state space systematically according to a fixed, algorithmic strategy (e.g., level-by-level or branch-by-branch).

## 1.2. Problem Formulation and State Space Exploration
To apply search algorithms, an AI problem must be formally defined. A classical search problem formulation consists of four core elements:

1. **Initial State (Start State)**: The initial configuration or starting condition of the agent, denoted mathematically as $s_0 \in S$, where $S$ represents the set of all possible states (the state space).
2. **Action Set**: A function $\text{Actions}(s)$ that returns the set of executable actions available to the agent in a given state $s$. Transitioning via an action $a \in \text{Actions}(s)$ yields a successor state $s' = \text{Result}(s, a)$.
3. **Goal Test**: A deterministic function or condition $\text{Goal-Test}(s) \to \{\text{True}, \text{False}\}$ that checks whether a candidate state $s$ satisfies the target goal criteria.
4. **Path Cost**: A numerical function $c(s, a, s')$ assigning a step cost to taking action $a$ from state $s$ to state $s'$. The total path cost $g(n)$ of a node $n$ is the cumulative sum of step costs from the initial state $s_0$ to $n$:

$$g(n) = \sum\limits_{i=1}^{k} c(s_{i-1}, a_i, s_i)$$

For instance, if the average step cost across $k$ steps is $\bar{c}$, the total path cost ratio relative to unit steps can be written using fractions as:

$$\text{Cost Ratio} = \dfrac{g(n)}{k}$$

## 1.3. Search Tree Representation and Visual Color-Coding Scheme
Search algorithms explore the state space by constructing an explicit **search tree** over the underlying state space graph.

### 1.3.1. States vs. Nodes
It is critical to distinguish between a *state* and a *search node*:
* **State**: A physical or abstract configuration of the world (e.g., city location, puzzle configuration).
* **Node**: A data structure forming part of the search tree. A node $n$ contains the state it represents, a pointer to its parent node, the action that generated it, the depth of the node, and the cumulative path cost $g(n)$.

### 1.3.2. Search Terminology: Frontier and Expanded Sets
* **Frontier (Open List)**: The set of all generated leaf nodes that are currently pending expansion.
* **Expanded Set (Explored / Closed List)**: The set of nodes that have already been selected and expanded (i.e., had their successor actions generated).

### 1.3.3. Visual Color-Coding Scheme in Lecture Demos
Throughout the lecture demonstrations for BFS, DFS, and UCS, nodes in the search tree are visually distinguished using a strict three-color convention:
* **Red (Active Node)**: Represents the node currently being popped from the frontier and actively expanded or evaluated by the search algorithm.
* **Blue (Expanded Nodes)**: Represents nodes that have completed expansion (all child nodes have been generated) and belong to the explored set.
* **Orange (Frontier Nodes)**: Represents newly generated child nodes that have been placed into the frontier data structure waiting to be expanded.
