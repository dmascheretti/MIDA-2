# Quiz · Introduction

Quick self-check on the course introduction. Answer first, then open the solution.

Guide chapter: [`guide/00-intro.md`](../guide/00-intro.md)

---

## A. Flashcards

**A1.** What are the two main problems of MIDA 2?

<details><summary>Answer</summary>

1. **System identification**: building a model of a dynamic system from measured data (black-box).
2. **Software (virtual) sensing**: estimating variables that aren't measured, from the ones that are (model-based with the KF, or black-box).

</details>

**A2.** Define the longitudinal wheel slip. What do $`\lambda = 0`$ and $`\lambda = 1`$ mean?

<details><summary>Answer</summary>

$`\lambda = \dfrac{v - \omega R}{v}`$ (braking). $`\lambda = 0`$: free-rolling wheel ($`\omega R = v`$). $`\lambda = 1`$: locked wheel ($`\omega = 0`$, $`v \gt 0`$).

</details>

**A3.** Why does the ABS control the slip around $`\bar\lambda`$?

<details><summary>Answer</summary>

$`F_x(\lambda)`$ has a peak at $`\bar\lambda`$: maximum braking force. Beyond the peak the system is unstable (more slip → less force → the wheel locks), and a locked wheel gives less braking force and no steering. The ABS keeps $`\lambda`$ near $`\bar\lambda`$.

</details>

**A4.** White-box vs. black-box modelling: one advantage and one drawback of each.

<details><summary>Answer</summary>

- **White-box** (first principles): physically interpretable; but slow to build, many parameters that are hard to measure.
- **Black-box** (from data): quick, no physics needed; but needs an informative experiment and validation, and the parameters have no physical meaning.
- **Grey-box**: physical structure + some parameters estimated from data.

</details>

**A5.** Why can't we simply measure the vehicle speed $`v`$ to compute $`\lambda`$?

<details><summary>Answer</summary>

GPS isn't always available (tunnels, urban canyons) and optical ground-speed sensors are expensive and unreliable (dirt, weather). So $`v`$ (and therefore $`\lambda`$) must be **estimated** from cheap measurements (wheel speeds, accelerations…): a SW-sensing problem.

</details>

**A6.** What is "end-to-end AI for control" and what is its main risk?

<details><summary>Answer</summary>

Learn directly the map from sensor measurements $`s(t)`$ to the control action $`u(t)`$, imitating a good existing controller. Risks: it's only as good as the data/controller it imitates, the data must cover all operating conditions, and closed-loop **stability guarantees** are hard to get.

</details>

---

## B. Multiple choice

**B1.** In the ABS example, input and output of the system are

(a) $`u = \lambda`$, $`y = V`$ (b) $`u = V`$ (motor voltage), $`y = \lambda`$ (slip) (c) $`u = F_x`$, $`y = v`$ (d) $`u = \omega`$, $`y = v`$

<details><summary>Answer</summary>

**(b)**.

</details>

**B2.** Which chapter matches "black-box identification, parametric, transfer function, time domain"?

(a) 2.1 (b) 2.2 (c) 2.3 (d) 2.4

<details><summary>Answer</summary>

**(b)**. 2.1 is non-parametric (SS, 4SID), 2.3 is the frequency domain, 2.4 is the Kalman filter.

</details>
