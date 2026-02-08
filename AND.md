# AND

## Task description

The **AND** task evaluates whether an evolved Dynamic Neural Field (DNF) architecture can implement a **logical conjunction** over two binary inputs.

The desired behavior is:

1. Two independent input fields encode binary values (0 or 1) as localized activation peaks.
2. The output field should exhibit a self-stabilized peak **only when both inputs are active**.
3. If either input is inactive, the output must remain at baseline.

---

## Highest-fitness minimal phenotype

The AND task converges reliably to a **minimal three-field architecture**:

* **Fields:** 3 (two inputs, one output)
* **Hidden fields:** 0
* **Connections:** 2 feedforward couplings (one from each input to the output)
* **Dynamics:**

  * Input fields: self-stabilized peaks representing binary values
  * Output field: self-stabilized peak gated by convergent excitation

<img alt="and-phenotype@320x" src="https://github.com/user-attachments/assets/757b3e50-2aa0-4e7f-b5bb-bce14c0ac0ad" />

The figure above illustrates:

* Individual input activations (top and bottom)
* Convergent coupling into the output field
* Output activation occurring **only when both inputs are active**

This implements logical AND without explicit thresholding or symbolic rules.

---

## Experiment-level statistics across runs

Analysed **100 runs**; **100 reached the fitness threshold**
(**100.0% success**, threshold = **0.950**)

### Generations to threshold (successful runs)

* **Mean:** 3.15
* **Median:** 3.00
* **Std:** 0.78

### Convergence speed

* **Mean convergence rate (fitness gain/gen):** 0.2407
* **Mean fitness improvement/gen:** 0.2407

### Architecture (successful solutions)

* **Hidden fields (mean ± std):** 0.00 ± 0.00
* **Enabled connections (mean ± std):** 2.00 ± 0.00

### Notable runs

| label                    | run                  | value    |
| ------------------------ | -------------------- | -------- |
| Highest max fitness      | 2026-02-07 20h47m11s | 0.988201 |
| Lowest max fitness       | 2026-02-07 20h05m46s | 0.950229 |
| Fastest to threshold     | 2026-02-07 20h03m03s | 2.0      |
| Slowest to threshold     | 2026-02-07 20h17m54s | 5.0      |
| Most hidden fields       | 2026-02-07 20h01m58s | 0.0      |
| Most enabled connections | 2026-02-07 20h01m58s | 2.0      |

---


https://github.com/user-attachments/assets/4a678057-521b-4156-bcce-1ec2c3da90eb


## Takeaway

The AND task demonstrates that neat-dnfs can:

* Solve **symbolic logical operations** using continuous neural dynamics
* Converge rapidly and reliably
* Produce **fully interpretable, minimal architectures**