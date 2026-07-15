# RUNLOG

## Baseline Run

**Hypothesis**

The provided starter implementation serves as the reference point for all future experiments.

**Configuration**

- Optimizer: Adam
- Learning Rate: 3e-4
- Scheduler: None
- Gradient Clipping: None
- Weight Tying: Disabled
- Training Steps: 2000

**Result**

- Dev BPB: **2.3718**

**Conclusion**

This established the reference performance for all subsequent experiments.

---

## Experiment 1

**Hypothesis**

AdamW with decoupled weight decay, gradient clipping, and weight tying may improve optimization stability and generalization within the fixed training budget.

**Changes**

- Adam → AdamW
- Added gradient clipping
- Enabled weight tying

**Result**

- Previous BPB: **2.3718**
- New BPB: **2.3962**

**Conclusion**

Performance degraded compared to the baseline. The additional regularization and optimizer change did not improve generalization under the fixed 2,000-step budget. This configuration was rejected.

---

## Experiment 2

**Hypothesis**

Weight tying alone may improve parameter sharing and reduce overfitting while keeping the original optimizer.

**Changes**

- Enabled weight tying
- Adam optimizer unchanged

**Result**

- Previous BPB: **2.3718**
- New BPB: **2.4122**

**Conclusion**

Weight tying alone resulted in worse development performance. The baseline configuration remained superior.

---

## Experiment 3

**Hypothesis**

A cosine learning rate schedule may improve convergence by gradually reducing the learning rate throughout training.

**Changes**

- Added CosineAnnealingLR scheduler
- Adam optimizer retained

**Result**

- Previous BPB: **2.3718**
- New BPB: **2.6768**

**Conclusion**

The scheduler significantly degraded development performance under the fixed optimization budget. This configuration was rejected.

---

# Final Decision

The original baseline model produced the lowest development BPB (**2.3718**) among all evaluated configurations.

Therefore, the baseline checkpoint (`ckpt.pt`) was selected as the final submission.