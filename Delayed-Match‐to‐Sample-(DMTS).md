# Delayed Match-to-Sample (DMTS)

## Task description

The **Delayed Match-to-Sample (DMTS)** task evaluates whether an evolved Dynamic Neural Field (DNF) architecture can perform **memory-guided decision-making**.

The desired behaviour is:

1. A **sample stimulus** is presented at a particular feature/location.
2. The system must **encode and maintain** this sample internally during a delay period.
3. Two or more **test stimuli** are then presented.
4. The system should **select the stimulus matching the memorised sample**, while suppressing non-matching alternatives.

This task is a canonical paradigm in cognitive neuroscience for studying **working memory and comparison-based decision processes**.

---

## Highest-fitness minimal phenotype

DMTS consistently requires a **three-field architecture**, with explicit separation between perception, memory, and decision:

* **Fields:** 3 (input, memory, output)
* **Hidden fields:** typically 1–3
* **Connections:** multiple feedforward couplings
* **Dynamics:**

  * Input field: stimulus-driven encoding of samples and test cues
  * Memory field: sustained representation of the sample across the delay
  * Output field: competitive selection biased toward the matching stimulus

<img alt="dmts-phenotype-wbg" src="https://github.com/user-attachments/assets/ad73b0f2-4dfa-4fb7-9d75-fb202a2f8792" />


The figure above illustrates:

* Encoding of the sample in a dedicated memory field
* Maintenance of the sample representation during the delay
* Matching-based selection in the output field

The evolved solution closely mirrors classical Dynamic Field Theory accounts of DMTS.

---

## Experiment-level statistics across runs

Analysed **104 runs**; **104 reached the fitness threshold**
(**100.0% success**, threshold = **0.950**)

---

### Generations to threshold (successful runs)

* **Mean:** 48.44
* **Median:** 41.00
* **Std:** 32.01

---

### Convergence speed

* **Mean convergence rate (fitness gain/gen):** 0.0177
* **Mean fitness improvement/gen:** 0.0201

---

### Architecture (successful solutions)

* **Hidden fields (mean ± std):** 1.30 ± 0.50
* **Enabled connections (mean ± std):** 3.46 ± 1.23

---

### Notable runs

| label                    | run                  | value    |
| ------------------------ | -------------------- | -------- |
| Highest max fitness      | 2026-01-22 12h47m03s | 0.987305 |
| Lowest max fitness       | 2026-01-28 05h08m57s | 0.950243 |
| Fastest to threshold     | 2026-01-23 00h27m03s | 10.0     |
| Slowest to threshold     | 2026-01-23 21h18m55s | 159.0    |
| Most hidden fields       | 2026-01-23 21h18m55s | 3.0      |
| Most enabled connections | 2026-01-23 21h18m55s | 8.0      |

---

## Takeaway

DMTS represents a **qualitative leap in cognitive complexity**:

* Evolution must coordinate **memory maintenance and stimulus comparison**.
* Convergence is slower and architectures are more elaborate.
* Nevertheless, neat-dnfs reliably evolves **interpretable, modular solutions** aligned with neurocognitive theory.

This task demonstrates that the framework supports **compositional cognition**, not just isolated instabilities.
