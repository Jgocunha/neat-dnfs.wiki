# Inhibition of Return (IOR)

## Task description

The **Inhibition of Return (IOR)** task evaluates whether an evolved Dynamic Neural Field (DNF) architecture can exhibit **novelty-biased orienting behaviour**, a well-established phenomenon in human attention.

The desired behaviour is:

1. An initial **cue stimulus** is presented at a spatial location.
2. The system forms an internal representation of the cued location.
3. After a delay, **two test cues** are presented simultaneously:

   * One at the **previously cued** location
   * One at a **novel** location
4. The system should preferentially respond to the **novel location**, inhibiting return to the previously attended position.

This task requires the emergence of a **persistent inhibitory trace** that biases subsequent selection decisions.

---

## Highest-fitness minimal phenotype

Unlike the earlier instability tasks, IOR consistently requires **additional structure** beyond a two-field architecture:

* **Fields:** 3 (input, memory, output)
* **Hidden fields:** typically 1–2
* **Connections:** multiple feedforward and inhibitory couplings
* **Dynamics:**

  * Input field: stimulus-driven representation of spatial cues
  * Memory field: sustained encoding of the initial cue
  * Output field: competitive selection biased by inhibitory input from memory

<img alt="ior-phenotype-wbg" src="https://github.com/user-attachments/assets/1f78691c-21f8-455c-bdad-e225af2bf384" />


The figure above illustrates:

* Storage of the initial cue in a dedicated memory field
* Inhibitory projections suppressing the previously cued location
* Selection of the **novel** cue in the output field

This architecture mirrors classical Dynamic Field Theory accounts of IOR.

---

## Experiment-level statistics across runs

Analysed **122 runs**; **122 reached the fitness threshold**
(**100.0% success**, threshold = **0.950**)

---

### Generations to threshold (successful runs)

* **Mean:** 76.03
* **Median:** 57.50
* **Std:** 54.53

---

### Convergence speed

* **Mean convergence rate (fitness gain/gen):** 0.0151
* **Mean fitness improvement/gen:** 0.0152

---

### Architecture (successful solutions)

* **Hidden fields (mean ± std):** 1.19 ± 0.39
* **Enabled connections (mean ± std):** 3.43 ± 0.96

---

### Notable runs

| label                    | run                  | value    |
| ------------------------ | -------------------- | -------- |
| Highest max fitness      | 2026-01-20 17h15m00s | 0.989475 |
| Lowest max fitness       | 2026-01-20 13h59m51s | 0.950067 |
| Fastest to threshold     | 2026-01-21 01h44m27s | 8.0      |
| Slowest to threshold     | 2026-01-21 23h38m17s | 193.0    |
| Most hidden fields       | 2026-01-20 13h18m36s | 2.0      |
| Most enabled connections | 2026-01-21 03h06m50s | 7.0      |

---

## Takeaway

IOR is the **most demanding task** in the benchmark suite:

* Convergence is slow and highly variable.
* Successful solutions require **explicit memory-mediated inhibition**.
* Evolution reliably discovers architectures consistent with **neuropsychological models of attention**.

This task demonstrates that neat-dnfs can evolve **functionally interpretable, multi-field cognitive architectures**, not just minimal reactive systems.