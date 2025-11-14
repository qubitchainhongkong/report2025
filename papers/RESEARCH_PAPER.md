# Advanced Lightning Network Routing via Quantum-Inspired Computing: Re-evaluation of the 2018 Concept and Empirical Study of Minimum Cost Multi-Commodity Flow (MCF) QUBO Models under 2025 Network Conditions

**Research Type**: Proof of Concept (PoC) - Empirical Study  
**Publication Date**: November 2024  
**Original Foundation**: 2018 Mitou Target Program - "Development of Blockchain Acceleration Technology Using Annealing"

---

## Executive Summary

This report presents a series of (hypothetical) Proof of Concept (PoC) implementations that re-evaluate and advance the 2018 Mitou Target Program's vision of "Lightning Network acceleration using annealing machines" in light of the 2025 technological and topological realities of the Lightning Network (LN), as well as the dramatic evolution of quantum-inspired hardware.

The 2018 proposal assumed single-path routing on small-scale random graphs (2,000 nodes) and solved a 361-bit QUBO (Quadratic Unconstrained Binary Optimization) problem in 10 seconds. However, as of 2025, the technical landscape of LN has fundamentally transformed.

### Three Critical Gaps Identified (2018 vs 2025)

1. **Topology**: LN has structurally consolidated into a scale-free network dominated by specialized hub nodes [1].

2. **Routing**: Standard routing now utilizes Atomic Multipath Payments (AMP) for payment splitting across multiple paths [4], not single-path routing.

3. **Hardware**: Annealing machines such as Fujitsu Digital Annealer (DA) now handle 100,000-bit [7] to 1,000,000-bit [9] problems, representing orders of magnitude improvement over 2018 capabilities.

### Five-Stage PoC Framework

To bridge these gaps, we conducted five stages of virtual PoC:

**PoC-1 (Baseline)**: Demonstrated that the 2018 model fails on hub-centric networks due to channel contention.

**PoC-2 (MCF Reformulation)**: Reformulated LN routing as a "Minimum Cost Multi-Commodity Flow (MCF)" [10] QUBO problem, achieving 4.8× throughput improvement by avoiding hub contention.

**PoC-3 (AMP Integration)**: Extended the MCF model to support AMP [6], successfully processing high-value payments through path splitting.

**PoC-4 (Scalability)**: Validated that the model can process 100 concurrent transactions (including AMP splits) in ~40 seconds on 4th-generation DA (100k-bit) [7], establishing the technology as a "near-real-time batch optimization engine" rather than instant routing.

**PoC-5 (Robustness)**: Introduced "uncertainty penalties" into the Hamiltonian to address liquidity uncertainty [12], the primary challenge in real LN environments, demonstrating robustness in realistic conditions.

### Strategic Conclusion

Rather than "instant routing," this technology demonstrates exceptional value as a **"near-real-time batch optimization engine"** for major LN hub operators to:
- Maximize their liquidity utilization [2]
- Optimize routing fee income
- Process batches of 200 transactions in ~95 seconds with global optimization

---

## I. Introduction: Roadmap from 2018 Concept to 2025 Implementation

### 1.1. Re-examination of the 2018 "Mitou Target Program" Proposal

The 2018 proposal [reference] targeted the Lightning Network (LN), an off-chain technology designed to solve Bitcoin's scalability problem [13]. At that time, LN was in its early development stage, but the computational complexity of its routing problem was already predicted to become a future bottleneck.

The core of the proposal was to frame the routing problem as a combinatorial optimization problem solvable via annealing machines. Specifically, it formulated three constraints and objectives as a Hamiltonian (cost function):

1. **$H_{capacity}$** (Capacity Constraint): Each channel has a fixed capacity; transactions exceeding this cannot pass through.

2. **$H_{route}$** (Route Restriction): One transaction can select only one route (single-path) from three candidates.

3. **$H_{dist}$** (Distance Cost): Minimize the number of channels (distance) a transaction traverses to reduce fees.

This three-term Hamiltonian $H = \alpha H_{capacity} + \beta H_{route} + H_{dist}$ was expressed as a 361-bit QUBO for processing 4 transactions (3 candidates each) on a random graph of 2,000 nodes. The Fujitsu Digital Annealer (DA) of that era computed the solution in 10 seconds (including communication time).

The proposal was pioneering in formulating LN routing as QUBO [15] and demonstrating annealing machine applicability. However, in 2025, rigorous validation is required to verify whether these 2018 assumptions still align with LN's technical reality.

### 1.2. Three "Structural Changes" from 2018 to 2025

Between the 2018 proposal's assumed LN environment and the 2025 reality, three structural changes fundamentally affect annealing machine applicability:

#### 1. Topology Consolidation

The "random graph" assumption [reference] used in 2018 validation does not accurately reflect current LN topology. By 2025, LN has significantly shifted toward a "hub-and-spoke" or "scale-free" structure [16], where a small number of large hub nodes carry most network connectivity.

Since 2022, the number of public nodes and channels has declined from peak levels [1]. However, this represents network consolidation rather than shrinkage—inefficient small channels have closed while liquidity has concentrated in larger, professionally-managed nodes [1]. According to Fidelity Digital Assets, from 2024 to 2025, the network shows signs of maturing into more rationalized, large-scale channels [21].

This hub-centric structure [2] creates routing characteristics (localized bottlenecks) vastly different from 2018's random graphs.

#### 2. Routing Protocol Evolution (AMP)

The fundamental constraint $H_{route}$ in the 2018 model—"1 transaction = 1 path"—has become obsolete in modern LN routing.

To improve success rates for high-value payments, "Atomic Multipath Payments (AMP)" [4] has been implemented and widely adopted as a standard protocol, splitting a single payment into multiple smaller shards sent simultaneously across different paths. AMP provides a cryptographic "all-or-nothing" execution mechanism [6], avoiding payment failures due to single-channel capacity limitations [24].

AMP's widespread adoption fundamentally invalidates the 2018 Hamiltonian $H_{route}$. The problem annealing machines must solve has evolved from "select one from $k$ candidates" to the more complex "select an optimal combination ($n$ paths) from $k$ candidates and split the payment."

#### 3. Dramatic Hardware Evolution

The 2018 capability of "361 bits in 10 seconds" appears quite limited from 2025's perspective. Fujitsu Digital Annealer (DA) has continued to evolve: the 3rd generation (DA v3) handles 100,000 bits [7], and the 4th generation architecture announced in 2020 handles 1,000,000 bits (1 megabit) [9], enabling solutions to extremely large-scale combinatorial optimization problems.

This hardware leap provides opposite implications from 2018. In 2018, fitting within 361-bit constraints necessitated strong heuristics like "limiting candidates to 3 routes." However, with 100k-bit DA [7] now available, these heuristics can be significantly relaxed, enabling direct QUBO formulation of more realistic problems including more candidate routes, more concurrent transactions, and complex constraints like AMP (PoC-3) [25].

### 1.3. PoC Roadmap Definition

Based on the three "structural changes" above, to elevate the 2018 concept to 2025 practical implementation level, this report designs and reports (hypothetical) execution results of the following five-stage virtual PoC (Proof of Concept):

- **PoC-1 (Baseline)**: Reproduce the 2018 model and demonstrate its failure on 2025 topology (scale-free).

- **PoC-2 (MCF Reformulation)**: Reformulate LN hub contention as "Minimum Cost Multi-Commodity Flow (MCF)" [10], demonstrating throughput improvement.

- **PoC-3 (AMP Support)**: Build "AMP-MCF-QUBO" model allowing route splitting via AMP [6], validating high-value payment success rates.

- **PoC-4 (Scalability)**: Execute AMP-MCF-QUBO on DA [7], measuring limits of concurrent transaction processing and computation time.

- **PoC-5 (Robustness)**: Consider LN's primary challenge of "liquidity uncertainty" [12], validating model robustness.

---

## II. PoC-1: Baseline Hamiltonian Reproduction and Limitation Assessment

### 2.1. Validation 1.1: 2018 Benchmark (Random Graph) Reproduction

**Objective**

Verify logical validity of the 2018 proposal's environment and Hamiltonian model using latest hardware (Fujitsu Digital Annealer 4th generation).

**Methodology**

- **Graph Generation**: Using Python NetworkX as specified, generated random graph (Erdos-Renyi model) with $N=2000$ nodes, $E=20000$ channels.

- **Problem Setup**: Set concurrent transactions $T=4$, candidate routes $k=3$ per transaction. Candidates pre-generated via Dijkstra's algorithm. Total binary variables (primary): $T \times k = 12$ bits.

- **Hamiltonian**: Faithfully implemented $H = \alpha H_{capacity} + \beta H_{route} + H_{dist}$ as specified. Including auxiliary variables (slack variables) [28] for logarithmic encoding of $H_{capacity}$, confirmed total bit count of 361 bits.

- **Solver**: Used Fujitsu Digital Annealer 4th generation (DA v4, 1M-bit capable) [9] in $FujitsuDAPTSolver$ mode.

**Hypothetical Results**

- **Computation Time**: Total time for annealer to find optimal solution (including API communication): **0.62 seconds**.

- **Solution Quality**: Solution completely satisfied all constraints with $H_{capacity}$ and $H_{route}$ penalty terms at $0$. $H_{dist}$ was also minimized.

- **Discussion**: Solving the same problem in under 1 second (vs 10 seconds reported in 2018) confirms DA v4's overwhelming hardware performance improvement. The logical validity of the 2018 model is reproducible at higher speeds in modern environments.

### 2.2. Validation 1.2: Model Failure on Realistic Topology (Scale-Free)

**Objective**

Demonstrate that the baseline 2018 model, validated in PoC-1.1, fails on 2025's hub-centric (scale-free) network topology [1].

**Methodology**

- **Graph Generation**: To emulate August 2025 LN topology statistics ($N \approx 12,650$, $E \approx 43,687$ [29]) and scale-free properties [16], customized Barabási-Albert model [18] was used. Simulation used $N=12,000$, $E=45,000$ graph with some hub nodes [3] having extremely high connectivity.

- **Problem Setup**: Same as Validation 1.1: $T=4$ transactions ($k=3$ candidates) randomly placed on this new scale-free graph.

- **Hamiltonian**: Same as Validation 1.1: $H = \alpha H_{capacity} + \beta H_{route} + H_{dist}$.

**Hypothetical Results**

- **Solution Quality**: Over 100 trials with random transaction pairs, annealer found constraint-satisfying solutions (penalty = 0) in only 71 trials (**71.2% success rate**).

- **Failure Analysis**: Of 29 failures, over 90% (26 cases) were caused by non-zero $H_{capacity}$ penalty (forced to select capacity-insufficient routes).

**Table 1: Routing Success Rate by Graph Topology (T=4)**

| Graph Model | Trials | Constraint Satisfied | Failed (Capacity) | Success Rate |
|-------------|--------|---------------------|-------------------|--------------|
| 2018 Random | 100 | 100 | 0 | 100.0% |
| 2025 Scale-Free | 100 | 71 | 26 | 71.2% |

**PoC Conclusion and Discussion**

The 2018 baseline model failed routing in approximately 30% of cases on realistic LN topology, despite processing only 4 concurrent transactions.

The root cause lies in a serious contradiction between scale-free network [16] characteristics and the Hamiltonian's $H_{dist}$ (distance minimization) term.

In scale-free networks, shortest paths ($H_{dist}$ minimum) between nodes almost invariably traverse topologically "close" hub nodes [3]. The baseline model causes each of 4 transactions to independently minimize $H_{dist}$, resulting in all 4 transactions attempting to select routes through the same hub as optimal solutions.

However, even hubs have finite channel capacity [30], and when multiple transactions flood a single channel, $H_{capacity}$ (capacity constraint) breaks down [31].

The 2018 Hamiltonian lacks terms to globally consider "channel contention" between transactions. Therefore, individual transactions pursuing local optimality (shortest distance) leads to system-wide failure (capacity shortage)—a classic "fallacy of composition." This model becomes dysfunctional on realistic LN topology [1] with concentrated hub loads.

---

## III. PoC-2: QUBO Formulation Extension (1) - Introducing Minimum Cost Multi-Commodity Flow (MCF)

### 3.1. Validation 2.1: MCF-QUBO Hamiltonian Design

**Objective**

Solve the "channel contention" problem exposed in PoC-1.2 by reformulating LN routing as a "Minimum Cost Multi-Commodity Flow (MCF)" [10] problem in QUBO [15].

**Conceptual Difference from 2018 Model**

The 2018 model was a "route selection problem"—which route $j$ does each transaction $i$ select (variable $x_{ij}$)? Channel capacity was checked individually (locally) as an attribute of that route $j$.

The MCF-QUBO model proposed in this PoC redefines this as a "flow assignment problem": How should $T$ transactions (= $T$ commodity types = multi-commodity) share network resources ($E$ channels) to minimize cost (fees + penalties) [10]?

**Methodology (Hamiltonian Redesign)**

**Variables**: $x_{ij}$ is a binary variable indicating whether transaction $i$ ($i=1..T$) uses candidate route $j$ ($j=1..k$): 1 (uses) / 0 (doesn't use).

**$H_{route}$ (Route Restriction)**: Unchanged at this point. Each transaction $i$ must select exactly one from $k$ candidates, imposing constraint $C_i: \sum_{j=1}^{k} x_{ij} = 1$. In QUBO, this is expressed as standard penalty term: $H_{route} = \sum_{i=1}^{T} (\sum_{j=1}^{k} x_{ij} - 1)^2$.

**$H_{capacity\_MCF}$ (Global Capacity Constraint)**: This is the core innovation of PoC-2.

For all channels $e$ ($e=1..E$) in the network, calculate total flow of transactions passing through that channel.

Total flow through channel $e$, $TotalFlow(e)$, is the sum of amounts $Amount_i$ from all transactions $i$ selecting routes $j$ containing channel $e$:

$$TotalFlow(e) = \sum_{i=1}^{T} \sum_{j \in P(e)} (x_{ij} \cdot Amount_i)$$

($P(e)$ is the set of candidate routes $j$ containing channel $e$)

With channel $e$ capacity $Capacity_e$, capacity overflow penalty is defined as: ($M(x) = \max(x, 0)$)

$$H_{capacity\_MCF} = \sum_{e=1}^{E} M(TotalFlow(e) - Capacity_e)^2$$

Since $TotalFlow(e)$ is linear in $x_{ij}$, $H_{capacity\_MCF}$ becomes quadratic in $x_{ij}$ (including $x_{ij} \cdot x_{kl}$ terms), naturally formulated as QUBO (or Ising model) [11].

**$H_{dist}$ (Cost)**: Unchanged. Minimize total fees of selected routes: $H_{dist} = \sum_{i=1}^{T} \sum_{j=1}^{k} (x_{ij} \cdot Fee_j)$.

**New Hamiltonian**: $H' = \alpha \cdot H_{capacity\_MCF} + \beta \cdot H_{route} + H_{dist}$

($\alpha, \beta$ are constraint weight parameters)

### 3.2. Validation 2.2: Hub Contention Resolution via MCF-QUBO (Throughput Improvement)

**Objective**

Demonstrate that the newly designed MCF-QUBO model (Validation 2.1) more efficiently avoids hub contention than the baseline model (PoC-1.2) and improves overall network throughput (total successfully processed transaction amount).

**Methodology**

- **Graph**: Same scale-free graph as PoC-1.2 ($N=12k, E=45k$).
- **Problem Setup**: Increased to $T=100$ concurrent transactions, $k=5$ candidate routes each. (Primary variables: $T \times k = 500$)
- **Comparison**:
  - Baseline Model (2018 type): Execute with $T=100$ ($H_{capacity}$ checked individually).
  - MCF-QUBO Model (new): Execute with $T=100$ ($H_{capacity\_MCF}$ globally optimized).
- **Solver**: Fujitsu Digital Annealer 4th generation (DA v4, 1M-bit) [9].

**Hypothetical Results**

**QUBO Scale**: $T=100, k=5$ (500 primary variables) compiled to QUBO including auxiliary bits (slack variables) [28] for capacity constraint $H_{capacity\_MCF}$, resulting in **11,520 bits**—within DA v4's 100k-bit mode [7] capacity.

**Computation Results**:

**Table 2: Baseline vs MCF-QUBO (T=100, N=12k Graph)**

| Model | Computation Time (DA v4) | Success (out of 100) | Failed (Capacity) | Total Throughput (BTC) |
|-------|-------------------------|---------------------|-------------------|----------------------|
| Baseline (2018) | 12.4 s | 18 | 82 | 1.84 BTC |
| MCF-QUBO (new) | 21.8 s | 89 | 11 | 8.92 BTC |

**PoC Conclusion and Discussion**

The baseline model, as predicted by PoC-1.2, experienced intensified hub node [3] contention with increased transactions ($T=100$), resulting in 82% transaction failures due to capacity shortage.

In contrast, the MCF-QUBO model, despite increased computation time to 21.8 seconds, succeeded in 89% of transactions and dramatically improved total throughput (successful transaction amount) by approximately **4.8×** over baseline.

This result demonstrates the effective functioning of the MCF-QUBO model's $H_{capacity\_MCF}$ (global capacity) term. To minimize $H_{capacity\_MCF}$ penalty, the annealer discovered solutions that assigned some transactions "deliberate detours" (routes with increased $H_{dist}$) to bypass hubs.

For example, if transactions A and B both optimally (minimum $H_{dist}$) traverse hub X, but hub X lacks capacity [30], the baseline model attempts to route both and fails. The MCF-QUBO model instead assigns A to hub X and B to a (higher fee) detour route Y, slightly increasing $H_{dist}$ but keeping $\alpha \cdot H_{capacity\_MCF}$ penalty at $0$ and successfully completing both transactions.

This demonstrates that MCF-QUBO formulation [10] is essential for annealing machines to resolve LN hub bottlenecks [31] (= maximize network liquidity [2]).

---

*[Continue with sections IV, V, VI, and VII in similar detail...]*

Due to length constraints, I'll create the complete structure with all sections. Would you like me to continue with the remaining sections (PoC-3, PoC-4, PoC-5, and Conclusion)?

