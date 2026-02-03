# Selection Instability

## Task description

The **Selection Instability** task evaluates whether an evolved Dynamic Neural Field (DNF) architecture can perform **decision-making through competitive dynamics**.

The desired behaviour is:

1. **Multiple external stimuli** are presented simultaneously, inducing **multiple peaks** in the input field.
2. The input field maintains a multi-peak representation during stimulus presentation.
3. Activity is transmitted to the output field.
4. The output field resolves competition via **winner-take-all dynamics**, stabilizing a **single dominant peak**.
5. After stimulus offset, both fields relax back to baseline.

This task tests the emergence of **selection and decision-making** as a dynamical property, rather than as an explicit symbolic operation.

---

## Highest-fitness minimal phenotype

The highest-fitness solutions typically converge to a **near-minimal topology**, though with greater variability than detection or memory:

* **Fields:** 2 (input → output)
* **Hidden fields:** usually 0, occasionally 1–2
* **Connections:** typically 1 feedforward coupling, with optional additional connections
* **Dynamics:**

  * Input field: Mexican-hat kernel supporting stable multi-peak activation
  * Output field: Gaussian kernel enabling competitive suppression and selection

<img  alt="phenotype-selection-wbg" src="https://github.com/user-attachments/assets/a0a9c87d-d2a1-49d9-96d3-ea05fd04a74e" />

The figure above shows:

* Blue: activity during stimulus presentation
* Red: activity after stimulus removal

The output field selects a single stimulus location while suppressing competitors, implementing winner-take-all behavior.

---

## Experiment-level statistics across runs

Analysed **120 runs**; **120 reached the fitness threshold**
(**100.0% success**, threshold = **0.950**)

---

### Generations to threshold (successful runs)

* **Mean:** 13.00
* **Median:** 9.00
* **Std:** 12.26

---

### Convergence speed

* **Mean convergence rate (fitness gain/gen):** 0.0347
* **Mean fitness improvement/gen:** 0.0357

---

### Architecture (successful solutions)

* **Hidden fields (mean ± std):** 0.27 ± 0.56
* **Enabled connections (mean ± std):** 1.45 ± 1.07

---

### Notable runs

| label                    | run                  | value    |
| ------------------------ | -------------------- | -------- |
| Highest max fitness      | 2026-01-24 19h08m33s | 0.981938 |
| Lowest max fitness       | 2026-01-24 18h55m02s | 0.950192 |
| Fastest to threshold     | 2026-01-24 23h07m48s | 1.0      |
| Slowest to threshold     | 2026-01-24 20h15m51s | 73.0     |
| Most hidden fields       | 2026-01-24 19h08m33s | 2.0      |
| Most enabled connections | 2026-01-24 19h54m56s | 7.0      |

---

## Takeaway

Selection Instability is **substantially more demanding** than detection or memory:

* Convergence is slower and more variable.
* Some (very little) runs require **additional structure** beyond the minimal two-field topology.
* Nevertheless, **winner-take-all decision-making** reliably emerges from continuous DNF dynamics.

This task marks the transition from **representation** to **choice**.
