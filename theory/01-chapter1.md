# Chapter 1 (2.1) — Black-box system identification: non-parametric methods with state-space models (time domain)

> Original slides: [`slides/original/01-chapter1.pdf`](../slides/original/01-chapter1.pdf) (60 slides)
>
> Format per slide: **Slide (corrected)** · **⚠️ Errata** (only where the original has mistakes) · **Explanation**.
>
> **Notation used in the whole chapter**
> - $u(t)$ input, $y(t)$ output, $x(t)\in\mathbb R^n$ state, $t$ integer (discrete time).
> - State-space matrices: $F$ (state), $G$ (input), $H$ (output), $D$ (feedthrough).
> - Impulse response: $\omega(t)$, $t = 0, 1, 2, \dots$
> - $z$ is the **one-step-ahead (shift) operator**: $z\,x(t) = x(t+1)$, $z^{-1}x(t) = x(t-1)$.
> - **Hankel matrix**: written $\mathcal H$ here, so it isn't confused with the output matrix $H$.

---

## Slide 1 — Chapter title

**Slide (corrected)**
- *Chapter 1 — Black-box system identification: non-parametric methods*, done with a **state-space** representation in the **time domain**.
- Pipeline in the picture: measured data $u(t), y(t)$ → impulse response → **Hankel matrix**
$$
\mathcal H_{qd} =
\begin{bmatrix}
\omega(1) & \omega(2) & \cdots & \omega(d)\\
\omega(2) & \omega(3) & \cdots & \omega(d+1)\\
\vdots & \vdots & \ddots & \vdots\\
\omega(q) & \omega(q+1) & \cdots & \omega(q+d-1)
\end{bmatrix}
$$
→ **state-space model** $\;x(t+1) = Fx(t) + Gu(t),\quad y(t) = Hx(t)$.

**⚠️ Errata**
- The title-slide matrix starts from $\omega(0)$ and is called $H$, the same letter as the output matrix. For a strictly proper system $\omega(0) = D = 0$, and the Hankel matrix used in the method (from slide ~25 on) starts at $\omega(1)$. See the later slides for the exact definition.

**Explanation**
This is the plan of the chapter in one picture. First get the impulse response (directly or from data). Arrange it in a structured matrix (Hankel). Then, with linear algebra (rank and SVD), read off the order $n$ and the matrices $F, G, H$. This family of methods is called **subspace identification (4SID)**. It is *non-parametric* because we do not choose a parametric model structure (like ARMAX) in advance: the order and the model come out of the data.

---

## Slide 2 — The three representations of a system; state-space (internal)

**Slide (corrected)**
We study **discrete-time, dynamic, linear** systems, $u(t) \to \boxed{\text{System},\ x(t)} \to y(t)$.

**Representation 1 — state space (internal)**: $x(t) = [x_1(t), \dots, x_n(t)]^\top$ is the vector of internal variables. Its size $n$ is the **order** of the system.

**Explanation**
"Internal" means the representation describes what happens *inside* the system (the state), not just the input-output relation. The other two representations (transfer function and impulse response) are "external": they only describe the input→output map.

---

## Slide 3 — State-space representation of an LTI system

**Slide (corrected)**
$$
\begin{cases}
x(t+1) = F\,x(t) + G\,u(t) & \text{state equation (dynamic)}\\
y(t) = H\,x(t) + D\,u(t) & \text{output equation (static)}
\end{cases}
$$
| Object | Dimension |
|---|---|
| $x(t)$ | $\mathbb R^n$ (state) |
| $u(t)$ | $\mathbb R^m$ (inputs) |
| $y(t)$ | $\mathbb R^p$ (outputs) |
| $F$ | $n\times n$ |
| $G$ | $n\times m$ |
| $H$ | $p\times n$ |
| $D$ | $p\times m$ |

SISO case ($m = p = 1$): $F$ is $n\times n$, $G$ is $n\times 1$, $H$ is $1\times n$, $D$ is $1\times 1$ (a scalar). If the system is **strictly proper**, $D = 0$.

**Explanation**
- The **state equation** is the "memory" of the system: the next state depends on the present state and input.
- The **output equation** is static (no memory): it reads the output from the current state (and input).
- **Strictly proper** ($D = 0$) means the input at time $t$ doesn't affect $y(t)$ instantly; there is at least a one-step delay. Almost all physical systems sampled correctly are strictly proper, and in this course we almost always take $D = 0$.

---

## Slide 4 — Stability: continuous time vs. discrete time

**Slide (corrected)**
| | Continuous time | Discrete time |
|---|---|---|
| Model | $\dot x = Ax + Bu,\ y = Cx + Du$ | $x(t+1) = Fx(t) + Gu(t),\ y = Hx + Du$ |
| Asymptotic stability | all eigenvalues of $A$ have $\operatorname{Re}(\lambda) < 0$ (open left half-plane) | all eigenvalues of $F$ have $\lvert\lambda\rvert < 1$ (strictly inside the unit circle) |

**Explanation**
In discrete time, the free motion is $x(t) = F^t x(0)$. Each mode behaves like $\lambda^t$, which goes to 0 if and only if $|\lambda| < 1$. The map $z = e^{s\Delta}$ (sampling with period $\Delta$) sends the left half-plane into the unit disc. That is why the two conditions correspond.

---

## Slide 5 — Example: SISO system of order $n = 2$; non-uniqueness of the SS representation

**Slide (corrected)**
$$
\begin{cases}
x_1(t+1) = \tfrac12 x_1(t) + 2u(t)\\
x_2(t+1) = x_1(t) + 2x_2(t) + u(t)\\
y(t) = \tfrac14 x_1(t) + \tfrac12 x_2(t)
\end{cases}
\quad\Rightarrow\quad
F = \begin{bmatrix}\tfrac12 & 0\\ 1 & 2\end{bmatrix},\ 
G = \begin{bmatrix}2\\1\end{bmatrix},\ 
H = \begin{bmatrix}\tfrac14 & \tfrac12\end{bmatrix},\ 
D = 0
$$
$F$ is lower triangular, so its eigenvalues are $\tfrac12$ and $2$. Since $|2| > 1$, the system is **unstable**.

**Remark: the state-space representation is not unique.** For any invertible $T\in\mathbb R^{n\times n}$, the change of state $x' = Tx$ gives
$$
F' = TFT^{-1},\quad G' = TG,\quad H' = HT^{-1},\quad D' = D,
$$
which is an equivalent realization of the *same* input-output system.

**Explanation**
Proof of the remark: substitute $x = T^{-1}x'$:
$T^{-1}x'(t+1) = FT^{-1}x'(t) + Gu(t) \Rightarrow x'(t+1) = TFT^{-1}x'(t) + TGu(t)$, and $y = HT^{-1}x' + Du$.
The transfer function doesn't change: $H'(zI - F')^{-1}G' = HT^{-1}\,T(zI-F)^{-1}T^{-1}\,TG = H(zI-F)^{-1}G$.

**Why this matters for identification**: from input/output data we can never recover "the" true $F, G, H$, only one of the infinitely many equivalent realizations. Identification is therefore **unique up to a change of basis $T$**. The eigenvalues of $F$ (the poles) *are* invariant, since similar matrices share eigenvalues.

---

## Slide 6 — Representation 2: transfer function (external); shift operator

**Slide (corrected)**
In discrete time, a transfer function (TF) is obtained easily from an input-output description by using the **shift operator $z$**:
- backward shift: $z^{-1}x(t) = x(t-1)$; forward shift: $z\,x(t) = x(t+1)$;
- linearity: $z^{-1}\big(a x_1(t) + b x_2(t)\big) = a x_1(t-1) + b x_2(t-1)$;
- repeated application: $z^{-1}\big(z^{-1}x(t)\big) = x(t-2) = z^{-2}x(t)$, and in general $z^{-k}x(t) = x(t-k)$.

Compared with continuous time: working with the $z$ operator is much simpler than the Laplace transform of a CT system. No integrals are needed; it is just bookkeeping of time shifts.

**⚠️ Errata**
- The original writes the operator as $\mathcal Z^{-1}(\cdot)$. The symbol $\mathcal Z^{-1}$ normally means the *inverse Z-transform*, which is a different thing. Here we mean the **shift operator** $z^{-1}$ applied to a time signal.

**Explanation**
In this course (as in MIDA 1) $z$ is used as an *operator on signals*, not as a complex variable of a transform. All the algebra is the same, and it lets you write a difference equation as "polynomial in $z^{-1}$ × signal".

---

## Slide 7 — Example: difference equation and transfer function

**Slide (corrected)**
Difference equation:
$$
y(t) = -\tfrac16 y(t-1) + \tfrac18 y(t-2) + \tfrac12 u(t-1) + \tfrac14 u(t-2)
$$
(past-output terms = recursive / autoregressive part; input terms = exogenous part).

Move all $y$ terms to the left and use $z^{-1}$:
$$
\Big(1 + \tfrac16 z^{-1} - \tfrac18 z^{-2}\Big)\,y(t) = \Big(\tfrac12 z^{-1} + \tfrac14 z^{-2}\Big)\,u(t)
$$
$$
\Rightarrow\quad W(z) = \frac{y(t)}{u(t)} = \frac{\tfrac12 z^{-1} + \tfrac14 z^{-2}}{1 + \tfrac16 z^{-1} - \tfrac18 z^{-2}}
$$

**⚠️ Errata**
- The original box writes "$G(t) = \dfrac{\frac12 t^{-1} + \frac14 t^{-2}}{1 + \frac16 t^{-1} - \frac18 t^{-2}}$". The variable must be **$z$**, not $t$, and the TF is a function of $z$: $W(z)$ (or $G(z)$).
- The "equivalent input-output form" at the bottom just repeats the previous line.
- Careful with signs: $-\tfrac16 y(t-1)$ on the right becomes $+\tfrac16 z^{-1}$ on the left, and $+\tfrac18 y(t-2)$ becomes $-\tfrac18 z^{-2}$. The original has this right.

**Explanation**
Recipe: (1) collect all $y$ terms on the left; (2) replace $y(t-k)$ with $z^{-k}y(t)$; (3) factor out $y(t)$ and $u(t)$; (4) divide. Writing "$y(t)/u(t)$" is a formal notation: it means $y(t) = W(z)u(t)$.

---

## Slide 8 — Transfer function from input to output

**Slide (corrected)**
$$
y(t) = \frac{\big(\tfrac12 + \tfrac14 z^{-1}\big)\,z^{-1}}{1 + \tfrac16 z^{-1} - \tfrac18 z^{-2}}\,u(t)
\qquad
W(z) = \frac{B(z)\,z^{-1}}{A(z)},\quad B(z) = \tfrac12 + \tfrac14 z^{-1},\ A(z) = 1 + \tfrac16 z^{-1} - \tfrac18 z^{-2}
$$
With **positive powers of $z$** (multiply numerator and denominator by $z^2$):
$$
W(z) = \frac{\tfrac12 z + \tfrac14}{z^2 + \tfrac16 z - \tfrac18}
$$

**Explanation**
- Poles: roots of $z^2 + \tfrac16 z - \tfrac18 = 0$, i.e. $z = \frac{-\frac16 \pm \sqrt{\frac1{36} + \frac12}}{2} = \frac{-\frac16 \pm \frac{\sqrt{19}}{6}}{2}$, so $z \approx 0.280$ and $z \approx -0.447$. Both are inside the unit circle, so the system is stable.
- Zero: $z = -\tfrac12$.
- Relative degree (denominator degree − numerator degree) $= 2 - 1 = 1$: one step of pure delay, so the system is strictly proper.

---

## Slide 9 — Remark: $W(z)$ is a rational function of $z$

**Slide (corrected)**
$$
W(z) = \frac{B(z)}{A(z)}\,z^{-k}
$$
- $B(z)$ and $A(z)$ are polynomials, so $W(z)$ is a rational function of $z$.
- $z^{-k}$ is a **pure delay** of $k$ sampling steps.
- With $B$ and $A$ written in powers of $z^{-1}$ and both having a nonzero constant term, the system is **strictly proper if and only if $k \ge 1$**. In positive powers of $z$, this means the numerator degree is strictly smaller than the denominator degree.
- A strictly proper system has **no direct feedthrough**: $y(t)$ depends only on *past* inputs (and past outputs), never on $u(t)$.

**⚠️ Errata**
- The last bullet of the original ("depends only on past inputs/outputs (and past inputs due to the delay)") is redundant. The point is just: $y(t)$ doesn't depend on $u(t)$.

---

## Slide 10 — Step response: continuous time vs. discrete time

**Slide (corrected)**
- A step input in continuous time, and its sampled version (dots at the sampling instants).
- The output step response in CT is a continuous curve. The DT response consists of the **samples** of that curve.

**Explanation**
A discrete-time system obtained by sampling a CT system gives (with a zero-order hold on the input) exactly the CT response at the sampling instants. Here the DT response starts to move one step after the input steps: that is the one-step delay of a strictly proper DT system.

---

## Slide 11 — Representation 3: convolution with the impulse response

**Slide (corrected)**
- **Input**: discrete unit impulse, $u(t) = 1$ for $t = 0$ and $0$ otherwise.
- **Output**: the **impulse response** (I.R.) $\omega(t)$, $t = 0, 1, 2, \dots$
- If the system is **strictly proper**, $\omega(0) = 0$.

**Explanation**
With $D = 0$ and $x(0) = 0$: $x(1) = G$, $y(1) = HG$, $x(2) = FG$, $y(2) = HFG$, ... So
$$
\omega(0) = D,\qquad \omega(t) = H F^{t-1} G \quad (t \ge 1).
$$
This formula is **the key formula of the whole chapter** (the Markov parameters). For a stable system $\omega(t) \to 0$ as $t\to\infty$, because $F^{t-1} \to 0$.

---

## Slide 12 — Input-output relationship as a convolution

**Slide (corrected)**
$$
y(t) = \sum_{k=0}^{\infty} \omega(k)\,u(t-k)
$$
The output is the convolution of the input with the impulse-response coefficients. The I.R. is an *invariant property* of the system: it doesn't depend on the input.

**Explanation**
Why: by linearity and time invariance, the input is a sum of shifted, scaled impulses, $u(t) = \sum_k u(k)\,\delta(t-k)$. Each one produces a shifted, scaled impulse response, and adding them up gives the convolution. This is valid with zero initial conditions, or for a stable system once the initial transient has died out. For a strictly proper system the sum effectively starts at $k = 1$.

The I.R. completely describes the I/O behaviour, but it is an **infinite** sequence of numbers. That is why it is called a *non-parametric* representation.

---

## Slide 13 — Relationship between the three representations

**Slide (corrected)**
Three representations: **#1 SS** (state space), **#2 TF** (transfer function), **#3 IR** (impulse response). There are $3\times 2 = 6$ possible transformations between them. *Can we do all 6?*

**Explanation**
Preview of the answer (the next slides give the details):
| From → To | How |
|---|---|
| SS → TF | $W(z) = H(zI - F)^{-1}G + D$ |
| TF → SS | realization (e.g. control canonical form) |
| TF → IR | long division of $W(z)$ in powers of $z^{-1}$: $W(z) = \sum_t \omega(t) z^{-t}$ |
| IR → TF | $W(z) = \sum_{t=0}^\infty \omega(t)z^{-t}$ (a series; turning it into a rational function is not trivial) |
| SS → IR | $\omega(0) = D$, $\omega(t) = HF^{t-1}G$ |
| **IR → SS** | **the hard one**: this is the *realization problem*, solved with the **Hankel matrix** (Ho–Kalman). It is the core of this chapter. |

---

## Slide 14 — Most common case: #1 (SS) → #2 (TF)

**Slide (corrected)**
Start from $x(t+1) = Fx(t) + Gu(t)$, $y(t) = Hx(t)$ (with $D = 0$) and apply the operator $z$:
$$
z\,x(t) = Fx(t) + Gu(t) \;\Rightarrow\; (zI - F)\,x(t) = G\,u(t) \;\Rightarrow\; x(t) = (zI-F)^{-1}G\,u(t)
$$
$$
y(t) = \underbrace{H(zI - F)^{-1}G}_{W(z)}\;u(t) \qquad\Longrightarrow\qquad \boxed{W(z) = H(zI-F)^{-1}G\ (+D)}
$$
$I$ is the $n\times n$ identity matrix. It is needed because $z$ is a scalar while $F$ is a matrix.

**⚠️ Errata**
- The original writes the TF as "$W(t)$". The TF is a function of the operator $z$: **$W(z)$**.

**Explanation**
Since $(zI - F)^{-1} = \dfrac{\operatorname{adj}(zI - F)}{\det(zI - F)}$, the **denominator of $W(z)$ is the characteristic polynomial of $F$**, unless some factors cancel with the numerator. So the poles of $W(z)$ are a *subset* of the eigenvalues of $F$. Slides 15–16 show an example where they are a strict subset.

---

## Slide 15 — Example: compute the TF (SISO, $n = 2$)

**Slide (corrected)**
$$
\begin{cases}
x_1(t+1) = x_1(t) + u(t)\\
x_2(t+1) = \tfrac12 x_1(t) + 2x_2(t) + u(t)\\
y(t) = x_1(t)
\end{cases}
\qquad
F = \begin{bmatrix}1 & 0\\ \tfrac12 & 2\end{bmatrix},\ G = \begin{bmatrix}1\\1\end{bmatrix},\ H = \begin{bmatrix}1 & 0\end{bmatrix},\ D = 0
$$
Eigenvalues of $F$ (triangular): $1$ and $2$. Neither is strictly inside the unit circle: $z = 2$ is unstable, and $z = 1$ is on the unit circle (not asymptotically stable).

**Step 1.** $zI - F = \begin{bmatrix} z-1 & 0\\ -\tfrac12 & z-2\end{bmatrix}$, so
$(zI-F)^{-1} = \dfrac{1}{(z-1)(z-2)}\begin{bmatrix} z-2 & 0\\ \tfrac12 & z-1\end{bmatrix}$
(using $\begin{bmatrix}a&b\\c&d\end{bmatrix}^{-1} = \frac{1}{ad-bc}\begin{bmatrix}d&-b\\-c&a\end{bmatrix}$).

**Step 2.**
$$
W(z) = \begin{bmatrix}1&0\end{bmatrix}\frac{1}{(z-1)(z-2)}\begin{bmatrix} z-2 & 0\\ \tfrac12 & z-1\end{bmatrix}\begin{bmatrix}1\\1\end{bmatrix}
= \frac{z-2}{(z-1)(z-2)} = \frac{1}{z-1}
$$
A single pole at $z = 1$: not asymptotically stable.

**⚠️ Errata**
- The original says "one eigenvalue of $F$ is unstable". More precisely: $\lambda = 2$ is unstable, and $\lambda = 1$ is only marginally stable. Neither is asymptotically stable.

**Explanation**
The factor $(z - 2)$ **cancels**. The unstable eigenvalue $2$ doesn't show up in the TF. Here's why: $y = x_1$, and $x_1$ evolves on its own ($x_1(t+1) = x_1(t) + u(t)$) without ever being influenced by $x_2$. So $x_2$, and its mode $2^t$, never reaches the output: it is **unobservable**. You can check with the observability matrix $O = \begin{bmatrix}H\\HF\end{bmatrix} = \begin{bmatrix}1&0\\1&0\end{bmatrix}$, which has rank $1 < 2$. The reachability matrix $R = [G\ \ FG] = \begin{bmatrix}1&1\\1&\tfrac52\end{bmatrix}$ has $\det = \tfrac32 \neq 0$, so the system *is* fully reachable.

---

## Slide 16 — Internal vs. external representations

**Slide (corrected)**
- **Internal (SS)**: order $= n$ = dimension of the state. In the example $n = 2$, with 2 eigenvalues ($1$ and $2$).
- **External (TF)**: order = degree of the denominator of $W(z)$ **after all cancellations**. In the example the order is 1, with one pole ($z = 1$).
- **From the "outside", part of the system is invisible!** When the TF order is lower than $n$, the system is **not fully observable and/or not fully reachable (controllable)**.

**⚠️ Errata**
- The original says the TF order is the "relative degree/order of the denominator". **Relative degree** is something else (denominator degree − numerator degree = the pure delay). The order of a TF is the **denominator degree once the TF is reduced to lowest terms**.
- The original uses $y(z)/u(z)$ and $N(z)/D(z)$. With $D$ already used for the feedthrough matrix, it is clearer to write $W(z) = B(z)/A(z)$.

**Explanation**
Key theorem (Kalman decomposition): the TF only "sees" the part of the system that is **both reachable and observable**. So:
$$
\text{order of } W(z) = n \iff \text{the SS realization is fully reachable and fully observable (a *minimal* realization).}
$$
Consequence for identification: from I/O data we can only identify the reachable + observable part. The realizations we construct are therefore always **minimal**.

---

## Slide 17 — #2 (TF) → #1 (SS): realization

**Slide (corrected)**
Problem: the realization is **not unique**; there are infinitely many equivalent ones (slide 5). One of them is the **controllable (reachable) canonical form**. Given the strictly proper SISO TF
$$
W(z) = \frac{b_1 z^{n-1} + b_2 z^{n-2} + \dots + b_n}{z^n + a_1 z^{n-1} + \dots + a_n}
$$
(order $n$ = denominator degree; the leading coefficient of the denominator can always be made 1; strictly proper ⇒ numerator degree $< n$):
$$
F = \begin{bmatrix}
0 & 1 & 0 & \cdots & 0\\
0 & 0 & 1 & \cdots & 0\\
\vdots & & & \ddots & \vdots\\
0 & 0 & \cdots & 0 & 1\\
-a_n & -a_{n-1} & \cdots & -a_2 & -a_1
\end{bmatrix},\quad
G = \begin{bmatrix}0\\0\\\vdots\\0\\1\end{bmatrix},\quad
H = \begin{bmatrix} b_n & b_{n-1} & \cdots & b_1\end{bmatrix},\quad D = 0
$$

**Explanation**
How to remember it: the **last row of $F$** holds the denominator coefficients, *negated and in reverse order*. $H$ holds the numerator coefficients in reverse order. $G$ is the last unit vector. The form is always reachable by construction. It is observable if and only if numerator and denominator have no common roots.

---

## Slide 18 — Example: realization of a strictly proper TF ($n = 3$)

**Slide (corrected)**
$$
W(z) = \frac{2z^2 + \tfrac12 z + \tfrac14}{z^3 + \tfrac14 z^2 + \tfrac13 z + \tfrac15}
\quad\Rightarrow\quad a_1 = \tfrac14,\ a_2 = \tfrac13,\ a_3 = \tfrac15;\quad b_1 = 2,\ b_2 = \tfrac12,\ b_3 = \tfrac14
$$
$$
F = \begin{bmatrix} 0&1&0\\0&0&1\\ -\tfrac15 & -\tfrac13 & -\tfrac14\end{bmatrix},\quad
G = \begin{bmatrix}0\\0\\1\end{bmatrix},\quad
H = \begin{bmatrix}\tfrac14 & \tfrac12 & 2\end{bmatrix},\quad D = 0
$$
Order $n = 3$; strictly proper (numerator degree 2 < 3). This is *one* possible realization.

---

## Slide 19 — #2 (TF) → #3 (IR): long division

**Slide (corrected)**
Example: $W(z) = \dfrac{1}{z - \tfrac12} = \dfrac{z^{-1}}{1 - \tfrac12 z^{-1}}$. In the time domain, $y(t) = \tfrac12 y(t-1) + u(t-1)$.

Long division of $z^{-1}$ by $1 - \tfrac12 z^{-1}$:
1. $z^{-1}$: subtract $z^{-1}(1 - \tfrac12 z^{-1})$, remainder $\tfrac12 z^{-2}$;
2. $\tfrac12 z^{-2}$: subtract $\tfrac12 z^{-2}(1 - \tfrac12 z^{-1})$, remainder $\tfrac14 z^{-3}$;
3. $\tfrac14 z^{-3}$: remainder $\tfrac18 z^{-4}$; ...

Result: $W(z) = z^{-1} + \tfrac12 z^{-2} + \tfrac14 z^{-3} + \dots$

**Explanation**
Write $W(z) = \sum_{t\ge0}\omega(t)z^{-t}$. The coefficients of the division *are* the impulse response: $\omega(0) = 0,\ \omega(1) = 1,\ \omega(2) = \tfrac12,\ \omega(3) = \tfrac14, \dots$. Always divide in **negative** powers of $z$ (start from the lowest power of $z^{-1}$).

---

## Slide 20 — #2 → #3: impulse response, and the geometric-series shortcut

**Slide (corrected)**
$$
W(z) = \frac{z^{-1}}{1 - \tfrac12 z^{-1}} = 0 + 1\,z^{-1} + \tfrac12 z^{-2} + \tfrac14 z^{-3} + \tfrac18 z^{-4} + \tfrac1{16}z^{-5} + \dots
$$
$$
y(t) = 0\cdot u(t) + 1\cdot u(t-1) + \tfrac12 u(t-2) + \tfrac14 u(t-3) + \dots,\qquad
\text{I.R.} = \{0,\ 1,\ \tfrac12,\ \tfrac14,\ \tfrac18,\ \tfrac1{16},\ \dots\}
$$
More elegant: use the geometric series $\sum_{k=0}^\infty a^k = \dfrac{1}{1-a}$ (for $|a| < 1$):
$$
W(z) = z^{-1}\cdot\frac{1}{1 - \tfrac12 z^{-1}} = z^{-1}\sum_{k=0}^\infty\big(\tfrac12 z^{-1}\big)^k
\;\Rightarrow\; \omega(t) = \big(\tfrac12\big)^{t-1}\ (t\ge1),\quad \omega(0) = 0
$$

**Explanation**
In general, for a first-order system $W(z) = \dfrac{b\,z^{-1}}{1 - a z^{-1}}$ you get $\omega(t) = b\,a^{t-1}$ for $t\ge1$. Check with the SS formula: $F = a, G = 1, H = b$ gives $HF^{t-1}G = b\,a^{t-1}$ ✓.

---

## Slide 21 — Remarks on naming: IIR vs. FIR filters

**Slide (corrected)**
- $W(z) = \dfrac{z^{-1} + \tfrac12 z^{-2}}{1 + \tfrac13 z^{-1}}$: numerator → **zeros**, denominator → **poles** (the recursive part). In the time domain, $y(t) = -\tfrac13 y(t-1) + u(t-1) + \tfrac12 u(t-2)$. The I.R. is infinitely long, so this is an **IIR** (*Infinite Impulse Response*) filter.
- $W(z) = z^{-1} + \tfrac12 z^{-2} + \tfrac13 z^{-3}$: no denominator, so no recursive part. In the time domain, $y(t) = u(t-1) + \tfrac12 u(t-2) + \tfrac13 u(t-3)$, and I.R. $= \{0, 1, \tfrac12, \tfrac13, 0, 0, \dots\}$. This is an **FIR** (*Finite Impulse Response*) filter.

**⚠️ Errata**
- "No poles" for the FIR filter: strictly speaking, an FIR filter has **all its poles at $z = 0$**. Here $W(z) = \frac{z^2 + \frac12 z + \frac13}{z^3}$ has a triple pole at the origin. So FIR filters are always (asymptotically) stable.

**Explanation**
FIR = moving average (MA) of the input; IIR = has an autoregressive (AR) part. An FIR with $M$ coefficients is a "truncated impulse response" model. This idea comes back in chapter 2.5 for black-box software sensors.

---

## Slide 22 — #3 (IR) → #2 (TF)

**Slide (corrected)**
Definition: for a discrete-time signal $s(t)$ with $s(t) = 0$ for $t < 0$, the **Z-transform** is
$$
\mathcal Z\big(s(t)\big) = \sum_{t=0}^{+\infty} s(t)\,z^{-t}
$$
(it is a function of $z$, not of $t$, and it is the transform of a *signal*). One can prove:
$$
\boxed{W(z) = \mathcal Z\big(\omega(t)\big) = \sum_{t=0}^{+\infty}\omega(t)\,z^{-t}}
$$
**The TF of a system is the Z-transform of a special signal: its impulse response.**

In practice this formula is **not very useful**: we need *all* values of the I.R. up to $\infty$, and the I.R. must be known exactly (noise-free).

**⚠️ Errata**
- "$s(t) = \phi$ for $t<0$": $\phi$ (empty set) is used to mean **zero**. It should read $s(t) = 0$.

**Explanation**
This is why IR → TF/SS is "the hard direction". A *measured* I.R. is finite and noisy, so you can't just sum the series and recognise a rational function. The 4SID method (next slides) solves it robustly.

---

## Slide 23 — #1 (SS) → #3 (IR)

**Slide (corrected)**
With $D = 0$ and zero initial conditions $x(0) = 0$, simulate:
$$
\begin{aligned}
x(1) &= Gu(0) & y(1) &= HGu(0)\\
x(2) &= FGu(0) + Gu(1) & y(2) &= HFGu(0) + HGu(1)\\
x(3) &= F^2Gu(0) + FGu(1) + Gu(2) & y(3) &= HF^2Gu(0) + HFGu(1) + HGu(2)
\end{aligned}
$$
Generalising:
$$
y(t) = 0\cdot u(t) + \underbrace{HG}_{\omega(1)}u(t-1) + \underbrace{HFG}_{\omega(2)}u(t-2) + \underbrace{HF^2G}_{\omega(3)}u(t-3) + \dots
$$
$$
\boxed{\omega(t) = \begin{cases} 0 & t \le 0\\ HF^{t-1}G & t > 0\end{cases}}
$$

**⚠️ Errata**
- Initial conditions written as "$x(0) = \phi$": they mean $x(0) = 0$. The condition "$y(0) = 0$" follows from $x(0) = 0$ and $D = 0$; it isn't a separate condition.

**Explanation**
**Learn this derivation by heart**: it is a classic theory question. The numbers $\omega(t) = HF^{t-1}G$ are called the **Markov parameters** of the system. They don't depend on the choice of state coordinates: $H T^{-1}(TFT^{-1})^{t-1}TG = HF^{t-1}G$.

---

## Slide 24 — Transformations between the three representations: the missing arrow

**Slide (corrected)**
All transformations are easy except **#3 (IR) → #1 (SS)** (IR → TF is possible in theory but impractical). Going back from a **measured** I.R. to an SS model is the key task of **4SID: Subspace-based State-Space System IDentification**. 4SID is implemented in MATLAB's System Identification Toolbox as `n4sid(...)`.

**Explanation**
"Subspace" because the method works with the column/row spaces (subspaces) of a structured data matrix (the Hankel matrix), using rank and SVD. Advantages: no iterative optimisation, no local minima, MIMO systems handled naturally, and the order $n$ is estimated from the data.

---

## Slide 25 — Two key concepts of systems theory: observability and controllability

**Slide (corrected)**
We consider the SS model $x(t+1) = Fx(t) + Gu(t)$, $y(t) = Hx(t)$.

**Explanation**
Both concepts are needed to understand (a) why the TF can "hide" part of the system (slides 15–16), and (b) the factorisation of the Hankel matrix, which is the heart of 4SID.

---

## Slide 26 — Observability: definition

**Slide (corrected)**
The system is **fully observable** if and only if the observability matrix
$$
\mathcal O = \begin{bmatrix} H\\ HF\\ HF^2\\ \vdots\\ HF^{n-1}\end{bmatrix}\qquad (\text{size } pn\times n;\ n\times n \text{ for SISO})
$$
is full rank: $\operatorname{rank}(\mathcal O) = n$.
- **Interpretation**: by "watching" the output $y(t)$ we can **reconstruct (estimate)** the whole state $x(t)$.
- Observability is a property of the **state and the output**. It depends only on the pair $(F, H)$.

**Explanation**
Where it comes from: with $u = 0$, $y(0) = Hx(0)$, $y(1) = HFx(0)$, ..., $y(n-1) = HF^{n-1}x(0)$. In compact form, $[y(0), \dots, y(n-1)]^\top = \mathcal O\,x(0)$. We can solve for $x(0)$ uniquely if and only if $\mathcal O$ has full column rank. Stopping at $F^{n-1}$ is enough because of the Cayley–Hamilton theorem: $F^n$ is a linear combination of $I, F, \dots, F^{n-1}$, so higher powers add no new rank.

Observability is exactly the condition for a **state observer / Kalman filter** to work (chapter 4).

---

## Slide 27 — Controllability (reachability): definition

**Slide (corrected)**
The system is **fully controllable (reachable)** if and only if the controllability (reachability) matrix
$$
\mathcal R = \begin{bmatrix} G & FG & F^2G & \cdots & F^{n-1}G\end{bmatrix}\qquad(n\times mn)
$$
is full rank: $\operatorname{rank}(\mathcal R) = n$.
- **Interpretation**: by driving the input $u(t)$ we can **influence (move)** the whole state $x(t)$, i.e. reach any state from $x(0) = 0$.
- Controllability is a property of the **state and the input**. It depends only on the pair $(F, G)$.

**Explanation**
From $x(0) = 0$: $x(n) = F^{n-1}Gu(0) + \dots + FGu(n-2) + Gu(n-1) = \mathcal R\,[u(n-1), \dots, u(0)]^\top$. Every state can be reached if and only if $\mathcal R$ has rank $n$. (In discrete time, "reachability" is the precise word; the course uses "controllability" for the same matrix.)

---

## Slide 28 — Example: two-state system (not observable)

**Slide (corrected)**
$$
\begin{cases} x_1(t+1) = \tfrac12 x_1(t)\\ x_2(t+1) = \tfrac13 x_2(t) + u(t)\\ y(t) = \tfrac14 x_1(t)\end{cases}
\qquad F = \begin{bmatrix}\tfrac12&0\\0&\tfrac13\end{bmatrix},\ G = \begin{bmatrix}0\\1\end{bmatrix},\ H = \begin{bmatrix}\tfrac14 & 0\end{bmatrix},\ D = 0
$$
$$
\mathcal O = \begin{bmatrix} H\\HF\end{bmatrix} = \begin{bmatrix}\tfrac14 & 0\\ \tfrac18 & 0\end{bmatrix},\quad \operatorname{rank}(\mathcal O) = 1 < 2 \Rightarrow \text{NOT observable.}
$$
Block diagram: $u$ only drives $x_2$, the output only reads $x_1$, and the two blocks are not connected.

**Explanation**
The TF is $W(z) = H(zI-F)^{-1}G = 0$: the input has no effect on the output at all. $x_2$ is reachable but unobservable. $x_1$ is observable but unreachable. Neither part is both, so the TF is zero.

---

## Slide 29 — Same example with the coupling term $\tfrac16 x_2(t)$: observability

**Slide (corrected)**
Second system: $x_1(t+1) = \tfrac12 x_1(t) + \tfrac16 x_2(t)$, everything else unchanged, so
$$
F = \begin{bmatrix}\tfrac12 & \tfrac16\\ 0 & \tfrac13\end{bmatrix},\quad
\mathcal O = \begin{bmatrix}H\\HF\end{bmatrix} = \begin{bmatrix}\tfrac14 & 0\\ \tfrac18 & \tfrac1{24}\end{bmatrix},\quad \operatorname{rank} = 2 = n \Rightarrow \text{fully observable.}
$$

**⚠️ Errata**
- The original slide still shows $F = \begin{bmatrix}\tfrac12&0\\0&\tfrac13\end{bmatrix}$ for the **second** system. With the extra term $\tfrac16 x_2(t)$ in the first equation, the correct matrix is $F = \begin{bmatrix}\tfrac12&\tfrac16\\0&\tfrac13\end{bmatrix}$. The $\mathcal O$ computed on the slide ($HF = [\tfrac18,\ \tfrac1{24}]$) *is* the correct one for the new $F$. Slide 30 shows the right $F$.

---

## Slide 30 — Same example: controllability

**Slide (corrected)**
| | First system ($F = \operatorname{diag}(\tfrac12, \tfrac13)$) | Second system ($F = \begin{bmatrix}\tfrac12&\tfrac16\\0&\tfrac13\end{bmatrix}$) |
|---|---|---|
| $\mathcal R = [G\ \ FG]$ | $\begin{bmatrix}0&0\\1&\tfrac13\end{bmatrix}$ | $\begin{bmatrix}0&\tfrac16\\1&\tfrac13\end{bmatrix}$ |
| rank | $1 < 2$: **NOT fully controllable** | $2 = n$: **fully controllable** |

**Explanation**
One coupling term ($x_2 \to x_1$) makes the second system both reachable and observable, i.e. **minimal**. Its TF has order 2:
$W(z) = H(zI-F)^{-1}G = \dfrac{\tfrac14\cdot\tfrac16}{(z-\tfrac12)(z-\tfrac13)} = \dfrac{1/24}{(z-\tfrac12)(z-\tfrac13)}$.

---

## Slide 31 — General final remark: Kalman decomposition into four subsystems

**Slide (corrected)**
Every SS system can be split (after a change of basis) into four subsystems:
| Subsystem | Reached by $u$? | Seen in $y$? |
|---|---|---|
| **O, C** (observable, controllable) | yes | yes |
| NO, C | yes | no |
| O, NC | no | yes (only through initial conditions) |
| NO, NC | no | no |

The **transfer function $W(z)$ represents only the O-C part.**

**Explanation**
That is why the TF (and the impulse response, and any input/output data) can only ever reveal the observable-and-controllable part. Identification from I/O data always returns a **minimal realization** of that part.

---

## Slide 32 — The Hankel matrix

**Slide (corrected)**
Built from the I.R. $\{\omega(1), \omega(2), \dots\}$ (without $\omega(0)$), the **Hankel matrix of order $n$** is
$$
\mathcal H_n = \begin{bmatrix}
\omega(1) & \omega(2) & \omega(3) & \cdots & \omega(n)\\
\omega(2) & \omega(3) & \omega(4) & \cdots & \omega(n+1)\\
\vdots & & & \ddots & \vdots\\
\omega(n) & \omega(n+1) & \omega(n+2) & \cdots & \omega(2n-1)
\end{bmatrix}\qquad(n\times n)
$$
It is **constant along the anti-diagonals**: entry $(i,j)$ is $\omega(i+j-1)$. The last element is $\omega(2n-1)$.

---

## Slide 33 — Factorisation of the Hankel matrix

**Slide (corrected)**
Since $\omega(i+j-1) = HF^{i+j-2}G = (HF^{i-1})(F^{j-1}G)$,
$$
\boxed{\mathcal H_n = \mathcal O\cdot\mathcal R},\qquad
\mathcal O = \begin{bmatrix}H\\HF\\\vdots\\HF^{n-1}\end{bmatrix}\ (n \text{ block rows}),\quad
\mathcal R = \begin{bmatrix}G & FG & \cdots & F^{n-1}G\end{bmatrix}\ (n \text{ block columns}).
$$
**This factorisation is the key step exploited by subspace identification (4SID).**

**⚠️ Errata**
- The original says "From the impulse response $\{\omega(0), \omega(1), \dots\}$ we build...". $\omega(0)$ is **not** used in the Hankel matrix (it equals $D$, which is 0 here).

**Explanation**
Consequences:
1. If the realization is minimal, $\operatorname{rank}\mathcal O = \operatorname{rank}\mathcal R = n$. So $\operatorname{rank}(\mathcal H_k) = n$ for every $k \ge n$: **the rank of the Hankel matrix is the order of the system.**
2. If we can split a Hankel matrix into two factors, the first one "is" $\mathcal O$ and the second "is" $\mathcal R$, up to a change of basis $T$: $\mathcal O T^{-1}$ and $T\mathcal R$ give the same product. From them we can read $H$, $G$, and $F$.

---

## Slide 34 — Starting point: a measured impulse response (noise-free)

**Slide (corrected)**
Experiment: apply an impulse $u(t) = \delta(t)$ (1 at $t=0$, 0 otherwise) and record the output for $t = 0, \dots, N$. Dataset: $\{\omega(0), \omega(1), \dots, \omega(N)\}$.

**First assumption: noise-free measurement of the I.R.** (ideal situation).

**Explanation**
In practice an impulse is a short, large pulse. If you can't apply one, you can still get the I.R. from any sufficiently exciting input (e.g. white noise) by estimating an FIR model, or with correlation analysis. The 4SID method then works on that estimated I.R. The exact identification from arbitrary I/O data is beyond these slides, but `n4sid` does it.

---

## Slide 35 — 4SID, noise-free case, Step 1: find the order $n$

**Slide (corrected)**
Build $\mathcal H_1, \mathcal H_2, \mathcal H_3, \dots$ with increasing size and check the rank of each:
$$
\mathcal H_1 = [\omega(1)],\quad \mathcal H_2 = \begin{bmatrix}\omega(1)&\omega(2)\\\omega(2)&\omega(3)\end{bmatrix},\quad \mathcal H_3 = \dots
$$
As long as $\operatorname{rank}(\mathcal H_k) = k$ (full rank), keep going. **The first time $\mathcal H_{n+1}$ is NOT full rank** ($\operatorname{rank}(\mathcal H_{n+1}) = n < n+1$), **STOP: the order of the system is $n$.**

**Explanation**
This follows from consequence 1 of slide 33: $\operatorname{rank}\mathcal H_k \le \min(k, n)$, with equality $= n$ for every $k \ge n$. If $\omega(1) = 0$ (e.g. a system with an extra delay), $\mathcal H_1$ already has rank 0. In practice you look at $\operatorname{rank}\mathcal H_k$ for large $k$ rather than stopping at the first drop.

---

## Slide 36 — Step 2: factorise $\mathcal H_{n+1}$ into two rectangular matrices

**Slide (corrected)**
$\mathcal H_{n+1}$ is $(n+1)\times(n+1)$ with rank $n$. Factorise it as
$$
\mathcal H_{n+1} = \mathcal O_{n+1}\,\mathcal R_{n+1},\qquad
\mathcal O_{n+1} = \begin{bmatrix}H\\HF\\\vdots\\HF^{n}\end{bmatrix}\ \big((n+1)\times n\big),\quad
\mathcal R_{n+1} = \begin{bmatrix}G & FG & \cdots & F^nG\end{bmatrix}\ \big(n\times(n+1)\big).
$$
$\mathcal O_{n+1}$ and $\mathcal R_{n+1}$ are the *extended* observability and controllability matrices (one block more than $n$).

**Explanation**
Any full-rank factorisation of a rank-$n$ matrix into $(n+1)\times n$ times $n\times(n+1)$ works, and different factorisations differ by an invertible $T$ (a change of basis). A numerically good one is the SVD (slide 47). We need $n+1$ rows (one more than $n$) because the shift-invariance trick of slide 38 "uses up" one block row.

---

## Slide 37 — Step 3: estimate $\hat H$ and $\hat G$

**Slide (corrected)**
$$
\hat H = \mathcal O_{n+1}(1,:)\quad\text{(first block row)},\qquad \hat G = \mathcal R_{n+1}(:,1)\quad\text{(first block column)}.
$$

**Explanation**
Directly from the structure: the first block row of $\mathcal O$ is $H$, the first block column of $\mathcal R$ is $G$. For MIMO, "row 1" means the first $p$ rows and "column 1" the first $m$ columns.

---

## Slide 38 — Estimate $\hat F$: shift-invariance of $\mathcal O_{n+1}$

**Slide (corrected)**
Define
$$
\mathcal O_1 = \mathcal O_{n+1}(1\!:\!n,\ :) = \begin{bmatrix}H\\HF\\\vdots\\HF^{n-1}\end{bmatrix},\qquad
\mathcal O_2 = \mathcal O_{n+1}(2\!:\!n+1,\ :) = \begin{bmatrix}HF\\HF^2\\\vdots\\HF^{n}\end{bmatrix}.
$$
**Shift-invariance property**: $\mathcal O_2 = \mathcal O_1\,F$. Since $\mathcal O_1$ is $n\times n$ and invertible (the system is observable):
$$
\boxed{\hat F = \mathcal O_1^{-1}\,\mathcal O_2}
$$

**Explanation**
"Shift invariance": moving down one block row in $\mathcal O$ is the same as multiplying on the right by $F$. This is the trick that recovers $F$ without knowing it.

**Summary of the noise-free algorithm (Ho–Kalman)**
1. Find $n$ = rank of the Hankel matrix.
2. Factorise $\mathcal H_{n+1} = \mathcal O_{n+1}\mathcal R_{n+1}$.
3. $\hat H$ = first row of $\mathcal O_{n+1}$; $\hat G$ = first column of $\mathcal R_{n+1}$.
4. $\hat F = \mathcal O_1^{-1}\mathcal O_2$.

---

## Slide 39 — The algorithm is batch and non-parametric; why it was useless for decades

**Slide (corrected)**
- **Batch**: it uses the whole dataset at once (not recursive). **Non-parametric**: no model structure is chosen beforehand.
- It needs very little data: $\{\omega(1), \dots, \omega(2n+1)\}$ to build $\mathcal H_{n+1}$. For $n = 4$, that's 9 samples of the I.R.
- **Reason**: the very strong assumption of **noise-free** data.
- **Important remark**: this noise-free algorithm was known since the '60s (Ho & Kalman, 1966), but it was **useless in practice**. On real (noisy) data it gives wrong results: it is not robust to noise.

**⚠️ Errata**
- The original says "$\{\omega(0), \dots, \omega(2n-1)\}$ ... 8 samples for $n=4$". But Step 2 builds $\mathcal H_{n+1}$, whose last element is $\omega(2n+1)$, so you need $\omega(1), \dots, \omega(2n+1)$: **$2n+1$ samples** (9 for $n = 4$). $\omega(0)$ is not needed. The order test of Step 1 uses the same data.

**Explanation**
Why noise kills it: with noise, $\mathcal H_k$ is **always full rank** (random perturbations break every exact linear dependence), so Step 1 never stops. The fix (slides 41–52) is to use **all** the data in one large Hankel matrix and to separate "system" from "noise" with the **SVD**.

---

## Slide 40 — From "sleeping" until the '90s to a fundamental tool: the SVD

**Slide (corrected)**
- The method stayed "asleep" until the '90s, when computer-aided numerical linear algebra made it a fundamental tool.
- **Singular Value Decomposition** $A = U\Sigma V^\top$. Robust, efficient algorithms for it were developed by G. Golub (Stanford) and co-workers, mostly from the late '60s on. It is at the core of MATLAB (Matrix Laboratory) and of many data-analysis tools (e.g. early web search ranking / latent semantic analysis).
- **Takeaway**: with modern computational tools, the method became a central and powerful technique.

**⚠️ Errata**
- "SVD fully developed by G. Golub in the '90s" is historically inaccurate. The Golub–Kahan (1965) and Golub–Reinsch (1970) algorithms date from the '60s–'70s. Subspace identification (N4SID, MOESP...) became popular in the '90s, once SVD of *large* data matrices was cheap on computers. Also, Google's original PageRank is an *eigenvector* computation, not an SVD. Treat that bullet as anecdotal.

---

## Slide 41 — Real case: noisy measurement of the I.R.

**Slide (corrected)**
$$
\tilde y(t) = \omega(t) + \eta(t)
$$
$\tilde y(t)$: measured signal; $\omega(t)$: clean (true) I.R.; $\eta(t)$: additive measurement noise. Dataset: $\{\tilde y(0), \tilde y(1), \dots, \tilde y(N)\}$.

---

## Slide 42 — Step 1 (noisy case): build "one shot" the Hankel matrix with ALL the data

**Slide (corrected)**
$$
\tilde{\mathcal H}_{qd} = \begin{bmatrix}
\tilde y(1) & \tilde y(2) & \cdots & \tilde y(d)\\
\tilde y(2) & \tilde y(3) & \cdots & \tilde y(d+1)\\
\vdots & & \ddots & \vdots\\
\tilde y(q) & \tilde y(q+1) & \cdots & \tilde y(q+d-1)
\end{bmatrix}\in\mathbb R^{q\times d}
$$
**Choice of $q$ and $d$**
- The last sample used is $\tilde y(q+d-1)$. To use all the data: $q + d - 1 = N \Rightarrow d = N - q + 1$.
- Choose $d \ge q$ (the course's convention) and make $q$ as large as possible, to average out the noise, while respecting the constraint. Example with $N = 1000$: $q = 450 \Rightarrow d = 551$; $q = 400 \Rightarrow d = 601$.
- $q$ must also be larger than the expected order $n$ (it's an upper bound on the order we can detect).

**Explanation**
This is the key difference from the noise-free case: instead of the *smallest* Hankel matrix that reveals the rank, we build the *largest* one. Each I.R. sample then appears many times (along an anti-diagonal), and the SVD averages the noise out.

---

## Slide 43 — Step 2: SVD of $\tilde{\mathcal H}_{qd}$ (the key new step)

**Slide (corrected)**
$$
\tilde{\mathcal H}_{qd} = \tilde U\,\tilde\Sigma\,\tilde V^\top,\qquad \tilde U: q\times q,\quad \tilde\Sigma: q\times d,\quad \tilde V: d\times d
$$
- $\tilde U$ and $\tilde V$ are square and **orthogonal**: $\tilde U^\top\tilde U = I$, $\tilde V^\top\tilde V = I$. For a real orthogonal matrix, $M^{-1} = M^\top$.
- $\tilde\Sigma$ is a $q\times d$ rectangular diagonal matrix. Its non-negative diagonal entries $\sigma_1\ge\sigma_2\ge\dots\ge\sigma_q\ge0$ are the **singular values** of $\tilde{\mathcal H}_{qd}$.
- In MATLAB: `[U, S, V] = svd(M);`

---

## Slide 44 — SVD of the Hankel matrix: singular values

**Slide (corrected)**
$$
\tilde\Sigma = \begin{bmatrix}
\sigma_1 & & & 0 & \cdots & 0\\
& \ddots & & \vdots & & \vdots\\
& & \sigma_q & 0 & \cdots & 0
\end{bmatrix}\quad(q < d)
$$
- The singular values are real, non-negative, and sorted in decreasing order.
- **Interpretation**: the SVD is a form of "diagonalisation" for rectangular matrices.
- **Connection with eigenvalues**: for a generic matrix $M$, the singular values are the square roots of the eigenvalues of $MM^\top$: $\sigma_i(M) = \sqrt{\lambda_i(MM^\top)}$.

**Explanation**
Why the SVD is the right tool: $\operatorname{rank}(M)$ = number of nonzero singular values. More importantly, by the **Eckart–Young theorem**, the best rank-$n$ approximation of $M$ (in the 2-norm and Frobenius norm) is the one you get by keeping only the $n$ largest singular values. That is exactly what Steps 3–4 do.

---

## Slide 45 — Step 3: split the singular values into "system" and "noise"

**Slide (corrected)**
Plot $\sigma_i$ against $i$:
- **Ideal case**: a clear "jump" after $\sigma_n$. The first $n$ values are large (system), the rest are small and roughly flat (noise). Choose $n$ at the jump.
- **Real case**: the separation is often not clear. Choosing $n$ is a trade-off, done with criteria, trial and error, or **cross-validation** on separate data.

Example: $N = 1000$, $q = 400$, a clear jump at $n = 8$.

**Explanation**
With noise-free data you would have exactly $n$ nonzero singular values and $q - n$ zeros. Noise lifts all of them a bit, but if the signal-to-noise ratio is good, the "system" ones stay well above the "noise floor". Too small an $n$ → under-fitting (missing dynamics). Too large an $n$ → over-fitting (modelling noise, spurious poles).

---

## Slide 46 — Step 4: build the "clean" Hankel matrix $\hat{\mathcal H}_{qd}$

**Slide (corrected)**
Keep the first $n$ columns of $\tilde U$, the top-left $n\times n$ block of $\tilde\Sigma$, and the first $n$ columns of $\tilde V$:
$$
\hat U = \tilde U(:,1\!:\!n)\ (q\times n),\quad \hat S = \operatorname{diag}(\sigma_1,\dots,\sigma_n)\ (n\times n),\quad \hat V = \tilde V(:,1\!:\!n)\ (d\times n)
$$
$$
\hat{\mathcal H}_{qd} = \hat U\,\hat S\,\hat V^\top \qquad\text{("clean" Hankel matrix)}
$$
Decomposition: $\tilde{\mathcal H}_{qd} = \hat{\mathcal H}_{qd} + \mathcal H_{\text{res},qd}$ (noisy data = clean part + noise-related residual, all $q\times d$).
**Rank reduction**: $\operatorname{rank}(\tilde{\mathcal H}_{qd}) = q$ (generically), while $\operatorname{rank}(\hat{\mathcal H}_{qd}) = n \ll q$.

**⚠️ Errata**
- In the picture, $\hat V^\top$ is drawn as the first $n$ **rows** of $\tilde V$. It should be the first $n$ rows of $\tilde V^\top$, i.e. the first $n$ **columns** of $\tilde V$.

**Explanation**
Note: $\hat{\mathcal H}_{qd}$ is no longer *exactly* a Hankel matrix (its anti-diagonals aren't constant any more). That doesn't matter: we only use its factorisation.

---

## Slide 47 — Step 5: factorise $\hat{\mathcal H}_{qd} = \hat{\mathcal O}\hat{\mathcal R}$

**Slide (corrected)**
$$
\hat{\mathcal H}_{qd} = \hat U\hat S\hat V^\top = \underbrace{\hat U\hat S^{1/2}}_{\hat{\mathcal O}\ (q\times n)}\;\underbrace{\hat S^{1/2}\hat V^\top}_{\hat{\mathcal R}\ (n\times d)},\qquad \hat S^{1/2} = \operatorname{diag}(\sqrt{\sigma_1},\dots,\sqrt{\sigma_n})
$$
$\hat{\mathcal O}$ can be taken as the **extended observability matrix** and $\hat{\mathcal R}$ as the **extended controllability matrix**.

**Explanation**
Splitting $\hat S$ evenly between the two factors is a common, "balanced" choice. Any split $\hat U\hat S^{\alpha}\cdot\hat S^{1-\alpha}\hat V^\top$ would work, giving a different (equivalent) state basis.

---

## Slide 48 — Step 5: extract $\hat H$, $\hat G$, $\hat F$ from $\hat{\mathcal O}$ and $\hat{\mathcal R}$

**Slide (corrected)**
$$
\hat{\mathcal O} = \begin{bmatrix}\hat H\\ \hat H\hat F\\ \vdots\\ \hat H\hat F^{q-1}\end{bmatrix}\in\mathbb R^{q\times n},\qquad
\hat{\mathcal R} = \begin{bmatrix}\hat G & \hat F\hat G & \cdots & \hat F^{d-1}\hat G\end{bmatrix}\in\mathbb R^{n\times d}
$$
- $\hat H = \hat{\mathcal O}(1,:)$ (first row); $\hat G = \hat{\mathcal R}(:,1)$ (first column).
- $\hat{\mathcal O}_1 = \hat{\mathcal O}(1\!:\!q-1,\ :)$, $\hat{\mathcal O}_2 = \hat{\mathcal O}(2\!:\!q,\ :)$, both $(q-1)\times n$.
- **Shift invariance**: $\hat{\mathcal O}_1\hat F = \hat{\mathcal O}_2$. But $\hat{\mathcal O}_1$ is now **rectangular** ($(q-1)\times n$ with $q-1 > n$), so it has no ordinary inverse. → We need to solve an *overdetermined* linear system (slides 49–51).

---

## Slide 49 — Remark: solutions of $Ax = b$ (cases 1 and 2)

**Slide (corrected)**
$A\in\mathbb R^{h\times n}$, $x\in\mathbb R^n$, $b\in\mathbb R^h$.
1. **Underdetermined** ($h < n$): more unknowns than equations. If $A$ has full row rank, there are **infinitely many** solutions (for every $b$).
2. **Square** ($h = n$): if $\det A \ne 0$, there is a **unique** solution $x = A^{-1}b$.

---

## Slide 50 — Case 3: overdetermined system → least squares

**Slide (corrected)**
3. **Overdetermined** ($h > n$, typically $h\gg n$): more equations than unknowns, and in general **no exact solution**.

Approximate solution by **least squares**: $\min_x \|Ax - b\|_2^2$. Setting the gradient to zero gives the **normal equations**
$$
A^\top A\,x = A^\top b\quad\Longrightarrow\quad \hat x = (A^\top A)^{-1}A^\top b
$$
(valid when $A$ has full column rank, so that $A^\top A$ is invertible).

**Explanation**
Derivation: $J(x) = (Ax - b)^\top(Ax - b)$, $\nabla J = 2A^\top(Ax - b) = 0$. The matrix $A^+ = (A^\top A)^{-1}A^\top$ is the (Moore–Penrose) **pseudo-inverse** of $A$. This is the same least-squares formula as in MIDA 1 (ARX identification) and chapter 2.

---

## Slide 51 — Apply the "trick" to $\hat{\mathcal O}_1 F = \hat{\mathcal O}_2$

**Slide (corrected)**
Multiply on the left by $\hat{\mathcal O}_1^\top$ (this makes the matrix in front of $F$ square, $n\times n$):
$$
\hat{\mathcal O}_1^\top\hat{\mathcal O}_1\,F = \hat{\mathcal O}_1^\top\hat{\mathcal O}_2
\quad\Longrightarrow\quad
\boxed{\hat F = \big(\hat{\mathcal O}_1^\top\hat{\mathcal O}_1\big)^{-1}\hat{\mathcal O}_1^\top\,\hat{\mathcal O}_2}
$$

**Explanation**
This is the least-squares solution of $\hat{\mathcal O}_1 F \approx \hat{\mathcal O}_2$, column by column: we pick the $F$ that minimises $\|\hat{\mathcal O}_1F - \hat{\mathcal O}_2\|_F^2$. In MATLAB, `F = O1 \ O2` or `F = pinv(O1)*O2`. When $q - 1 = n$ it reduces to $\hat F = \hat{\mathcal O}_1^{-1}\hat{\mathcal O}_2$ (slide 38).

---

## Slide 52 — Result: a black-box state-space model estimated from a noisy I.R.

**Slide (corrected)**
$$
\begin{cases}x(t+1) = \hat F x(t) + \hat G u(t)\\ y(t) = \hat H x(t)\end{cases}
\quad\Longrightarrow\quad
\hat W(z) = \hat H(zI - \hat F)^{-1}\hat G
$$
- This is the **basic 4SID algorithm**, which requires an impulse-response experiment.
- 4SID can be extended to **any type of experiment** (inputs: step, white noise, PRBS, ...).

**⚠️ Errata**
- Title: "BB-SFS model" should be **BB-SS model** (black-box **state-space** model).

### Summary: the full 4SID algorithm (noisy case) — exam-ready
1. Collect the noisy I.R. $\tilde y(1), \dots, \tilde y(N)$.
2. Build $\tilde{\mathcal H}_{qd}$ ($q$ rows, $d = N - q + 1$ columns, $q\le d$).
3. SVD: $\tilde{\mathcal H}_{qd} = \tilde U\tilde\Sigma\tilde V^\top$.
4. Look at the singular values and choose $n$ (where they "jump").
5. Truncate: $\hat{\mathcal H}_{qd} = \hat U\hat S\hat V^\top$ (rank $n$).
6. $\hat{\mathcal O} = \hat U\hat S^{1/2}$, $\hat{\mathcal R} = \hat S^{1/2}\hat V^\top$.
7. $\hat H = \hat{\mathcal O}(1,:)$, $\hat G = \hat{\mathcal R}(:,1)$, $\hat F = \hat{\mathcal O}_1^+\hat{\mathcal O}_2$.

---

## Slide 53 — Remark: optimality of 4SID

**Slide (corrected)**
4SID is **optimal** because it computes the **best possible rank reduction** of $\tilde{\mathcal H}_{qd}$: $\tilde{\mathcal H}_{qd} = \hat{\mathcal H}_{qd} + \tilde{\mathcal H}_{\text{res},qd}$, and the residual is thrown away.

In general a rank reduction can be done in many ways. Example:
$$
\underbrace{\begin{bmatrix}2&5&3&6&5\\5&3&6&5&7\\3&6&5&7&1\end{bmatrix}}_{\text{rank } 3}
= \underbrace{\begin{bmatrix}1&0&0&0&0\\0&1&0&0&0\\0&0&0&0&0\end{bmatrix}}_{\text{rank } 2}
+ \underbrace{\begin{bmatrix}1&5&3&6&5\\5&2&6&5&7\\3&6&5&7&1\end{bmatrix}}_{\text{residual}}
$$
This *is* a rank-2 reduction, but **not an optimal one**: the residual is huge.

---

## Slide 54 — Goal: rank reduction with the smallest residual

**Slide (corrected)**
Discard the **minimum amount of information**. 4SID minimises the **Frobenius norm** of the residual:
$$
\|\tilde{\mathcal H}_{\text{res},qd}\|_F = \sqrt{\sum_{i,j}\big(\tilde{\mathcal H}_{\text{res},qd}^{ij}\big)^2},\qquad \text{e.g. } \left\|\begin{bmatrix}1&2&3\\4&5&6\end{bmatrix}\right\|_F = \sqrt{1^2 + 2^2 + \dots + 6^2} = \sqrt{91}
$$
Optimality is achieved by "cutting off" the noise: keep the first $n$ singular values and discard the rest.

**Explanation**
**Eckart–Young–Mirsky theorem**: among all matrices of rank $\le n$, the truncated SVD $\hat U\hat S\hat V^\top$ is the closest to $\tilde{\mathcal H}$ in Frobenius norm, and the minimum residual is $\|\tilde{\mathcal H}_{\text{res}}\|_F = \sqrt{\sigma_{n+1}^2 + \dots + \sigma_q^2}$. So the discarded "energy" is exactly the sum of the squared discarded singular values.

---

## Slide 55 — SVD as a turning point in machine learning

**Slide (corrected)**
The SVD makes algorithms optimal and efficient, through:
- **separation** of the important/meaningful information from noise;
- **compression** of information;
- **complexity (order) reduction**; ...

**Explanation**
The same idea appears in PCA (principal component analysis), low-rank matrix completion, latent semantic analysis, and model-order reduction. Keeping the dominant singular directions is a recurring ML principle.

---

## Slide 56 — Numerical example: the system

**Slide (corrected)**
$$
F = \begin{bmatrix}\tfrac12 & 0\\ 1 & \tfrac14\end{bmatrix},\quad G = \begin{bmatrix}1\\0\end{bmatrix},\quad H = \begin{bmatrix}0 & 1\end{bmatrix},\quad D = 0\ \text{(strictly proper)}
$$
$n = 2$, SISO. $\operatorname{eig}(F) = \{\tfrac12, \tfrac14\}$ (triangular), so the system is **asymptotically stable**. In time-domain equations:
$$
\begin{cases}x_1(t+1) = \tfrac12 x_1(t) + u(t)\\ x_2(t+1) = x_1(t) + \tfrac14 x_2(t)\\ y(t) = x_2(t)\end{cases}
$$

---

## Slide 57 — Block scheme; observability and controllability

**Slide (corrected)**
Block scheme: $u \to [x_1$ loop with gain $\tfrac12] \to x_1 \to [x_2$ loop with gain $\tfrac14] \to x_2 \to y$ (a cascade of two first-order systems).

By visual inspection both look fine. Formal check:
$$
\mathcal O = \begin{bmatrix}H\\HF\end{bmatrix} = \begin{bmatrix}0&1\\1&\tfrac14\end{bmatrix}\ (\text{rank } 2 \Rightarrow \text{fully observable}),\qquad
\mathcal R = [G\ \ FG] = \begin{bmatrix}1&\tfrac12\\0&1\end{bmatrix}\ (\text{rank } 2 \Rightarrow \text{fully controllable})
$$
Extended matrices with 3 blocks:
$$
\mathcal O_3 = \begin{bmatrix}H\\HF\\HF^2\end{bmatrix} = \begin{bmatrix}0&1\\1&\tfrac14\\ \tfrac34 & \tfrac1{16}\end{bmatrix},\qquad
\mathcal R_3 = [G\ \ FG\ \ F^2G] = \begin{bmatrix}1&\tfrac12&\tfrac14\\0&1&\tfrac34\end{bmatrix}
$$

**⚠️ Errata**
- **Numerical error**: the original has the last row of $\mathcal O_3$ as $[\tfrac34,\ \tfrac16]$. The correct value: $HF^2 = (HF)F = [1,\ \tfrac14]\begin{bmatrix}\tfrac12&0\\1&\tfrac14\end{bmatrix} = [\tfrac12 + \tfrac14,\ \tfrac1{16}] = [\tfrac34,\ \tfrac1{16}]$.
- The label "extended ($n = 3$)" is misleading: the order is still $n = 2$. What's 3 is the **number of block rows/columns**.
- Typos: "Controllabilità" → "Controllability"; footer "Savarese" → "Savaresi".

**Check**: $\mathcal O_3\mathcal R_3 = \begin{bmatrix}0&1&\tfrac34\\1&\tfrac34&\tfrac7{16}\\\tfrac34&\tfrac7{16}&\tfrac{15}{64}\end{bmatrix} = \mathcal H_3$ ✓ (compare slide 60). With the wrong $\tfrac16$ the product wouldn't match.

---

## Slide 58 — Transfer function from $u$ to $y$

**Slide (corrected)**
Direct computation:
- $x_1(t+1) = \tfrac12 x_1(t) + u(t) \Rightarrow (z - \tfrac12)x_1(t) = u(t) \Rightarrow x_1(t) = \dfrac{1}{z-\tfrac12}u(t)$
- $(z - \tfrac14)x_2(t) = x_1(t) \Rightarrow x_2(t) = \dfrac{1}{(z-\tfrac12)(z-\tfrac14)}u(t)$
- $y = x_2 \Rightarrow$
$$
W(z) = \frac{1}{(z-\tfrac12)(z-\tfrac14)} = \frac{1}{z^2 - \tfrac34 z + \tfrac18}
$$
Two poles $z = \tfrac12, \tfrac14$, the same as $\operatorname{eig}(F)$: no cancellations, because the system is observable and controllable (minimal). Compact form: $W(z) = H(zI-F)^{-1}G$.

**⚠️ Errata**
- The original writes "$x_1(z) = \dots$" in the box, mixing up a signal $x_1(t)$ with its transform. With the operator notation it is $x_1(t) = \frac{1}{z - 1/2}u(t)$.

---

## Slide 59 — Impulse response up to $\omega(5)$

**Slide (corrected)**
$$
W(z) = \frac{z^{-2}}{1 - \tfrac34 z^{-1} + \tfrac18 z^{-2}} = z^{-2} + \tfrac34 z^{-3} + \tfrac7{16}z^{-4} + \tfrac{15}{64}z^{-5} + \dots
$$
$$
\omega(0) = 0,\ \omega(1) = 0,\ \omega(2) = 1,\ \omega(3) = \tfrac34,\ \omega(4) = \tfrac7{16},\ \omega(5) = \tfrac{15}{64}
$$
Strictly proper with relative degree 2: a **two-step delay**, so the first nonzero sample is at $t = 2$.

**Explanation — quick ways to compute this**
- Recursion from the difference equation $y(t) = \tfrac34 y(t-1) - \tfrac18 y(t-2) + u(t-2)$ with an impulse input: $\omega(2) = 1$, $\omega(3) = \tfrac34$, $\omega(4) = \tfrac34\cdot\tfrac34 - \tfrac18 = \tfrac7{16}$, $\omega(5) = \tfrac34\cdot\tfrac7{16} - \tfrac18\cdot\tfrac34 = \tfrac{21}{64} - \tfrac6{64} = \tfrac{15}{64}$ ✓
- Or via Markov parameters $\omega(t) = HF^{t-1}G$: $HG = 0$, $HFG = 1$, $HF^2G = \tfrac34$ ✓

---

## Slide 60 — Hankel matrices of increasing size → system order

**Slide (corrected)**
$$
\mathcal H_1 = [0]\ (\text{rank } 0),\quad
\mathcal H_2 = \begin{bmatrix}0&1\\1&\tfrac34\end{bmatrix}\ (\det = -1,\ \text{rank } 2),\quad
\mathcal H_3 = \begin{bmatrix}0&1&\tfrac34\\1&\tfrac34&\tfrac7{16}\\\tfrac34&\tfrac7{16}&\tfrac{15}{64}\end{bmatrix}\ (\text{rank } 2 < 3)
$$
The rank reaches 2 and **stays at 2** when the size grows: **$n = 2$**. Factorisation: $\mathcal H_3 = \mathcal O_3\mathcal R_3$ (with the corrected $\mathcal O_3$ of slide 57).

**⚠️ Errata**
- The slide calls $\mathcal H_3$ the "first rank deficiency". In fact $\mathcal H_1 = [0]$ is already rank-deficient (rank 0 < 1), because $\omega(1) = 0$ (two-step delay). If you applied the stopping rule of slide 35 literally ("stop at the first $\mathcal H_{n+1}$ that is not full rank"), you would stop at $n = 0$, which is wrong. **The correct rule**: the order is the value at which $\operatorname{rank}(\mathcal H_k)$ **stops growing** with $k$ (here $\operatorname{rank}\mathcal H_2 = \operatorname{rank}\mathcal H_3 = 2$). The naive rule works only when $\omega(1)\neq 0$.
- Third row of $\mathcal H_3$: it satisfies $r_3 = \tfrac34 r_2 - \tfrac18 r_1$ (the same recursion as the I.R.). That linear dependence is why the rank is 2.

**Explanation — finish the example (exam style)**
Noise-free Ho–Kalman with the factors from slide 57:
- $\hat H$ = first row of $\mathcal O_3$ = $[0\ \ 1]$ ✓; $\hat G$ = first column of $\mathcal R_3$ = $[1\ \ 0]^\top$ ✓.
- $\mathcal O_1 = \begin{bmatrix}0&1\\1&\tfrac14\end{bmatrix}$, $\mathcal O_2 = \begin{bmatrix}1&\tfrac14\\\tfrac34&\tfrac1{16}\end{bmatrix}$.
 $\mathcal O_1^{-1} = \begin{bmatrix}-\tfrac14&1\\1&0\end{bmatrix}$, so $\hat F = \mathcal O_1^{-1}\mathcal O_2 = \begin{bmatrix}-\tfrac14+\tfrac34 & -\tfrac1{16}+\tfrac1{16}\\ 1 & \tfrac14\end{bmatrix} = \begin{bmatrix}\tfrac12 & 0\\1&\tfrac14\end{bmatrix}$ ✓

Here we recover exactly the original matrices because we used the "true" factorisation. With an SVD-based factorisation we would get an equivalent $(T\!FT^{-1}, TG, HT^{-1})$ with the same eigenvalues $\{\tfrac12, \tfrac14\}$ and the same $W(z)$.

---

# 📌 Chapter 1 — Key exam questions (theory)
1. Define the three representations (SS, TF, IR) and show how to go from each to the others. Derive $W(z) = H(zI-F)^{-1}G$ and $\omega(t) = HF^{t-1}G$.
2. Why is the SS representation not unique? Show the change of basis and that $W(z)$ is invariant.
3. Define observability and controllability. What is the relationship between the order of the TF and $n$? (Kalman decomposition.)
4. Define the Hankel matrix and prove $\mathcal H = \mathcal O\mathcal R$. Why is $\operatorname{rank}\mathcal H = n$?
5. Describe the 4SID algorithm in the noise-free case (Ho–Kalman), and explain why it fails with noise.
6. Describe the 4SID algorithm with noisy data: Hankel matrix $q\times d$, SVD, choice of $n$, truncation, $\hat{\mathcal O}, \hat{\mathcal R}$, estimate of $H, G, F$ with least squares. In what sense is it optimal?
