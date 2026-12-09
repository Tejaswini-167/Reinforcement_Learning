
# Reinforcement Learning - Laboratory Experiments

A collection of hands-on Reinforcement Learning (RL) laboratory experiments implemented in Python using Gymnasium.

The repository covers environment exploration, agent-environment interaction, dynamic programming, Temporal-Difference learning, and reinforcement learning algorithms.

## 📚 Experiments

| No. | Experiment | Main Concepts | Implementation |
|---|---|---|---|
| 01 | FrozenLake Environment | State space, action space, transition probabilities, policies and episode returns | [Notebook](01.FrozenLake_Environment/FrozenLake_Environment.ipynb) |
| 02 | CartPole Environment | Gymnasium, observations, actions, random policy and rendering | [Python](<02.Cart Pole Environment/lab2-CatrPole Environment.py>) · [Output](<02.Cart Pole Environment/output.txt>) |
| 03 | FrozenLake using Value Iteration | MDP, Bellman updates, value function and policy extraction | [Python](03.FrozenLake_using_Value_Iteration/lab_3.py) · [Output](03.FrozenLake_using_Value_Iteration/output.txt) |
| 04 | Temporal-Difference (TD) Prediction | State-value estimation, TD(0), learning rate and discount factor | [Python](<04.TD Prediction/Lab4.py>) · [Output](<04.TD Prediction/outputs.txt>) |
| 05 | SARSA Algorithm | Q-table, epsilon-greedy policy and on-policy TD control | [Python](<05.SARSA Algorithm/Lab5.py>) · [Output](<05.SARSA Algorithm/output.txt>) |

---

## 🧠 Concepts Covered

### 1. Reinforcement Learning Environments

- Understanding agent-environment interaction.
- Exploring observation spaces and action spaces.
- Inspecting state transition probabilities.
- Executing random and deterministic policies.
- Running episodes and observing cumulative rewards.
- Visualizing environments using Gymnasium.

### 2. CartPole Environment

- Working with the CartPole-v1 environment.
- Understanding continuous observations and discrete actions.
- Applying a random action-selection policy.
- Observing episode returns.
- Capturing rendered environment frames.

### 3. Value Iteration

- Understanding Markov Decision Processes (MDPs).
- Iteratively updating state-value estimates.
- Computing action values using transition probabilities and rewards.
- Extracting a greedy policy from the value function.

### 4. Temporal-Difference (TD) Prediction

- Estimating state values under a policy.
- Applying the TD(0) update:

  V(s) ← V(s) + α [r + γV(s') − V(s)]

- Understanding learning rate (α) and discount factor (γ).
- Updating value estimates using successive observations.

### 5. SARSA Algorithm

- Initializing a state-action value table (Q-table).
- Selecting actions using an epsilon-greedy strategy.
- Updating Q-values using the next state and next action.
- Understanding on-policy Temporal-Difference control.

---

## 🛠️ Technologies and Libraries

| Technology / Library | Purpose |
|---|---|
| Python | Programming language |
| Gymnasium | Reinforcement learning environments |
| NumPy | Numerical operations and value calculations |
| Pandas | Displaying value and Q-tables |
| Pillow (PIL) | Saving rendered environment frames |
| Pygame | Environment rendering |
| Jupyter Notebook | Interactive experiments |

---

## 📂 Repository Structure

```text
Reinforcement_Learning/
│
├── 01.FrozenLake_Environment/
│   └── FrozenLake_Environment.ipynb
│
├── 02.Cart Pole Environment/
│   ├── lab2-CatrPole Environment.py
│   └── output.txt
│
├── 03.FrozenLake_using_Value_Iteration/
│   ├── lab_3.py
│   └── output.txt
│
├── 04.TD Prediction/
│   ├── Lab4.py
│   └── outputs.txt
│
├── 05.SARSA Algorithm/
│   ├── Lab5.py
│   └── output.txt
│
├── Screenshots/
│   ├── lab2-output.png
│   └── lab4-output.png
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.x
- pip
- Jupyter Notebook (for Experiment 01)
- Display environment for visual simulations.

### 1. Clone the Repository

```bash
git clone https://github.com/Tejaswini-167/Reinforcement_Learning.git

cd Reinforcement_Learning
```

### 2. Install Required Libraries

```bash
python -m pip install gymnasium numpy pandas pillow pygame notebook
```

### 3. Run the Experiments

**Experiment 01 - FrozenLake Environment**

```bash
jupyter notebook
```

Open `01.FrozenLake_Environment/FrozenLake_Environment.ipynb` and execute the cells.

**Experiment 02 - CartPole Environment**

```bash
python "02.Cart Pole Environment/lab2-CatrPole Environment.py"
```

**Experiment 03 - Value Iteration**

```bash
python 03.FrozenLake_using_Value_Iteration/lab_3.py
```

**Experiment 04 - TD Prediction**

```bash
python "04.TD Prediction/Lab4.py"
```

**Experiment 05 - SARSA Algorithm**

```bash
python "05.SARSA Algorithm/Lab5.py"
```

Experiments using `render_mode="human"` require a graphical display and appropriate rendering dependencies.

---

## 🖼️ Screenshots

### CartPole Environment

![CartPole environment output](Screenshots/lab2-output.png)

### TD Prediction

![TD Prediction environment output](Screenshots/lab4-output.png)

---

## 📌 Notes

- These are academic laboratory implementations intended to demonstrate reinforcement learning concepts.
- Random policies and environment transitions can produce different results across runs.
- The number of episodes and steps is limited for demonstration purposes.
- The saved outputs should not be interpreted as evidence of a fully trained or converged agent.
- A desktop display and rendering dependencies may be required for visual experiments.

---

## 🎯 Learning Outcomes

Through these experiments, I practised:

- Exploring reinforcement learning environments and their state/action spaces.
- Understanding rewards, policies, episodes and state transitions.
- Applying dynamic programming through Value Iteration.
- Estimating state values using Temporal-Difference learning.
- Understanding state-action value functions and SARSA updates.
- Implementing reinforcement learning concepts using Python and Gymnasium.

---

**Subject:** Reinforcement Learning Laboratory

**Programming Language:** Python

**Environment Library:** Gymnasium

**Repository:** [Reinforcement_Learning](https://github.com/Tejaswini-167/Reinforcement_Learning)
