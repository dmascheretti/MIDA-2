# 2.4 · Software sensing with the Kalman filter

## Overview

*Chapter 2.4 — SW-sensing in state space, using feedback on models: the **Kalman Filter**.*
State-space model with noise: $`x(t+1) = Fx(t) + Gu(t) + v_1(t)`$, $`y(t) = Hx(t) + v_2(t)`$. The Kalman filter (a copy of the model, corrected by the gain $`K`$) takes $`y(t)`$ and produces the state estimate $`\hat x(t)`$.

### State-space model with noise; the model is GIVEN

```math
\begin{cases}x(t+1) = Fx(t) + Gu(t) + v_1(t)\\ y(t) = Hx(t) + v_2(t)\end{cases}
```
**Assumption**: the system model is **given**, usually developed in a **white-box** way (physics).

Unlike chapters 2.1–2.2, here we don't identify the model: we **use** it to estimate what we can't measure. (If you don't have the model, you identify it first with 4SID, chapter 2.1, or by grey-box methods.)

## Why software sensing

### Motivation and goals of the KF (1 and 2)

Given an SS model, KF theory solves the following problems optimally:
1. **$`k`$-step-ahead prediction of the output** $`\hat y(t+k\mid t)`$: already solved in chapter 2.2 with TF models.
2. **$`k`$-step-ahead prediction of the state** $`\hat x(t+k\mid t)`$ from $`\{u(1..t)\}`$, $`\{y(1..t)\}`$. **New**: the state is not measured, and this can't be done with TF models (they have no state).

### Goal 3: estimating the state (filtering)

3. **Estimate the state now**: $`\hat x(t\mid t)`$, given $`\{y(1),\dots,y(t)\}`$. Not a prediction but an **estimate** of the current state. This is **SW-sensing / virtual sensing / variable estimation**.

### Why SW-sensing matters

MIMO system: $`m`$ inputs (control variables or measurable disturbances), $`n`$ states (internal variables), $`p`$ measured outputs.
**Typical situation: $`n\gg p`$**, i.e. far fewer sensors than state variables.
Having the **full state** (measured or estimated) is very important for: **controller design** (e.g. state-feedback methods) and **monitoring** (fault detection, ageing detection, predictive maintenance).

### SW-sensing fills the gap between sensors and states

System with non-measured disturbances. Its measured inputs and outputs feed a **Kalman filter** (the SW-sensing algorithm), which outputs $`\hat x(t\mid t)`$: a "**sensorless**" measurement of the state.

### Example: tyre pressure monitoring

1. **Direct TPMS**: 4 physical pressure sensors (one per wheel).
2. **Indirect TPMS (i-TPMS)**: **software estimation** of $`\hat p_1,\dots,\hat p_4`$ from wheel speeds $`\omega_1..\omega_4`$, GPS, steering angle.

How i-TPMS works: a deflated tyre has a smaller rolling radius, so it spins faster at the same vehicle speed, and its torsional/vertical resonance frequency shifts. Comparing the wheel speeds against each other and against the vehicle speed (GPS) reveals the pressure change, with no extra sensors.

### Design dilemma: SW-sensing vs. physical sensing

When both options exist there's a **trade-off between fixed and variable cost**. Physical sensing has a **variable** cost ($`N\times`$ unit cost); SW-sensing has a **fixed** development cost (the algorithm), with a near-zero cost per unit.
- **Large-volume production**: SW-sensing is cheaper.
- **Low-volume production**: physical sensors can be cheaper.
- If physical sensing is **not an option**, the choice is easy.

Break-even analysis: plot total cost vs. production volume $`N`$. Physical sensing is a line through the origin (slope = unit cost); SW-sensing is a nearly flat line at the development cost. They cross at $`N^* = \text{dev. cost}/\text{unit cost}`$; above $`N^*`$ SW-sensing wins.

### Key questions in SW-sensing design

1. **Is it cheaper** than physical sensing? (cost)
2. **Is it feasible?** → **observability** of the state from the outputs.
3. **Is the quality good enough?** The SW-sensing estimation error plays the role of the noise of a physical sensor.

### SW-sensing with a cheap physical sensor

Is SW-sensing useful even when a cheap physical sensor is available? **Yes.**
- Main benefit: improve the **SNR** of the physical sensor (noise cleaning).
- **Redundancy (fail-safe)**: monitor whether the physical sensor works well (**fault detection**), and replace it on-line if it fails.
- Key setup: a **primary** physical sensor plus a **secondary (redundant)** SW sensor.

### Improving a physical sensor

We measure $`y_1(t) = x_2(t)`$, but the measurement is affected by significant noise. Standard solution: **low-pass filtering** → $`\hat y_1(t)`$, a smooth but **delayed** version of $`x_2(t)`$.

### Low-pass filtering vs. SW-sensing in feedback

- A low-pass filter introduces a **phase lag**.
- If the filtered signal is used for **feedback control**, the lag reduces the **phase margin**: less robustness, risk of instability.
- A **software sensor** (model-based estimation, using $`u`$ and $`y`$) gives **noise reduction without phase lag**, because it exploits the structure of the physical system.

A filter only knows the signal, so to reject noise it must average over the past (introducing delay). An observer knows the **dynamics**: it can *predict* how the signal should evolve and use the noisy measurement only to correct that prediction. The model "fills in" the missing information instead of a delay.

## The basic system and its assumptions

### From the basic system to extensions

1. **Basic system**: no exogenous input (time series), linear, time-invariant. Basic problem: **one-step prediction**.
2. **Extensions**: $`k`$-step prediction (including $`k = 0`$, the "filter"), exogenous input, time-varying systems ($`F(t), G(t), \dots`$).
3. **Nonlinear** systems → **Extended Kalman Filter (EKF)**.

### Detailed description of the basic system

```math
\mathcal S:\ \begin{cases}x(t+1) = Fx(t) + v_1(t) & \text{(state equation)}\\ y(t) = Hx(t) + v_2(t) & \text{(output equation)}\end{cases}
```
(For the basic problem $`u(t)`$ is removed, i.e. $`Gu(t)`$ and $`Du(t)`$ are crossed out.) $`x\in\mathbb R^n`$, $`y\in\mathbb R^p`$. MIMO in general (SISO is a special case).

### The state noise $`v_1(t)`$

$`v_1(t)\in\mathbb R^n`$ is the **state noise** (or **model noise**): it accounts for model errors and unmeasured disturbances. $`v_1\sim WN(0, V_1)`$:
1. $`E[v_1(t)] = 0`$;
2. $`E[v_1(t)v_1(t)^\top] = V_1`$: an $`n\times n`$ covariance matrix, symmetric, **positive semidefinite** ($`V_1\succeq0`$);
3. $`E[v_1(t)v_1(t-\tau)^\top] = 0`$ for all $`t`$ and all $`\tau\ne0`$ (**whiteness**).

$`V_1`$ is only semidefinite because some states may not be disturbed at all (e.g. an integrator: position = integral of velocity, exact).

### The output noise $`v_2(t)`$

$`v_2(t)\in\mathbb R^p`$ is the **output (measurement) noise**, $`v_2\sim WN(0, V_2)`$: zero mean; $`E[v_2v_2^\top] = V_2`$, $`p\times p`$, symmetric, **positive definite by assumption** ($`V_2\succ0`$); white.
$`V_2\succ0`$ is needed in the KF equations, where $`HPH^\top + V_2`$ must be invertible.

$`V_2\succ0`$ means every sensor has *some* noise. Physically reasonable, and it guarantees that the matrix inverted in the gain formula is nonsingular.

### Relationship between $`v_1`$ and $`v_2`$

```math
E\big[v_1(t)v_2(t-\tau)^\top\big] = \begin{cases}V_{12} & \tau = 0\\ 0 & \tau\neq0\end{cases}
```
They can be correlated only at the same time. $`V_{12}`$ is the $`n\times p`$ cross-covariance. In real applications we almost always assume **$`V_{12} = 0`$** ($`v_1\perp v_2`$).

### Initial conditions

Probabilistic description of $`x(1)`$: $`E[x(1)] = X_0`$, $`\operatorname{var}[x(1)] = E[(x(1) - X_0)(x(1) - X_0)^\top] = P_0`$.
$`P_0 = 0`$ means the initial condition is known perfectly. Also assume $`x(1)\perp v_1(t)`$ and $`x(1)\perp v_2(t)`$ (the I.C. is uncorrelated with the noises).
These are technical assumptions that guarantee the theoretical **optimality** of the KF.

## The Kalman filter equations

### The KF solution for the basic problem (no proof)

```math
\begin{aligned} \hat x(t+1\mid t) &= F\hat x(t\mid t-1) + K(t)\,e(t) &&\text{state eq. with correction}\\ \hat y(t\mid t-1) &= H\hat x(t\mid t-1) &&\text{output eq.}\\ e(t) &= y(t) - \hat y(t\mid t-1) &&\text{innovation (output error)}\\ K(t) &= \big(FP(t)H^\top + V_{12}\big)\big(HP(t)H^\top + V_2\big)^{-1} &&\text{KF gain}\\ P(t+1) &= \big(FP(t)F^\top + V_1\big) - \big(FP(t)H^\top + V_{12}\big)\big(HP(t)H^\top + V_2\big)^{-1}\big(FP(t)H^\top + V_{12}\big)^\top &&\text{Difference Riccati Equation (DRE)} \end{aligned}
```
Two dynamic equations, each needing an initial condition: $`\hat x(1\mid0) = E[x(1)] = X_0`$, $`P(1) = \operatorname{var}[x(1)] = P_0`$.

**Memorise this algorithm**: it is the core of the chapter. The gain $`K(t)`$ and $`P(t)`$ do **not** depend on the data, so they can be computed off-line. Only $`\hat x`$ depends on the measurements.

Don't confuse the innovation $`e(t)`$ with the white noise $`e(t)`$ of the ARMA chapter. They are related: for the steady-state KF, the innovation is exactly the white noise of the equivalent canonical model.

### Structure of $`K(t)`$ and the DRE

Every term has the shape $`\big(\square\,P(t)\,\lozenge^\top + \text{noise matrix}\big)`$:
- **"State"**: $`FP(t)F^\top + V_1`$
- **"Output"**: $`HP(t)H^\top + V_2`$
- **"Mix"**: $`FP(t)H^\top + V_{12}`$

```math
K(t) = (\text{Mix})(\text{Output})^{-1},\qquad P(t+1) = (\text{State}) - (\text{Mix})(\text{Output})^{-1}(\text{Mix})^\top
```

A memory trick: $`F`$ goes with the state, $`H`$ with the output, and the noise matrix matches the pair ($`F,F\to V_1`$; $`H,H\to V_2`$; $`F,H\to V_{12}`$).

### The DRE is an autonomous nonlinear matrix difference equation

The DRE is a **nonlinear, matrix, difference equation** (studied by Count Jacopo Riccati in the early **1700s**). It's an **autonomous** dynamical system (no inputs):
```math
P(t+1) = f\big(P(t)\big),\qquad P(1) = P_0
```

### Meaning of $`P(t)`$

```math
P(t) = E\Big[\big(x(t) - \hat x(t\mid t-1)\big)\big(x(t) - \hat x(t\mid t-1)\big)^\top\Big] = \operatorname{cov}\big[x(t) - \hat x(t\mid t-1)\big]
```
$`P(t)`$ ($`n\times n`$, symmetric, positive semidefinite) is the **covariance matrix of the one-step prediction error of the state**.

That's why $`P`$ is so useful: its diagonal entries are the **variances of the estimation errors of each state**. It tells you how good the software sensor is (the "quality" key question) **before** you even run it on data.

### Block scheme of the KF

- **Physical system** $`\mathcal S`$: $`v_1\to(+)\to z^{-1}\to x(t)\to H\to(+v_2)\to y(t)`$, with feedback through $`F`$.
- **KF algorithm**: an identical copy, $`\hat x(t+1\mid t)\to z^{-1}\to\hat x(t\mid t-1)\to H\to\hat y(t\mid t-1)`$, with feedback through $`F`$, plus the **feedback correction**: $`e(t) = y(t) - \hat y(t\mid t-1)`$ is multiplied by $`K(t)`$ and added to the state update.
- Outputs: $`\hat y(t\mid t-1)`$ and the state estimate $`\hat x(t\mid t-1)`$.

### The idea behind the KF: simple and intuitive

- Make a **replica** of the system equations, without noise (a **digital twin**).
- Compute the estimated output $`\hat y(t\mid t-1)`$ and compare it with the real output $`y(t)`$.
- Make a **feedback correction** proportional to the output error.

The feedback is used **not for control** but for **state estimation**: the goal is to keep the model **aligned** with the real system.

Without correction ($`K = 0`$), the replica runs in open loop: any mismatch in the initial condition, or any disturbance $`v_1`$, makes it drift away from the real state (or diverge, if $`F`$ is unstable). The correction "pulls" it back using the measured output. The KF chooses $`K(t)`$ **optimally**, trading off trust in the model ($`V_1`$) against trust in the sensor ($`V_2`$).

### The idea of the "state observer" (known well before Kalman)

Kalman's fundamental contribution: showing how to compute the **optimal correction gain $`K(t)`$**.
$`K(t)`$ can easily be a big $`n\times p`$ matrix, which is very hard to tune by hand.
- $`K`$ **"too small"**: poor correction, poor estimation performance (the filter basically runs open loop).
- $`K`$ **"too big"**: the filter can become **unstable** and/or **over-amplify the noise** (it trusts the noisy sensor too much).

"State observer" (Luenberger, 1960s): the same structure, with $`K`$ chosen by **pole placement** of $`F - KH`$. The KF chooses $`K`$ to **minimise the variance of the estimation error**, taking the noise statistics into account.

### Kalman's optimal solution for $`K(t)`$

Kalman gave the **optimal** $`K(t)`$ in **closed form**, starting from the system model $`\{F, G, H, V_1, V_2, V_{12}\}`$ (plus $`X_0`$, $`P_0`$).
- The design **does NOT require a training dataset**: the basic KF is **not** an ML technique. We only need the model equations of $`\mathcal S`$.
- The **"dark side"**: we need reliable values of $`V_1, V_2, (V_{12})`$. These are usually estimated **empirically from a dataset**, so in practice the KF does need some "**training**" (tuning) on data.

Typical practice: $`V_2`$ from the sensor **datasheet** (or from data recorded with the system at rest). $`V_1`$ is a **tuning knob**: increase it if the filter is too slow or follows the model too much, decrease it if it's too noisy.

## Steady-state Kalman filter

### The KF is LTV even though the system is LTI

Even if $`\mathcal S`$ is **LTI**, the KF is an **LTV** system, because $`K(t)`$ is a time-varying matrix.

### Two problems with an LTV KF

1. **Checking asymptotic stability is very difficult** (nearly impossible in high dimension). Reminder: for an LTI system you check $`\operatorname{eig}(F)`$. For an LTV system, **even if all eigenvalues of $`F(t)`$ are strictly inside the unit circle for every $`t`$, stability is NOT guaranteed** (counter-intuitive).
2. **Computational load**: at every step $`K(t)`$ and the DRE must be updated. That can be very demanding when $`n`$ and $`p`$ are large, mainly because of the inversion of $`HP(t)H^\top + V_2`$ ($`p\times p`$).

### Looking for the LTI asymptotic solution

If $`P(t)\to\bar P`$ as $`t\to\infty`$, then $`K(t)\to\bar K`$. Using this **fixed gain** makes the KF an **LTI system** (the **steady-state Kalman filter**).

### Assume the steady-state KF exists; check its stability

```math
\hat x(t+1\mid t) = F\hat x(t\mid t-1) + \bar K\big(y(t) - H\hat x(t\mid t-1)\big) = \underbrace{(F - \bar KH)}_{\text{state matrix of the KF}}\hat x(t\mid t-1) + \bar K\,y(t)
```
The KF is stable if and only if all the eigenvalues of $`F - \bar KH`$ are strictly inside the unit circle. **This is different from the stability of the system**, which depends on $`\operatorname{eig}(F)`$.

The estimation error $`\tilde x(t) = x(t) - \hat x(t\mid t-1)`$ evolves as
$`\tilde x(t+1) = (F - \bar KH)\tilde x(t) + v_1(t) - \bar Kv_2(t)`$.
So stability of $`F - \bar KH`$ means **the effect of a wrong initial estimate dies out** and the error stays bounded. A **stable filter can estimate the state of an unstable system** (that's one of the main points of the KF).

### Existence of $`\bar K`$ ↔ existence of $`\bar P`$ (equilibrium of the DRE)

Reminder: an equilibrium of $`\dot x = f(x)`$ solves $`0 = f(\bar x)`$ (CT); an equilibrium of $`x(t+1) = f(x(t))`$ solves $`\bar x = f(\bar x)`$ (DT). Apply this to the DRE $`P(t+1) = f(P(t))`$: $`\bar P = f(\bar P)`$.

### The Algebraic Riccati Equation (ARE)

```math
\bar P = \big(F\bar PF^\top + V_1\big) - \big(F\bar PH^\top + V_{12}\big)\big(H\bar PH^\top + V_2\big)^{-1}\big(F\bar PH^\top + V_{12}\big)^\top
```
Not a dynamic equation but an **algebraic** one: the **ARE**. If $`\bar P`$ exists, it must solve the ARE (it's an equilibrium of the DRE). Then $`\bar K = (F\bar PH^\top + V_{12})(H\bar PH^\top + V_2)^{-1}`$.
**Three questions:**
1. **Existence**: does the ARE have (positive semidefinite) solutions?
2. **Convergence**: does $`P(t)\to\bar P`$ for every $`P_0\succeq0`$?
3. **Stability**: are all the eigenvalues of $`F - \bar KH`$ strictly inside the unit circle?

The ARE generally has **several** solutions (it's quadratic in $`\bar P`$), some of which aren't positive semidefinite (they can't be covariance matrices). We need the one that is p.s.d. **and** gives a stable filter (the "stabilising solution").

### Use the asymptotic KF theorems

Answering the three questions directly is very complicated, especially for large $`n`$. Two famous **asymptotic KF theorems** give **sufficient** (unfortunately **not necessary**) conditions for existence, convergence and stability.

### First asymptotic theorem

**Assumptions**: $`V_{12} = 0`$; $`\mathcal S`$ is **asymptotically stable** (all eigenvalues of $`F`$ strictly inside the unit circle).
**Then**:
- the ARE has **one unique** positive semidefinite solution $`\bar P\succeq0`$;
- the DRE **converges** to $`\bar P`$ for any $`P_0\succeq0`$;
- the corresponding $`\bar K`$ makes all the eigenvalues of $`F - \bar KH`$ strictly inside the unit circle.

### Preparing theorem 2: rewrite the state noise

Replace $`v_1(t)`$ by $`\Gamma\omega(t)`$ with $`\omega\sim WN(0, I)`$, so that $`V_1 = \Gamma\Gamma^\top`$ ($`\Gamma`$ is a "square root" of $`V_1`$).
Scalar example: $`v_1\sim WN(0,4) \Rightarrow v_1(t) = 2\,\omega(t)`$, $`\omega\sim WN(0,1)`$, $`\Gamma = 2`$.
```math
\mathcal S:\ \begin{cases}x(t+1) = Fx(t) + \Gamma\omega(t), & \omega\sim WN(0, I)\\ y(t) = Hx(t) + v_2(t), & v_2\sim WN(0, V_2)\end{cases}
```

For a diagonal $`V_1 = \operatorname{diag}(\lambda_i^2)`$, $`\Gamma = \operatorname{diag}(\lambda_i)`$. If some $`\lambda_i = 0`$ (states without noise), $`\Gamma`$ can be taken with fewer columns. In general use a Cholesky factor.

### Observability and controllability (from the noise)

- **Observability** of $`x`$ from $`y`$: $`\mathcal O = [H;\ HF;\ \dots;\ HF^{n-1}]`$ has full rank.
- **Controllability of $`x`$ from the noise** $`v_1 = \Gamma\omega`$: $`\mathcal R = [\Gamma\ \ F\Gamma\ \ \cdots\ \ F^{n-1}\Gamma]`$ has full rank.

Controllability from noise means: **every state is "excited" by the noise**. Intuitively, if a state isn't disturbed at all, the filter becomes "over-confident" about it ($`P\to`$ singular in that direction), and the steady-state gain stops correcting it. If that state is also unstable, the filter can fail.

### Second asymptotic theorem

**Assumptions**: $`V_{12} = 0`$; $`(F, H)`$ **observable**; $`(F, \Gamma)`$ **controllable**. **Asymptotic stability of the system is NOT required.**
**Then**:
- the ARE has **one unique positive definite** solution $`\bar P\succ0`$ (positive *definite*, which is stronger than positive semidefinite);
- the DRE **converges** to $`\bar P`$ for any $`P_0\succeq0`$;
- the corresponding $`\bar K`$ makes all the eigenvalues of $`F - \bar KH`$ strictly inside the unit circle.

| | Theorem 1 | Theorem 2 |
|---|---|---|
| Needs | $`F`$ asymptotically stable | $`(F,H)`$ observable, $`(F,\Gamma)`$ controllable |
| Gives | unique $`\bar P\succeq0`$ | unique $`\bar P\succ0`$ |
| Use when | stable system | possibly **unstable** system (e.g. integrators) |

Both need $`V_{12} = 0`$. Both are only **sufficient**: if neither applies, the steady-state KF may still work, but there's no guarantee.
(Weaker conditions exist, "detectability" and "stabilisability", but they aren't part of the course.)

## Coloured noise: state extension

### Coloured (non-white) noise: the trick is state extension

The KF formulas assume $`v_1`$ and $`v_2`$ are **white**. If they aren't, we **include the noise dynamics in the system** (an **extended** system).
Example:
```math
\mathcal S:\ \begin{cases}x(t+1) = a\,x(t) + \eta(t)\\ y(t) = b\,x(t) + v_2(t)\end{cases},\quad v_2\sim WN(0,1),\quad \eta(t) = \frac{1}{1 - cz^{-1}}e(t)\ \text{(AR(1), coloured)},\ e\sim WN(0,1),\ e\perp v_2
```
The KF formulas can't be used as they are.

### State extension

$`\eta(t) = c\,\eta(t-1) + e(t)`$, so $`\eta(t+1) = c\,\eta(t) + e(t+1)`$. Define $`\nu(t) = e(t+1)\sim WN(0,1)`$, $`\nu\perp v_2`$:
```math
\eta(t+1) = c\,\eta(t) + \nu(t)
```
Extended state: $`x_1(t) = x(t)`$, $`x_2(t) = \eta(t)`$, $`X(t) = [x_1(t),\ x_2(t)]^\top`$.

### Extended system in standard form

```math
\begin{cases}x_1(t+1) = a\,x_1(t) + x_2(t)\\ x_2(t+1) = c\,x_2(t) + \nu(t)\\ y(t) = b\,x_1(t) + v_2(t)\end{cases} \qquad F = \begin{bmatrix}a & 1\\ 0 & c\end{bmatrix},\quad H = \begin{bmatrix}b & 0\end{bmatrix},\quad V_1 = \begin{bmatrix}0&0\\0&1\end{bmatrix},\quad V_2 = 1,\quad V_{12} = 0
```
Now the system is in the standard form for the KF ($`n = 2`$): the noise dynamics have become part of the system dynamics. In practice this problem typically shows up on $`v_2`$ (a sensor with non-white measurement noise), and it's solved the same way.

Check the theorems: eigenvalues of $`F`$ are $`a`$ and $`c`$. If $`|a|, |c| \lt 1`$, theorem 1 applies. Otherwise check theorem 2: $`\mathcal O = \begin{bmatrix}b & 0\\ ab & b\end{bmatrix}`$ has full rank if $`b\neq0`$; with $`\Gamma = [0\ \ 1]^\top`$, $`\mathcal R = \begin{bmatrix}0 & 1\\ 1 & c\end{bmatrix}`$ always has full rank.

**Coloured *measurement* noise** $`v_2(t) = \frac1{1 - dz^{-1}}e_2(t)`$: add the state $`x_3 = v_2`$ with $`x_3(t+1) = d\,x_3(t) + e_2(t+1)`$, and $`y = Hx + x_3`$. The new output noise is then **zero**, so $`V_2 = 0`$, which breaks the assumption $`V_2\succ0`$. In practice you add a small fictitious $`V_2 \gt 0`$ (or use the more advanced "measurement differencing" approach).

## Extensions of the Kalman filter

### Extension #1: multi-step prediction

Assumption: $`\hat x(t+1\mid t)`$ is available (basic solution). The future noise is white with zero mean, so its best prediction is 0:
```math
\hat x(t+2\mid t) = F\hat x(t+1\mid t),\quad \hat x(t+3\mid t) = F^2\hat x(t+1\mid t),\ \dots
```
```math
\boxed{\hat x(t+k\mid t) = F^{k-1}\hat x(t+1\mid t),\qquad \hat y(t+k\mid t) = H\hat x(t+k\mid t)}
```
(with an input: $`\hat x(t+k\mid t) = F\hat x(t+k-1\mid t) + Gu(t+k-1)`$, if the future inputs are known.)

### Extension #2: the "filter" $`\hat x(t\mid t)`$

If $`V_{12} = 0`$ (and no input), then $`\hat x(t+1\mid t) = F\hat x(t\mid t)`$, so
```math
\hat x(t\mid t) = F^{-1}\hat x(t+1\mid t).
```
**Problem**: if $`F`$ is **not invertible**, this doesn't work. There's a dedicated **filter formula** (below), which is also the one used in practice.

### KF in "filter" form (valid if $`V_{12} = 0`$)

```math
\begin{cases} \hat x(t\mid t) = F\hat x(t-1\mid t-1) + K_0(t)\,e(t)\\ \hat y(t\mid t-1) = H\hat x(t\mid t-1),\qquad \hat x(t\mid t-1) = F\hat x(t-1\mid t-1)\\ e(t) = y(t) - \hat y(t\mid t-1)\quad\text{(the error is still in prediction form)} \end{cases}
```
**Filter gain**: $`K_0(t) = P(t)H^\top\big(HP(t)H^\top + V_2\big)^{-1}`$.
**DRE**: the same as in prediction form. **Predictor gain** (if $`V_{12} = 0`$): $`K(t) = FP(t)H^\top\big(HP(t)H^\top + V_2\big)^{-1} = F\,K_0(t)`$.

Standard two-step reading (predict / update):
1. **Predict**: $`\hat x(t\mid t-1) = F\hat x(t-1\mid t-1)\ (+Gu(t-1))`$.
2. **Update (correct)**: $`\hat x(t\mid t) = \hat x(t\mid t-1) + K_0(t)\big(y(t) - H\hat x(t\mid t-1)\big)`$.

### Extension #3: exogenous input $`u(t)`$

System: $`x(t+1) = Fx(t) + Gu(t) + v_1(t)`$, $`y = Hx + v_2`$. KF:
```math
\hat x(t+1\mid t) = F\hat x(t\mid t-1) + Gu(t) + K(t)e(t)
```
**$`K(t)`$ is identical to the case without $`Gu(t)`$, and $`P(t)`$ is the same**, because $`Gu(t)`$ is known and adds no uncertainty.

### Extension #4: from LTI to LTV

$`x(t+1) = F(t)x(t) + G(t)u(t) + v_1(t)`$, $`y(t) = H(t)x(t) + v_2(t)`$.
**The KF is exactly the same**: replace $`F, G, H`$ with $`F(t), G(t), H(t)`$ in every equation. There is **no** asymptotic solution, of course. Most typical situation: **ageing** of the system (slow variation of its parameters).

## Extended Kalman filter (EKF)

### Extension #5: nonlinear systems (Extended KF, EKF)

```math
\mathcal S:\ \begin{cases}x(t+1) = f\big(x(t)\big) + g\big(u(t)\big) + v_1(t)\\ y(t) = h\big(x(t)\big) + v_2(t)\end{cases}
```
with $`f, g, h`$ nonlinear and of class $`C^1`$ (differentiable). Example ($`n = 1`$): $`x(t+1) = \tfrac13x^5(t) + u^3(t) + v_1(t)`$, $`y(t) = e^{x(t)} + v_2(t)`$.
How do we design a KF? Follow the general idea: a replica of the system plus a feedback correction.

### EKF block scheme

The EKF replicates the **nonlinear** system ($`g(\cdot)`$, $`f(\cdot)`$, $`h(\cdot)`$, without noise) and corrects it with the innovation $`e(t) = y(t) - \hat y(t\mid t-1)`$. **The question: what gain?**

### Two options for the EKF gain

1. The gain is a **nonlinear function** of $`e(t)`$: $`K(e(t))`$. The most "natural" choice, but hard to design.
2. The gain is (again) a **linear time-varying** block: $`K(t)\,e(t)`$. **This is the EKF choice**: it reuses almost all the KF formulas.

### EKF in practice: local linearisation at each step

Approximate a **time-invariant nonlinear** system with a **linear time-varying** one, then use the standard KF formulas for LTV systems (extension #4):
```math
K(t) = \big(F(t)P(t)H(t)^\top + V_{12}\big)\big(H(t)P(t)H(t)^\top + V_2\big)^{-1},\qquad P(t+1) = \big(F(t)P(t)F(t)^\top + V_1\big) - (\cdots)(\cdots)^{-1}(\cdots)^\top
```

### Computing $`F(t)`$ and $`H(t)`$; the EKF algorithm

```math
F(t) = \left.\frac{\partial f(x)}{\partial x}\right|_{x = \hat x(t\mid t-1)},\qquad H(t) = \left.\frac{\partial h(x)}{\partial x}\right|_{x = \hat x(t\mid t-1)}
```
(Jacobian matrices, evaluated at each sampling time around the last prediction.)
**EKF algorithm, at each step:**
1. take the last prediction $`\hat x(t\mid t-1)`$;
2. compute $`F(t)`$ and $`H(t)`$;
3. compute $`K(t)`$ and update $`P(t)\to P(t+1)`$;
4. prediction update with the **nonlinear** model: $`\hat x(t+1\mid t) = f(\hat x(t\mid t-1)) + g(u(t)) + K(t)\big(y(t) - h(\hat x(t\mid t-1))\big)`$; iterate.

**Example (the scalar nonlinear system above)**
: $`f(x) = \tfrac13x^5 \Rightarrow F(t) = \tfrac53\hat x(t\mid t-1)^4`$; $`h(x) = e^x \Rightarrow H(t) = e^{\hat x(t\mid t-1)}`$.

Remark: $`F(t)`$ can also be evaluated at the filtered estimate $`\hat x(t\mid t)`$ (the most up-to-date one), while $`H(t)`$ is evaluated at $`\hat x(t\mid t-1)`$. Evaluating both at $`\hat x(t\mid t-1)`$ is the simpler prediction-form EKF.

### Remarks on the EKF

- A **major extension** of the KF, applicable to a large class of nonlinear systems.
- **No asymptotic solution** (it is intrinsically LTV).
- **Main issues**: it's almost impossible to guarantee asymptotic stability theoretically (only extensive empirical validation is possible), and it's computationally demanding.
- Widely used today, but mostly limited to **non-safety-critical** applications (e.g. not for ABS), **non-mission-critical** applications (e.g. not for a rover on Mars), and cases with plenty of computing power.

## Case study: suspended seat

### Example ("almost" a real application): a suspended seat

A **suspended seat** in an off-highway vehicle (e.g. a tractor). **Sensors**: an elongation (stroke) sensor between seat and cabin; a vertical accelerometer at the bottom of the cabin.
**Problem**: estimate the **vertical speed of the seat** (useful for control strategies such as skyhook, for active or semi-active suspensions).

### Step 1: white-box model

Mass $`M`$ (seat + driver), spring stiffness $`K`$, shock-absorber damping $`C`$. $`z`$ = height of the seat; $`z_d`$ = height of the cabin floor (the **disturbance**).
**Sensors**: $`\ddot z_d`$ (accelerometer on the cabin) and $`z - z_d`$ (stroke). **Variable to estimate**: $`\hat{\dot z}`$.

### Newton's law (vertical motion)

```math
M\ddot z = -C\big(\dot z - \dot z_d\big) - K\big(z - z_d\big)\ \big(-Mg\big)
```
Shock absorber: a force proportional and opposite to the elongation **speed** (dissipative). Spring: proportional and opposite to the **elongation** (conservative). **Gravity is constant**: it can be neglected by working around the equilibrium (static deflection).

Careful: here $`K`$ (spring stiffness) and $`C`$ (damping) are physical parameters, not the Kalman gain or the output matrix.

### 4th-order system: state, input, output

We need to add the 2nd-order dynamics from $`\ddot z_d`$ (measured) to $`z_d`$, so overall we get a **4th-order** system:
```math
X(t) = \begin{bmatrix}z\\ \dot z\\ z_d\\ \dot z_d\end{bmatrix} = \begin{bmatrix}x_1\\x_2\\x_3\\x_4\end{bmatrix}\quad(\text{we need to estimate } x_2 = \dot z), \qquad u(t) = \ddot z_d(t),\qquad y(t) = z - z_d.
```

### Block diagram and the CT state-space form

Input $`u = \ddot z_d`$; output $`y = z - z_d`$; plus unmeasurable disturbances. CT state-space model: $`\dot X = AX + Bu`$, $`y = CX`$ (4 first-order equations).

### Continuous-time state-space model

```math
\begin{cases} \dot x_1 = x_2\\ \dot x_2 = -\frac CM(x_2 - x_4) - \frac KM(x_1 - x_3)\\ \dot x_3 = x_4\\ \dot x_4 = u\\ y = x_1 - x_3 \end{cases} \qquad A = \begin{bmatrix}0&1&0&0\\ -\frac KM & -\frac CM & \frac KM & \frac CM\\ 0&0&0&1\\0&0&0&0\end{bmatrix},\ B = \begin{bmatrix}0\\0\\0\\1\end{bmatrix},\ C_{out} = \begin{bmatrix}1&0&-1&0\end{bmatrix},\ D = 0
```
LTI, 4th order, SISO.

### Discretisation (forward Euler)

Choose a sampling time $`\Delta`$ (e.g. $`\Delta = 5`$ ms, $`f_s = 200`$ Hz, Nyquist frequency $`f_N = 100`$ Hz).
Forward Euler: $`\dot X\approx\dfrac{X(t + \Delta) - X(t)}{\Delta}`$. Example: $`\dot x_1 = x_2 \Rightarrow x_1(t+\Delta) = x_1(t) + \Delta\,x_2(t)`$.

In general, forward Euler gives $`F = I + \Delta A`$, $`G = \Delta B`$. It's simple, but it's only accurate (and can only preserve stability) if $`\Delta`$ is small compared with the system's time constants. The exact alternative is $`F = e^{A\Delta}`$, $`G = \int_0^\Delta e^{A\tau}d\tau\,B`$ (zero-order hold).

### Discrete-time state-space representation

```math
F = I + \Delta A = \begin{bmatrix}1&\Delta&0&0\\ -\frac{K\Delta}M & 1 - \frac{C\Delta}M & \frac{K\Delta}M & \frac{C\Delta}M\\ 0&0&1&\Delta\\0&0&0&1\end{bmatrix},\quad G = \begin{bmatrix}0\\0\\0\\\Delta\end{bmatrix},\quad H = \begin{bmatrix}1&0&-1&0\end{bmatrix},\quad D = 0
```
With the noises: $`x(t+1) = Fx(t) + Gu(t) + v_1(t)`$, $`y(t) = Hx(t) + v_2(t)`$, where $`v_1 = [v_{1,1}, v_{1,2}, v_{1,3}, v_{1,4}]^\top`$.

### Noise covariances

$`v_1\sim WN(0, V_1)`$, $`v_2\sim WN(0, V_2)`$, and we assume $`V_{12} = 0`$.
```math
V_1 = \operatorname{diag}\big(\lambda_{1,1}^2,\ \lambda_{1,2}^2,\ \lambda_{1,3}^2,\ \lambda_{1,4}^2\big)
```
- $`\lambda_{1,1}^2, \lambda_{1,2}^2, \lambda_{1,3}^2`$: no obvious physical meaning, so they're set by **empirical calibration**. Further simplification: $`\lambda_{1,1}^2 = \lambda_{1,2}^2 = \lambda_{1,3}^2 = \lambda_1^2`$ (a single tuning knob).
- $`\lambda_{1,4}^2`$: it can be linked to the **accelerometer** measurement noise. Since $`u = \ddot z_d`$ is measured with noise $`n_a`$, it enters as $`\Delta\cdot n_a`$ in the $`x_4`$ equation, so $`\lambda_{1,4}^2 = \Delta^2\sigma_{acc}^2`$.
- $`V_2 = \lambda_2^2`$: the variance of the **stroke sensor** noise (from the datasheet).

### The system is ready for the KF: which theorem applies?

With the noises added, the system is in the standard form for the Kalman filter. The plan would be: solve the ARE → find $`\bar P`$ → find $`\bar K`$ (steady-state filter). But first check which asymptotic theorem applies:
- **Theorem 1 does not apply as is.** $`F`$ is block upper-triangular with diagonal blocks $`\begin{bmatrix}1&\Delta\\-\frac{K\Delta}M&1-\frac{C\Delta}M\end{bmatrix}`$ and $`\begin{bmatrix}1&\Delta\\0&1\end{bmatrix}`$. The second block has a **double eigenvalue at $`z = 1`$** (the double integrator $`\ddot z_d\to\dot z_d\to z_d`$), so the system is **not** asymptotically stable.
- **Theorem 2 does not apply either**: $`(F, H)`$ is **not observable**. Adding the same constant to $`x_1 = z`$ and $`x_3 = z_d`$ changes neither the output $`y = x_1 - x_3`$ nor the dynamics: absolute heights can't be seen from relative measurements (the same holds for a common offset on $`\dot z`$ and $`\dot z_d`$).
- **Practical fix**: model the cabin motion as a **stationary** process, e.g. a "leaky" double integrator $`x_4(t+1) = (1-\alpha)x_4(t) + \Delta u(t)`$, $`x_3(t+1) = (1-\beta)x_3(t) + \Delta x_4(t)`$ with small $`\alpha,\beta \gt 0`$ (physically, $`z_d`$ and $`\dot z_d`$ have zero mean: the tractor doesn't fly away). Then $`F`$ is asymptotically stable and **Theorem 1 applies**: solve the ARE → $`\bar P`$ → $`\bar K`$. This is why the example is only "almost" real.

## Exam theory questions

1. Motivation for software sensing; the cost trade-off; the 3 key questions (cost, feasibility = observability, quality = $`P`$).
2. Basic system: assumptions on $`v_1`$, $`v_2`$, $`V_{12}`$, initial conditions.
3. **Write the KF equations** (predictor form): state update, innovation, gain, DRE, initial conditions. Meaning of $`P(t)`$. Block diagram and the "digital twin + feedback" idea.
4. Why the KF is LTV; steady-state KF; stability = $`\operatorname{eig}(F - \bar KH)`$; the ARE and the 3 questions.
5. **State and compare the two asymptotic theorems.**
6. Coloured noise: the state-extension trick (with an example).
7. Extensions: $`k`$-step prediction, filter form $`\hat x(t\mid t)`$ (gain $`K_0`$), exogenous input (why $`K`$ doesn't change), LTV.
8. **EKF**: linearisation, Jacobians, algorithm, limits.
