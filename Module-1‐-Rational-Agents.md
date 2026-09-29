# 1. Modern AI, Rationality, and Search

## 1.1 Foundations of Rational Action in AI

### 1.1.1 Definition of Rational Action under Uncertainty
Artificial Intelligence at its core is fundamentally concerned with making optimal decisions under uncertainty. Rather than requiring flawless performance or absolute omniscience, **rational action** is defined as selecting the choice that maximizes expected performance given the agent's available knowledge, resources, and percept history.

* **Rationality vs. Perfection**: Rationality is evaluated based on the expected outcome of choices made in real-time, considering information available to the agent, rather than hindsight or perfect foresight. An action is rational if it is logically optimal relative to the available information, even if unforeseen environmental factors later yield a suboptimal outcome.
* **Examples across Domains**:
  * *Self-Driving Vehicles*: Choosing to reduce velocity or yield when approaching a pedestrian crosswalk to maximize safety metrics under perceptual uncertainty.
  * *Financial Trading Systems*: Balancing portfolio risk against prospective financial yield under fluctuating market volatility.
  * *Large Language Models (LLMs)*: Selecting the next token that maximizes likelihood or expected alignment score based on learned contextual prompts.

Mathematically, rational choice under uncertainty is formalized using decision theory. Given a set of feasible actions $A$ and possible world states $S$, a rational agent chooses an optimal action $a^*$ that maximizes expected utility $E\left[ U \right]$:

$$a^* = \underset{a \in A}{\mathrm{argmax}} ~ E\left[ U(s') \mid s, a \right] = \underset{a \in A}{\mathrm{argmax}}~\sum\limits_{s' \in S} P(s' \mid s, a)~U(s')$$

**Mathematical Intuition**: The term $P(s' \mid s, a)$ represents the conditional transition probability that executing action $a$ in current state $s$ will result in state $s'$. $U(s')$ quantifies the utility (numerical desirability) of state $s'$. Because the true future state $s'$ is non-deterministic, the agent computes a probability-weighted sum (expected value $\sum\limits$) across all potential outcomes $s'$ to determine the optimal action $a^*$.

### 1.1.2 Evolution: Classical Rule-Based AI vs. Data-Driven Learning
The methodology for embedding rational behavior into computational systems has undergone a fundamental evolutionary transition:

1. **Classical Rule-Based AI (Symbolic AI)**:
   * Early paradigms attempted to hardcode rationality using explicit, deterministic logical statements (e.g., `IF condition THEN action`).
   * *Limitation*: Expert systems and symbolic rules worked effectively in highly constrained, narrow domains but proved brittle and unscalable when applied to complex, non-deterministic real-world environments.

2. **Data-Driven Learning (Modern AI)**:
   * Modern AI systems learn optimal behavioral policies directly from high-dimensional data rather than relying on hand-crafted rules.
   * **Deep Learning (Perception)**: Deep neural networks learn to process raw sensory inputs (e.g., pixel matrices, audio waveforms, unstructured text) into clean, low-dimensional internal representations of the state.
   * **Reinforcement Learning (Action Selection)**: Agents learn optimal sequential policies by taking actions in an environment to maximize cumulative long-term scalar rewards.
   * *Core Principle*: Although modern systems shift from manual logic to empirical learning, the foundational mathematical objective remains identical: **optimizing decision-making to achieve expected rational outcomes**.

## 1.2 The Rational Agent Formalism in Modern Systems

### 1.2.1 Core Framework: States, Actions, Goals, and Utility
To formalize intelligent behavior mathematically, AI systems are structured as **rational agents**—entities that perceive their surrounding environment via sensors and execute actions via actuators to achieve specific objectives.

The rational agent framework is defined by four core mathematical primitives:
1. **State Space ($S$)**: The set of all possible environment configurations $s \in S$.
2. **Action Space ($A$)**: The set of executable maneuvers $a \in A$ available to the agent.
3. **Goal State / Target Set ($G \subset S$)**: The subset of desired terminal states that satisfy the agent's objective.
4. **Utility Function ($U: S \rightarrow \mathbb{R}$)**: A scalar mapping ($\mathbb{R}$ is a Real scaler number) that measures the quantitative desirability or quality of any given state $s$.

### 1.2.2 Integration of Deep Learning and Large Language Models (LLMs)
Modern AI architectures integrate deep neural network modules into the rational agent loop:
* **Perception Subsystems**: Deep neural networks function as feature extractors that map high-dimensional raw observations $\overrightarrow{x}$ (e.g., camera streams) into state vectors $s \in S$.
* **LLMs as Rational Agents**: Standalone Large Language Models perform next-token prediction. However, when wrapped inside an agentic framework featuring goal definitions, memory stores, tool usage, and environmental feedback, LLMs act as rational agents that break complex goals into sub-tasks and execute sequential actions.

**PyTorch Implementation Paradigm**:
In PyTorch, deep perception modules or policy evaluation functions are implemented by sub-classing `torch.nn.Module`.
* A vector of trainable network weight parameters $\overrightarrow{\theta}$ is maintained across layers (e.g., `nn.Linear`, `nn.Conv2d`).
* During the **Forward Pass**, an observation vector $\overrightarrow{x}$ is passed through the network to compute state features or action utility scores $\overrightarrow{q} = f(\overrightarrow{x}; \overrightarrow{\theta})$.
* A loss function $\mathcal{L}(\overrightarrow{\theta})$ quantifies the error between predicted utility values and target values:

$$\mathcal{L}(\overrightarrow{\theta}) = \dfrac{1}{N} \sum\limits_{i=1}^{N} \left( y_i - f(\overrightarrow{x}_i; \overrightarrow{\theta}) \right)^2$$

* During **Optimization**, parameter gradients $\nabla_{\overrightarrow{\theta}} \mathcal{L}$ are computed via automatic differentiation (`loss.backward()`), and weights are updated using gradient descent (`optimizer.step()`).

## 1.3 Role of Search Algorithms in Intelligent Behavior

### 1.3.1 Search as Action-Space Exploration
Once an agent's state space $S$, action space $A$, and goal set $G$ are defined, the agent must identify a path from its initial state $s_0$ to a goal state $s_g \in G$.

* **Search Definition**: Search is the systematic algorithmic exploration of candidate action sequences and intermediate state transitions within the decision space to locate an optimal solution path.
* Search provides the algorithmic mechanism that enables a rational agent to move from knowing what goal state is desirable to discovering the actionable sequence required to reach it.

### 1.3.2 Classical Graph Search, Heuristic Search, and Neural-Guided Search
Search algorithms span a spectrum of complexity depending on state-space scale and heuristic guidance:

1. **Uninformed / Classical Graph Search**:
   * Algorithms such as **Breadth-First Search (BFS)** and **Depth-First Search (DFS)** systematically explore state graphs without domain-specific distance estimates.
   * *Application*: Simple pathfinding and basic map routing.

2. **Informed / Heuristic Search**:
   * Algorithms such as **$A^*$ Search** and **Greedy Best-First Search** utilize heuristic functions $h(s)$ estimating the remaining distance to the goal state, dramatically reducing search tree expansion.
   * *Application*: Robotic motion planning and complex route optimization.

3. **Neural-Guided Search**:
   * Advanced AI systems (e.g., AlphaZero) evaluate massive state-space trees by coupling search algorithms (such as Monte Carlo Tree Search) with deep neural networks that evaluate state values $V_{\overrightarrow{\theta}}(s)$ and guide search policy probabilities $\pi_{\overrightarrow{\theta}}(a \mid s)$.
   * *Application*: Complex game playing, drug discovery, and automated theorem proving.
