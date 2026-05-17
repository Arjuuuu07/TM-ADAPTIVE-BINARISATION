# TM-ADAPTIVE-BINARISATION
# Binary Cut Pipeline for Tsetlin Machine
**Iterative Literal Search for Tabular Binary Classification**

Independent research project exploring adaptive binarization for Tsetlin Machines. The pipeline achieves consistent accuracy improvements across 8 benchmark datasets by refining cut-points using automata feedback.

---

## Results Summary

Evaluated against three strong baselines on public tabular datasets:

| Dataset | Best Baseline | Our Pipeline | Δ Accuracy |
|---|---|---|---|
| **Diabetes** | 0.7191 | **0.8090** | +0.0899 |
| **German Credit** | 0.7550 | **0.7700** | +0.0150 |
| Magic Telescope | 0.8651 | 0.8743 | +0.0092 |
| Breast Cancer | 0.9649 | 0.9737 | +0.0088 |
| Load Grid | 0.9773 | 0.9834 | +0.0061 |
| Bank Churn | 0.8682 | 0.8723 | +0.0041 |
| Online Shoppers | 0.9004 | 0.9041 | +0.0037 |
| HTRU2 | 0.9810 | 0.9826 | +0.0016 |

**8/8 datasets improved on accuracy · 7/8 improved on F1**

Baselines: Thermometer TM, Literal Budget TM (2/4/8), Weighted Clause TM + LR

---

## Pipeline Architecture

Standard Tsetlin Machine binarization uses fixed percentile cuts before training. This pipeline iteratively refines those boundaries using Tsetlin Automata state feedback.

**Phase 1** — 9-percentile cuts for continuous features, boundary cuts for discrete  
**Initial TM** — 50-epoch training, extract TA states per literal  
**3-Rule Pruning** — Keep literals with strong automata signal (TA state threshold, inclusion rate, weighted sum)  
**Phase 2** — Add midpoint cuts between all known boundaries (survived + pruned), train, prune weak literals via 3-rule TA analysis, keep if improvement  
**Phase 3** — Iterative bisection between all known cuts (survived + pruned); each round trains, prunes weak literals via 3-rule TA analysis, and loops until patience exhausted on continuous search (up to 20 rounds)  
**Final Training** — 100 epochs on refined literal set + LR head for calibrated probabilities

Key insight: Let the automata themselves signal which boundaries are informationally useful, then densify the representation exactly where needed.

---

## Technical Highlights

- **Adaptive literal selection** — TA state analysis identifies which cut-points contribute to learned rules vs noise
- **Feature-type aware pruning** — Discrete features protected from aggressive pruning; continuous features refined iteratively
- **Multi-phase search** — Coarse-to-fine boundary refinement balances exploration and convergence
- **Clause activation head** — Logistic regression on TM clause outputs for probability calibration and AUC measurement

---

## Implementation Notes

Built using:
- **pyTsetlinMachine** (CAIR, University of Agder) — Core TM implementation
- **scikit-learn** — Baselines, metrics, preprocessing
- Train/Val/Test split: 60% / 20% / 20%
- Best validation-accuracy checkpointing throughout training

---

## Baseline Comparisons

All methods use the same train/val/test splits and hyperparameters where applicable:

**Thermometer TM** — Fixed decile cuts, no refinement  
**Literal Budget TM** — Clause sparsity constraints (2 / 4 / 8 literals per clause)  
**Weighted Clause TM** — TM + LR on clause activations (Phoulady et al. 2020)  

AUC computed via LR on clause activations for all methods to ensure fair comparison.

---

## Code Availability

Code available upon request — currently preparing for academic submission.

---

## References

- Granmo, O.-C. (2018). *The Tsetlin Machine*
- Abeyrathna, K. D., et al. (2023). *The Literal Budget Tsetlin Machine*
- Phoulady, A., et al. (2020). *The Weighted Tsetlin Machine*

---

*MSc AI & ML, IIIT Lucknow — 2025*
