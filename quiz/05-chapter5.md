# Quiz · 2.5 — Black-box software sensing

Answer each question on paper first, then open the solution. In past exams this chapter shows up as a **theory question** (section C).

Guide chapter: [`guide/05-chapter5.md`](../guide/05-chapter5.md)

---

## A. Flashcards

**A1.** For an LTI system, what is the structure of a black-box SW sensor?

<details><summary>Answer</summary>

$`\hat x(t\mid t) = S_{ux}(z)\,u(t-1) + S_{yx}(z)\,y(t)`$: two transfer functions, from $`u`$ and from $`y`$ to the state estimate. It is the same structure as the steady-state KF in filter form, but the TFs are identified from data (MIMO identification, e.g. ARX by least squares).

</details>

**A2.** What must the training dataset contain? What about production?

<details><summary>Answer</summary>

**Training**: $`u(t)`$, $`y(t)`$ **and the state $`x(t)`$**, measured, e.g. with expensive sensors on a prototype (supervised learning). **Production**: only $`u`$ and $`y`$; the state sensors are removed.

</details>

**A3.** What is the key limit of black-box SW sensing compared with the KF?

<details><summary>Answer</summary>

It can only estimate variables that can be **measured at least during training**. The KF can estimate physically unmeasurable states, because it uses a model.

</details>

**A4.** Architecture #1: what is it, and why isn't it the most used?

<details><summary>Answer</summary>

A **recurrent (dynamic) neural network** with inputs $`u, y`$ and output $`\hat x`$: each neuron feeds back its own output through a delay. Very general, but **training is hard** (optimisation / back-propagation through time), and neither convergence of training nor **stability** of the trained network is guaranteed.

</details>

**A5.** Architecture #2: what is it? Pros and cons?

<details><summary>Answer</summary>

**FIR-like cascade**: a fixed linear dynamic part (delay lines $`u(t-1..t-n_u)`$, $`y(t..t-n_y)`$) followed by a **static** nonlinear parametric function $`f(\cdot;\theta)`$ (e.g. a feed-forward NN).
- Pros: training only on a static function (easy); **stable by construction** (no feedback).
- Cons: the input dimension of $`f`$ is large, $`m\,n_u + p\,(n_y + 1)`$, especially for slow dynamics (long delay lines): many parameters, much data.

</details>

**A6.** Why is the number of inputs $`p\,(n_y + 1)`$ and not $`p\,n_y`$?

<details><summary>Answer</summary>

Because the **current** measurement $`y(t)`$ is used too ($`y(t), y(t-1), \dots, y(t-n_y)`$): the sensor estimates $`\hat x(t\mid t)`$, a filter, like the KF in filter form. The input only enters with $`u(t-1), \dots, u(t-n_u)`$.

</details>

**A7.** Architecture #3: what changes from #2? Pros and cons?

<details><summary>Answer</summary>

**IIR-like cascade**: $`f`$ also receives past states $`x(t-1), \dots, x(t-n_x)`$.
- Training: use the **measured** past states as inputs (still a static regression, easy).
- Production: feed back the **estimated** states $`\hat x(t-1\mid t-1), \dots`$ (the loop is closed).
- Pros: much shorter delay lines ⇒ smaller input dimension than #2; training much simpler than #1.
- Cons: the closed loop can be **unstable** (as in #1); errors can accumulate.

</details>

**A8.** Linear analogues of the three architectures?

<details><summary>Answer</summary>

#1 ↔ state space / IIR; #2 ↔ FIR (NFIR / NARX without output feedback); #3 ↔ ARX / IIR (NARX with output feedback).

</details>

**A9.** KF vs. black box: give 3 differences.

<details><summary>Answer</summary>

- KF needs a white-box model; black box doesn't.
- Black box needs a training set **including the states**; the KF (in principle) doesn't, apart from tuning $`V_1, V_2`$.
- KF is interpretable and easy to re-tune for similar systems (change physical parameters); black box must be re-trained with a new dataset.
- KF can estimate unmeasurable variables; black box can't.
- Accuracy: black box can be very good if the data are representative; KF is as good as its model.

</details>

---

## B. Multiple choice

**B1.** Which architecture is stable by construction?

(a) #1 (b) #2 (c) #3 (d) none

<details><summary>Answer</summary>

**(b)**. No feedback: bounded inputs give a bounded output (for a bounded/continuous $`f`$).

</details>

**B2.** In architecture #3, during training the past states fed to $`f`$ are

(a) the estimated ones (b) the measured ones (c) zero (d) random

<details><summary>Answer</summary>

**(b)**. The measured states are in the training set, so training is a static regression. In production they're replaced by the estimates.

</details>

**B3.** $`u\in\mathbb R^2`$, $`y\in\mathbb R^3`$, $`n_u = 4`$, $`n_y = 5`$. In architecture #2 the input dimension of $`f`$ is

(a) 23 (b) 26 (c) 15 (d) 18

<details><summary>Answer</summary>

**(b)**. $`m\,n_u + p\,(n_y + 1) = 2\cdot4 + 3\cdot6 = 26`$.

</details>

**B4.** You must estimate a variable that **cannot** be measured even on a test prototype. You use

(a) architecture #2 (b) architecture #3 (c) a Kalman filter (d) a recurrent NN

<details><summary>Answer</summary>

**(c)**. All black-box methods need the target variable in the training data.

</details>

---

## C. Theory questions asked in past exams

1. *(2025-01-09, 2026-02-11)* Describe the architectures for black-box SW sensing that combine a **linear dynamic** part with a **static nonlinear** part (architectures #2 and #3). Discuss their pros and cons.

<details><summary>Answer outline</summary>

- Draw both block diagrams: delay lines on $`u`$ ($`u(t-1)\dots u(t-n_u)`$) and $`y`$ ($`y(t)\dots y(t-n_y)`$) → static $`f(\cdot;\theta)`$ → $`\hat x(t\mid t)`$; for #3, add the feedback of $`\hat x(t-1)\dots\hat x(t-n_x)`$ through delays.
- Say what is fixed (the linear part: just delays) and what is trained ($`\theta`$ of the static function), and that the dataset must contain the state.
- #2: easy training, stable by construction, but high input dimension $`m\,n_u + p\,(n_y+1)`$ (critical for slow dynamics).
- #3: shorter delay lines (memory carried by the fed-back states), training still static (measured states as inputs), but possible instability in production, when the loop is closed on the estimates.
- Conclude: no absolute best; compare with #1 (recurrent NN: general but hard to train, no stability guarantee).

</details>

2. Compare model-based (KF) and black-box SW sensing. → guide: "Final comparison: model-based (KF) vs. black-box sensing"
