# Directed Reading Notes

Notes from an ongoing independent reading group covering logic, statistics, decision theory, and machine learning. Each entry summarizes a paper or book chapter — key ideas, methods, and open questions worth thinking about further.

Topics so far: stochastic optimal control, mean-field games, world models, reinforcement learning.

---

## Entries

### Mean-Field Optimal Control and Reinforcement Learning
*Yong & Zhou, Stochastic Controls (1999) — presented by group*

**The setup**
- N agents with symmetric dynamics, minimizing a cooperative social cost
- Challenging because each agent's policy depends on the full state of all N agents
- As N grows, this becomes intractable

**The key insight: McKean-Vlasov SDEs**
- Instead of tracking all N agents, represent the system via a single representative agent whose dynamics depend on the distribution of all agents
- This gives a compact, Markovian state representation that scales independently of N
- The tradeoff: the SDE has a circular dependency — the distribution affects the dynamics, which affect the distribution — requiring a fixed-point approach (see Motte & Pham, 2022)

**Two solution approaches**

*Pontryagin Maximum Principle (PMP)*
- Derive a Hamiltonian from running cost + dynamics constraint
- Minimize H over the control u
- Solve the adjoint (backward ODE)
- Analogous to policy iteration and Riccati equations in control theory

*Dynamic Programming Principle (DPP)*
- Hamilton-Jacobi-Bellman equation in the space of probability measures P_2(R^d)
- Solved via PDE methods or deep learning approximations

**What this connects to**
- Actor-critic architectures with q-functions for mean-field control
- The adjoint equations in PMP look structurally similar to backpropagation
- RL with unknown dynamics fits naturally into the McKean-Vlasov framework via model-free approximation

---

### World Models and Video Generation
*Google, 2024 — presented by Vinod Srinivasan*

**The problem with model-free RL**
- Previous model-free algorithms require millions of frames and are computationally expensive
- Raw pixels cannot capture full state (velocity, occluded joints, latent intent)
- Multi-step prediction compounds errors quickly

**The approach: learned world models**
- Define the environment as a partially observable Markov decision process with:
  - Transition function
  - Observation function
  - Reward function
- Learn a latent representation of state that captures what raw pixels miss
- Use the model to simulate future states rather than requiring real environment interactions

**Architecture details**
- Recurrent state using GRU (gated recurrent unit) rather than standard RNN
- Stochastic component: 30-dimensional Gaussian to capture visual uncertainty
  - Without this, predictions average over futures and produce blurry outputs
  - The model learns a conditional Gaussian distribution over latent states
- Loss function: evidence lower bound (ELBO)
  - Reconstruction term: visual fidelity
  - KL regularization term: consistency of learned transitions
- Activation: ELU preferred over ReLU (avoids dead neuron problem; GRU gating makes this less critical but ELU is cleaner)

**Why this matters**
- Enables planning in latent space — much cheaper than real rollouts
- Multimodal futures: the stochastic component lets the model represent multiple plausible next states
- Applications: self-driving, robotics, any setting where real-world interaction is costly

**Open question worth thinking about**
- How do you ensure the latent space is semantically meaningful rather than just reconstruction-optimal?
- Jensen's inequality comes up in the ELBO derivation — worth formalizing

---

## Format for new entries

When adding a new entry, use this structure:

```
### Title
*Source — presenter or context*

**The setup** — what problem does this address

**The key insight** — the main idea in plain language

**The method** — how it works technically

**What this connects to** — links to other ideas, tools, or open questions
```

Topics queue: network theory, optimization, decision-making under uncertainty, additional RL
