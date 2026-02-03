# neat-dnfs wiki

<img src="https://github.com/user-attachments/assets/56160f1e-4aac-4b70-bd4b-e440718c6d03" alt="logo" width="800" height="800">


<p align="center">
  <b>Welcome to the neat-dnfs wiki.</b><br/>
  This site documents the benchmark tasks, evolved minimal phenotypes, and statistical results across runs.
</p>

---

## What is neat-dnfs?

**neat-dnfs** is a neuroevolutionary framework that extends **NEAT** to evolve **Dynamic Neural Field (DNF)** architectures—optimizing both **intrinsic field dynamics** (e.g., kernel parameters, time constants) and **inter-field topology** (fields + couplings). 

[![Watch the video](https://img.youtube.com/vi/2QaL6OVnpkY/maxresdefault.jpg)](https://youtu.be/2QaL6OVnpkY)
---

## Task suite overview

Our evaluation follows a hierarchy of tasks where behaviour must emerge from continuous-time and space DNF dynamics. 
Each task page includes:

* A short task description + trial structure
* The **highest-fitness solution** (with **minimal topology**)
* **Experiment-level statistics across runs** (success rates, generations-to-threshold, architecture complexity, performance, notable runs)

### Core Dynamic Field Theory mechanisms

These tasks target foundational DFT behaviours: detecting input, maintaining working memory, and selecting among competitors. 

* **Detection Instability**
  A transient stimulus should create a peak that propagates to the output, then both fields should return to baseline after stimulus removal. 

* **Memory Instability**
  Like detection, but the **output** must maintain a self-sustained peak after stimulus offset (working memory), while the input returns to baseline. 

* **Selection Instability**
  Two stimuli are presented; the input represents both, while the output must settle into **winner-take-all** selection of a single location, then decay after offset. 

### Neuropsychology-grounded compositional tasks

These require structural innovation—typically introducing an intermediate field that stores an internal trace and biases later decisions. 

* **DMTS (Delayed Match-to-Sample)**
  Sample → delay → test (match vs non-match). The system must internally retain the sample information during the delay and then select the matching item in the test phase. 

* **IOR (Inhibition of Return)**
  Cue → delay → test (old + new). The model should detect the **novel** cue first, via a persisting inhibitory trace of the cued location. 

### Logic tasks

Simple boolean tasks included for comparison/coverage:

* **AND**
* **XOR**

---

## Where to start

### Task pages

Browse tasks here (each page includes best phenotype + stats):

* Detection Instability
* Memory Instability
* Selection Instability
* DMTS
* IOR
* AND
* XOR

### Statistics

Each task page contains experiment-level summaries, for example:

* success rate and fitness threshold attainment
* generations-to-threshold distribution (mean/median/std)
* convergence speed (fitness gain/gen)
* architecture statistics (hidden fields, enabled connections)
* notable runs (highest fitness, fastest convergence, etc.)
