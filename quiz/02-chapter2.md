# Quiz · 2.2 — Parametric identification (ARMA, prediction, PEM)

Answer each question on paper first, then open the solution. Section C has exercises in the style of past exam questions; the date in brackets says which exam each one is modelled on (PDFs in [`exams/`](../exams)).

Guide chapter: [`guide/02-chapter2.md`](../guide/02-chapter2.md)

---

## A. Flashcards

**A1.** Define white noise $`e(t)\sim WN(\mu, \lambda^2)`$.

<details><summary>Answer</summary>

A stationary process with $`E[e(t)] = \mu`$, $`\operatorname{Var}[e(t)] = \lambda^2`$ and $`\gamma_e(\tau) = 0`$ for $`\tau \ne 0`$ (no correlation between different time instants). It is completely unpredictable from its past. Its spectrum is flat: $`\Gamma_e(\omega) = \lambda^2`$.

</details>

**A2.** Write an $`\text{ARMA}(n,m)`$ model and its transfer function.

<details><summary>Answer</summary>

$`y(t) = a_1y(t-1) + \dots + a_ny(t-n) + c_0e(t) + c_1e(t-1) + \dots + c_me(t-m)`$, $`e\sim WN(0,\lambda^2)`$.

$`y(t) = W(z)e(t)`$, $`W(z) = \dfrac{C(z)}{A(z)} = \dfrac{c_0 + c_1z^{-1} + \dots + c_mz^{-m}}{1 - a_1z^{-1} - \dots - a_nz^{-n}}`$.

</details>

**A3.** When is an ARMA process stationary?

<details><summary>Answer</summary>

When $`W(z)`$ is **asymptotically stable**: all poles (roots of $`A(z)`$, in positive powers of $`z`$) strictly inside the unit circle. The zeros don't matter for stationarity. An MA process is always stationary.

</details>

**A4.** List the conditions for a **canonical** representation $`W(z) = C(z)/A(z)`$.

<details><summary>Answer</summary>

1. $`C(z)`$ and $`A(z)`$ **monic** (leading coefficient 1);
2. $`C(z)`$ and $`A(z)`$ with the **same degree** (in positive powers of $`z`$);
3. **coprime** (no common factors);
4. all **poles and zeros strictly inside** the unit circle (poles: stationarity; zeros: the inverse filter $`A/C`$ is stable, so the predictor is stable).

</details>

**A5.** How do you move a zero from outside to inside the unit circle?

<details><summary>Answer</summary>

With an **all-pass filter**: replace the factor $`(1 + cz^{-1})`$, $`|c| \gt 1`$, by $`(1 + \tfrac1cz^{-1})`$ and multiply the noise variance by $`c^2`$. Example: $`1 + 2z^{-1}`$ with $`\lambda^2`$ → $`1 + \tfrac12z^{-1}`$ with $`4\lambda^2`$. The spectrum doesn't change.

</details>

**A6.** Formula of the spectrum of $`y(t) = W(z)e(t)`$.

<details><summary>Answer</summary>

$`\Gamma_y(\omega) = |W(e^{j\omega})|^2\lambda^2 = W(e^{j\omega})W(e^{-j\omega})\lambda^2`$. It is real, even, $`\ge 0`$ and $`2\pi`$-periodic. Draw it on $`[0, \pi]`$ (or $`[-\pi,\pi]`$) by computing a few points: $`\omega = 0, \pi/2, \pi`$.

</details>

**A7.** Write the optimal $`k`$-step predictor "from data" for a canonical ARMA.

<details><summary>Answer</summary>

Long division for $`k`$ steps: $`\dfrac{C(z)}{A(z)} = E(z) + z^{-k}\dfrac{\tilde F(z)}{A(z)}`$, with $`E(z) = e_0 + e_1z^{-1} + \dots + e_{k-1}z^{-(k-1)}`$.

$`\hat y(t\mid t-k) = \dfrac{\tilde F(z)}{C(z)}\,y(t-k)`$, i.e. $`\hat y(t+k\mid t) = \dfrac{\tilde F(z)}{C(z)}\,y(t)`$.

Error: $`\varepsilon(t) = E(z)e(t)`$, $`\operatorname{Var}[\varepsilon] = \lambda^2(e_0^2 + \dots + e_{k-1}^2)`$.

</details>

**A8.** Formula of the 1-step predictor. What is its error variance?

<details><summary>Answer</summary>

$`\hat y(t\mid t-1) = \dfrac{C(z) - A(z)}{C(z)}\,y(t)`$. The error is $`\varepsilon(t) = e(t)`$, so its variance is $`\lambda^2`$.

</details>

**A9.** Properties of $`\operatorname{Var}[y(t) - \hat y(t\mid t-k)]`$ as a function of $`k`$.

<details><summary>Answer</summary>

$`0`$ for $`k = 0`$; $`\lambda^2`$ for $`k = 1`$; **non-decreasing** in $`k`$; tends to $`\operatorname{Var}[y(t)] = \gamma_y(0)`$ for $`k\to\infty`$ (the predictor tends to the mean).

</details>

**A10.** Define $`\text{ESR}(k)`$ and its range.

<details><summary>Answer</summary>

$`ESR(k) = \dfrac{\operatorname{Var}[y(t) - \hat y(t\mid t-k)]}{\operatorname{Var}[y(t)]}`$, with $`0 \le ESR(k) \le 1`$. It is non-decreasing in $`k`$; $`ESR \to 1`$ as $`k\to\infty`$. A value close to 1 already at $`k = 1`$ means the process is nearly white (hard to predict).

</details>

**A11.** How do you predict a process with non-zero mean?

<details><summary>Answer</summary>

Remove the mean: $`\tilde y(t) = y(t) - \mu_y`$ is zero-mean with the same dynamics. Predict $`\tilde y`$, then add $`\mu_y`$ back: $`\hat y(t\mid t-k) = \mu_y + \hat{\tilde y}(t\mid t-k)`$. With $`y = \frac{C}{A}e`$, $`e\sim WN(\mu_e, \lambda^2)`$: $`\mu_y = \frac{C(1)}{A(1)}\mu_e`$.

</details>

**A12.** What are the 4 steps of the parametric identification procedure?

<details><summary>Answer</summary>

1. Collect data. 2. Choose a model class $`\mathcal M(\theta)`$. 3. Choose a performance index $`J_N(\theta)`$ — PEM: $`J_N(\theta) = \frac1N\sum_t\varepsilon(t;\theta)^2`$, with $`\varepsilon`$ the 1-step prediction error. 4. Minimise: $`\hat\theta_N = \arg\min J_N(\theta)`$.

</details>

**A13.** Why is AR identification easy and ARMA identification hard?

<details><summary>Answer</summary>

For AR (and ARX) the predictor is **linear in $`\theta`$**, so $`J_N(\theta)`$ is quadratic: one minimum, explicit least-squares solution $`\hat\theta = \big(\sum\varphi\varphi^\top\big)^{-1}\sum\varphi y`$. For ARMA the predictor has $`C(z)`$ in the denominator, so $`J_N(\theta)`$ is non-quadratic, with possible local minima: iterative methods (Newton, quasi-Newton) and multiple restarts.

</details>

**A14.** What does PEM converge to when the true system is **not** in the model class?

<details><summary>Answer</summary>

To the model in the class that minimises the **variance of the 1-step prediction error** $`\bar J(\theta) = E[\varepsilon(t;\theta)^2]`$. If the system is in the class, $`\hat\theta \to \theta^\circ`$ and $`\bar J(\theta^\circ) = \lambda^2`$; otherwise the minimum $`\bar J`$ is larger than $`\lambda^2`$.

</details>

**A15.** How do you choose the model order? Name two tools.

<details><summary>Answer</summary>

$`J_N`$ always decreases with the order (over-fitting). Use **cross-validation** (training/validation split: pick the order where the validation cost stops decreasing) or order-penalising criteria (FPE, AIC, MDL). Finally check the residuals with a **whiteness test** (Anderson test on the normalised covariance of $`\varepsilon`$).

</details>

**A16.** ARMAX: write the model and the 1-step predictor.

<details><summary>Answer</summary>

$`A(z)y(t) = B(z)u(t-d) + C(z)e(t)`$.

$`\hat y(t\mid t-1) = \dfrac{C(z) - A(z)}{C(z)}\,y(t) + \dfrac{B(z)}{C(z)}\,u(t-d)`$.

</details>

---

## B. Multiple choice

**B1.** $`y(t) = 0.5y(t-1) + e(t) + 2e(t-1)`$, $`e\sim WN(0,1)`$. Which is true?

(a) not stationary (zero outside) (b) stationary, already canonical (c) stationary, not canonical (d) not stationary, not canonical

<details><summary>Answer</summary>

**(c)**. The pole $`0.5`$ is inside the unit circle ⇒ stationary. The zero $`-2`$ is outside ⇒ not canonical.

</details>

**B2.** For any canonical ARMA, the 1-step prediction error variance equals

(a) $`\gamma_y(0)`$ (b) $`\lambda^2`$ (c) $`0`$ (d) $`\lambda^2(1 + c_1^2)`$

<details><summary>Answer</summary>

**(b)**. $`\varepsilon(t\mid t-1) = e(t)`$.

</details>

**B3.** $`y(t) = e(t) + 0.5e(t-1)`$. $`\gamma_y(2)`$ equals

(a) 0.5 (b) 0.25 (c) 0 (d) 1.25

<details><summary>Answer</summary>

**(c)**. For an MA($`m`$), $`\gamma_y(\tau) = 0`$ for $`|\tau| \gt m`$.

</details>

**B4.** A process has $`ESR(1) = 0.95`$. This means

(a) the predictor is badly designed (b) the process is almost white (c) the model is not canonical (d) the process is not stationary

<details><summary>Answer</summary>

**(b)**. The optimal predictor can only remove 5% of the variance: there's very little correlation with the past.

</details>

**B5.** The PEM cost of an AR($`n`$) model, minimised on the same data, as $`n`$ grows

(a) increases (b) is non-increasing (c) has a minimum at the true order (d) is constant

<details><summary>Answer</summary>

**(b)**. The classes are nested: a larger model can always reproduce a smaller one. That's why you need validation data or a penalised criterion.

</details>

**B6.** $`y(t) = \tfrac{1}{1-0.5z^{-1}}e(t)`$, $`e\sim WN(1, 0.75)`$. The mean of $`y`$ is

(a) 1 (b) 0.5 (c) 2 (d) 0

<details><summary>Answer</summary>

**(c)**. $`\mu_y = W(1)\mu_e = \dfrac{1}{1 - 0.5}\cdot1 = 2`$.

</details>

---

## C. Exam-style exercises

**C1.** *(like 2023-09-07 ex. 1 and 2024-01-16 ex. 1)* $`y(t) = 0.5y(t-1) + e(t) + 2e(t-1)`$, $`e\sim WN(0,1)`$.

a. Is $`y`$ stationary? b. Write it in canonical form. c. Compute and sketch $`\Gamma_y(\omega)`$. d. Find $`\hat y(t\mid t-1)`$ and its error variance. e. Find $`\hat y(t\mid t-2)`$, its error variance, and $`ESR(1)`$, $`ESR(2)`$.

<details><summary>Solution</summary>

**a.** $`W(z) = \dfrac{1 + 2z^{-1}}{1 - 0.5z^{-1}}`$. Pole in $`0.5`$, inside ⇒ asymptotically stable ⇒ $`y`$ is stationary.

**b.** The zero $`-2`$ is outside. All-pass: $`1 + 2z^{-1} \to 1 + 0.5z^{-1}`$, variance $`\times4`$:

$`\displaystyle y(t) = \frac{1 + 0.5z^{-1}}{1 - 0.5z^{-1}}\eta(t),\quad \eta\sim WN(0,4)\quad\Longleftrightarrow\quad y(t) = 0.5y(t-1) + \eta(t) + 0.5\eta(t-1)`$

**c.** $`\Gamma_y(\omega) = \dfrac{|1 + 0.5e^{-j\omega}|^2}{|1 - 0.5e^{-j\omega}|^2}\cdot4 = 4\,\dfrac{1.25 + \cos\omega}{1.25 - \cos\omega}`$.
$`\Gamma_y(0) = 36`$, $`\Gamma_y(\pi/2) = 4`$, $`\Gamma_y(\pi) = 4/9 \approx 0.44`$. Low-pass shape, monotonically decreasing on $`[0,\pi]`$.

**d.** $`\hat y(t\mid t-1) = \dfrac{C - A}{C}y(t) = \dfrac{z^{-1}}{1 + 0.5z^{-1}}y(t)`$ ⇒

$`\displaystyle \hat y(t\mid t-1) = -0.5\,\hat y(t-1\mid t-2) + y(t-1)`$

Error variance $`= \lambda_\eta^2 = 4`$.

**e.** Long division, 2 steps: $`\dfrac{1 + 0.5z^{-1}}{1 - 0.5z^{-1}} = 1 + z^{-1} + z^{-2}\dfrac{0.5}{1 - 0.5z^{-1}}`$. So $`E(z) = 1 + z^{-1}`$, $`\tilde F(z) = 0.5`$.

$`\displaystyle \hat y(t\mid t-2) = \frac{0.5}{1 + 0.5z^{-1}}y(t-2)\ \Rightarrow\ \hat y(t\mid t-2) = -0.5\,\hat y(t-1\mid t-3) + 0.5\,y(t-2)`$

Error variance $`= (1 + 1^2)\cdot4 = 8`$.
$`\operatorname{Var}[y] = \lambda^2\dfrac{1 + c^2 + 2ac}{1 - a^2} = 4\cdot\dfrac{1 + 0.25 + 0.5}{0.75} = \dfrac{28}{3}\approx 9.33`$.
$`ESR(1) = 4/9.33 \approx 0.43`$, $`ESR(2) = 8/9.33 \approx 0.86`$.

</details>

**C2.** *(like 2023-09-07 ex. 2 and 2026-01-21 ex. 2)* True system $`\mathcal S`$: $`y(t) = e(t) + 0.5e(t-1)`$, $`e\sim WN(0,1)`$.
Identify with PEM (asymptotically, $`N\to\infty`$):
a. $`\mathcal M_1`$: $`y(t) = ay(t-1) + \xi(t)`$; b. $`\mathcal M_2`$: $`y(t) = a_1y(t-1) + a_2y(t-2) + \xi(t)`$; c. $`\mathcal M_3`$: $`y(t) = \xi(t) + c\,\xi(t-1)`$.
d. Compare the three $`\hat\lambda^2`$ and interpret.

<details><summary>Solution</summary>

Covariances of $`\mathcal S`$: $`\gamma(0) = 1.25`$, $`\gamma(1) = 0.5`$, $`\gamma(\tau) = 0`$ for $`\tau\ge2`$.

**a.** $`\varepsilon(t) = y(t) - ay(t-1)`$, $`\bar J(a) = (1 + a^2)\gamma(0) - 2a\gamma(1)`$. $`\partial\bar J/\partial a = 0`$ ⇒ $`\hat a = \gamma(1)/\gamma(0) = 0.4`$.
$`\hat\lambda_1^2 = \bar J(\hat a) = \gamma(0) - \gamma(1)^2/\gamma(0) = 1.25 - 0.2 = 1.05`$.

**b.** Normal (Yule–Walker) equations: $`\begin{bmatrix}1.25 & 0.5\\0.5 & 1.25\end{bmatrix}\begin{bmatrix}a_1\\a_2\end{bmatrix} = \begin{bmatrix}0.5\\0\end{bmatrix}`$ ⇒ $`\hat a_1 = \tfrac{10}{21}\approx0.476`$, $`\hat a_2 = -\tfrac{4}{21}\approx-0.190`$.
$`\hat\lambda_2^2 = \gamma(0) - \hat a_1\gamma(1) - \hat a_2\gamma(2) = \tfrac{85}{84}\approx1.012`$.

**c.** $`\mathcal S \in \mathcal M_3`$ (and $`\mathcal S`$ is canonical, zero in $`-0.5`$), so PEM finds the true system: $`\hat c = 0.5`$, $`\hat\lambda_3^2 = 1`$.

**d.** $`1.05 \gt 1.012 \gt 1`$. $`\mathcal M_3`$ is the best: it contains $`\mathcal S`$ and reaches the minimum possible value $`\lambda^2 = 1`$. The AR models are mis-specified: an MA(1) is an AR($`\infty`$) ($`\frac{1}{1 + 0.5z^{-1}} = 1 - 0.5z^{-1} + 0.25z^{-2} - \dots`$), so each extra AR term gets closer, but no finite AR reaches $`\lambda^2 = 1`$.

</details>

**C3.** *(like 2026-02-11 ex. 3 and 2024-07-17 ex. 2)* $`y(t) = 0.5y(t-1) + e(t)`$, $`e\sim WN(1, 0.75)`$.

a. Compute mean and variance of $`y`$. b. Find the optimal 1-step predictor and its error variance. c. A realization of $`y`$ stays roughly in the band $`2 \pm 3`$. Is it consistent?

<details><summary>Solution</summary>

**a.** $`\mu_y = \dfrac{\mu_e}{1 - 0.5} = 2`$. For $`\tilde y = y - 2`$: $`\tilde y(t) = 0.5\tilde y(t-1) + \tilde e(t)`$, $`\tilde e\sim WN(0, 0.75)`$. $`\operatorname{Var}[y] = \dfrac{0.75}{1 - 0.25} = 1`$.

**b.** $`\hat{\tilde y}(t\mid t-1) = 0.5\tilde y(t-1)`$ ⇒ $`\hat y(t\mid t-1) = 2 + 0.5(y(t-1) - 2) = 0.5\,y(t-1) + 1`$ (i.e. $`+\mu_e`$). Error $`= \tilde e(t)`$, variance $`0.75`$.

**c.** Yes: $`\sigma_y = 1`$, so $`\pm3\sigma = \pm3`$ around the mean 2 contains almost all the samples.

</details>

**C4.** *(like 2024-01-16 ex. 1)* $`y(t) = 3e(t-1) - e(t-3)`$, $`e\sim WN(0,1)`$.

a. Write the canonical form. b. Find $`\hat y(t\mid t-1)`$ (recursive form) and the error variance. c. Compute $`\operatorname{Var}[y]`$ and $`ESR(1)`$.

<details><summary>Solution</summary>

**a.** $`y(t) = z^{-1}(3 - z^{-2})e(t) = z^{-1}\,3\,(1 - \tfrac13z^{-2})e(t)`$. The zeros $`z = \pm1/\sqrt3`$ are inside; the pure delay doesn't change the process (it's stationary). Canonical form:

$`\displaystyle y(t) = \eta(t) - \tfrac13\eta(t-2),\qquad \eta\sim WN(0, 9)`$

**b.** $`C(z) = 1 - \tfrac13z^{-2}`$, $`A(z) = 1`$: $`\hat y(t\mid t-1) = \dfrac{-\tfrac13z^{-2}}{1 - \tfrac13z^{-2}}y(t)`$ ⇒

$`\displaystyle \hat y(t\mid t-1) = \tfrac13\,\hat y(t-2\mid t-3) - \tfrac13\,y(t-2)`$

Error variance $`= 9`$.

**c.** $`\operatorname{Var}[y] = 9(1 + \tfrac19) = 10`$ (check on the original form: $`9 + 1 = 10`$ ✓). $`ESR(1) = 9/10 = 0.9`$.

</details>

---

## D. Theory questions asked in past exams

1. *(2024-01-16, 2024-07-17)* Find (full proof) the optimal **$`k`$-step predictor** of an $`\text{ARMAX}(n, m, p+k)`$ model in canonical form. → guide: "Prediction for an ARMAX model" … "Optimal predictor (from data) and prediction error"
2. *(2026-02-11, 2025-01-09)* Main properties of the **$`k`$-step prediction error variance** of an ARMA; definition and properties of **ESR($`k`$)**. → guide: "Properties of Var[…]" and "Error-to-Signal Ratio (ESR)"
3. Define the **canonical representation** and explain why it's needed for prediction. → guide: "Definition: canonical representation"
4. Explain the **PEM** method; why AR/ARX lead to least squares, and ARMA to iterative optimisation. → guide: "Identification: the PEM procedure"
5. How do you choose the **model order**, and how do you validate the model (cross-validation, whiteness test)? → guide: "Model order selection and validation"
