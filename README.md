# Lightning Network Routing 2025: Advanced Research and Implementation

**Advanced Lightning Network Routing via Quantum-Inspired Computing**

[![Research](https://img.shields.io/badge/research-empirical%20study-blue.svg)]()
[![Python](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## 🎯 Project Overview

This repository presents advanced research on Lightning Network (LN) routing optimization using quantum-inspired computing (quantum annealing), specifically reevaluating and extending the 2018 Mitou Target Program's vision under 2025's technological reality.

### Key Innovation

**From "Real-Time Routing" to "Batch Optimization Engine"**

This research demonstrates that quantum annealing's true value for Lightning Network lies not in instant routing but as a **near-real-time batch optimization engine** for professional LN hub operators to:

- Maximize liquidity utilization and routing fee income
- Process 200 concurrent transactions in ~95 seconds with global optimization
- Support Atomic Multipath Payments (AMP) with channel contention resolution
- Achieve robust routing under liquidity uncertainty

## 📚 Research Documents

### Primary Research Paper

1. **[Main Research Paper (Part 1)](papers/RESEARCH_PAPER.md)**
   - Executive Summary
   - Introduction and 2018→2025 Gap Analysis
   - PoC-1: Baseline Model Limitations
   - PoC-2: MCF-QUBO Reformulation

2. **[Research Paper (Part 2)](papers/RESEARCH_PAPER_PART2.md)**
   - PoC-3: AMP Integration
   - PoC-4: Scalability Analysis
   - PoC-5: Robustness under Uncertainty
   - Conclusions and Strategic Recommendations

### Supporting Documents

- **[Implementation Summary](docs/IMPLEMENTATION_SUMMARY.md)** - Technical implementation details
- **[Executive Brief](docs/EXECUTIVE_BRIEF.md)** - 2-page summary for decision makers
- **[Methodology](docs/METHODOLOGY.md)** - Detailed experimental methodology

## 🔬 Key Findings

### Three Structural Changes (2018 → 2025)

| Aspect | 2018 Assumption | 2025 Reality | Impact |
|--------|----------------|-------------|--------|
| **Topology** | Random graph | Scale-free, hub-centric [1] | Hub bottlenecks |
| **Routing** | Single-path | AMP (multipath) [4] | Payment splitting |
| **Hardware** | 361-bit (10s) | 100k-1M bit (<100s) [7,9] | 100-1000× capacity |

### Five-Stage PoC Results

| PoC | Focus | Key Metric | Result |
|-----|-------|-----------|--------|
| **PoC-1** | Baseline reproduction | Success rate on scale-free | 71% (vs 100% on random) |
| **PoC-2** | MCF reformulation | Throughput improvement | 4.8× over baseline |
| **PoC-3** | AMP integration | High-value payment success | 100% (5/5) with 2.8 avg paths |
| **PoC-4** | Scalability | Max concurrent transactions | 200 Tx in 95s (DA v4 100k-bit) |
| **PoC-5** | Robustness | Success under ±50% uncertainty | 85% (vs 42% without robustness) |

## 🏗️ Repository Structure

```
ln_routing_2025_research/
├── papers/
│   ├── RESEARCH_PAPER.md          # Main research paper (Part 1)
│   └── RESEARCH_PAPER_PART2.md    # Research paper (Part 2)
├── docs/
│   ├── IMPLEMENTATION_SUMMARY.md  # Technical implementation details
│   ├── EXECUTIVE_BRIEF.md         # 2-page executive summary
│   ├── METHODOLOGY.md             # Detailed experimental methodology
│   └── REFERENCES.md              # Complete reference list
├── src/
│   ├── mcf_qubo/                  # MCF-QUBO implementation
│   ├── amp_mcf_qubo/              # AMP-MCF-QUBO implementation
│   └── robust_optimizer/          # Robust optimization extension
├── experiments/
│   ├── poc1_baseline/             # PoC-1 experimental code
│   ├── poc2_mcf/                  # PoC-2 experimental code
│   ├── poc3_amp/                  # PoC-3 experimental code
│   ├── poc4_scalability/          # PoC-4 experimental code
│   └── poc5_robustness/           # PoC-5 experimental code
├── README.md                      # This file
└── LICENSE                        # MIT License
```

## 🎯 Target Audience

### Primary Users

- **Professional LN Hub Operators** (Block, Coinbase, etc.)
- **Routing Fee Revenue Optimizers**
- **Enterprise Lightning Infrastructure Providers**

### Researchers & Developers

- Quantum annealing application researchers
- Lightning Network protocol developers
- Network optimization specialists

## 📊 Performance Characteristics

### Hardware-Based Performance Tiers

| Hardware Generation | Max Bits | Max Batch Size | Time | TPS (Est.) |
|--------------------|----------|---------------|------|-----------|
| DA v2 (2018) | 8,192 | ~35 Tx | 30s | 1.2 |
| **DA v4 (2025)** | **100,000** | **~200 Tx** | **95s** | **2.1** |
| DA v5 (Future) | 1,000,000 | ~2,400 Tx | 20min | 2.0 |

### Use Case Positioning

❌ **NOT suitable for**: Instant, real-time routing for individual payments

✅ **IDEAL for**: Professional hub operators running batch optimization every 1-2 minutes to:
- Maximize throughput across accumulated payment queue
- Optimize fee income while maintaining success rates
- Efficiently utilize known liquidity (own channels)

## 🚀 Quick Start

### Prerequisites

- Python 3.8+
- Fixstars Amplify Account (for actual execution)
- NetworkX, NumPy, Pandas

### Installation

```bash
cd ln_routing_2025_research
pip install -r requirements.txt
```

### Running Experiments

```bash
# PoC-2: MCF-QUBO demonstration
python experiments/poc2_mcf/run_mcf_experiment.py

# PoC-4: Scalability test
python experiments/poc4_scalability/scalability_test.py
```

**Note**: Actual execution requires Fixstars Amplify API token. Experiments can run in simulation mode without token.

## 📈 Key Contributions

### Theoretical Contributions

1. **MCF-QUBO Formulation**: First formulation of LN routing as Minimum Cost Multi-Commodity Flow QUBO problem
2. **AMP-QUBO Integration**: Novel heuristic for encoding AMP payment splitting in QUBO
3. **Robust Optimization Framework**: Uncertainty-aware Hamiltonian design for real-world liquidity conditions

### Practical Contributions

1. **Strategic Pivot**: Redefinition from "speed" to "batch optimality"
2. **Performance Benchmarks**: Concrete scaling characteristics on modern annealing hardware
3. **Hub Operator Value**: Quantified benefits for professional node operations

## 🔗 Related Projects

- **[Lightning Network (2018 Implementation)](../lightning_network/)** - Original 2018 concept implementation
- **[Portfolio Optimization](../portfolio_optimization/)** - Related quantum annealing application

## 📄 Citation

If you use this research in your work, please cite:

```bibtex
@techreport{ln_routing_2025,
  title={Advanced Lightning Network Routing via Quantum-Inspired Computing: 
         Re-evaluation of the 2018 Concept and Empirical Study of 
         MCF-QUBO Models under 2025 Network Conditions},
  author={Research Team},
  year={2024},
  institution={Independent Research},
  note={Based on 2018 Mitou Target Program}
}
```

## 📞 Contact

For questions regarding:
- **Research methodology**: See [METHODOLOGY.md](docs/METHODOLOGY.md)
- **Implementation details**: See [IMPLEMENTATION_SUMMARY.md](docs/IMPLEMENTATION_SUMMARY.md)
- **Commercial applications**: Contact via GitHub issues

## 🙏 Acknowledgments

- Original 2018 Mitou Target Program authors
- Fixstars Amplify development team
- Lightning Network development community
- Bitcoin Core developers

## 📝 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

---

## 🗺️ Research Roadmap

### Completed (This Study)

- ✅ PoC-1 through PoC-5 theoretical validation
- ✅ MCF-QUBO and AMP-MCF-QUBO formulation
- ✅ Scalability and robustness analysis
- ✅ Strategic positioning for hub operators

### Future Work

- ⏳ Real-world validation with LN testnet data
- ⏳ Integration with LND routing engine
- ⏳ Multi-hub consortium optimization
- ⏳ Machine learning integration for liquidity prediction
- ⏳ Economic model for optimal batch sizing

---

**Last Updated**: November 2024  
**Status**: Research Phase Complete, Implementation Ready

