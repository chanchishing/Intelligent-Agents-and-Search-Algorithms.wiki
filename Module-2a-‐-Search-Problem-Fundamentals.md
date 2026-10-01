# 1. Introduction to Search Problems

## 1.1 Definition and Core Concepts of a Search Problem

### 1.1.1 Goal-Based Agents and Problem-Solving Environment
In artificial intelligence, an **agent** is an entity that perceives its environment through sensors and acts upon that environment through actuators. While simple reflex agents act purely on current percepts, a **goal-based agent** requires explicit goal information to guide its decisions when the correct action sequence depends on reaching a target state.

A **search problem** is a computational abstraction used by goal-based agents operating in a deterministic, fully observable, static, and discrete environment. In such an environment, the agent can consider the future consequences of a sequence of actions before executing them in the physical world.

The primary task of a goal-based agent facing a search problem is **problem-solving by search**:
1. **Formulate Goal**: The agent adopts a goal based on its current situation and performance measure. The goal specifies a set of desirable world states.
2. **Formulate Problem**: The agent determines the states and actions to consider, constructing an abstract state-space representation.
3. **Search**: The agent computationally explores sequences of hypothetical actions within its internal model to discover a path from its initial state to a goal state.
4. **Execution**: Once a valid path (solution sequence) is computed, the agent executes the planned actions sequentially in the real environment.

### 1.1.2 Search Space vs. State Space
A fundamental conceptual distinction in search problem design lies between the **State Space** and the **Search Space**:

* **State Space**: The graph of all possible environment configurations (states) reachable from any given starting point, connected by allowable transitions (actions). The state space represents the actual domain topology. Formally, if $S$ denotes the set of all valid configurations, the state space can be modeled as a directed graph $G = (V, E)$, where the set of vertices $V = S$ corresponds to environment states and the directed edges $E \subseteq V \times V$ correspond to valid state transitions resulting from deterministic actions.
* **Search Space**: The set of all candidate solution paths being explicitly constructed and evaluated by the search algorithm. While the state space is fixed by the physical or abstract domain definition, the search space is dynamically generated during the search process, often visualized as a **Search Tree** expanding outward from the initial state.

Because multiple different action sequences may lead to the exact same physical state (a phenomenon known as **path convergence** or **redundant paths**), a single environment state in the state space can correspond to infinitely many nodes in the unconstrained search space.

## 1.2 Search Trees and State Space Graphs

### 1.2.1 Search Nodes vs. Environment States
It is critical to distinguish between an **Environment State** and a **Search Node**:

* **Environment State**: Represents a physical or abstract configuration of the world (e.g., the current coordinates of a robot or a specific arrangement of tiles on a board). An environment state contains only the information needed to specify the current condition of the world.
* **Search Node**: A data structure created by the search algorithm to build and navigate the search tree. A search node $n$ is a specific point in the search tree, keeping track of the path taken to reach a given environment state.

Formally, a search node $n$ is defined as a data structure containing five primary attributes:
1. `n.STATE`: The environment state $s \in S$ to which the node corresponds.
2. `n.PARENT`: A pointer to the node $n'$ in the search tree that generated this node.
3. `n.ACTION`: The action $a \in Actions(s_{parent})$ applied to the parent's state to produce `n.STATE`.
4. `n.PATH-COST`: The total path cost $g(n)$, representing the sum of step costs along the path from the root node (initial state) to node $n$.
5. `n.DEPTH`: The distance (number of edges) from the root node to node $n$, defined recursively as $n.DEPTH = n.PARENT.DEPTH + 1$ with $root.DEPTH = 0$.

#### Mathematical Derivation of Cumulative Path Cost
Let $n_0, n_1, \dots, n_k$ be a sequence of nodes along a path in the search tree, corresponding to states $s_0, s_1, \dots, s_k$ and actions $a_1, a_2, \dots, a_k$. The step cost of transitioning from state $s_{i-1}$ to $s_i$ via action $a_i$ is denoted by $c(s_{i-1}, a_i, s_i)$.

The cumulative path cost $g(n_k)$ is derived recursively as follows:

$$
\begin{alignat*}{4}
&& g(n_k) &= g(n_{k-1}) + c(s_{k-1}, a_k, s_k) && \text{Recursive step cost formulation} \\
&& &= g(n_{k-2}) + c(s_{k-2}, a_{k-1}, s_{k-1}) + c(s_{k-1}, a_k, s_k) && \text{Expand parent path cost } g(n_{k-1}) \\
&& &= g(n_0) + \sum\limits_{i=1}^{k} c(s_{i-1}, a_i, s_i) && \text{Unroll summation from root node } n_0 \\
&& &= 0 + \sum\limits_{i=1}^{k} c(s_{i-1}, a_i, s_i) && \because g(n_0) = 0 \text{ for root node } n_0 \\
&& &= \sum\limits_{i=1}^{k} c(s_{i-1}, a_i, s_i) && \text{Final path cost expression}
\end{alignat*}
$$

#### Mathematical Mapping: Nodes vs. States
Let $\pi: N \to S$ be the projection mapping from the set of search nodes $N$ in the search tree to the set of environment states $S$. The mapping $\pi$ is **surjective** over reachable states (every reachable state corresponds to at least one node) but is **not injective** in general, because multiple distinct search nodes $n_1, n_2 \in N$ (representing distinct paths) can map to the exact same state $s \in S$:

$$
\pi(n_1) = \pi(n_2) = s \quad \text{where } n_1 \neq n_2
$$

### 1.2.2 Redundant Paths, Cycles, and Looping Concerns
When an agent expands a search tree over a state space graph, the structure of the underlying graph profoundly impacts search efficiency and termination guarantees.

#### Redundant Paths
A **redundant path** occurs when there are multiple distinct action sequences leading from state $s_0$ to state $s_k$. For instance, in a grid-world navigation problem, moving $\text{East} \to \text{North}$ yields the same environment state as moving $\text{North} \to \text{East}$. Without proper duplicate detection, the search tree exponentially replicates nodes representing identical states, inflating both time and space complexity.

#### Cycles and Looping
A **cycle** (or loop) exists in a state space graph if there is a non-empty sequence of actions $a_1, a_2, \dots, a_k$ that leads from a state $s$ back to itself ($s \to s_1 \to s_2 \dots \to s$).

If an unconstrained tree-search algorithm expands nodes without checking for repeated states along a path, a cycle generates an **infinite path** in the search tree:

$$
s_0 \to s_1 \to \dots \to s \to s_1 \to s \dots \to \infty
$$

This causes tree-search algorithms (such as Uninformed Depth-First Search) to enter infinite loops, rendering the algorithm **incomplete** even when the underlying state space is finite.

#### Graph-Search Strategy (Duplicate State Elimination)
To prevent infinite loops and eliminate redundant search effort, search algorithms incorporate a **closed list** (or **explored set**) alongside the **open list** (or **frontier**). This transition transforms a pure **Tree-Search** into a **Graph-Search**:

* **Frontier (Open List)**: The set of all leaf nodes currently generated but not yet expanded.
* **Explored Set (Closed List)**: The set of all environment states that have already been expanded.

When a node $n$ is selected for expansion, its state $n.STATE$ is added to the explored set. Any child node generated whose state is already present in either the explored set or the frontier is handled according to duplicate elimination rules (discarded or updated based on path cost optimality constraints), ensuring that no environment state is expanded more than once.
