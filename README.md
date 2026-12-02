# MIDA 2 — Model Identification and Data Analysis, Part 2 (study repo)

Study material for the **MIDA 2** exam (Politecnico di Milano). Goal: 30 L.

## Structure

| Folder | Content |
|---|---|
| `slides/original/` | The course slides as distributed (PDF, image-only). **They contain errors**: use them together with the corrected notes. |
| `theory/` | **Corrected slides + written explanation**, one file per chapter. Every slide is transcribed with corrected content, a **⚠️ Errata** block listing the bugs in the original, and an **Explanation** with derivations. |
| `theory/html/` | The same notes rendered as HTML with formulas (open in a browser). |
| `exercises/` | *(to be added)* |

## Chapters

| # | File | Topic | Slides |
|---|---|---|---|
| 0 | [`theory/00-intro.md`](theory/00-intro.md) | Introduction: ABS example, white-box vs black-box, SW-sensing, course outline | 12 |
| 2.1 | [`theory/01-chapter1.md`](theory/01-chapter1.md) | Non-parametric identification: SS/TF/IR, observability & controllability, Hankel matrix, **4SID** (Ho–Kalman + SVD) | 60 |
| 2.2 | [`theory/02-chapter2.md`](theory/02-chapter2.md) | Parametric identification: ARMA, canonical form, **optimal predictor**, PEM, LS, ARMAX, model selection | 115 |
| 2.4 | [`theory/04-chapter4.md`](theory/04-chapter4.md) | **Kalman filter**: DRE/ARE, asymptotic theorems, extensions, **EKF**, suspended-seat example | 61 |
| 2.5 | [`theory/05-chapter5.md`](theory/05-chapter5.md) | Black-box SW-sensing: LTI case, 3 NN architectures, KF vs black box | 14 |

Chapter 2.3 (frequency-domain identification) and 2.6 (grey-box) are not in the slide set yet.

## How to study

1. Read each chapter file from top to bottom. The **Explanation** blocks contain the derivations that are typically asked as theory questions.
2. At the end of every chapter there is a **📌 Key exam questions** list: practise answering each one on paper, with full derivations.
3. Check the **⚠️ Errata** blocks: several numerical examples in the original slides are wrong (e.g. ch.1 slide 57 $\mathcal O_3$, ch.2 slide 79 $\hat\lambda^2$, ch.4 slide 40 matrix $F$, ch.4 slide 43 filter gain, ch.4 slide 61 wrong use of Theorem 1).

## Most important corrections (summary)

| Where | Bug in the original | Correct |
|---|---|---|
| Ch.1 s.39 | needs $\omega(0..2n-1)$, 8 samples for $n=4$ | needs $\omega(1..2n+1)$, **9** samples |
| Ch.1 s.46 | $\hat V^\top$ = first $n$ rows of $\tilde V$ | first $n$ **columns** of $\tilde V$ (rows of $\tilde V^\top$) |
| Ch.1 s.57 | $HF^2 = [\tfrac34,\ \tfrac16]$ | $HF^2 = [\tfrac34,\ \tfrac1{16}]$ |
| Ch.1 s.60 | rule "stop at first rank-deficient $\mathcal H$" | order = rank at which $\operatorname{rank}\mathcal H_k$ stops growing (fails when $\omega(1)=0$) |
| Ch.2 s.12 | MA/AR obtained by crossing out the wrong order | MA: $n=0$; AR: $m=0$ |
| Ch.2 s.42 | $\varepsilon$ depends on $e(t..t+k-1)$ | depends on $e(t..t-k+1)$ |
| Ch.2 s.45 | $e(t)=\tfrac32\eta(t-1)$ | $\eta(t)=\tfrac32 e(t-1)$ |
| Ch.2 s.79 | $\hat\lambda^2 = 5/16$ | $\hat\lambda^2 = 39/128 \approx 0.305$ |
| Ch.4 s.40 | $F=\begin{bmatrix}a&1\\c&0\end{bmatrix}$ | $F=\begin{bmatrix}a&1\\0&c\end{bmatrix}$ |
| Ch.4 s.43 | $K_0 = PH^\top(HPH^\top+V_{12})^{-2}$ | $K_0 = PH^\top(HPH^\top+V_2)^{-1}$ |
| Ch.4 s.53/55 | sensor $\ddot z$, input $u=\dot z_d$ | sensor $\ddot z_d$, input $u=\ddot z_d$ |
| Ch.4 s.61 | "system asymptotically stable → Theorem 1" | double eigenvalue at 1 (integrators) and unobservable: neither theorem applies as is |
