# Quiz · 2.1 — Non-parametric identification (4SID)

Answer each question on paper first, then open the solution. Section C has exercises in the style of past exam questions; the date in brackets says which exam each one is modelled on (PDFs in [`exams/`](../exams)).

Guide chapter: [`guide/01-chapter1.md`](../guide/01-chapter1.md)

---

## A. Flashcards

**A1.** What are the three representations of an LTI system? Which one is *internal*?

<details><summary>Answer</summary>

1. **State space** $`x(t+1) = Fx(t) + Gu(t)`$, $`y(t) = Hx(t) + Du(t)`$. This is the internal one: it describes the states.
2. **Transfer function** $`W(z) = H(zI - F)^{-1}G + D`$. External (input→output).
3. **Impulse response / convolution** $`y(t) = \sum_{k\ge0}\omega(k)\,u(t-k)`$. External.

</details>

**A2.** Write the formulas SS → TF and SS → IR.

<details><summary>Answer</summary>

$`W(z) = H(zI - F)^{-1}G + D`$.

$`\omega(0) = D`$, $`\omega(k) = HF^{k-1}G`$ for $`k \ge 1`$.

</details>

**A3.** Why is the SS representation *not unique*? What stays the same?

<details><summary>Answer</summary>

Any change of coordinates $`\tilde x = Tx`$ ($`T`$ invertible) gives $`\tilde F = TFT^{-1}`$, $`\tilde G = TG`$, $`\tilde H = HT^{-1}`$, $`\tilde D = D`$: infinitely many SS models with the **same TF and the same IR**. The eigenvalues of $`F`$, the order $`n`$ and the I/O behaviour stay the same.

</details>

**A4.** How do you get the IR from a TF in practice?

<details><summary>Answer</summary>

By **long division** of the numerator by the denominator in powers of $`z^{-1}`$: $`W(z) = \omega(0) + \omega(1)z^{-1} + \omega(2)z^{-2} + \dots`$. For first-order factors use the geometric series $`\dfrac{1}{1 - az^{-1}} = \sum_k a^kz^{-k}`$.

</details>

**A5.** Define observability and controllability (reachability) and give the rank tests.

<details><summary>Answer</summary>

- **Observable**: the state can be reconstructed from a finite window of output measurements. Test: $`\mathcal O = [H;\ HF;\ \dots;\ HF^{n-1}]`$ has rank $`n`$.
- **Controllable / reachable**: every state can be reached from the origin with a suitable input. Test: $`\mathcal R = [G\ \ FG\ \ \dots\ \ F^{n-1}G]`$ has rank $`n`$.

</details>

**A6.** What does the Kalman decomposition tell you about the TF?

<details><summary>Answer</summary>

The state space splits into 4 parts: reachable/observable, reachable/unobservable, unreachable/observable, unreachable/unobservable. **Only the reachable and observable part appears in the TF / IR.** The other modes cancel (pole-zero cancellations), so the order of $`W(z)`$ can be smaller than $`\dim x`$.

</details>

**A7.** Write the Hankel matrix of order $`k`$. Which samples of the IR does it use?

<details><summary>Answer</summary>

$`\displaystyle \mathcal H_k = \begin{bmatrix} \omega(1) & \omega(2) & \cdots & \omega(k)\\ \omega(2) & \omega(3) & \cdots & \omega(k+1)\\ \vdots & & & \vdots\\ \omega(k) & \omega(k+1) & \cdots & \omega(2k-1) \end{bmatrix}`$

It uses $`\omega(1),\dots,\omega(2k-1)`$ (not $`\omega(0)`$). It is constant along the anti-diagonals.

</details>

**A8.** Why is $`\mathcal H_{k} = \mathcal O_k\mathcal R_k`$?

<details><summary>Answer</summary>

Entry $`(i,j)`$ is $`\omega(i+j-1) = HF^{i+j-2}G = (HF^{i-1})(F^{j-1}G)`$: row $`i`$ of the extended observability matrix times column $`j`$ of the extended reachability matrix. So $`\operatorname{rank}\mathcal H_k \le n`$, with equality for $`k\ge n`$ when the system is minimal.

</details>

**A9.** How do you find the order $`n`$ from noise-free IR data?

<details><summary>Answer</summary>

Build $`\mathcal H_1, \mathcal H_2, \dots`$ and compute the rank (or determinant). The order is the first $`n`$ such that $`\operatorname{rank}\mathcal H_{n+1} = \operatorname{rank}\mathcal H_n = n`$ (for SISO: $`\det\mathcal H_n \ne 0`$ and $`\det\mathcal H_{n+1} = 0`$).

</details>

**A10.** List the steps of the noise-free 4SID (Ho–Kalman) algorithm.

<details><summary>Answer</summary>

1. Find $`n`$ (rank of $`\mathcal H_k`$).
2. Factorise $`\mathcal H_{n+1} = \mathcal O_{n+1}\mathcal R_{n+1}`$ ($`\mathcal O_{n+1}`$ is $`(n+1)\times n`$, $`\mathcal R_{n+1}`$ is $`n\times(n+1)`$).
3. $`\hat H`$ = first row of $`\mathcal O_{n+1}`$; $`\hat G`$ = first column of $`\mathcal R_{n+1}`$.
4. $`\hat F = \mathcal O_1^{-1}\mathcal O_2`$ (shift invariance: $`\mathcal O_1`$ = first $`n`$ rows, $`\mathcal O_2`$ = last $`n`$ rows).
5. $`\hat D = \omega(0)`$.

</details>

**A11.** Why did Ho–Kalman stay "useless" until the '90s?

<details><summary>Answer</summary>

It assumes **noise-free** data. With noise, $`\mathcal H_k`$ is always full rank, so step 1 never stops and the order can't be found. The fix is the **SVD**: build one big Hankel matrix with all the data, look at the singular values, keep the $`n`$ "large" ones (system) and discard the small ones (noise).

</details>

**A12.** In the noisy algorithm, how is $`\hat F`$ obtained? Why not $`\mathcal O_1^{-1}\mathcal O_2`$?

<details><summary>Answer</summary>

$`\hat{\mathcal O}`$ is tall ($`q\times n`$ with $`q \gt n`$), so $`\hat{\mathcal O}_1 F = \hat{\mathcal O}_2`$ is an **overdetermined** system with no exact solution. Use least squares: $`\hat F = (\hat{\mathcal O}_1^\top\hat{\mathcal O}_1)^{-1}\hat{\mathcal O}_1^\top\hat{\mathcal O}_2`$ (pseudo-inverse).

</details>

**A13.** In what sense is 4SID "optimal"?

<details><summary>Answer</summary>

Truncating the SVD gives the matrix of rank $`n`$ **closest** to the measured Hankel matrix (Frobenius / 2-norm, Eckart–Young). It is not optimal in a prediction-error sense, and the result has no explicit parametric model class.

</details>

---

## B. Multiple choice

**B1.** $`W(z) = \dfrac{z - 0.5}{(z-0.5)(z+0.2)}`$. The I/O order of the system is

(a) 2 (b) 1 (c) 0 (d) it depends on the realization

<details><summary>Answer</summary>

**(b)**. The factor $`(z - 0.5)`$ cancels: $`W(z) = \dfrac{1}{z + 0.2}`$. The mode in $`0.5`$ is unreachable or unobservable, so it doesn't appear in the I/O behaviour.

</details>

**B2.** With noisy IR data, the Hankel matrix $`\tilde{\mathcal H}_k`$ is

(a) rank $`n`$ for $`k \ge n`$ (b) always full rank (c) always singular (d) symmetric positive definite

<details><summary>Answer</summary>

**(b)**. Random noise breaks every exact linear dependence. That's why you need the SVD to separate system and noise.

</details>

**B3.** For $`n = 3`$, how many IR samples does noise-free 4SID need (including $`D`$)?

(a) 6 (b) 7 (c) 8 (d) 9

<details><summary>Answer</summary>

**(c)**. $`\mathcal H_{n+1} = \mathcal H_4`$ uses $`\omega(1),\dots,\omega(7)`$, plus $`\omega(0) = D`$: 8 samples.

</details>

**B4.** Singular values of a $`6\times6`$ Hankel matrix: $`12.1,\ 4.3,\ 0.09,\ 0.07,\ 0.05,\ 0.04`$. A reasonable order is

(a) 1 (b) 2 (c) 3 (d) 6

<details><summary>Answer</summary>

**(b)**. There is a clear jump after the second value; the rest are at the noise level.

</details>

**B5.** In 4SID, which statement is FALSE?

(a) It is non-parametric (b) It is batch (c) It needs the model order fixed in advance (d) It returns an SS model

<details><summary>Answer</summary>

**(c)**. The order is an *output* of the algorithm (rank / SVD), not an a-priori choice.

</details>

**B6.** $`F = \begin{bmatrix}0.6 & 0.2\\0.2 & 0.6\end{bmatrix}`$, $`G = \begin{bmatrix}1\\1\end{bmatrix}`$. The pair $`(F, G)`$ is

(a) reachable (b) not reachable (c) reachable only if $`H \ne 0`$ (d) cannot be decided

<details><summary>Answer</summary>

**(b)**. $`FG = [0.8;\ 0.8] = 0.8\,G`$, so $`\mathcal R = [G\ \ FG]`$ has rank 1. $`G`$ is an eigenvector of $`F`$: the input only excites the mode $`0.8`$.

</details>

---

## C. Exam-style exercises

**C1.** *(like 2026-01-21 ex. 1 and 2024-06-19 ex. 1)* The impulse response of an LTI system is
$`\omega(0) = 0,\ \omega(1) = 2,\ \omega(2) = 1,\ \omega(k) = 0`$ for $`k\ge3`$.

a. Find the order with the Hankel method and a state-space realization $`(F, G, H, D)`$.
b. The input is white noise $`u(t)\sim WN(0,\lambda^2)`$. Give a minimal description of the output process $`y(t)`$ and classify it.

<details><summary>Solution</summary>

**a.** $`\mathcal H_1 = [2]`$, rank 1. $`\mathcal H_2 = \begin{bmatrix}2&1\\1&0\end{bmatrix}`$, $`\det = -1 \ne 0`$. $`\mathcal H_3 = \begin{bmatrix}2&1&0\\1&0&0\\0&0&0\end{bmatrix}`$, $`\det = 0`$. So $`n = 2`$.

Factorise $`\mathcal H_3 = \mathcal O_3\mathcal R_3`$. A simple choice: $`\mathcal R_3`$ = first two rows of $`\mathcal H_3`$, $`\mathcal O_3 = \begin{bmatrix}1&0\\0&1\\0&0\end{bmatrix}`$.
- $`H`$ = first row of $`\mathcal O_3`$ = $`[1\ \ 0]`$
- $`G`$ = first column of $`\mathcal R_3`$ = $`[2;\ 1]`$
- $`\mathcal O_1 = I`$, $`\mathcal O_2 = \begin{bmatrix}0&1\\0&0\end{bmatrix}`$ ⇒ $`F = \mathcal O_1^{-1}\mathcal O_2 = \begin{bmatrix}0&1\\0&0\end{bmatrix}`$
- $`D = \omega(0) = 0`$

Check: $`HG = 2`$, $`HFG = 1`$, $`HF^2G = 0`$ ✓. (Any other factorisation gives an equivalent realization.)

**b.** $`W(z) = 2z^{-1} + z^{-2}`$, so $`y(t) = 2u(t-1) + u(t-2) = z^{-1}(2 + z^{-1})u(t)`$. The delay doesn't change a stationary process, and $`2 + z^{-1} = 2(1 + \tfrac12z^{-1})`$ has its zero in $`-\tfrac12`$, inside the unit circle. Canonical form:

$`\displaystyle y(t) = \eta(t) + \tfrac12\eta(t-1),\qquad \eta\sim WN(0, 4\lambda^2)`$

An **MA(1)** process.

</details>

**C2.** *(like 2026-02-11 ex. 2.2)* $`W(z) = \dfrac{z - 0.2}{z^2 - 0.7z + 0.1}`$.

a. Compute $`\omega(0),\dots,\omega(3)`$.
b. Show with the Hankel method that the order is **not** 2, and explain why.

<details><summary>Solution</summary>

**a.** Long division in $`z^{-1}`$:
$`\dfrac{z - 0.2}{z^2 - 0.7z + 0.1} = z^{-1} + 0.5z^{-2} + 0.25z^{-3} + \dots`$
So $`\omega(0) = 0`$, $`\omega(1) = 1`$, $`\omega(2) = 0.5`$, $`\omega(3) = 0.25`$.

**b.** $`\det\mathcal H_2 = \det\begin{bmatrix}1 & 0.5\\0.5 & 0.25\end{bmatrix} = 0.25 - 0.25 = 0`$. So the order is 1, not 2.

It can't be noise: the samples are exact, and noise would make the Hankel matrix full rank, not singular. The reason is a **pole-zero cancellation**: $`z^2 - 0.7z + 0.1 = (z - 0.2)(z - 0.5)`$, so $`W(z) = \dfrac{1}{z - 0.5}`$. The mode in $`0.2`$ is unreachable or unobservable and doesn't appear in the I/O behaviour.

</details>

**C3.** *(like 2025-02-13 ex. 1)* $`F = \begin{bmatrix}0.6&0.2\\0.2&0.6\end{bmatrix}`$, $`G = \begin{bmatrix}1\\1\end{bmatrix}`$, $`H = [1\ \ 0]`$, $`D = 0`$.

a. Compute the Hankel matrix $`\mathcal H_2`$ and the I/O order.
b. Compute the TF and interpret the result.

<details><summary>Solution</summary>

**a.** $`FG = [0.8;\ 0.8]`$, $`F^2G = [0.64;\ 0.64]`$. So $`\omega(1) = 1`$, $`\omega(2) = 0.8`$, $`\omega(3) = 0.64`$.
$`\mathcal H_2 = \begin{bmatrix}1&0.8\\0.8&0.64\end{bmatrix}`$, $`\det = 0`$ ⇒ I/O order **1**, although $`\dim x = 2`$.

**b.** $`\det(zI - F) = (z - 0.6)^2 - 0.04 = (z - 0.8)(z - 0.4)`$.
$`(zI - F)^{-1}G = \dfrac{1}{(z-0.8)(z-0.4)}\begin{bmatrix}z-0.6 & 0.2\\0.2 & z-0.6\end{bmatrix}\begin{bmatrix}1\\1\end{bmatrix} = \dfrac{z-0.4}{(z-0.8)(z-0.4)}\begin{bmatrix}1\\1\end{bmatrix}`$
$`W(z) = H(zI - F)^{-1}G = \dfrac{1}{z - 0.8}`$.

Interpretation: $`G`$ is the eigenvector of the eigenvalue $`0.8`$, so the input never excites the mode $`0.4`$. The system is **not reachable** ($`\mathcal R = [G\ \ FG]`$ has rank 1). The unreachable mode cancels from $`W(z)`$, which is why the Hankel matrix has rank 1.

</details>

---

## D. Theory questions asked in past exams

Practise writing a full answer (definitions + derivation + remarks), about one page each.

1. *(2023-09-07)* Explain the **realization** of a transfer function into a state-space representation. → guide: "#2 (TF) → #1 (SS): realization"
2. *(2024-07-17)* Starting from an SS model, find the formula for the **transfer function** and for the **impulse response**. → guide: "Most common case: #1 (SS) → #2 (TF)" and "#1 (SS) → #3 (IR)"
3. *(2024-02-12)* Explain why (and how) the noise-free square Hankel matrix $`\mathcal H_{n+1}`$ can be factorised as the product of the extended observability and reachability matrices. → guide: "Factorisation of the Hankel matrix"
4. Describe 4SID with noisy data, step by step: why the SVD, how to choose $`n`$, how to get $`\hat F`$ by least squares. → guide: "4SID with noisy data (SVD)"
