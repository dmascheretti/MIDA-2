# Quiz · 2.4 — Software sensing with the Kalman filter

Answer each question on paper first, then open the solution. Section C has exercises in the style of past exam questions; the date in brackets says which exam each one is modelled on (PDFs in [`exams/`](../exams)).

Guide chapter: [`guide/04-chapter4.md`](../guide/04-chapter4.md)

---

## A. Flashcards

**A1.** Write the basic system for the KF and the assumptions on the noises.

<details><summary>Answer</summary>

$`\displaystyle x(t+1) = Fx(t) + v_1(t),\qquad y(t) = Hx(t) + v_2(t)`$

$`v_1\sim WN(0, V_1)`$, $`V_1 \succeq 0`$; $`v_2\sim WN(0, V_2)`$, $`V_2 \succ 0`$; $`E[v_1(t)v_2(t)^\top] = V_{12}`$ (cross-covariance only at the same time instant). Initial state: $`E[x(1)] = X_0`$, $`\operatorname{Var}[x(1)] = P_0`$, uncorrelated with the noises.

</details>

**A2.** Write the 5 equations of the KF (1-step predictor).

<details><summary>Answer</summary>

$`\displaystyle \begin{aligned} \hat x(t+1\mid t) &= F\hat x(t\mid t-1) + K(t)e(t)\\ \hat y(t\mid t-1) &= H\hat x(t\mid t-1)\\ e(t) &= y(t) - \hat y(t\mid t-1)\\ K(t) &= (FP(t)H^\top + V_{12})(HP(t)H^\top + V_2)^{-1}\\ P(t+1) &= (FP(t)F^\top + V_1) - (FP(t)H^\top + V_{12})(HP(t)H^\top + V_2)^{-1}(FP(t)H^\top + V_{12})^\top \end{aligned}`$

Initial conditions: $`\hat x(1\mid0) = X_0`$, $`P(1) = P_0`$.

</details>

**A3.** What is $`P(t)`$?

<details><summary>Answer</summary>

The covariance of the 1-step state prediction error: $`P(t) = \operatorname{Var}[x(t) - \hat x(t\mid t-1)]`$. It doesn't depend on the data, so $`P(t)`$ and $`K(t)`$ can be computed off-line.

</details>

**A4.** Why is the KF time-varying even for an LTI system? What do we want instead?

<details><summary>Answer</summary>

$`K(t)`$ depends on $`P(t)`$, which evolves with the DRE. We want the **steady-state** (LTI) filter with constant $`\bar K`$, from $`\bar P`$ = solution of the **ARE** (an equilibrium of the DRE): cheaper to implement and easy to analyse. Then we must check existence, convergence $`P(t)\to\bar P`$, and stability of $`F - \bar KH`$.

</details>

**A5.** State the **first** asymptotic theorem.

<details><summary>Answer</summary>

If $`V_{12} = 0`$ and the system is **asymptotically stable** (all eigenvalues of $`F`$ inside the unit circle), then: the ARE has a unique solution $`\bar P \succeq 0`$; the DRE converges to $`\bar P`$ for any $`P_0 \succeq 0`$; $`F - \bar KH`$ is asymptotically stable.

</details>

**A6.** State the **second** asymptotic theorem.

<details><summary>Answer</summary>

If $`V_{12} = 0`$, $`(F, H)`$ is **observable** and $`(F, \Gamma)`$ is **controllable** (with $`V_1 = \Gamma\Gamma^\top`$), then: the ARE has a unique solution $`\bar P \succ 0`$ (positive **definite**); the DRE converges to $`\bar P`$ for any $`P_0 \succeq 0`$; $`F - \bar KH`$ is asymptotically stable. Stability of the system is **not** required.

</details>

**A7.** How do you get $`\Gamma`$ from $`V_1`$?

<details><summary>Answer</summary>

Any square root with $`\Gamma\Gamma^\top = V_1`$. Diagonal $`V_1 = \operatorname{diag}(\lambda_i^2)`$ ⇒ $`\Gamma = \operatorname{diag}(\lambda_i)`$. Example: $`V_1 = \begin{bmatrix}4&0\\0&1\end{bmatrix}`$ ⇒ $`\Gamma = \begin{bmatrix}2&0\\0&1\end{bmatrix}`$. In general, a Cholesky factor.

</details>

**A8.** The theorems don't apply. Does that mean the steady-state KF doesn't exist?

<details><summary>Answer</summary>

No. They are only **sufficient** conditions. You must study the DRE/ARE directly (e.g. graphically in the scalar case) to check existence, convergence and stability.

</details>

**A9.** The state noise is coloured: $`v_1(t) = \frac{1}{1 - az^{-1}}\eta(t)`$. What do you do?

<details><summary>Answer</summary>

**State extension**: add a state $`x_{n+1}(t) = v_1(t)`$ with $`x_{n+1}(t+1) = a\,x_{n+1}(t) + \eta(t+1)`$. The new state noise is white again, and the extended system is in the standard KF form. Same trick for a coloured $`v_2`$.

</details>

**A10.** Write the $`k`$-step state predictor and the filter $`\hat x(t\mid t)`$.

<details><summary>Answer</summary>

- $`\hat x(t+k\mid t) = F^{k-1}\hat x(t+1\mid t)`$, $`\hat y(t+k\mid t) = H\hat x(t+k\mid t)`$.
- Filter (if $`V_{12} = 0`$): $`\hat x(t\mid t) = F\hat x(t-1\mid t-1) + K_0(t)e(t)`$, with $`K_0(t) = P(t)H^\top(HP(t)H^\top + V_2)^{-1}`$. Equivalently $`\hat x(t\mid t) = \hat x(t\mid t-1) + K_0(t)e(t)`$, and $`K(t) = FK_0(t)`$.

</details>

**A11.** How does the KF change with a known input $`u(t)`$? Does $`P(t)`$ change?

<details><summary>Answer</summary>

$`\hat x(t+1\mid t) = F\hat x(t\mid t-1) + Gu(t) + K(t)e(t)`$ (and $`\hat y = H\hat x + Du`$ if $`D\ne0`$). $`P(t)`$ and $`K(t)`$ are **unchanged**: a known input adds no uncertainty.

</details>

**A12.** Describe the EKF algorithm.

<details><summary>Answer</summary>

System $`x(t+1) = f(x(t), u(t)) + v_1(t)`$, $`y(t) = h(x(t)) + v_2(t)`$. At every step:
1. Linearise at the current estimate: $`F(t) = \frac{\partial f}{\partial x}\big|_{\hat x(t\mid t-1)}`$, $`H(t) = \frac{\partial h}{\partial x}\big|_{\hat x(t\mid t-1)}`$.
2. Compute $`K(t)`$ and $`P(t+1)`$ with the DRE, using $`F(t)`$, $`H(t)`$.
3. Update the estimate with the **nonlinear** model: $`\hat x(t+1\mid t) = f(\hat x(t\mid t-1), u(t)) + K(t)\big(y(t) - h(\hat x(t\mid t-1))\big)`$.

It's an LTV filter that must be computed on-line (no off-line $`K`$). No guarantee of convergence or stability.

</details>

**A13.** How can the KF be used for **grey-box identification**?

<details><summary>Answer</summary>

Model the unknown physical parameter $`\theta`$ as an extra state that is (almost) constant: $`\theta(t+1) = \theta(t) + w(t)`$, $`w\sim WN(0, V_w)`$ with small $`V_w`$ (a random walk lets the filter track it). Extend the state $`\tilde x = [x;\ \theta]`$. The extended system is usually **nonlinear** ($`\theta`$ multiplies states), so use the **EKF**. The estimate $`\hat\theta(t\mid t)`$ is the identified parameter, obtained on-line. $`V_w`$ trades tracking speed against noise on $`\hat\theta`$.

</details>

**A14.** What is the main practical "dark side" of the KF?

<details><summary>Answer</summary>

It needs a reliable model **and** reliable noise covariances $`V_1`$, $`V_2`$ ($`V_{12}`$). In practice $`V_1, V_2`$ are tuned or estimated from data, so some "training" on a dataset is still needed.

</details>

---

## B. Multiple choice

**B1.** $`F = 2`$, $`H = 1`$, $`V_1 = 1`$, $`V_2 = 1`$, $`V_{12} = 0`$. Which theorem applies?

(a) only theorem 1 (b) only theorem 2 (c) both (d) none

<details><summary>Answer</summary>

**(b)**. $`F = 2`$ is unstable (no theorem 1). $`\mathcal O = 1 \ne 0`$, $`\mathcal R = \Gamma = 1 \ne 0`$ ⇒ theorem 2.

</details>

**B2.** In the second theorem, $`\bar P`$ is

(a) positive semidefinite (b) positive definite (c) diagonal (d) zero

<details><summary>Answer</summary>

**(b)**. Theorem 2 gives $`\bar P \succ 0`$ (stronger than theorem 1's $`\bar P \succeq 0`$).

</details>

**B3.** A state is neither measured (directly or indirectly) nor coupled to the others, and evolves as $`x_1(t+1) = 0.5x_1(t) + w(t)`$. In steady state

(a) $`\hat x_1(t+1\mid t) \to 0`$ and $`\bar P_{11} = \operatorname{Var}[x_1]`$ (b) $`\bar P_{11} = 0`$ (c) the KF diverges (d) $`\hat x_1 = y`$

<details><summary>Answer</summary>

**(a)**. The gain on $`x_1`$ is zero (the measurement brings no information on it). The best prediction is its mean (0), and the error variance is the variance of the state itself: $`\operatorname{Var}[w]/(1 - 0.25)`$.

</details>

**B4.** Adding a known input $`Gu(t)`$ to the system

(a) increases $`P(t)`$ (b) changes $`K(t)`$ (c) leaves $`P`$ and $`K`$ unchanged (d) makes the KF nonlinear

<details><summary>Answer</summary>

**(c)**.

</details>

**B5.** $`V_{12} \ne 0`$. The asymptotic theorems

(a) still apply (b) cannot be used (c) apply only for stable systems (d) apply only if $`V_2 \gt 0`$

<details><summary>Answer</summary>

**(b)**. Both theorems assume $`V_{12} = 0`$. Study the DRE directly (e.g. graphically).

</details>

**B6.** Which is FALSE about the EKF?

(a) $`K(t)`$ must be computed on-line (b) it uses the nonlinear $`f, h`$ for the prediction (c) it has guaranteed stability (d) it linearises at the current estimate

<details><summary>Answer</summary>

**(c)**. There are no general convergence or stability guarantees.

</details>

---

## C. Exam-style exercises

**C1.** *(like 2024-02-12 ex. 1)* $`x(t+1) = 2x(t) + v_1(t)`$, $`y(t) = x(t) + v_2(t)`$, $`v_1\sim WN(0,7)`$, $`v_2\sim WN(0,2)`$, $`v_1\perp v_2`$.

a. Is the variance of the steady-state 1-step state prediction error bounded? Compute it.
b. Write the steady-state predictor and the TF from $`y(t)`$ to $`\hat x(t+1\mid t)`$.
c. Compute the filter gain $`\bar K_0`$ and the variance of the filtering error.
d. Now $`v_1(t) = 0.5v_1(t-1) + \eta(t)`$, $`\eta\sim WN(0,\sigma^2)`$. Find $`\sigma^2`$ so that $`\operatorname{Var}[v_1]`$ is unchanged, write the new model in KF form and discuss the theorems.

<details><summary>Solution</summary>

**a.** $`F = 2`$: not stable, no theorem 1. $`V_{12} = 0`$, $`\mathcal O = H = 1 \ne 0`$, $`\Gamma = \sqrt7`$, $`\mathcal R = \Gamma \ne 0`$ ⇒ theorem 2: unique $`\bar P \gt 0`$, convergence, stable predictor. So the variance is bounded.

Scalar ARE: $`\bar P = F^2\bar P + V_1 - \dfrac{F^2\bar P^2}{\bar P + V_2} = 4\bar P + 7 - \dfrac{4\bar P^2}{\bar P + 2}`$.
Multiply by $`(\bar P + 2)`$: $`\bar P^2 - 13\bar P - 14 = 0`$ ⇒ $`\bar P = 14`$ (the root $`-1`$ is discarded).

**b.** $`\bar K = \dfrac{F\bar P}{\bar P + V_2} = \dfrac{28}{16} = 1.75`$; $`F - \bar KH = 0.25`$ (stable ✓).

$`\displaystyle \hat x(t+1\mid t) = 0.25\,\hat x(t\mid t-1) + 1.75\,y(t)\quad\Rightarrow\quad \frac{\hat x(t+1\mid t)}{y(t)} = \frac{1.75}{1 - 0.25z^{-1}} = \frac{1.75z}{z - 0.25}`$

**c.** $`\bar K_0 = \dfrac{\bar P}{\bar P + V_2} = \dfrac{14}{16} = 0.875`$ (and $`\bar K = F\bar K_0`$ ✓).
Filtering error variance: $`\bar P - \dfrac{\bar P^2}{\bar P + V_2} = 14 - 12.25 = 1.75`$, much smaller than 14: using $`y(t)`$ helps a lot.

**d.** $`\operatorname{Var}[v_1] = \dfrac{\sigma^2}{1 - 0.25} = 7`$ ⇒ $`\sigma^2 = 5.25`$.
State extension $`x_1 = x`$, $`x_2 = v_1`$:

$`\displaystyle \begin{bmatrix}x_1\\x_2\end{bmatrix}(t+1) = \underbrace{\begin{bmatrix}2&1\\0&0.5\end{bmatrix}}_{F}\begin{bmatrix}x_1\\x_2\end{bmatrix}(t) + \begin{bmatrix}0\\\eta(t+1)\end{bmatrix},\qquad y(t) = \underbrace{[1\ \ 0]}_{H}x(t) + v_2(t)`$

$`V_1 = \begin{bmatrix}0&0\\0&5.25\end{bmatrix}`$, $`V_2 = 2`$, $`V_{12} = 0`$, $`\Gamma = [0;\ \sqrt{5.25}]`$.
$`\mathcal O = \begin{bmatrix}1&0\\2&1\end{bmatrix}`$, rank 2 ✓. $`\mathcal R = [\Gamma\ \ F\Gamma] = \sqrt{5.25}\begin{bmatrix}0&1\\1&0.5\end{bmatrix}`$, rank 2 ✓. Theorem 2 applies again: the error variance stays bounded.

</details>

**C2.** *(like 2026-02-11 ex. 1.1 and 2024-01-16 ex. 2)*
$`x_1(t+1) = 0.8x_1(t) + w_1(t)`$, $`x_2(t+1) = 0.5x_2(t) + w_2(t)`$, $`y(t) = x_2(t) + r(t)`$, with $`w_1\sim WN(0, 0.36)`$, $`w_2\sim WN(0, 7/8)`$, $`r\sim WN(0,1)`$, all independent.

a. Write $`F, H, V_1, V_2, V_{12}`$. b. Which theorem applies? c. Compute $`\bar P`$, $`\bar K`$ and the steady-state predictor. Interpret $`\hat x_1`$.

<details><summary>Solution</summary>

**a.** $`F = \begin{bmatrix}0.8&0\\0&0.5\end{bmatrix}`$, $`H = [0\ \ 1]`$, $`V_1 = \begin{bmatrix}0.36&0\\0&7/8\end{bmatrix}`$, $`V_2 = 1`$, $`V_{12} = 0`$.

**b.** Theorem 1 (eigenvalues $`0.8, 0.5`$ inside the circle, $`V_{12} = 0`$): unique $`\bar P\succeq0`$, convergence, stable predictor. Theorem 2 does **not** apply: $`\mathcal O = \begin{bmatrix}0&1\\0&0.5\end{bmatrix}`$ has rank 1 ($`x_1`$ unobservable).

**c.** The two states are decoupled, so $`\bar P`$ is diagonal and the ARE splits.
- $`x_2`$: $`\bar P_{22} = 0.25\bar P_{22} + \tfrac78 - \dfrac{0.25\bar P_{22}^2}{\bar P_{22} + 1}`$ ⇒ $`\bar P_{22} = 1`$. $`\bar K_2 = \dfrac{0.5\cdot1}{1 + 1} = 0.25`$.
- $`x_1`$: no gain ($`\bar K_1 = 0`$), $`\bar P_{11} = 0.64\bar P_{11} + 0.36`$ ⇒ $`\bar P_{11} = 1 = \operatorname{Var}[x_1]`$.

$`\bar K = [0;\ 0.25]`$, $`F - \bar KH = \begin{bmatrix}0.8&0\\0&0.25\end{bmatrix}`$:

$`\displaystyle \hat x(t+1\mid t) = \begin{bmatrix}0.8&0\\0&0.25\end{bmatrix}\hat x(t\mid t-1) + \begin{bmatrix}0\\0.25\end{bmatrix}y(t)`$

$`\hat x_1(t+1\mid t) = 0.8\,\hat x_1(t\mid t-1) \to 0`$: $`y`$ brings no information on $`x_1`$, so the best prediction is its mean (0), and the error variance is the whole variance of $`x_1`$.

</details>

**C3.** *(like 2026-02-11 ex. 1.2)* $`F = 2`$, $`H = 1`$, $`V_1 = 0`$, $`V_2 = 1`$, $`V_{12} = 0`$.

a. Write the DRE and discuss the theorems. b. Discuss graphically the convergence of $`P(t)`$. c. Which equilibrium gives a stable predictor?

<details><summary>Solution</summary>

**a.** $`P(t+1) = 4P(t) - \dfrac{4P(t)^2}{P(t) + 1} = \dfrac{4P(t)}{P(t) + 1}`$.
Theorem 1: no ($`F = 2`$ unstable). Theorem 2: no ($`V_1 = 0`$ ⇒ $`\Gamma = 0`$, not controllable). So study the DRE directly.

**b.** $`f(P) = \dfrac{4P}{P + 1}`$: passes through the origin, vertical asymptote $`P = -1`$, horizontal asymptote $`P(t+1) = 4`$, increasing and concave for $`P \gt -1`$. Equilibria from $`P = f(P)`$: $`\bar P_1 = 0`$, $`\bar P_2 = 3`$.
On the cobweb diagram (bisector $`P(t+1) = P(t)`$): for any $`P_0 \gt 0`$, $`P(t) \to 3`$; $`\bar P_1 = 0`$ is reached only if $`P_0 = 0`$ exactly. (Slopes: $`f'(0) = 4 \gt 1`$, unstable; $`f'(3) = 4/16 = 0.25 \lt 1`$, stable.)

**c.** $`\bar P_2 = 3`$: $`\bar K = \dfrac{2\cdot3}{3 + 1} = 1.5`$, $`F - \bar KH = 0.5`$, stable ✓.
$`\bar P_1 = 0`$: $`\bar K = 0`$, $`F - \bar KH = 2`$, **unstable**. If you "trust" the initial state completely, the filter never corrects it, and any error grows like $`2^t`$.

</details>

**C4.** *(like 2024-07-17 ex. 1)* $`y(t) = 1.2\,y(t-1) + e(t-1)`$, $`e\sim WN(0,4)`$.

a. Can you use the "classic" TF-based predictor? b. Write an SS representation and the KF matrices. c. Discuss the steady-state KF. d. Compute $`\hat y(t+1\mid t)`$ and its error variance.

<details><summary>Solution</summary>

**a.** $`y(t) = \dfrac{1}{z - 1.2}e(t)`$: pole in $`1.2`$, outside ⇒ **not stationary**. The classic predictor assumes a stationary process in canonical form, so it can't be used.

**b.** $`x(t+1) = 1.2x(t) + e(t)`$, $`y(t) = x(t)`$. $`F = 1.2`$, $`G = 0`$, $`H = 1`$, $`D = 0`$, $`\Gamma = 2`$, $`V_1 = 4`$, $`V_2 = 0`$, $`V_{12} = 0`$.

**c.** Not stable ⇒ no theorem 1. $`V_{12} = 0`$, $`\mathcal O = 1 \ne 0`$, $`\mathcal R = \Gamma = 2 \ne 0`$ ⇒ theorem 2: unique $`\bar P \gt 0`$, convergence, stable predictor.

**d.** ARE: $`\bar P = 1.44\bar P + 4 - \dfrac{(1.2\bar P)^2}{\bar P} = 4`$. $`\bar K = \dfrac{1.2\cdot4}{4} = 1.2`$, $`F - \bar KH = 0`$ (stable ✓).
$`\hat x(t+1\mid t) = 1.2\,y(t)`$ ⇒ $`\hat y(t+1\mid t) = 1.2\,y(t)`$.
Error: $`y(t+1) - \hat y(t+1\mid t) = e(t)`$ ⇒ variance $`= 4`$.

</details>

---

## D. Theory questions asked in past exams

1. *(2023-09-07, 2024-06-19)* Explain how the **KF can be used for grey-box identification**. → flashcard A13; guide: "Extended Kalman filter (EKF)"
2. *(2026-01-21)* Describe in detail the **EKF** algorithm. → guide: "Computing F(t) and H(t); the EKF algorithm"
3. *(2025-02-13)* Starting from the basic KF, describe the extensions to **multi-step prediction**, **exogenous input**, **time-varying** systems. → guide: "Extensions of the Kalman filter"
4. Write the 5 equations of the KF and explain the meaning of each term, $`P(t)`$ included. → guide: "The KF solution for the basic problem"
5. State and compare the two **asymptotic theorems**. → guide: "First / Second asymptotic theorem"
6. Explain the **state-extension** trick for coloured noise. → guide: "Coloured noise: state extension"
