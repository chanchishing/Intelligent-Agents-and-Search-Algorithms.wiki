# 1. State Search Problems and Configuration Formulation

## 1.1. Path Search vs. State (Configuration) Search

In traditional search algorithms (such as Breadth-First Search, Depth-First Search, or $A^*$ Search), the primary objective is to discover a sequence of state transitions—a path—from a designated initial state $s_0$ to a goal state $s_{goal}$. In these path search problems, the path itself constitutes the solution, and the total path cost $g(n)$ is a critical metric to minimize.

Conversely, a major class of optimization problems in Artificial Intelligence focuses strictly on finding a valid final state that satisfies a set of domain constraints or optimizes a given objective function. In these **State Search (or Configuration Search)** problems, the sequence of actions or transitions used to reach the goal state is entirely irrelevant. The search algorithm does not retain or evaluate the trajectory through the search space; it evaluates only the structural quality and validity of candidate configurations $s \in S$.

### 1.1.1. Path Search Paradigm

* **Solution Representation**: An ordered sequence of actions $\langle a_1, a_2, \dots, a_k \rangle$ leading from initial state $s_0$ to goal state $s_g$.
* **Evaluation Metric**: Path cost function $g(n) = \sum\limits_{i=1}^{k} c(s_{i-1}, a_i, s_i)$, where $c(s_{i-1}, a_i, s_i)$ represents the step cost of executing action $a_i$.
* **Primary Objective**: Answering the question *"How do we get to an optimal goal state from the starting state?"*
* **Memory Requirement**: Algorithms must maintain path histories (e.g., frontier queues or tree nodes) to reconstruct the action sequence upon termination.

### 1.1.2. State Search Paradigm

* **Solution Representation**: A single state configuration $s \in S$ representing a complete assignment of values to system variables.
* **Evaluation Metric**: Objective function $f(s)$ or heuristic evaluation function $h(s)$ assessing state quality or constraint satisfaction.
* **Primary Objective**: Answering the question *"What does an optimal or valid state configuration look like?"*
* **Memory Requirement**: Search algorithms operate directly on candidate states, typically storing only the current state (and potentially a small neighborhood), eliminating the need for search tree maintenance.

## 1.2. Formal Problem Formulation for Configuration Problems

To formally specify a configuration problem in local search optimization, we define the mathematical components governing the state space and evaluation criteria.

### 1.2.1. Core Mathematical Components

A configuration problem is formally defined by a triple $(S, G, f)$:

1. **State Space ($S$)**: The set of all possible complete encodings representing candidate configurations of the system.
2. **Goal Test ($G(s)$)**: A boolean function $G: S \to \{0, 1\}$ that evaluates whether a given state $s \in S$ satisfies all mandatory domain constraints:

$$
G(s) = \begin{cases} 1, & \text{if } s \text{ satisfies all constraints} \\
                     0, & \text{otherwise}
       \end{cases}
$$

3. **Objective / Heuristic Function ($f(s)$ or $h(s) $)**: A real-valued function $f: S \to \mathbb{R}$ mapping each state $s$ to a quantitative score. In minimization problems (such as constraint violation counting), $h(s)$ quantifies the degree of conflict in configuration $s$, where $h(s) = 0$ indicates a fully valid solution:

$$
s^* = \underset{s \in S}{\mathrm{argmax}}~h(s)
$$

Unlike classical path search models, configuration formulations do **not** include an explicit path cost function $g(n)$, as intermediate transition steps carry no penalty or value.

### 1.2.2. State Space Representation & Combinatorial Explosion

The choice of state encoding directly influences the size of the state space $|S|$ and the efficiency of local search operations. A structured, compact representation can eliminate large classes of invalid configurations *a priori*. However, even with highly optimized encodings, configuration problems inherently suffer from **combinatorial explosion**.

#### 1.2.2.1. Mathematical Analysis: The 8-Queens State Space

Consider the classic 8-Queens problem to place $8$ chess queens on an $8 \times 8$ chessboard such that no two queens attack each other—meaning no two queens share the same row, column, or diagonal. A naive representation allowing arbitrary placements of $8$ queens on an $8 \times 8$ chessboard yields a state space size of:

$$
|S_{\text{naive}}| = \binom{64}{8} = \dfrac{64!}{8! \cdot (64 - 8)!} = 4,426,165,368 \text{ states}
$$

To optimize this representation, we apply domain knowledge: since no valid solution can contain two queens in the same column, we construct a compact array representation $\overrightarrow{s} = [r_1, r_2, \dots, r_8]^T$, where $r_i \in \{1, 2, \dots, 8\}$ denotes the row index of the queen in column $i$. 

This array encoding guarantees exactly one queen per column by design, completely excluding duplicate column placements.

To compute the size of the reduced state space $|S_{\text{compact}}|$, we evaluate the number of independent choices across all $8$ columns:

$$
\begin{alignat*}{4}
&& |S_{\text{compact}}| &= \prod\limits_{i=1}^{8} 8 && \text{Since each column } i \text{ has } 8 \text{ possible row choices} \\
&& &= 8^8 && \\
&& &= 16,777,216 \text{ states} && \text{Exact number of valid array configurations} \\
\end{alignat*}
$$

**Complexity Intuition**: Although the compact array encoding reduces the search space by a factor of over $263$ (from $\sim 4.42 \times 10^9$ down to $\sim 1.68 \times 10^7$), exploring $16.78$ million states via exhaustive enumeration remains computationally impractical for real-time systems. As problem dimensions scale (e.g., $N$-Queens where $|S| = N^N$), local search methods become essential to navigate these combinatorial state spaces without constructing full search trees.

## 1.3. Classic Benchmark Configuration Problems

### 1.3.1. 8-Queens Problem

* **Configuration Vector**: $\overrightarrow{s} = [r_1, r_2, \dots, r_8]^T \in \{1, \dots, 8\}^8$.
* **Constraint**: No two queens may attack each other along rows, columns, or diagonals.
* **Objective Function $h(s)$**: Number of pairs of queens attacking each other. A pair $(i, j)$ with $1 \le i < j \le 8$ is in conflict if:

$$
r_i = r_j \quad \text{(same row)} \lor |r_i - r_j| = |i - j| \quad \text{(same diagonal)}
$$

* **Goal Condition**: Find $s^*$ such that $h(s^\*) = 0$.

### 1.3.2. Graph Coloring Problem

* **Input**: An undirected graph $G = (V, E)$ with vertex set $V = \{v_1, v_2, \dots, v_n\}$ and edge set $E$, alongside a color palette $C = \{1, 2, \dots, k\}$.
* **Configuration State**: A mapping vector $\overrightarrow{c} = [c_1, c_2, \dots, c_n]^T \in C^n$, assigning color $c_i \in C$ to vertex $v_i$.
* **Adjacency Constraint**: No two adjacent vertices may share the same color.
* **Objective Function**: Count of monochromatic edges (conflict edges):

$$
h(\overrightarrow{c}) = \sum\limits_{(v_i, v_j) \in E} \mathbb{I}(c_i = c_j)
$$

where $\mathbb{I}(\cdot)$ is the indicator function returning $1$ if $c_i = c_j$ and $0$ otherwise.

### 1.3.3. University Course Scheduling

* **Variables**: Course sections $U = \{u_1, u_2, \dots, u_m\}$, classrooms $R = \{r_1, r_2, \dots, r_p\}$, and time slots $T = \{t_1, t_2, \dots, t_q\}$.
* **Configuration State**: An assignment mapping tuple $\overrightarrow{s}_i = (r_j, t_k)$ for each course section $u_i$.
* **Constraints**:
  1. *Room Capacity & Non-Overlap*: No two large courses assigned to the same room $r_j$ at time $t_k$.
  2. *Instructor Allocation*: Instructors cannot be double-booked across multiple locations simultaneously.
  3. *Cohort Non-Overlap*: Mandatory courses for the same student academic year must not conflict in time slot $t_k$.
* **Goal**: Discover a complete schedule assignment satisfying all hard constraints ($h(s) = 0$).

## 1.4. Real-World Applications in AI and Computing

The abstract mathematical structure of configuration search directly mirrors major industrial optimization challenges in computer systems and operational engineering.

### 1.4.1. Cloud Computing Resource Allocation

In modern data centers, cloud orchestrators must assign thousands of virtual machines (VMs) and containerized microservices to physical host servers containing multi-core CPU and GPU clusters.

* **Configuration State**: Mapping vector $\overrightarrow{m}$, where $m_i$ designates the physical host node assigned to task $i$.
* **Constraints & Objectives**:
  * Avoid overloading physical host CPU/RAM capacity.
  * Minimize network latency by co-locating interdependent tasks.
  * Minimize overall cluster energy consumption by consolidating workloads onto fewer host nodes.

### 1.4.2. Vehicle Routing and Fleet Logistics

Logistics platforms optimize fleet delivery operations originating from central distribution warehouses.

* **Configuration State**: Assignment matrix specifying driver-to-route pairings, package staging orders inside trucks, and distribution center staging schedules.
* **Constraints & Objectives**:
  * Time-window constraints (e.g., guaranteed delivery before 12:00 PM).
  * Vehicle capacity, refrigerated cargo ordering, and driver shift hour limits.
  * Minimize multi-objective route cost, factoring in distance, traffic congestion, and fuel consumption.

### 1.4.3. Wireless Network Frequency Assignment

Cellular base stations and Wi-Fi access points must assign radio channel frequencies to transmitters to maximize throughput across geographical coverage regions.

* **Configuration State**: Frequency channel assignment vector $\overrightarrow{f}$ mapping frequency channels to transmitters.
* **Structural Isomorphism**: This problem is structurally isomorphic to the **Graph Coloring Problem**, where base stations correspond to vertices $V$, potential signal interference regions correspond to edges $E$, and radio frequency channels correspond to colors $C$.
* **Objective**: Allocate non-interfering channel frequencies to neighboring transmitters while ensuring fair bandwidth distribution across the network.
