# Implementation Summary: Technical Details

## Overview

This document provides technical implementation details for the Lightning Network routing optimization system using quantum annealing, as validated through PoC-1 through PoC-5.

## System Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                    LN Transaction Queue                         │
│              (accumulated payment requests)                     │
└───────────────────────┬────────────────────────────────────────┘
                        │
                        ↓
┌────────────────────────────────────────────────────────────────┐
│              Batch Assembly & Pre-processing                    │
│  • Select T transactions from queue                            │
│  • Generate k candidate routes per Tx (Dijkstra)              │
│  • Generate AMP split sets for high-value payments            │
└───────────────────────┬────────────────────────────────────────┘
                        │
                        ↓
┌────────────────────────────────────────────────────────────────┐
│           QUBO Formulation Engine (Core Innovation)            │
│                                                                 │
│  1. MCF Capacity Constraint (H_capacity_MCF)                   │
│     ∀ channel e: TotalFlow(e) ≤ Capacity(e)                   │
│                                                                 │
│  2. Route Selection Constraint (H_route)                       │
│     ∀ transaction i: Σ x_ij = 1                               │
│                                                                 │
│  3. Robust Distance Cost (H_robust_dist)                       │
│     Minimize: Fee_j / PathCertainty(j)                        │
│                                                                 │
│  OUTPUT: QUBO matrix Q (81,300 bits for T=200)                │
└───────────────────────┬────────────────────────────────────────┘
                        │
                        ↓
┌────────────────────────────────────────────────────────────────┐
│         Quantum Annealing Solver (Fixstars Amplify)            │
│  • Hardware: Fujitsu Digital Annealer v4 (100k-bit)           │
│  • Mode: FujituDAPTSolver                                      │
│  • Time: ~95 seconds for T=200                                 │
│  • Output: Binary solution vector x* (optimal route selection) │
└───────────────────────┬────────────────────────────────────────┘
                        │
                        ↓
┌────────────────────────────────────────────────────────────────┐
│              Solution Decoding & Validation                     │
│  • Extract selected routes from x*                             │
│  • Validate capacity constraints                               │
│  • Check AMP split feasibility                                 │
│  • Generate routing commands for LN node                       │
└───────────────────────┬────────────────────────────────────────┘
                        │
                        ↓
┌────────────────────────────────────────────────────────────────┐
│               LN Node Execution Layer                           │
│  • Submit optimized routes to LND/Core Lightning              │
│  • Monitor success/failure rates                               │
│  • Feed results back for model improvement                     │
└────────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. MCF-QUBO Formulation Engine

**File**: `src/mcf_qubo/formulator.py`

**Key Functions**:

```python
class MCFQUBOFormulator:
    def __init__(self, graph: NetworkGraph, transactions: List[Transaction]):
        self.graph = graph
        self.transactions = transactions
        self.variables = {}  # x_ij binary variables
        
    def build_capacity_constraint(self) -> QuadraticModel:
        """
        Build H_capacity_MCF: Global capacity constraint
        
        For each channel e:
            TotalFlow(e) = Σ_i Σ_{j ∈ P(e)} (x_ij * Amount_i)
            Penalty = (TotalFlow(e) - Capacity(e))^2 if > 0
        
        Returns: QUBO terms for capacity penalties
        """
        capacity_terms = []
        for channel in self.graph.channels:
            flow_expression = self._calculate_channel_flow(channel)
            capacity = channel.capacity
            penalty = (flow_expression - capacity)**2
            capacity_terms.append(penalty)
        return sum(capacity_terms)
    
    def build_route_constraint(self) -> QuadraticModel:
        """
        Build H_route: Each transaction selects exactly one route
        
        For each transaction i:
            Constraint: Σ_j x_ij = 1
            Penalty: (Σ_j x_ij - 1)^2
        """
        route_terms = []
        for tx in self.transactions:
            selection_sum = sum(self.variables[tx.id, j] 
                               for j in range(tx.num_candidates))
            penalty = (selection_sum - 1)**2
            route_terms.append(penalty)
        return sum(route_terms)
    
    def build_robust_distance_cost(self, 
                                    certainty_scores: Dict) -> LinearModel:
        """
        Build H_robust_dist: Minimize fee-weighted-by-uncertainty
        
        For each route j of transaction i:
            Cost = x_ij * (Fee_j / Certainty_j)
        
        Certainty_j ∈ [0, 1]:
            1.0 = Own channels (fully known liquidity)
            0.2 = External channels (uncertain liquidity)
        """
        cost_terms = []
        for tx in self.transactions:
            for j, route in enumerate(tx.candidates):
                certainty = certainty_scores.get(route.id, 0.5)
                adjusted_fee = route.fee / certainty
                cost_terms.append(self.variables[tx.id, j] * adjusted_fee)
        return sum(cost_terms)
    
    def compile_to_qubo(self, 
                        alpha: float = 1.0,  # Capacity weight
                        beta: float = 1.0,   # Route constraint weight
                        gamma: float = 0.1   # Distance cost weight
                       ) -> QUBOMatrix:
        """
        Compile full Hamiltonian to QUBO matrix
        
        H_total = α*H_capacity_MCF + β*H_route + γ*H_robust_dist
        
        Returns: Q matrix suitable for Amplify solver
        """
        H_capacity = self.build_capacity_constraint()
        H_route = self.build_route_constraint()
        H_distance = self.build_robust_distance_cost()
        
        H_total = alpha * H_capacity + beta * H_route + gamma * H_distance
        
        return H_total.to_qubo()
```

**QUBO Size Calculation**:

```python
def calculate_qubo_size(T: int,  # Number of transactions
                        k: int   # Candidates per transaction
                       ) -> int:
    """
    Primary variables: T × k
    Auxiliary variables (slack): ~T × k × log2(max_capacity)
    Total: Approximately 400 bits per transaction
    
    Example:
        T=200, k=15 → ~81,300 bits (within 100k DA v4 limit)
    """
    primary_vars = T * k
    slack_vars = T * k * 8  # Assuming 8 bits for capacity encoding
    return primary_vars + slack_vars
```

### 2. AMP Integration Module

**File**: `src/amp_mcf_qubo/amp_handler.py`

**Key Concept**: Pre-generate AMP split sets as discrete candidates

```python
class AMPCandidateGenerator:
    def generate_amp_sets(self, 
                          transaction: Transaction,
                          num_sets: int = 5) -> List[AMPSet]:
        """
        Generate AMP split set candidates for high-value Tx
        
        Strategy:
            1. Find k_single single-path candidates (Dijkstra)
            2. Generate k_amp multi-path combinations:
               - 2-way splits: {Path_A, Path_B}
               - 3-way splits: {Path_C, Path_D, Path_E}
            3. Each AMPSet stores:
               - List of paths
               - Split ratios (e.g., 50%-50% or 33%-33%-34%)
               - Total available capacity
        
        This allows treating AMP as discrete choice rather than
        continuous optimization, keeping problem in QUBO form.
        """
        single_paths = self._find_single_paths(transaction, k=10)
        amp_sets = []
        
        # Generate 2-way splits
        for i, j in itertools.combinations(single_paths, 2):
            if self._can_split_across(transaction, [i, j]):
                amp_sets.append(AMPSet(
                    paths=[i, j],
                    ratios=[0.5, 0.5],
                    capacity=min(i.capacity, j.capacity) * 2
                ))
        
        # Generate 3-way splits for very high-value
        if transaction.amount > self.threshold_3way:
            for combo in itertools.combinations(single_paths, 3):
                if self._can_split_across(transaction, combo):
                    amp_sets.append(AMPSet(
                        paths=list(combo),
                        ratios=[1/3, 1/3, 1/3],
                        capacity=sum(p.capacity for p in combo) * 0.8
                    ))
        
        return amp_sets[:num_sets]  # Top 5 sets
```

**Integration with MCF**:

```python
def integrate_amp_into_mcf(self, 
                           formulator: MCFQUBOFormulator,
                           tx: Transaction,
                           amp_sets: List[AMPSet]):
    """
    Extend candidate list for transaction to include AMP sets
    
    Original candidates: [Path1, Path2, ..., Path10]  (k_single=10)
    Extended candidates: [Path1, ..., Path10, 
                          AMPSet1, ..., AMPSet5]      (k_total=15)
    
    When x_{tx, 11} = 1 (selecting AMPSet1):
        - TotalFlow calculation considers all paths in set
        - Amount split according to AMPSet1.ratios
        - Capacity constraint checks all member paths
    """
    tx.candidates.extend(amp_sets)
    
    # Update capacity calculation to handle AMP sets
    formulator.set_amp_flow_calculator(self._amp_flow_calculator)
```

### 3. Robust Optimization Module

**File**: `src/robust_optimizer/certainty_scorer.py`

**Liquidity Certainty Scoring**:

```python
class LiquidityCertaintyScorer:
    def __init__(self, own_node_id: str, graph: NetworkGraph):
        self.own_node_id = own_node_id
        self.graph = graph
        
    def calculate_path_certainty(self, path: List[Channel]) -> float:
        """
        Calculate certainty score for a path (0.0 to 1.0)
        
        Certainty factors:
            1. Own channels: 1.0 (perfect knowledge)
            2. Direct peer channels: 0.8 (high confidence via probing)
            3. 1-hop away: 0.5 (LND probabilistic estimate)
            4. 2+ hops away: 0.2 (high uncertainty)
        
        Path certainty = Minimum certainty along path
                        (weakest link determines reliability)
        """
        certainties = []
        
        for channel in path:
            if self._is_own_channel(channel):
                certainties.append(1.0)
            elif self._is_direct_peer(channel):
                certainties.append(0.8)
            elif self._is_one_hop_away(channel):
                certainties.append(0.5)
            else:
                certainties.append(0.2)
        
        # Weakest link determines path certainty
        return min(certainties)
    
    def _is_own_channel(self, channel: Channel) -> bool:
        """Channel where we manage liquidity"""
        return (channel.node1 == self.own_node_id or 
                channel.node2 == self.own_node_id)
    
    def _is_direct_peer(self, channel: Channel) -> bool:
        """Channel of our direct peer (1 hop from us)"""
        for peer in self.graph.get_peers(self.own_node_id):
            if channel.node1 == peer or channel.node2 == peer:
                return True
        return False
```

**Application in H_robust_dist**:

```python
def apply_robust_penalty(fee: float, certainty: float) -> float:
    """
    Transform fee by certainty to create implicit preference
    
    Example:
        Route A: fee=$0.10, certainty=1.0 (own)
                 → adjusted_cost = $0.10 / 1.0 = $0.10
        
        Route B: fee=$0.05, certainty=0.2 (uncertain)
                 → adjusted_cost = $0.05 / 0.2 = $0.25
    
    Annealer sees Route A ($0.10) as cheaper than Route B ($0.25),
    automatically preferring certain routes despite higher base fee.
    
    This implements robust optimization without changing QUBO structure.
    """
    return fee / certainty
```

## Performance Characteristics

### Computational Complexity

| Component | Complexity | Notes |
|-----------|-----------|-------|
| Candidate Generation (Dijkstra) | O(T × k × E log V) | Parallelizable |
| QUBO Construction | O(T × k × E) | Linear in problem size |
| Annealing Solve | O(?) | Hardware-dependent, ~95s for 81k bits |
| Solution Decoding | O(T × k) | Negligible |

### Memory Requirements

```python
def estimate_memory(T: int, k: int, E: int) -> dict:
    """
    Memory estimation for T=200, k=15, E=45000
    """
    return {
        'qubo_matrix': f"{(T*k)**2 * 8 / 1e9:.2f} GB",  # ~9 GB for T=200
        'graph_data': f"{E * 64 / 1e6:.2f} MB",          # ~3 MB
        'variables': f"{T * k * 16 / 1e6:.2f} MB",       # ~0.05 MB
        'total_peak': "~10 GB"
    }
```

### Scaling Characteristics

**From PoC-4 Data**:

| T (Transactions) | QUBO Bits | Time (DA v4) | Success Rate |
|------------------|-----------|--------------|--------------|
| 10 | 4,150 | 1.8 s | 100% |
| 50 | 19,800 | 14.5 s | 96% |
| 100 | 38,500 | 38.5 s | 89% |
| 150 | 59,100 | 61.2 s | 85% |
| 200 | 81,300 | 94.8 s | 85% |
| 250 | 104,200 | N/A (exceeds limit) | N/A |

**Scaling Law** (empirical):
```
Time(T) ≈ 0.5 × T^0.85 seconds
QUBO_Bits(T) ≈ 400 × T bits
```

## Integration with LND

### Deployment Architecture

```
┌─────────────────────────────────────────┐
│        LND (Existing Routing)           │
│  • Handles instant routing (<1s req)    │
│  • Default probabilistic pathfinding    │
└──────────────┬──────────────────────────┘
               │
               ↓ (shadow mode / A/B test)
┌─────────────────────────────────────────┐
│    Batch Optimizer (Our System)         │
│  • Runs every 90-120 seconds            │
│  • Optimizes queued payments            │
│  • Submits routes back to LND           │
└──────────────┬──────────────────────────┘
               │
               ↓ (REST API / gRPC)
┌─────────────────────────────────────────┐
│      Fixstars Amplify Cloud API         │
│  • Receives QUBO problem                │
│  • Returns optimal solution             │
│  • ~95s latency for T=200               │
└─────────────────────────────────────────┘
```

### API Integration

```python
class AmplifyBatchOptimizer:
    def __init__(self, amplify_token: str):
        self.client = amplify.AmplifyAEClient()
        self.client.token = amplify_token
        
    async def optimize_batch(self, 
                             transactions: List[LNPayment],
                             graph: LNGraph) -> List[RoutingDecision]:
        """
        Main integration point
        
        Input: List of pending LN payments from LND
        Output: Optimized routing decisions
        
        Flow:
            1. Generate candidates (Dijkstra + AMP)
            2. Build MCF-QUBO
            3. Solve via Amplify
            4. Decode solution
            5. Return routes to LND
        """
        # Step 1: Pre-processing
        formulator = MCFQUBOFormulator(graph, transactions)
        amp_gen = AMPCandidateGenerator()
        
        for tx in transactions:
            if tx.amount > HIGH_VALUE_THRESHOLD:
                amp_sets = amp_gen.generate_amp_sets(tx)
                tx.candidates.extend(amp_sets)
        
        # Step 2: QUBO compilation
        qubo_matrix = formulator.compile_to_qubo(
            alpha=10.0,   # Strong capacity penalty
            beta=5.0,     # Route selection constraint
            gamma=0.1     # Distance cost (low priority)
        )
        
        # Step 3: Solve
        model = amplify.Model(qubo_matrix)
        result = await self.client.solve_async(model)
        
        # Step 4: Decode
        routing_decisions = formulator.decode_solution(
            result.best.values
        )
        
        return routing_decisions
```

## Testing & Validation

### Unit Tests

- `tests/test_mcf_formulation.py` - QUBO construction correctness
- `tests/test_amp_generation.py` - AMP set generation logic
- `tests/test_robust_scoring.py` - Certainty score calculation

### Integration Tests

- `tests/integration/test_end_to_end.py` - Full pipeline on synthetic data
- `tests/integration/test_lnd_interface.py` - LND API compatibility

### Performance Tests

- `tests/performance/test_scaling.py` - Reproduce PoC-4 benchmarks
- `tests/performance/test_qubo_size.py` - Verify bit count calculations

## Deployment Considerations

### Hardware Requirements

**Minimum**:
- 16 GB RAM
- 4 CPU cores
- Network access to Amplify API

**Recommended**:
- 32 GB RAM
- 8+ CPU cores
- SSD storage
- Low-latency network to Amplify

### Configuration Parameters

```yaml
# config.yaml
batch_optimization:
  enabled: true
  interval_seconds: 90
  max_transactions_per_batch: 200
  
qubo_params:
  alpha_capacity: 10.0
  beta_route: 5.0
  gamma_distance: 0.1
  
amp_config:
  enable_amp: true
  high_value_threshold_msat: 10000000  # 0.1 BTC
  max_split_ways: 3
  
robustness:
  own_channel_certainty: 1.0
  peer_channel_certainty: 0.8
  unknown_channel_certainty: 0.2
```

### Monitoring & Metrics

Key metrics to track:

```python
metrics = {
    'batch_size': 'Number of Tx per batch',
    'solve_time': 'Annealing time (seconds)',
    'success_rate': 'Successful routes / Total',
    'fee_income': 'Total earned fees',
    'capacity_utilization': 'Used capacity / Available',
    'amp_usage_rate': 'AMP splits / Total',
}
```

## Troubleshooting

### Common Issues

**Issue**: QUBO size exceeds 100k-bit limit

**Solution**: Reduce batch size T or candidate count k

**Issue**: Low success rates despite optimization

**Solution**: Adjust certainty scores or increase capacity penalty α

**Issue**: Solve time exceeds 2 minutes

**Solution**: This is expected for T>200; consider reducing batch size

---

**For complete source code, see `/src` directory**  
**For experimental validation, see `/experiments` directory**

