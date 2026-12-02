# Chapter 2 (2.2) — Black-box system identification: parametric methods (TF domain, time domain)

> Original slides: [`slides/original/02-chapter2.pdf`](../slides/original/02-chapter2.pdf) (115 slides)
>
> Format per slide: **Slide (corrected)** · **⚠️ Errata** (only where the original has mistakes) · **Explanation**.
>
> Notation: $e(t)\sim WN(0,\lambda^2)$ is white noise with mean 0 and variance $\lambda^2$. $z^{-1}$ is the backward shift operator. $\gamma_y(\tau)$ is the covariance function and $\Gamma_y(\omega)$ the spectrum.
>
> ⚠️ **General remark on the original slides**: the page numbers in the slide footers are wrong (many slides show "5", "6", ...). This file uses the PDF page number.

---

## Slide 1 — Chapter title

**Slide (corrected)**
*Chapter 2 — Black-box system identification: **parametric methods**, in the transfer-function (TF) domain and in the time domain.*
Pipeline: I/O data $u(t), y(t)$ → model with parameters $\theta$ → TF $W(z) = B(z)/A(z)$ → time-domain form, e.g.
$$y(t) = -\theta_1 y(t-1) - \theta_2 y(t-2) + \theta_3 u(t-1) + \theta_4 u(t-2)$$
→ estimate $\hat\theta = \arg\min_\theta \sum_t \big(y(t) - \hat y(t\mid t-1,\theta)\big)^2$.

**Explanation**
"Parametric" (unlike chapter 1): first we **choose a model family** (AR, ARMA, ARX, ARMAX...) with a finite vector of parameters $\theta$. Then we pick the $\theta$ that makes the model's **one-step-ahead prediction** as close as possible to the data. This is the **Prediction Error Minimisation (PEM)** approach. The $\hat y$ in the cost is the *predictor* of $y(t)$ built from the model, not the model output by simulation.

---

## Slide 2 — What we will estimate: I/O systems and time series

**Slide (corrected)**
1. **I/O systems**: $u(t)\to G\to y(t)$. Classical problem; the goal is usually **control design**.
2. **Time series**: $G\to y(t)$ (an input-less system). The goal is **prediction**.

Content of the chapter: **prediction theory** for discrete-time, dynamic, linear systems.

---

## Slide 3 — Time series: definition and examples

**Slide (corrected)**
A time-series dataset is $\{y(1), y(2), \dots, y(N)\}$, sampled with sampling time $\Delta T$.
Examples: PM$_{10}$ concentration in Milan ($\Delta T$ = 1 day); the NYSE price of a listed company ($\Delta T$ = 1 day, 1 min, 1 s, 1 ms); hormone concentration in the blood; points scored by a basketball player over a season.

---

## Slide 4 — Time-series interpretation

**Slide (corrected)**
We observe **only** $y(t)$. It is the output of a system excited by a **large number of unmeasured inputs**, each of which is not measurable and/or has only a small influence on $y(t)$.

**Explanation**
This "many small unknown causes" picture is the intuition for modelling the inputs as one **random** signal (by the central limit theorem, often Gaussian).

---

## Slide 5 — How can we model a time series? (We need an input to produce an output!)

**Slide (corrected)**
Model: $e(t)\to\boxed{\text{mathematical model (digital filter)}}\to y(t)$, with a conventional input $e(t)\sim WN(0,\lambda^2)$.
Properties of this input: it is **fictitious** (a "remote" input), and it is **not measurable**.

---

## Slide 6 — The dataset as a realization of a stochastic process

**Slide (corrected)**
$\{y(1), \dots, y(N)\}$: $y(1)$ is the oldest sample, $y(N)$ the present (newest) one.
Mathematical interpretation: the data are **one finite realization of a stationary stochastic process (SSP)**.

---

## Slide 7 — Standard input for SSPs: white noise

**Slide (corrected)**
A common choice is white noise $e(t)\sim WN(0,\lambda^2)$. **Key property**: white noise is completely **unpredictable** from one step to the next. Its past tells you nothing about its future.

---

## Slide 8 — White noise in the probabilistic domain

**Slide (corrected)**
1. **Covariance function**: $E[e(t)] = 0\ \forall t$; $\gamma_e(0) = \lambda^2$; $\gamma_e(\tau) = 0\ \forall\tau\neq0$.
2. **Spectrum**: $\Gamma_e(\omega) = \lambda^2$ for all $\omega\in[-\pi,\pi]$ (flat: the energy is spread equally over all frequencies).
3. **Link between the two**: $\gamma_e(\tau) = \dfrac1{2\pi}\displaystyle\int_{-\pi}^{\pi}\Gamma_e(\omega)e^{j\omega\tau}d\omega$, which gives $\gamma_e(0) = \lambda^2$ and $\gamma_e(\tau) = 0$ for $\tau \ne 0$.

**⚠️ Errata**
- The slide says "zero autocorrelation for $t\neq0$". It should be for **$\tau\neq0$** (the lag, not the time).
- The slide calls $\gamma$ the "autocorrelation". Since the mean is zero, covariance and correlation coincide here. In general $\gamma_y(\tau) = E[(y(t)-m)(y(t-\tau)-m)]$ is the **covariance** function.

---

## Slide 9 — Exercise: match each signal with its spectrum

**Slide (corrected)**
Signals: **A** = slowly varying random signal (low-frequency); **B** = (almost) a sinusoid; **C** = fast, white-like noise.
Spectra: **1** = increasing with $\omega$ (high-pass); **2** = sharp peak (resonance); **3** = large at low frequencies, decreasing (low-pass).

**Solution**: A → 3 (low-pass), B → 2 (peak at the sinusoid's frequency), C → 1 (energy mostly at high frequencies).

**⚠️ Errata**
- Strictly, the spectrum of *ideal* white noise is flat. Signal C, which looks very "fast", matches spectrum 1 (more energy at high frequency). Also, the y-axis label $|Y(j\omega)|$ is continuous-time notation. For a DT stochastic process the right object is the spectrum $\Gamma_y(\omega)$, plotted for $\omega\in[0,\pi]$.

---

## Slide 10 — A time series as the output of an LTI system driven by white noise

**Slide (corrected)**
$e(t)\sim WN(0,\lambda^2)$ (remote, not measurable) → **LTI system (model)** → $y(t)$ (measurable). A very general class of such models: **ARMA models**.

---

## Slide 11 — Definition: ARMA$(n,m)$

**Slide (corrected)**
$$
y(t) = \underbrace{a_1y(t-1) + \dots + a_ny(t-n)}_{\text{AR part (past outputs)}} + \underbrace{c_0e(t) + c_1e(t-1) + \dots + c_me(t-m)}_{\text{MA part (current and past noise)}}
$$
Parameters: $a_1,\dots,a_n$, $c_0,\dots,c_m$. $n$ = order of the AR part, $m$ = order of the MA part.

**Explanation**
Usually we normalise $c_0 = 1$ and put the scale in the noise variance $\lambda^2$. Otherwise $(c_0, \lambda^2)$ are not identifiable separately: $c_0e(t)$ with variance $c_0^2\lambda^2$ is the same process. This normalisation is needed for the canonical representation (slide 30).

---

## Slide 12 — Special cases: MA$(m)$ and AR$(n)$

**Slide (corrected)**
- **MA$(m)$** = ARMA$(0, m)$: $y(t) = c_0e(t) + c_1e(t-1) + \dots + c_me(t-m)$.
- **AR$(n)$** = ARMA$(n, 0)$: $y(t) = a_1y(t-1) + \dots + a_ny(t-n) + c_0e(t)$.

**⚠️ Errata**
- The slide shows the "crossing out" the wrong way round. **MA$(m)$** is obtained by setting the **AR order** $n = 0$ (cross out $n$). **AR$(n)$** is obtained by setting the **MA order** $m = 0$ (cross out $m$), keeping $c_0e(t)$.

---

## Slide 13 — Nonlinear extension: N-ARMA

**Slide (corrected)**
$$
y(t) = f\big(y(t-1),\dots,y(t-n),\ e(t), e(t-1),\dots,e(t-m);\ \theta\big),\qquad e\sim WN(0,\lambda^2)
$$
$f(\cdot;\theta)$ is a **static (memoryless), nonlinear** function with parameters $\theta$: polynomials, splines, wavelets, neural networks...

**Explanation**
All the dynamics come from feeding in delayed signals. The function itself has no memory. This "dynamics through regressors + static nonlinear map" pattern is exactly how neural networks are used for system identification (chapter 2.5).

---

## Slide 14 — Transfer-function representation of ARMA$(n,m)$

**Slide (corrected)**
$$
\big(1 - a_1z^{-1} - \dots - a_nz^{-n}\big)y(t) = \big(c_0 + c_1z^{-1} + \dots + c_mz^{-m}\big)e(t)
\;\Rightarrow\;
y(t) = \frac{C(z)}{A(z)}e(t)
$$
$C(z) = c_0 + c_1z^{-1} + \dots + c_mz^{-m}$ (its roots are the **zeros**); $A(z) = 1 - a_1z^{-1} - \dots - a_nz^{-n}$ (its roots are the **poles**).
With positive powers (multiply by $z^n$, assuming $n\ge m$):
$$
y(t) = \frac{c_0z^n + c_1z^{n-1} + \dots + c_mz^{n-m}}{z^n - a_1z^{n-1} - \dots - a_n}\,e(t)
$$

**⚠️ Errata**
- The slide says "assuming $n > m$". It works for $n\ge m$. If $m > n$, multiply by $z^m$ instead, which adds $m-n$ poles at $z = 0$.

---

## Slide 15 — When is an ARMA process stationary?

**Slide (corrected)**
Reminder: $\{y(t)\}$ is **wide-sense stationary** if (i) $m_y(t) = m_y$ for all $t$ (constant mean), and (ii) $\gamma_y(t_1,t_2) = \gamma_y(\tau)$ depends only on the lag $\tau = t_1 - t_2$.
Checking this directly is complicated. We use a simple theoretical result instead (next slide).

---

## Slide 16 — Stationarity via the system representation

**Slide (corrected)**
If $y(t) = W(z)v(t)$, then $y(t)$ is an SSP (at steady state) if **$v(t)$ is an SSP and $W(z)$ is asymptotically stable**.

**Explanation**
This is a *sufficient* condition. "At steady state" means after the effect of the initial conditions has died out, which happens because $W$ is stable.

---

## Slide 17 — Stationarity of an ARMA process

**Slide (corrected)**
$e(t)\sim WN(0,\lambda^2)\to\dfrac{C(z)}{A(z)}\to y(t)$. White noise is an SSP by definition. So: **if all the poles (roots of $A(z)$, in positive powers) are strictly inside the unit circle, $y(t)$ is an SSP.**

**⚠️ Errata**
- The slide writes $WN(0,\sigma^2)$. Elsewhere the chapter uses $\lambda^2$. Same thing, but keep the notation consistent.

---

## Slide 18 — Example: MA(1)

**Slide (corrected)**
$y(t) = e(t) + \tfrac12e(t-1)$, $e\sim WN(0,1)$.
$y(t) = (1 + \tfrac12z^{-1})e(t) = \dfrac{z + \tfrac12}{z}e(t)$: one zero at $z = -\tfrac12$, one pole at $z = 0$.
The pole is inside the unit circle, so $y(t)$ is stationary.

**⚠️ Errata**
- Title "ARMA(∅,1)": the empty-set symbol is used to mean **0**. It should be ARMA(0,1) → MA(1).
- "$A(z)$: 1 (no poles) → pole at $z = 0$" is contradictory. In negative powers $A(z) = 1$ has no roots, but in positive powers the TF $\frac{z+1/2}{z}$ has **one pole at $z = 0$**. The positive-power form is what counts for the pole-zero plot.

**Explanation — useful exam facts for MA(1)** $y(t) = e(t) + c\,e(t-1)$:
$\gamma_y(0) = (1 + c^2)\lambda^2$, $\gamma_y(\pm1) = c\lambda^2$, $\gamma_y(\tau) = 0$ for $|\tau|\ge2$. Here: $\gamma(0) = 1.25$, $\gamma(1) = 0.5$.

---

## Slide 19 — Example: AR(1)

**Slide (corrected)**
$y(t) = \tfrac12y(t-1) + e(t)$, $e\sim WN(0,1)$.
$y(t)(1 - \tfrac12z^{-1}) = e(t) \Rightarrow y(t) = \dfrac{1}{1-\tfrac12z^{-1}}e(t) = \dfrac{z}{z - \tfrac12}e(t)$: zero at $z = 0$, pole at $z = \tfrac12$. Since $|\tfrac12| < 1$, the process is stationary.

**⚠️ Errata**
- "ARMA(1,∅)" should be ARMA(1,0).

**Explanation — useful exam facts for AR(1)** $y(t) = a\,y(t-1) + e(t)$, $|a| < 1$:
$\gamma_y(0) = \dfrac{\lambda^2}{1 - a^2}$, $\gamma_y(\tau) = a^{|\tau|}\gamma_y(0)$. Here: $\gamma(0) = \tfrac{1}{1 - 1/4} = \tfrac43$, $\gamma(1) = \tfrac23$, ...
Derivation: square both sides and take expectations. Since $e(t)$ is uncorrelated with $y(t-1)$: $\gamma(0) = a^2\gamma(0) + \lambda^2$.

---

## Slide 20 — Transfer functions of MA and AR models

**Slide (corrected)**
| | MA$(m)$ | AR$(n)$ |
|---|---|---|
| TF (positive powers) | $\dfrac{c_0z^m + c_1z^{m-1} + \dots + c_m}{z^m}$ | $\dfrac{z^n}{z^n - a_1z^{n-1} - \dots - a_n}$ |
| Zeros | $m$ (roots of $C$) | $n$ trivial zeros at $z = 0$ |
| Poles | $m$ trivial poles at $z = 0$ | $n$ (roots of $A$), in general nonzero |
| Filter | **FIR** | **IIR** |
| Stationary? | **always** | **not guaranteed**: only if all roots of $A$ are inside the unit circle |

**⚠️ Errata**
- The AR$(n)$ equation on the slide is missing the coefficient $c_0$ that slide 12 had. Fine if $c_0 = 1$ (the usual normalisation), but be consistent.

---

## Slide 21 — Computing the spectrum $\Gamma_y(\omega)$ of an ARMA process

**Slide (corrected)**
Definition: $\Gamma_y(\omega) = \displaystyle\sum_{\tau=-\infty}^{+\infty}\gamma_y(\tau)e^{-j\omega\tau}$ (the transform of the covariance function, which is hard to compute directly).
**Shortcut**: if $y(t) = W(z)v(t)$ with $W$ asymptotically stable and $v$ an SSP with spectrum $\Gamma_v(\omega)$:
$$
\boxed{\Gamma_y(\omega) = \big|W(e^{j\omega})\big|^2\,\Gamma_v(\omega)}
$$
For ARMA: $v = e\sim WN(0,\lambda^2)$, so $\Gamma_v(\omega) = \lambda^2$ and $\Gamma_y(\omega) = \left|\dfrac{C(e^{j\omega})}{A(e^{j\omega})}\right|^2\lambda^2$.

**Explanation**
This is the **fundamental theorem of spectral analysis**. Because $\Gamma$ is real, even, and $2\pi$-periodic, you only need to plot it on $[0,\pi]$. Example for AR(1): $\Gamma_y(\omega) = \dfrac{\lambda^2}{|1 - ae^{-j\omega}|^2} = \dfrac{\lambda^2}{1 + a^2 - 2a\cos\omega}$. For $a > 0$ it is low-pass (maximum at $\omega = 0$).

---

## Slide 22 — Frequency response and related plots

**Slide (corrected)**
| | Continuous time | Discrete time |
|---|---|---|
| TF | $W(s)$ | $W(z)$ |
| Frequency response | $W(j\omega)$: $s = j\omega$, $\omega\in\mathbb R$ (the imaginary axis) | $W(e^{j\omega})$: $z = e^{j\omega}$, $\omega\in[0,2\pi)$ or $[-\pi,\pi)$ (the unit circle) |

- **Nyquist plot**: $\{W(e^{j\omega}) : \omega\in[0,2\pi)\}$ in the complex plane.
- **Bode plots**: magnitude $|W(e^{j\omega})|$ (in dB) and phase $\angle W(e^{j\omega})$ against $\omega$.

**⚠️ Errata**
- For a DT system, $\omega$ is a normalised frequency (rad/sample) limited to $[0,\pi]$ (the Nyquist frequency). A Bode plot with a log axis up to $10^2$ rad/sample, as drawn, makes no sense in discrete time: the axis must stop at $\pi$.

---

## Slide 23 — Summary: four equivalent descriptions of an ARMA process

**Slide (corrected)**
1. **Time domain** (difference equation): $y(t) = a_1y(t-1) + \dots + a_ny(t-n) + c_0e(t) + \dots + c_me(t-m)$, $e\sim WN(0,\lambda^2)$.
2. **Transfer function**: $y(t) = \frac{C(z)}{A(z)}e(t)$, $C(z) = c_0 + \dots + c_mz^{-m}$, $A(z) = 1 - a_1z^{-1} - \dots - a_nz^{-n}$.
3. **Probabilistic**: mean $m_y$ and covariance function $\gamma_y(\tau)$, $\tau\in\mathbb Z$.
4. **Frequency domain**: mean $m_y$ and spectrum $\Gamma_y(\omega)$, $\omega\in[-\pi,\pi]$.

**⚠️ Errata**
- "$\Gamma_y(\omega)$, $\omega\in\mathbb R$": for a DT process the spectrum is $2\pi$-periodic, so it is enough (and correct) to say $\omega\in[-\pi,\pi]$.

---

## Slide 24 — Diagram of the transformations between the four representations

**Slide (corrected)**
Time domain ⇄ TF (by $z$-operator algebra). Time domain → probabilistic (by computing $m_y$ and $\gamma_y(\tau)$, e.g. with the Yule–Walker equations). TF → frequency domain ($\Gamma_y = |W(e^{j\omega})|^2\lambda^2$). Probabilistic ⇄ frequency domain (Fourier transform pair: $\Gamma_y(\omega) = \sum_\tau\gamma_y(\tau)e^{-j\omega\tau}$).

**⚠️ Errata**
- Here the time-domain equation is written as $y(t) + a_1y(t-1) + \dots$ (the opposite sign convention from slides 11–23). Both conventions are used in the course. Always check which one a formula assumes. **From slide 37 on, the slides use $A(z) = 1 + a_1z^{-1} + \dots + a_nz^{-n}$.**
- "$\gamma_y(z),\ z\in\mathbb Z$": it should be $\gamma_y(\tau)$, $\tau\in\mathbb Z$ (the lag, not the operator $z$).

---

## Slide 25 — Prediction in time-series analysis

**Slide (corrected)**
Dataset $\{y(1),\dots,y(N)\}$; $N$ is the present. Prediction: $\hat y(N+k\mid N)$, where $N+k$ is the time being predicted, $N$ is the present time (the last available data point), and $k$ is the **prediction horizon**.

---

## Slide 26 — Many reasonable ways to predict; what "optimal" means

**Slide (corrected)**
Example 1 (simple average): $\hat y(N+1\mid N) = \frac{y(N) + y(N-1) + y(N-2)}{3}$.
Example 2 (weighted average): $\hat y(N+1\mid N) = \tfrac12y(N) + \tfrac13y(N-1) + \tfrac16y(N-2)$. ... and many more.
**"Optimal" prediction** does **not** mean perfect (exact). It means that **no better prediction is possible** in a given sense. Here that sense is the **minimum variance of the prediction error**, $E[(y(t+k) - \hat y(t+k\mid t))^2]$.

---

## Slide 27 — Optimal prediction of ARMA processes: two stages

**Slide (corrected)**
1. **Find the optimal model** for the dataset: $\{y(1),\dots,y(N)\}\to y(t) = \frac{C(z)}{A(z)}e(t)$. We use prediction theory: a model is optimal if it minimises the prediction error → **PEM (Prediction Error Minimisation) method**.
2. **Use the model to compute the prediction** $\hat y(N+k\mid N)$.

Two technical tools are needed to derive the optimal predictor: the **all-pass filter** and the **canonical representation** of an ARMA model.

**⚠️ Errata**
- The box writes "Optimal prediction $y(N+k\mid N)$" without the hat. It should be $\hat y(N+k\mid N)$. Also, the logical order in the course is: first derive the predictor for a *known* model (stage 2), then use it to define the PEM cost and identify the model (stage 1).

---

## Slide 28 — First-order all-pass filter

**Slide (corrected)**
$$
T(z) = \frac1a\cdot\frac{z + a}{z + \frac1a},\qquad a\in\mathbb R,\ a\neq0
$$
Defined by one real number $a$. The zero ($z = -a$) and the pole ($z = -1/a$) are in **reciprocal positions**. Example: $T(z) = \frac13\frac{z + 3}{z + \frac13}$.

**Explanation**
Reciprocal positions mean: if the zero is outside the unit circle ($|a| > 1$), the pole is inside, and vice versa. That is exactly what we need to **move a zero (or pole) from outside to inside the unit circle without changing the spectrum**.

---

## Slide 29 — Main property: $|T(e^{j\omega})| = 1$

**Slide (corrected)**
$$
|T(e^{j\omega})|^2 = T(e^{j\omega})T(e^{-j\omega}) = \frac1{a^2}\frac{(e^{j\omega} + a)(e^{-j\omega} + a)}{(e^{j\omega} + \frac1a)(e^{-j\omega} + \frac1a)}
= \frac1{a^2}\frac{1 + a^2 + 2a\cos\omega}{1 + \frac1{a^2} + \frac2a\cos\omega} = \frac{1 + a^2 + 2a\cos\omega}{a^2 + 1 + 2a\cos\omega} = 1
$$
for every $a\ne0$ and every $\omega$ (using $e^{j\omega} + e^{-j\omega} = 2\cos\omega$).

**⚠️ Errata**
- "$\forall a\in\mathbb R$" should be "$\forall a\in\mathbb R\setminus\{0\}$" (for $a = 0$ the filter isn't defined).
- On the slide, the term $T(e^{-j\omega})$ is typeset as "$T(e^{\bar{}j\omega})$" (garbled minus sign).

---

## Slide 30 — Input and output of an all-pass filter are spectrally equivalent

**Slide (corrected)**
$y(t) = T(z)v(t)$ ⇒ $\Gamma_y(\omega) = |T(e^{j\omega})|^2\Gamma_v(\omega) = \Gamma_v(\omega)$: $y$ and $v$ are **spectrally equivalent**.
This **does not mean** $y(t) = v(t)$: the magnitude is 1, but the **phase shift is not zero**.

**⚠️ Errata**
- The phase plot on the slide isn't consistent with a real filter. For a real-coefficient filter the phase is an **odd** function of $\omega$ ($\angle T(e^{-j\omega}) = -\angle T(e^{j\omega})$), so it must be 0 at $\omega = 0$ and antisymmetric. The slide shows a curve going from 0 at $-\pi$ to $-\pi$ at $+\pi$, which is not odd.

**Explanation**
In particular, if $v$ is white noise, $y = T(z)v$ is **also white noise with the same variance**. That's the key fact used to build the canonical representation.

---

## Slide 31 — Infinitely many equivalent representations of the same process

**Slide (corrected)**
The process $y(t) = \frac{C(z)}{A(z)}e(t)$ has infinitely many **spectrally equivalent** and **probabilistically equivalent** representations (same $\Gamma_y$, same $\gamma_y$).
From our point of view **spectral equivalence is enough**, since $e(t)$ is not a real, measurable signal.

**Explanation**
Ways to obtain an equivalent representation: (i) multiply numerator and denominator by the same factor; (ii) multiply by an all-pass filter; (iii) scale $C$ by $\alpha$ and the noise variance by $1/\alpha^2$; (iv) time-shift the noise, $e(t)\to e(t-k)$. A *wide-sense* stationary process is fully characterised by $m_y$ and $\gamma_y$ (equivalently $\Gamma_y$), so all these models describe the same process. The canonical representation picks **one** of them.

---

## Slide 32 — Definition: canonical representation

**Slide (corrected)**
$y(t) = \frac{C(z)}{A(z)}e(t)$ is the **canonical representation** if:
1. $C(z)$ and $A(z)$ have the **same degree** (relative degree 0);
2. $C(z)$ and $A(z)$ are **monic**;
3. $C(z)$ and $A(z)$ are **coprime** (no common factors);
4. all the roots of $A(z)$ and $C(z)$ are **strictly inside the unit circle**.

**The canonical representation is unique.**

**Explanation**
Why each condition:
- (1) and (2): fix the arbitrary delay and scaling. With $C, A$ written as $1 + c_1z^{-1} + \dots$ and $1 + a_1z^{-1} + \dots$, the leading coefficient of the noise filter is $1$, so $e(t)$ enters $y(t)$ with gain 1 and no delay.
- (3): fixes the cancellation ambiguity (minimal order).
- (4), poles: stationarity. (4), zeros: the inverse filter $\frac{A(z)}{C(z)}$ is stable, so $e(t)$ can be reconstructed from the past of $y$. This is essential for the predictor ($e(t)$ becomes the **innovation**).
(Some textbooks allow zeros *on* the unit circle. In this course they must be strictly inside.)

---

## Slide 33 — Example: ARMA(1,3) — is it canonical?

**Slide (corrected)**
$$
y(t) = \frac{1 + 3z^{-1}}{2 + z^{-1}}\,e(t-2),\quad e\sim WN(0,1)
\;\Longleftrightarrow\;
y(t) = -\tfrac12y(t-1) + \tfrac12e(t-2) + \tfrac32e(t-3)\quad\text{(ARMA(1,3))}
$$
Written as $y(t) = \frac{z^{-2} + 3z^{-3}}{2 + z^{-1}}e(t)$:
- ❌ $C$ and $A$ do not have the same degree (there's a 2-step delay);
- ❌ the denominator is not monic (leading coefficient 2);
- ✅ coprime;
- ❌ $C(z)$ has a root **outside** the unit circle, at $z = -3$.

---

## Slide 34 — Find the canonical representation

**Slide (corrected)**
Factor and multiply by the all-pass filter $T(z) = \dfrac{3\,(1 + \frac13z^{-1})}{1 + 3z^{-1}}$, which has $|T(e^{j\omega})| = 1$:
$$
\frac{z^{-2}(1 + 3z^{-1})}{2(1 + \frac12z^{-1})}\cdot T(z) = \frac{1 + \frac13z^{-1}}{1 + \frac12z^{-1}}\cdot\frac32z^{-2}
$$
Define the new driving noise $\eta(t) = \tfrac32z^{-2}e(t) = \tfrac32e(t-2)$:
$E[\eta(t)] = \tfrac32E[e(t-2)] = 0$; $\operatorname{Var}[\eta(t)] = \tfrac94E[e(t-2)^2] = \tfrac94$. So $\eta(t)\sim WN(0,\tfrac94)$.

**⚠️ Errata**
- On the slide, "$G(z) = (\dots)\cdot T(z)$" is written as an **equality with the original TF**. It isn't one: multiplying by $T(z)$ gives a **different** TF that is only **spectrally equivalent** to the original. Write "$\sim$" (spectral equivalence), not "$=$".

**Explanation — general recipe to get the canonical form**
1. Remove pure delays from the noise (shift the noise: $e(t-k)\to e(t)$; still white, same variance).
2. Make $A$ and $C$ monic, moving the leading coefficients into the noise variance.
3. Cancel common factors.
4. Every zero/pole $z = -a$ outside the unit circle: replace the factor $(1 + az^{-1})$ by $a(1 + \frac1az^{-1})$ (an all-pass operation). The factor $a$ goes into the noise variance (multiplied by $a^2$).

---

## Slide 35 — Example (continued): result

**Slide (corrected)**
$$
y(t) = \frac{1 + \frac13z^{-1}}{1 + \frac12z^{-1}}\eta(t),\quad \eta\sim WN(0,\tfrac94)
\quad\Longleftrightarrow\quad
y(t) = -\tfrac12y(t-1) + \eta(t) + \tfrac13\eta(t-1)\quad\textbf{ARMA(1,1)}
$$
All four conditions hold, so this is the **canonical representation**, which is also the minimal-order one.

**Explanation**
Check of the variance: originally $C$ had leading coefficient 1 (from $z^{-2}$) with $e\sim WN(0,1)$ and the denominator had leading coefficient 2, giving a factor $\tfrac12$. Flipping the zero at $-3$ to $-\tfrac13$ multiplies by 3. Total gain $\tfrac32$, so the variance is $\tfrac94$ ✓.

---

## Slide 36 — Remark: AR and MA representations

**Slide (corrected)**
Any ARMA (or AR) process with a stable $A(z)$ can be written as an equivalent **MA($\infty$)** process (any IIR filter = an FIR($\infty$) filter). Example, AR(1):
$$
y(t) = \frac1{1 - \frac12z^{-1}}e(t) = \sum_{k=0}^\infty\big(\tfrac12z^{-1}\big)^ke(t) = e(t) + \tfrac12e(t-1) + \tfrac14e(t-2) + \tfrac18e(t-3) + \dots
$$
which is the same as $y(t) = \tfrac12y(t-1) + e(t)$.

**Explanation**
Likewise, an ARMA process with an invertible $C(z)$ (zeros inside the unit circle) can be written as AR($\infty$). This is the basis of the "high-order ARX approximates anything" idea.

---

## Slide 37 — The prediction problem for an ARMA$(n,m)$ process

**Slide (corrected)**
Model: $y(t) = \dfrac{C(z)}{A(z)}e(t)$, $e\sim WN(0,\lambda^2)$, with
$$
C(z) = 1 + c_1z^{-1} + \dots + c_mz^{-m},\qquad A(z) = 1 + a_1z^{-1} + \dots + a_nz^{-n}.
$$
**Assumption**: the model is in **canonical representation**. Monic, same degree: guaranteed by construction (constant term 1 in negative powers). Coprime, roots inside the unit circle: depend on the coefficients and must be checked.
**Problem**: find the optimal $k$-step-ahead predictor $\hat y(t+k\mid t)$.

**⚠️ Errata**
- **Sign convention change**: here $A(z) = 1 + a_1z^{-1} + \dots$ (with "+"), whereas slides 11–23 used $1 - a_1z^{-1} - \dots$. Both are fine; just don't mix them up in an exercise.
- The assumption box numbers conditions as "① constant term 1, ② guaranteed by construction", which doesn't match the numbering of slide 32. Correct mapping: conditions 1 and 2 (same degree, monic) are guaranteed by writing $C, A$ with constant term 1; conditions 3 and 4 (coprime, stable roots) depend on the coefficients.

---

## Slide 38 — Notation: prediction error

**Slide (corrected)**
$$
\varepsilon(t+k) = y(t+k) - \hat y(t+k\mid t)
$$
(prediction error = true value at $t+k$ − prediction made at time $t$).
Since all signals are stationary, we can shift everything by $k$:
$$
y(t+k) = \hat y(t+k\mid t) + \varepsilon(t+k)\quad\Longleftrightarrow\quad y(t) = \hat y(t\mid t-k) + \varepsilon(t)
$$

**⚠️ Errata**
- The title says "one-step-ahead prediction error", but the formula is the general **$k$-step** error. A more precise notation is $\varepsilon_k(t+k)$, because the error depends on $k$.

---

## Slide 39 — Fundamental property of the optimal predictor

**Slide (corrected)**
$$
E\big[\hat y(t+k\mid t)\,\varepsilon(t+k)\big] = 0
$$
The optimal predictor is **uncorrelated with its own prediction error**. If they were correlated, $\varepsilon$ would still contain useful information that the predictor hasn't used.

**Explanation**
This is the **orthogonality principle** of minimum-variance estimation. More strongly: the optimal error is uncorrelated with **all** the data available at time $t$ (every $y(t-i)$, $i\ge0$). Geometrically, $\hat y$ is the orthogonal projection of $y(t+k)$ onto the space spanned by the past data.

---

## Slide 40 — The key step: $k$-step long division of $C(z)$ by $A(z)$

**Slide (corrected)**
Do $k$ steps of long division of $C(z)$ by $A(z)$ (in powers of $z^{-1}$). The result is $E(z)$ (quotient) and $R(z)$ (remainder):
$$
C(z) = A(z)E(z) + R(z)\quad\Longleftrightarrow\quad \frac{C(z)}{A(z)} = E(z) + \frac{R(z)}{A(z)}
$$
- $E(z) = e_0 + e_1z^{-1} + \dots + e_{k-1}z^{-(k-1)}$, with $e_0 = 1$: **$k$ terms**.
- $R(z) = z^{-k}\tilde R(z)$: the remainder starts at $z^{-k}$.

**Example**: $y(t) = \frac{1 + \frac12z^{-1}}{1 + \frac13z^{-1}}e(t)$, $e\sim WN(0,1)$, canonical ARMA(1,1), $k = 2$:
1. $1 + \tfrac12z^{-1}$ divided by $1 + \tfrac13z^{-1}$: quotient $1$, remainder $\tfrac16z^{-1}$.
2. $\tfrac16z^{-1}$: quotient $\tfrac16z^{-1}$, remainder $-\tfrac1{18}z^{-2}$.

So $E(z) = 1 + \tfrac16z^{-1}$, $R(z) = -\tfrac1{18}z^{-2}$, $\tilde R(z) = -\tfrac1{18}$.

**⚠️ Errata**
- "Relationship between $C(t), A(z), \dots$": typo, it should be $C(z)$.
- In the long-division drawing, the first remainder line should read $C - 1\cdot A = (1 + \tfrac12z^{-1}) - (1 + \tfrac13z^{-1}) = \tfrac16z^{-1}$. The slide writes "$-1 - \tfrac13z^{-1}$" (the subtracted term) without the result line clearly separated. The numbers are correct.

---

## Slide 41 — Decomposition: past vs. future innovations

**Slide (corrected)**
$$
y(t) = \underbrace{E(z)e(t)}_{e(t),\dots,e(t-k+1)} + \underbrace{\frac{\tilde R(z)}{A(z)}e(t-k)}_{e(t-k),\,e(t-k-1),\dots}
$$
Standing at time $t-k$ (the present), the first term is **totally unpredictable**: it depends only on future white-noise samples. The second term is **totally known**: it depends only on past noise.

**Explanation**
This is *the* idea of the whole derivation. White noise is unpredictable, so the best we can do for future noise samples is predict their mean, which is 0. What's left is the part driven by past noise, which is fully known.

---

## Slide 42 — Optimal predictor "from noise"

**Slide (corrected)**
$$
\hat y(t\mid t-k) = \frac{\tilde R(z)}{A(z)}e(t-k)
$$
**Optimality check**: $\varepsilon(t) = y(t) - \hat y(t\mid t-k) = E(z)e(t)$, which depends on $e(t),\dots,e(t-k+1)$. The predictor depends on $e(t-k), e(t-k-1),\dots$ These sets don't overlap, and $e$ is white, so $E[\varepsilon(t)\hat y(t\mid t-k)] = 0$ ⇒ optimal.
But it is **useless in practice**: it needs $e(t)$, which can't be measured.

**⚠️ Errata**
- The slide says $\varepsilon(t)$ "depends on $e(t),\dots,e(t+K-1)$". **Wrong**: $E(z)e(t) = e(t) + e_1e(t-1) + \dots + e_{k-1}e(t-k+1)$ depends on $e(t),\dots,e(t-k+1)$ (the past, not the future, relative to $t$).
- "$= \varnothing$": the empty-set symbol is used for **0**. Same throughout the chapter.

---

## Slide 43 — Optimal predictor "from data" (the final formula)

**Slide (corrected)**
From the canonical form, the inverse filter is stable: $e(t) = \dfrac{A(z)}{C(z)}y(t)$. Substitute it into the predictor from noise:
$$
\hat y(t\mid t-k) = \frac{\tilde R(z)}{A(z)}z^{-k}\frac{A(z)}{C(z)}y(t)
\;\Longrightarrow\;
\boxed{\hat y(t\mid t-k) = \frac{\tilde R(z)}{C(z)}\,y(t-k)}
\quad\Longleftrightarrow\quad
\hat y(t+k\mid t) = \frac{\tilde R(z)}{C(z)}\,y(t)
$$

**Explanation**
**This is the formula to know by heart.** Recipe for exercises:
1. Put the model in canonical form.
2. Do $k$ steps of long division of $C$ by $A$ → $E$, $\tilde R$.
3. $\hat y(t\mid t-k) = \frac{\tilde R(z)}{C(z)}y(t-k)$; convert to the time domain if needed.
4. Error variance: $\operatorname{Var}[\varepsilon] = (e_0^2 + e_1^2 + \dots + e_{k-1}^2)\lambda^2$.

---

## Slide 44 — Remarks: stationarity, the error, and the case $k = 1$

**Slide (corrected)**
- From noise: $\hat y = \frac{\tilde R}{A}e(t-k)$ (poles = roots of $A$). From data: $\hat y = \frac{\tilde R}{C}y(t-k)$ (poles = roots of $C$). **Thanks to condition 4** of the canonical representation, both are stable, so the predictor is stationary.
- $\varepsilon(t) = E(z)e(t)$: the prediction error is an **MA$(k-1)$** process.
- **Special case $k = 1$**: the division stops after one step, so $E(z) = 1$ and $R(z) = C(z) - A(z)$ (this already contains the factor $z^{-1}$):
$$
\boxed{\hat y(t\mid t-1) = \frac{C(z) - A(z)}{C(z)}\,y(t)}
$$
and $\varepsilon(t) = e(t)$, so $\operatorname{Var}[\varepsilon] = \lambda^2$.

**Explanation**
The one-step error *is* the white noise $e(t)$. That's why $e(t)$ is called the **innovation**: it is exactly the part of $y(t)$ that could not be predicted from the past.

---

## Slide 45 — Example: canonical representation of an ARMA(1,1)

**Slide (corrected)**
$y(t) = \dfrac{z + 3}{2z + 1}e(t-1)$, $e\sim WN(0,1)$. Compute $\hat y(t\mid t-1)$ and $\hat y(t\mid t-2)$ from data, with the error variances.
- SSP? **Yes**: the pole $z = -\tfrac12$ is inside the unit circle.
- Canonical? **No**: zero at $z = -3$ (outside), not monic, delay.

Write $y(t) = \dfrac{z + 3}{2(z + \frac12)}z^{-1}e(t)$ and multiply by the all-pass filter $\dfrac{3(z + \frac13)}{z + 3}$:
$$
y(t) = \frac{z + \frac13}{z + \frac12}\,\eta(t),\qquad \eta(t) = \tfrac32e(t-1)\sim WN\big(0, \tfrac94\big)\qquad\text{(canonical, ARMA(1,1))}
$$

**⚠️ Errata**
- The slide says "Define $e(t) = \tfrac32\eta(t-1)$". It's the other way round: the new noise is **$\eta(t) = \tfrac32e(t-1)$** (so $\operatorname{Var}\eta = \tfrac94\cdot1 = \tfrac94$). With the slide's definition, the variance of $\eta$ would be $\tfrac49$.
- Again, multiplying by the all-pass filter gives a **spectrally equivalent** model, not the same TF.

---

## Slide 46 — Predictor for $k = 1$ and error variance

**Slide (corrected)**
- $m_y = E[y(t)] = 0$; $\gamma_y(0) = E[y(t)^2] = \tfrac73$.
- Negative powers: $y(t) = \dfrac{1 + \frac13z^{-1}}{1 + \frac12z^{-1}}\eta(t)$, so $C(z) = 1 + \tfrac13z^{-1}$, $A(z) = 1 + \tfrac12z^{-1}$.
- $k = 1$: $\hat y(t\mid t-1) = \dfrac{C - A}{C}y(t) = \dfrac{-\frac16z^{-1}}{1 + \frac13z^{-1}}y(t)$, i.e. in the time domain
$$
\hat y(t\mid t-1) = -\tfrac13\hat y(t-1\mid t-2) - \tfrac16y(t-1).
$$
- Error: $\varepsilon(t) = E(z)\eta(t) = \eta(t)$ ($E = 1$), $\operatorname{Var}[\varepsilon] = \tfrac94$.

**Explanation — computing $\gamma_y(0)$** for $y(t) = -\tfrac12y(t-1) + \eta(t) + \tfrac13\eta(t-1)$:
square both sides and take expectations. Use $E[y(t-1)\eta(t)] = 0$ and $E[y(t-1)\eta(t-1)] = \lambda^2$:
$\gamma(0) = \tfrac14\gamma(0) + \lambda^2 + \tfrac19\lambda^2 + 2(-\tfrac12)(\tfrac13)\lambda^2 = \tfrac14\gamma(0) + \tfrac79\lambda^2$
⇒ $\gamma(0) = \tfrac43\cdot\tfrac79\cdot\tfrac94 = \tfrac73$ ✓.

---

## Slide 47 — Case $k = 2$: 2-step predictor

**Slide (corrected)**
Division of $C = 1 + \tfrac13z^{-1}$ by $A = 1 + \tfrac12z^{-1}$:
1. quotient $1$, remainder $-\tfrac16z^{-1}$;
2. quotient $-\tfrac16z^{-1}$, remainder $-\tfrac16z^{-1} - \big(-\tfrac16z^{-1} - \tfrac1{12}z^{-2}\big) = +\tfrac1{12}z^{-2}$.

$E(z) = 1 - \tfrac16z^{-1}$, $R(z) = \tfrac1{12}z^{-2}$, $\tilde R = \tfrac1{12}$:
$$
\hat y(t\mid t-2) = \frac{1/12}{1 + \frac13z^{-1}}y(t-2)\quad\Longleftrightarrow\quad\hat y(t\mid t-2) = -\tfrac13\hat y(t-1\mid t-3) + \tfrac1{12}y(t-2)
$$
Error: $\varepsilon(t) = \eta(t) - \tfrac16\eta(t-1)$, so $E[\varepsilon^2] = \big(1 + \tfrac1{36}\big)\tfrac94 = \tfrac{37}{16}$.

---

## Slide 48 — Variance of the prediction error as a function of $k$

**Slide (corrected)**
$\operatorname{Var}[y(t) - \hat y(t\mid t-k)]$: $0$ for $k = 0$, $\tfrac94 = 2.25$ for $k = 1$, $\tfrac{37}{16} \approx 2.31$ for $k = 2$, ... → $\gamma_y(0) = \tfrac73\approx 2.33$ as $k\to\infty$.

**⚠️ Errata**
- The curve is drawn as a continuous line. The function is defined only for **integer** $k$, so it should be a set of points (a staircase is also fine).

---

## Slide 49 — Properties of $\operatorname{Var}[y(t) - \hat y(t\mid t-k)]$

**Slide (corrected)**
- $k = 0$: it is 0 (trivial).
- $k = 1$: it equals $\lambda^2$ (the WN variance).
- **Monotonically non-decreasing** in $k$: $\operatorname{Var}[y(t) - \hat y(t\mid t-k)] \ge \operatorname{Var}[y(t) - \hat y(t\mid t-k+1)]$. The longer the horizon, the bigger the error.
- $k\to\infty$: $\hat y(t\mid t-k)\to m_y$ and the error variance → $\operatorname{Var}[y(t)] = \gamma_y(0)$.

**Explanation**
The slide's inequality $\operatorname{Var}[\cdot\mid t-k] \le \operatorname{Var}[\cdot\mid t-k-1]$ is correct: $t-k-1$ means horizon $k+1$. Proof: $\operatorname{Var}_k = \lambda^2\sum_{i=0}^{k-1}e_i^2$, and going from $k$ to $k+1$ only **adds** the non-negative term $e_k^2\lambda^2$ (the first $k$ coefficients of the long division don't change).

---

## Slide 50 — Error-to-Signal Ratio (ESR)

**Slide (corrected)**
$$
ESR(k) = \frac{\operatorname{Var}[y(t) - \hat y(t\mid t-k)]}{\operatorname{Var}[y(t)]},\qquad 0\le ESR(k)\le1
$$
$0$ = perfect prediction; $1$ = no better than the trivial prediction $m_y$.
In our case: $ESR(1) = \dfrac{9/4}{7/3} = \dfrac{27}{28}\approx 0.96$ (96%). A **very bad** prediction, but it's not our fault: it's the *optimal* one.

**⚠️ Errata**
- $\tfrac{27}{28} = 0.964$, so it rounds to **0.96**, not 0.97.

---

## Slide 51 — Why is the one-step prediction so poor here?

**Slide (corrected)**
$y(t) = \dfrac{z + \frac13}{z + \frac12}\eta(t)$: the zero at $-\tfrac13$ and the pole at $-\tfrac12$ almost cancel.
$$
\Gamma_y(\omega) = \left|\frac{1 + \frac13e^{-j\omega}}{1 + \frac12e^{-j\omega}}\right|^{\mathbf 2}\cdot\frac94
$$
The spectrum is relatively flat ($\Gamma_y(0) = \tfrac{16}9\approx1.78$, $\Gamma_y(\pi) = 4$), so $y(t)$ is **almost white noise**, and white noise is unpredictable.

**⚠️ Errata**
- The square is missing on $|\cdot|$ in the formula for $\Gamma_y$.
- In the pole-zero plot, the zero at $-\tfrac13$ is drawn as a cross. Zeros are drawn as **circles (o)**, poles as crosses (×).

**Explanation**
General lesson: **predictability ↔ "colour" of the spectrum**. A process with a strongly peaked spectrum (poles close to the unit circle, not cancelled by zeros) is very predictable (low ESR). A process with a flat spectrum is not.

---

## Slide 52 — Can we always find the canonical form?

**Slide (corrected)**
**No**, not if there are zeros and/or poles **on** the unit circle. The reciprocal trick doesn't move them ($|z| = 1 \Rightarrow |1/z| = 1$).

**⚠️ Errata**
- Typo: "poles ɳh unit circle" should be "poles **on the** unit circle".

---

## Slide 53 — ARIMA models: roots at $+1$

**Slide (corrected)**
If $A(z)$ has roots at $z = +1$: the special class **ARIMA** ("I" = integrator)
$$
y(t) = \frac{C(z)}{A(z)(1 - z^{-1})^{\alpha}}e(t),\qquad \text{ARIMA}(n, \alpha, m)
$$
($n$ = AR order, $\alpha$ = number of integrators, $m$ = MA order).

**⚠️ Errata**
- The slide mixes positive powers, $(z-1)^\alpha$, with $A(z)$, $C(z)$ in negative powers. In negative powers the integrator is $(1 - z^{-1})^\alpha$.

---

## Slide 54 — Special case: ARIMA(0,1,0) = random walk

**Slide (corrected)**
$y(t) = \dfrac{z}{z-1}e(t) = \dfrac1{1 - z^{-1}}e(t) \Leftrightarrow y(t) = y(t-1) + e(t)$ (integrator of white noise = **random walk**).
**Not stationary** (pole at $z = 1$, its variance grows with $t$), but it can still be predicted from past data, because $C(z) = 1$ is trivially invertible:
$$
\hat y(t\mid t-1) = y(t-1)\quad\text{("tomorrow = today")},\qquad \operatorname{Var}[\varepsilon] = \lambda^2.
$$

**⚠️ Errata**
- The slide says "the roots of $C(z)$ are inside the unit circle". In negative powers, $C(z) = 1$ has no roots. In positive powers the numerator $z$ has a root at $0$. The point is that the inverse $A/C = 1 - z^{-1}$ is an FIR, so it's always stable.

---

## Slide 55 — A toy example: practical situation

**Slide (corrected)**
The last 5 samples of a zero-mean SSP: $y(1) = 1,\ y(2) = \tfrac12,\ y(3) = -\tfrac12,\ y(4) = 0,\ y(5) = -\tfrac12$. **Find $\hat y(6\mid5)$.**

---

## Slide 56 — Choosing the "right" model

**Slide (corrected)**
We need a model (we can't identify one from 5 samples yet). Consider two:
- **A**: $y(t) = \tfrac12y(t-1) + \tfrac14y(t-2) + e(t)$, $e\sim WN(0,\lambda^2)$;
- **B**: $y(t) = e(t) + \tfrac12e(t-1)$, $e\sim WN(0,\lambda^2)$.

$\lambda^2$ isn't needed for the *prediction* (only for its error variance). Which is right? We don't know: try both.

---

## Slide 57 — Using model A (AR(2))

**Slide (corrected)**
$y(t) = \dfrac{1}{1 - \frac12z^{-1} - \frac14z^{-2}}e(t)$: AR(2) in canonical form (roots of $z^2 - \tfrac12z - \tfrac14$ are $z = \frac{1\pm\sqrt5}{4}\approx 0.81, -0.31$, both inside the unit circle ✓).
$k = 1$: $\hat y(t\mid t-1) = \dfrac{C - A}{C}y(t) = \big(\tfrac12z^{-1} + \tfrac14z^{-2}\big)y(t)$, i.e.
$$
\hat y(t\mid t-1) = \tfrac12y(t-1) + \tfrac14y(t-2)\qquad(\text{no recursive part since } C = 1)
$$
$\hat y(6\mid5) = \tfrac12\cdot(-\tfrac12) + \tfrac14\cdot0 = -\tfrac14$.

**Explanation**
**AR models give an FIR predictor**: no past predictions are needed, and no initial conditions.

---

## Slide 58 — Using model B (MA(1))

**Slide (corrected)**
$y(t) = (1 + \tfrac12z^{-1})e(t)$: MA(1), canonical (zero at $-\tfrac12$).
$$
\hat y(t\mid t-1) = \frac{C - A}{C}y(t) = \frac{\frac12z^{-1}}{1 + \frac12z^{-1}}y(t)
\;\Longleftrightarrow\;
\hat y(t\mid t-1) = -\tfrac12\hat y(t-1\mid t-2) + \tfrac12y(t-1)
$$
This is **recursive**: we need past predictions. $\hat y(6\mid5) = -\tfrac12\hat y(5\mid4) + \tfrac12y(5)$, so we need $\hat y(5\mid4)$.

**⚠️ Errata**
- The slide writes the recursive term as $\hat y(t\mid t-2)$. It must be **$\hat y(t-1\mid t-2)$** (the one-step prediction made at the previous step).

---

## Slide 59 — Compute everything starting from an initial condition

**Slide (corrected)**
Initial condition for the predictor: $\hat y(1\mid0) = 0$ (= $m_y$).
- $\hat y(2\mid1) = -\tfrac12\cdot0 + \tfrac12\cdot1 = \tfrac12$
- $\hat y(3\mid2) = -\tfrac12\cdot\tfrac12 + \tfrac12\cdot\tfrac12 = 0$
- $\hat y(4\mid3) = -\tfrac12\cdot0 + \tfrac12\cdot(-\tfrac12) = -\tfrac14$
- $\hat y(5\mid4) = -\tfrac12\cdot(-\tfrac14) + \tfrac12\cdot0 = \tfrac18$
- $\hat y(6\mid5) = -\tfrac12\cdot\tfrac18 + \tfrac12\cdot(-\tfrac12) = -\tfrac5{16}$

**⚠️ Errata**
- The slide says the initial condition is "$y(0) = \varnothing$". What is actually set is the **predictor's** initial condition, $\hat y(1\mid0) = 0$. With a stable $C(z)$ the effect of this choice dies out exponentially (here like $(-\tfrac12)^t$).

---

## Slide 60 — Final results

**Slide (corrected)**
Model A → $\hat y(6\mid5) = -\tfrac14$; model B → $\hat y(6\mid5) = -\tfrac5{16}$. Different models give different predictions, hence we need a systematic way to **choose the model from data** (next section).

---

## Slide 61 — Next sub-chapter: identification of ARMA models from data (4-step procedure)

**Slide (corrected)**
A classical **parametric approach** (supervised learning with optimisation), unlike chapter 1.
**Step 1 — data collection and cleaning**: $\{y(1), y(2), \dots, y(N)\}$. Pre-processing: cleaning, outlier removal, **detrending**, **de-seasoning**.

**⚠️ Errata**
- Dataset written as "$\{y(t), y(2), \dots\}$": the first element is **$y(1)$**.

**Explanation**
ARMA models describe **zero-mean stationary** processes. Trends and seasonalities (deterministic components) must be removed first: subtract the mean, fit and remove a linear trend, remove periodic components. Otherwise the identified model is meaningless.

---

## Slide 62 — Step 2: choose (a priori) a parametric model class

**Slide (corrected)**
$$
\mathcal M(\theta):\ y(t) = \frac{1 + c_1z^{-1} + \dots + c_mz^{-m}}{1 + a_1z^{-1} + \dots + a_nz^{-n}}e(t),\quad e\sim WN(0,\lambda^2)
$$
$\theta = [a_1, \dots, a_n, c_1, \dots, c_m]^\top$, $n_\theta = n + m$ parameters: the ARMA$(n,m)$ model class.

**Explanation**
$\lambda^2$ is not in $\theta$: it is estimated afterwards as the minimum value of the cost (the variance of the residuals).

---

## Slide 63 — Step 3: choose a performance index $J(\theta)\ge0$

**Slide (corrected)**
$J:\mathbb R^{n_\theta}\to\mathbb R^+$ gives a quantitative assessment of the **quality** of a model.
$\mathcal M(\theta_1)$ is **better** than $\mathcal M(\theta_2)$ if $J(\theta_1) < J(\theta_2)$. So $J$ lets us **rank** models.

---

## Slide 64 — Our choice: the Prediction Error Method (PEM)

**Slide (corrected)**
$$
J_N(\theta) = \frac1N\sum_{t=1}^N\big(y(t) - \hat y(t\mid t-1;\theta)\big)^2
$$
$N$ data points, the whole dataset used for training. $y(t)$ is the measured output; $\hat y(t\mid t-1;\theta)$ is the one-step prediction made at $t-1$ by the model with parameters $\theta$.
$J_N(\theta)$ is the **sample variance of the one-step prediction error** of model $\mathcal M(\theta)$ on the dataset.
**PEM idea: a good model gives good predictions.**

**Explanation**
Why the one-step error? If the model is correct ($\theta = \theta^0$), the one-step error is exactly the white noise $e(t)$: its variance $\lambda^2$ is the smallest achievable, and it is unpredictable. Any wrong $\theta$ leaves some predictable structure in the error, which increases its variance. So, asymptotically, minimising $J_N$ picks the true model.

---

## Slide 65 — Step 4: optimisation

**Slide (corrected)**
$$
\hat\theta_N = \arg\min_\theta J_N(\theta)\ \Rightarrow\ \text{optimal model }\mathcal M(\hat\theta_N)
$$
**Step 5: validation**: a final check that $\mathcal M(\hat\theta_N)$ is really good (whiteness test on the residuals, cross-validation...).

---

## Slides 66–68 — Three possible shapes of $J_N(\theta)$

**Slide (corrected)**
1. **Quadratic** in $\theta$ (simplest): a unique minimum (unless the problem is degenerate), found with an **explicit formula** (least squares).
2. **Not quadratic but convex**: a unique minimum, but no closed form, so we need an **iterative** method (gradient, Newton...).
3. **Not quadratic and not convex**: **local minima**. We need iterative optimisation with **random, multiple initialisations**. The global minimum is **not guaranteed**.

---

## Slide 69 — Which case applies to AR and ARMA

**Slide (corrected)**
- $\mathcal M(\theta)$ = **AR** ⇒ optimisation problem of **type 1** (quadratic).
- $\mathcal M(\theta)$ = **ARMA** (or **MA**) ⇒ **type 3** (non-convex in general).
So we split the presentation into identification of **AR** models and identification of **ARMA** models.

**⚠️ Errata**
- The model is written $\mathcal M(\mathcal U)$; it should be $\mathcal M(\theta)$.

---

## Slide 70 — Estimating AR models from data

**Slide (corrected)**
1. Dataset $\{y(1),\dots,y(N)\}$.
2. AR$(n)$ class: $y(t) = \frac1{A(z)}e(t)$, $A(z) = 1 + a_1z^{-1} + \dots + a_nz^{-n}$, $e\sim WN(0,\lambda^2)$, $\theta = [a_1,\dots,a_n]^\top$, $n_\theta = n$.
3. PEM criterion: $J_N(\theta) = \frac1N\sum_t[y(t) - \hat y(t\mid t-1;\theta)]^2$.

---

## Slide 71 — AR$(n)$: one-step predictor

**Slide (corrected)**
$C(z) = 1$, so $\hat y(t\mid t-1;\theta) = \frac{C - A}{C}y(t) = [1 - A(z)]y(t) = -(a_1z^{-1} + \dots + a_nz^{-n})y(t)$:
$$
\hat y(t\mid t-1;\theta) = -a_1y(t-1) - a_2y(t-2) - \dots - a_ny(t-n)
$$
- **No recursive term**: only measured past outputs are used, no past predictions.
- **Linear in the parameters**: for fixed data, the prediction is a linear function of $\theta$.

---

## Slide 72 — Regression form; quadratic index

**Slide (corrected)**
$$
\varphi(t) = \begin{bmatrix}-y(t-1)\\-y(t-2)\\\vdots\\-y(t-n)\end{bmatrix}\in\mathbb R^n,\qquad
\hat y(t\mid t-1;\theta) = \varphi^\top(t)\theta,\qquad
J_N(\theta) = \frac1N\sum_{t=1}^N\big[y(t) - \varphi^\top(t)\theta\big]^2
$$
Quadratic in $\theta$ (the regressor is known from the data). Minimise with $\nabla_\theta J_N\big|_{\hat\theta_N} = 0$: a **linear least-squares problem**.

---

## Slide 73 — From the gradient to the normal equations

**Slide (corrected)**
$$
\nabla_\theta J_N(\theta) = -\frac2N\sum_{t=1}^N\varphi(t)\big[y(t) - \varphi^\top(t)\theta\big] = 0
\;\Longrightarrow\;
\Big[\sum_{t=1}^N\varphi(t)\varphi^\top(t)\Big]\theta = \sum_{t=1}^N\varphi(t)y(t)
$$
These are the **normal equations**: a square linear system in $n$ unknowns.

**Explanation — derivation step by step**
$\dfrac{\partial}{\partial\theta}\big[y - \varphi^\top\theta\big]^2 = 2\big[y - \varphi^\top\theta\big]\cdot(-\varphi)$.
Set the sum to zero: $\sum\varphi y = \sum\varphi\varphi^\top\theta$.

---

## Slide 74 — The least-squares estimate: unique and explicit

**Slide (corrected)**
$$
S_N\theta = r_N,\quad S_N = \sum_{t=1}^N\varphi(t)\varphi^\top(t)\ (n\times n),\quad r_N = \sum_{t=1}^N\varphi(t)y(t)\ (n\times1)
$$
**Uniqueness**: $\det(S_N)\ne0$ (equivalently, the regression matrix $\Phi = [\varphi(1),\dots,\varphi(N)]^\top$ has full column rank). Then:
$$
\boxed{\hat\theta_N = \Big[\sum_{t=1}^N\varphi(t)\varphi^\top(t)\Big]^{-1}\Big[\sum_{t=1}^N\varphi(t)y(t)\Big]}
$$
One-shot computation: no iterative nonlinear optimisation.

**Explanation**
- $S_N$ is always symmetric and **positive semidefinite**, so $J_N$ is convex. If $S_N$ is invertible, it is positive definite and the minimum is unique.
- $\frac1NS_N\to$ the covariance matrix of the regressors, built from $\gamma_y(0), \dots, \gamma_y(n-1)$ (a Toeplitz matrix). It is non-singular whenever $y$ is not a deterministic signal of low complexity: the data must be **"rich enough"** (persistent excitation).
- In practice the sums start at $t = n+1$, since $y(0), y(-1), \dots$ are not available.

---

## Slide 75 — Toy example: a complete estimation exercise

**Slide (corrected)**
Five zero-mean samples of an SSP: $y(1) = \tfrac12,\ y(2) = 0,\ y(3) = -1,\ y(4) = -\tfrac12,\ y(5) = \tfrac14$. **Goal**: estimate a model and predict $\hat y(6\mid5)$.

---

## Slide 76 — Model class AR(1)

**Slide (corrected)**
$y(t) = \dfrac{1}{1 - az^{-1}}e(t)$, $e\sim WN(0,\lambda^2)$, $\theta = [a]$, with $|a| < 1$ for the canonical form.
$\hat y(t\mid t-1;a) = a\,y(t-1)$: no auto-regression on $\hat y$, linear in $a$.

**⚠️ Errata**
- Sign convention again: here $A(z) = 1 - az^{-1}$, whereas slide 70 uses $1 + a_1z^{-1}$. With $A = 1 - az^{-1}$ the predictor is $+a\,y(t-1)$ ✓. Just be consistent.

---

## Slide 77 — Compute the performance index

**Slide (corrected)**
The sum starts at $t = 2$ ($y(0)$ is not available), so there are **4** terms:
$$
J(a) = \frac14\sum_{t=2}^5\big(y(t) - a\,y(t-1)\big)^2 = \frac14\Big[\big(0 - \tfrac a2\big)^2 + (-1 - 0)^2 + \big(-\tfrac12 + a\big)^2 + \big(\tfrac14 + \tfrac a2\big)^2\Big]
= \frac14\Big(\tfrac32a^2 - \tfrac34a + \tfrac{21}{16}\Big)
$$
Quadratic in $a$, minimised in closed form.

**⚠️ Errata**
- The slide's box writes $J_5(a) = \frac15\sum_{t=1}^5$, but then (correctly) uses $\frac14$ with 4 terms. The right formula is $\frac1{N-1}\sum_{t=2}^{N}$ (or keep $\frac1N$; the minimiser $\hat a$ doesn't change, only $\hat\lambda^2$ does).
- The third term: $y(4) - a\,y(3) = -\tfrac12 - a(-1) = -\tfrac12 + a$ ✓ (written as "$-\tfrac12 - a(-1)$" on the slide; fine).

---

## Slide 78 — Minimisation and optimal estimate

**Slide (corrected)**
$\dfrac{dJ}{da} = \tfrac14\big(3a - \tfrac34\big) = 0\Rightarrow\boxed{\hat a = \tfrac14}$. Unique minimiser (convex quadratic).
Model: $y(t) = \frac{1}{1 - \frac14z^{-1}}e(t)$; predictor $\hat y(t\mid t-1) = \tfrac14y(t-1)$; prediction $\hat y(6\mid5) = \tfrac14\cdot\tfrac14 = \tfrac1{16}$.

**Explanation — the same result with the LS formula**
$\hat a = \dfrac{\sum_{t=2}^5y(t)y(t-1)}{\sum_{t=2}^5y(t-1)^2} = \dfrac{0 + 0 + \frac12 - \frac18}{\frac14 + 0 + 1 + \frac14} = \dfrac{3/8}{3/2} = \tfrac14$ ✓

---

## Slide 79 — Estimating the noise variance

**Slide (corrected)**
$$
\hat\lambda^2 = J_N(\hat\theta_N) = \frac1N\sum_t\big(y(t) - \hat y(t\mid t-1;\hat\theta_N)\big)^2
$$
It estimates the variance of the prediction error $e(t)$, and it equals the minimum value of the cost.
Toy data:
$$
\hat\lambda^2 = J\big(\tfrac14\big) = \frac14\Big(\frac32\cdot\frac1{16} - \frac34\cdot\frac14 + \frac{21}{16}\Big) = \frac14\cdot\frac{3 - 6 + 42}{32} = \frac{39}{128}\approx0.305
$$

**⚠️ Errata**
- **Numerical error**: the slide gives $\hat\lambda^2 = \tfrac5{16} = 0.3125$. The correct value is **$\tfrac{39}{128}\approx0.305$**. Check with the residuals: $\varepsilon(2) = -\tfrac18$, $\varepsilon(3) = -1$, $\varepsilon(4) = -\tfrac14$, $\varepsilon(5) = \tfrac38$. Sum of squares $= \tfrac1{64} + 1 + \tfrac1{16} + \tfrac9{64} = \tfrac{78}{64}$; divided by 4 gives $\tfrac{78}{256} = \tfrac{39}{128}$ ✓.
- Title "(ESR)" and "Estimation of the Squared Residuals" is a wrong expansion: ESR was defined on slide 50 as the *Error-to-Signal Ratio*. Here we're just estimating $\lambda^2$ as the **mean squared residual**.

---

## Slide 80 — Choosing the model class: the optimal order

**Slide (corrected)**
Which order $n$? Typical approach: fit models of increasing order and compare a performance index ($J_N$ on validation data, or **information criteria**: FPE, AIC, MDL/BIC).

**Explanation**
$J_N(\hat\theta_N)$ on the **training** data always decreases as $n$ grows (more parameters = more flexibility), so it **can't** be used alone: that leads to over-fitting. Classical criteria (from MIDA 1):
- **FPE** $= \frac{N + n}{N - n}J_N(\hat\theta_N)$
- **AIC** $= \frac{2n}{N} + \ln J_N(\hat\theta_N)$
- **MDL** $= \frac{\ln N}{N}n + \ln J_N(\hat\theta_N)$ (more parsimonious, consistent)

Or **cross-validation**: compute $J$ on data not used for training.

---

## Slide 81 — Identification of ARMA$(n,m)$ models

**Slide (corrected)**
1. Dataset $D_N = \{y(1),\dots,y(N)\}$.
2. Model class: $y(t) = \frac{C(z)}{A(z)}e(t)$, assumed canonical, $\theta = [a_1..a_n, c_1..c_m]^\top$, $n_\theta = n + m$.
3. PEM: $J_N(\theta) = \frac1N\sum_t\big(y(t) - \hat y(t\mid t-1;\theta)\big)^2$.

---

## Slide 82 — ARMA one-step predictor and PEM

**Slide (corrected)**
$$
\hat y(t\mid t-1;\theta) = \frac{C(z;\theta) - A(z;\theta)}{C(z;\theta)}y(t),\qquad
\varepsilon(t;\theta) = \frac{A(z;\theta)}{C(z;\theta)}y(t),\qquad
J_N(\theta) = \frac1N\sum_{t=1}^N\Big[\frac{A(z;\theta)}{C(z;\theta)}y(t)\Big]^2
$$
$A/C$ is the model-dependent **whitening filter**. Since $C(z;\theta)$ appears in the **denominator**, $J_N(\theta)$ is in general **not quadratic** in $\theta$: no one-shot LS formula.

**Explanation**
Derivation of the error: $\varepsilon = y - \frac{C - A}{C}y = \frac{A}{C}y$. If the model is right, $\frac AC y = e$ (white): the filter "whitens" the data.

---

## Slide 83 — Minimising the ARMA prediction-error index

**Slide (corrected)**
Nonlinear optimisation: an iterative sequence $\theta^{(1)}\to\theta^{(2)}\to\dots\to\hat\theta_N$. At each iteration: evaluate the current model, compute a search direction, update the parameters, repeat until convergence.

---

## Slide 84 — Computing the $i$-th step: local quadratic approximation

**Slide (corrected)**
At each iteration: (1) build a **local quadratic approximation** of $J_N(\theta)$ around $\theta^{(i)}$; (2) take its minimiser as $\theta^{(i+1)}$.
⚠️ If the approximation is built around a point where the curvature is **negative** (concave), its stationary point is a maximum, and the "step" goes the wrong way (back up the hill).

---

## Slide 85 — Newton's method; quasi-Newton

**Slide (corrected)**
**Newton's method**:
$$
\theta^{(i+1)} = \theta^{(i)} - \big[\nabla^2J_N(\theta^{(i)})\big]^{-1}\nabla J_N(\theta^{(i)})
$$
- ✅ **Faster** than a simple gradient method (e.g. back-propagation in neural networks).
- ⚠️ Convergence **not guaranteed**: if the second derivative (Hessian) is not positive definite, it can step backwards.

**Quasi-Newton**: replace the Hessian with a **positive-definite approximation**. Then $\theta^{(i+1)} = \theta^{(i)} + \alpha^{(i)}d^{(i)}$, with $d^{(i)} = -\tilde H^{-1}\nabla J_N$ a descent direction and $\alpha^{(i)}$ a step size.

**Explanation — how it is done for PEM (Gauss–Newton)**
Since $J_N = \frac1N\sum\varepsilon^2$:
$\nabla J_N = \frac2N\sum\varepsilon(t)\nabla\varepsilon(t)$,
$\nabla^2J_N = \frac2N\sum\nabla\varepsilon\nabla\varepsilon^\top + \underbrace{\frac2N\sum\varepsilon\nabla^2\varepsilon}_{\text{neglected}}$.
Keeping only the first term gives an approximate Hessian that is **always positive semidefinite**. This is the quasi-Newton method used in practice (MIDA 1). The gradient $\nabla\varepsilon(t;\theta)$ is computed by filtering the data through $1/C(z)$:
$\partial\varepsilon/\partial a_i = \frac{1}{C}y(t-i)$, $\partial\varepsilon/\partial c_i = -\frac1C\varepsilon(t-i)$.

---

## Slide 86 — Local minima: multiple restarts

**Slide (corrected)**
With multiple local minima: run the iterative algorithm **several times from random initialisations** and keep the best result. ⚠️ The global minimum is still **not guaranteed**.

---

## Slide 87 — Optimal choice of the model order: balanced ARMA models

**Slide (corrected)**
General idea: try many model orders and choose the best. Use a sequence of **balanced** ARMA models: ARMA(1,0) ($n_\theta = 1$), ARMA(1,1) (2), ARMA(2,1) (3), ARMA(2,2) (4), ... up to ARMA$(M,M)$ ($n_\theta = 2M$).
Unless there's a specific reason to use pure AR or MA, there's no reason to keep $n$ and $m$ very different (e.g. ARMA(3,3) rather than ARMA(1,5)).
$2M$ can be large (e.g. 50), but it must satisfy **$2M\ll N$** (e.g. $N = 1000$).

---

## Slide 88 — Model selection by full identification for every order

**Slide (corrected)**
1. For each of the $2M$ classes, run a full identification → $2M$ models, each optimal within its class.
2. Naive idea: pick the one with the minimum residual error $J_N(\hat\theta_N; n_\theta)$. ⚠️ **That always picks the maximum order**: $J_N$ on the training data is non-increasing in $n_\theta$ (the model classes are nested).

---

## Slide 89 — Model selection via cross-validation

**Slide (corrected)**
The best model has to balance **error on the training data** against **ability to generalise**. Classical approach: **cross-validation**. Split the data into
$$
\underbrace{\{y(1),\dots,y(N/2)\}}_{\text{training set } \mathcal D_T}\quad\underbrace{\{y(N/2+1),\dots,y(N)\}}_{\text{validation set } \mathcal D_V}
$$
and run the identification for $n_\theta = 1,\dots,2M$.

**⚠️ Errata**
- The datasets are labelled "$\varnothing_T$", "$\varnothing_V$" (empty-set symbol) here and "$\Phi_T, \Phi_V$" on the next slide. Use one notation: $\mathcal D_T$, $\mathcal D_V$.

---

## Slide 90 — Cross-validation procedure

**Slide (corrected)**
For each $n_\theta = 1, 2, \dots, 2M$:
1. Find $\hat\theta_{N/2}$ by minimising $J_{N/2}(\theta; n_\theta; \mathcal D_T)$ (training set only).
2. Compute **both** $J_{N/2}(\hat\theta_{N/2}; n_\theta; \mathcal D_T)$ (training error) and $J_{N/2}(\hat\theta_{N/2}; n_\theta; \mathcal D_V)$ (validation error), using the **same** $\hat\theta_{N/2}$ obtained from the training set.

**⚠️ Errata**
- The callout says "$\tilde\theta_{N/2}$" while the formulas say $\hat\theta_{N/2}$. Same object; use $\hat\theta$.

---

## Slide 91 — Result: training vs. validation cost

**Slide (corrected)**
- Training cost (blue) **decreases monotonically** with $n_\theta$.
- Validation cost (red) decreases, then **increases again**.
- **Optimal order** $n_\theta^*$ = the **minimiser of the validation cost**.
- Left of $n_\theta^*$: **under-fitting** (order too small). Right: **over-fitting** (order too large; the model fits the noise of the training data and doesn't generalise).

---

## Slide 92 — Naive picture of under-/over-fitting

**Slide (corrected)**
Fitting the letter "A" with an increasing number of strokes: $n_\theta = 1$ (one stroke) and $2$ under-fit; $n_\theta = 3$ is correct; $n_\theta = 4, 5$ start fitting irrelevant details of the training drawing (noise), so the validation error goes up.

---

## Slide 93 — Final validation: whiteness test on the residuals

**Slide (corrected)**
Compute $\varepsilon(t) = y(t) - \hat y(t\mid t-1;\hat\theta_N;\hat n_\theta)$, $t = 1,\dots,N$.
If the model is **really optimal**, $\varepsilon$ must be **white**: $\hat\gamma_\varepsilon(\tau)\simeq0$ for $\tau\neq0$. Use a **whiteness test** (e.g. Anderson's test: check that the normalised sample correlations $\hat\gamma_\varepsilon(\tau)/\hat\gamma_\varepsilon(0)$ stay inside the confidence band $\pm\beta/\sqrt N$, with $\beta \approx 1.96$ for 95%).

**⚠️ Errata**
- The predictor is written "$\hat y(t/t-1,\dots)$" with a slash. The usual notation is $\hat y(t\mid t-1;\dots)$.

---

## Slide 94 — Whiteness test: decision

**Slide (corrected)**
Test OK → stop. Test fails → probably the **model class** is the problem: linear time-invariant (ARMA) models are not enough. Move to a larger class, e.g. **N-ARMA (nonlinear ARMA)**.

**Explanation**
Other possible causes of a failed test before going nonlinear: order too low, a missing input (use ARMAX), or a non-stationarity (a trend or seasonality not removed).

---

## Slide 95 — So far: time series. Can PEM be used for I/O models?

**Slide (corrected)**
Time-series model: $e(t)\to\frac{C(z)}{A(z)}\to y(t)$. Now the dataset is $\{u(1..N)\}, \{y(1..N)\}$ and we want $W(z)$ from $u$ to $y$.

---

## Slide 96 — A simple parametric PEM approach (ARX without noise modelling)

**Slide (corrected)**
Model class: $y(t) = \dfrac{B(z)}{A(z)}z^{-1}u(t)$, with $A(z) = 1 + a_1z^{-1} + \dots + a_nz^{-n}$, $B(z) = b_0 + b_1z^{-1} + \dots + b_pz^{-p}$; $\theta = [a_1..a_n, b_0..b_p]^\top$.
- $z^{-1}$: at least a one-step delay (strictly proper system).
- $u(t)$ is a **real, measurable** signal, so the canonical-representation "trick" (spectral equivalence) **does not apply** to $B(z)$: a different $B$ gives a different real output, not an equivalent one. That's why $b_0$ is free (not normalised to 1).

Time domain (present time $t-1$; everything on the right is known):
$$
y(t) = -a_1y(t-1) - \dots - a_ny(t-n) + b_0u(t-1) + \dots + b_pu(t-p-1)
$$

---

## Slide 97 — Prediction and optimisation

**Slide (corrected)**
$$
\hat y(t\mid t-1) = -a_1y(t-1) - \dots - a_ny(t-n) + b_0u(t-1) + \dots + b_pu(t-p-1) = \varphi^\top(t)\theta
$$
$J_N(\theta)$ is **quadratic** in $\theta$ (type 1) ⇒ unique explicit LS solution, the same formula as slide 74 with
$\varphi(t) = [-y(t-1),\dots,-y(t-n),\ u(t-1),\dots,u(t-p-1)]^\top$.

---

## Slide 98 — Noise in real data

**Slide (corrected)**
On real data the procedure above gives a **badly wrong** model: we **ignored the noise**. Noise that can't be measured enters the output.
- Chapter 1 approach: **clean** the data from noise (SVD).
- Here: **include a noise model** in the identification problem → **ARMAX** models.

**Explanation**
Precisely: the equation $y(t) = \varphi^\top(t)\theta$ isn't exactly satisfied by real data. If you write $y = \varphi^\top\theta + \text{residual}$ and the residual is **coloured** (not white), the LS estimate is **biased**: the residual is correlated with the past $y$'s inside $\varphi$. The ARX model $A(z)y(t) = B(z)u(t-1) + e(t)$ with **white** $e$ is unbiased. ARMAX adds a $C(z)$ to model coloured noise.

---

## Slide 99 — ARMAX: a new class of models for I/O systems

**Slide (corrected)**
$$
y(t) = a_1y(t-1) + \dots + a_ny(t-n) + e(t) + c_1e(t-1) + \dots + c_me(t-m) + b_0u(t-k) + \dots + b_pu(t-k-p),\quad e\sim WN(0,\lambda^2)
$$
**ARMAX$(n, m, p + k)$**: AR order $n$, MA order $m$, exogenous (X) part with $p+1$ coefficients and **pure delay $k$**.

**⚠️ Errata**
- Sign convention: here the AR coefficients have "+" signs on the right-hand side (i.e. $A(z) = 1 - a_1z^{-1} - \dots$). On slide 101 $A(z) = 1 + a_1z^{-1} + \dots$. Pick one.

---

## Slide 100 — I/O model with additive noise

**Slide (corrected)**
$$
y(t) = \frac{B(z)}{A(z)}u(t-k) + \frac{C(z)}{A(z)}e(t)
$$
An I/O model from $u$ to $y$, plus an **additive** noise model (coloured noise built from white noise). Note that the two TFs share the denominator $A(z)$.

**Explanation**
The common $A(z)$ is a modelling *choice* (the noise passes through the same dynamics as the input). Models with different denominators exist too (Box–Jenkins, Output-Error), but they aren't in these slides.

---

## Slide 101 — Prediction for an ARMAX model

**Slide (corrected)**
Assumption: the noise part $\frac{C(z)}{A(z)}$ is in **canonical form**. We **cannot** require a canonical form for the exogenous part, because $u$ is a real signal.
With a delay $k$, the meaningful horizon (e.g. for control design) is $k$ → we study the **$k$-step-ahead** predictor.

---

## Slide 102 — Splitting $C(z)/A(z)$ and the optimal predictor from noise

**Slide (corrected)**
$k$ steps of long division: $\frac{C}{A} = E + \frac{\tilde R z^{-k}}{A}$. Then
$$
y(t) = \underbrace{\frac{B}{A}u(t-k)}_{\text{known at } t-k} + \underbrace{E(z)e(t)}_{\text{unpredictable at } t-k} + \underbrace{\frac{\tilde R(z)}{A(z)}e(t-k)}_{\text{known at } t-k}
$$
$$
\hat y(t\mid t-k) = \frac{B(z)}{A(z)}u(t-k) + \frac{\tilde R(z)}{A(z)}e(t-k)\qquad\text{(from noise)}
$$

**⚠️ Errata**
- In the final formula on the slide, the noise term is written $\frac{\tilde R(z)z^{-k}}{A(z)}e(t)$. That's correct ($= \frac{\tilde R}{A}e(t-k)$), but it is easy to misread it as $e(t)$, i.e. future noise. Writing $e(t-k)$ is clearer.

---

## Slide 103 — Predictor from data (eliminate the noise)

**Slide (corrected)**
From the model, $e(t) = \frac{A}{C}y(t) - \frac{B}{C}u(t-k)$. Substitute (with $R(z) = \tilde R(z)z^{-k}$):
$$
\hat y(t\mid t-k) = \frac BAu(t-k) + \frac RA\Big[\frac ACy(t) - \frac BCu(t-k)\Big]
= \frac{B(C - R)}{AC}u(t-k) + \frac RCy(t)
$$
Using $C - R = AE$:
$$
\boxed{\hat y(t\mid t-k) = \frac{B(z)E(z)}{C(z)}u(t-k) + \frac{\tilde R(z)}{C(z)}y(t-k)}
$$

**⚠️ Errata**
- On the second line of the slide, $\frac{R(z)}{A(z)}$ has $A(z)$ crossed out *before* the bracket is multiplied out. Only the $A$ in the $y$-term cancels; the $u$-term keeps $\frac{RB}{AC}$ (as the next line correctly shows). The cancellation is drawn misleadingly.

---

## Slide 104 — Optimal predictor (from data) and prediction error

**Slide (corrected)**
$$
\hat y(t\mid t-k) = \frac{B(z)E(z)}{C(z)}u(t-k) + \frac{\tilde R(z)}{C(z)}y(t-k)
$$
- Remove the X part ($B = 0$) and you get exactly the ARMA predictor.
- $\varepsilon(t) = y(t) - \hat y(t\mid t-k) = E(z)e(t)$: **the same error as the ARMA part**. The X part adds no uncertainty, since it is deterministic (known).

---

## Slide 105 — Special case $k = 1$

**Slide (corrected)**
$k = 1\Rightarrow E(z) = 1\Rightarrow\varepsilon(t) = e(t)$:
$$
\boxed{\hat y(t\mid t-1) = \frac{B(z)}{C(z)}u(t-1) + \frac{C(z) - A(z)}{C(z)}y(t)}
$$

**Explanation — sanity check on ARX** ($C = 1$): $\hat y(t\mid t-1) = B(z)u(t-1) + (1 - A(z))y(t)$. That is exactly the linear regression of slide 97 ✓.

---

## Slide 106 — Identification of ARMAX models

**Slide (corrected)**
Dataset $\{u(1..N)\}, \{y(1..N)\}$. Model class:
$$
y(t) = \frac{B(z)}{A(z)}u(t-1) + \frac{C(z)}{A(z)}e(t),\quad
\theta = [a_1..a_n,\ b_0..b_p,\ c_1..c_m]^\top,\ n_\theta = n + m + p + 1
$$
(noise part assumed canonical). Generic model: **ARMAX$(n, m, p+1)$**.

---

## Slide 107 — Using $k = 1$ doesn't lose generality

**Slide (corrected)**
$k = 1$ is the **most general** case. If the true system has delay $k = 3$, i.e. $y(t) = \frac BAu(t-3) + \frac CAe(t)$, identifying with $k = 1$ (and a large enough $p$) gives $\hat b_0\simeq0$, $\hat b_1\simeq0$, so the **true delay is $k = 3$**. The identification tells us the delay; the model assumes only the minimum possible delay, $k = 1$.

**⚠️ Errata**
- "$\hat b_0 = \varnothing$, $\hat b_1 = \varnothing$" should read $\hat b_0 = 0$, $\hat b_1 = 0$ (approximately, with noisy data).

---

## Slide 108 — Performance index (PEM) for ARMAX

**Slide (corrected)**
$$
J_N(\theta) = \frac1N\sum_{t=1}^N\Big(\frac{A(z;\theta)}{C(z;\theta)}y(t) - \frac{B(z;\theta)}{C(z;\theta)}u(t-1)\Big)^2
$$
$C(z;\theta)$ is in the **denominator** ⇒ not quadratic in general.

---

## Slide 109 — Optimisation, model types, and validation

**Slide (corrected)**
| Model | $J_N(\theta)$ | Optimisation |
|---|---|---|
| **ARX** ($C = 1$) | quadratic | type 1: one-shot **least squares** |
| **ARMAX / MAX** ($C\neq1$) | non-quadratic | type 2 or 3: **iterative** + randomised restarts |

Order selection: cross-validation. Validation: check that $\varepsilon(t) = y(t) - \hat y(t\mid t-1;\hat\theta_N)$ is **white**.

---

## Slide 110 — When to use ARMA or ARMAX: example 1 (electric motor)

**Slide (corrected)**
System: an electric motor; output $y(t)$ = motor torque. Inputs: **current** (measurable, controllable, dominant); temperature, supply voltage, nearby magnetic fields (not controllable, not measurable, marginal).
**Easy decision** → an I/O model (**ARMAX**), with the current as $u(t)$ and everything else in the noise.

---

## Slide 111 — Modelling approach: core model + disturbance model

**Slide (corrected)**
$u(t)\to$ **I/O model** → (+) → $y(t)$, with a **noise model** added at the output. All other inputs are lumped into **one noise model** driven by $e(t)$: $u\to\frac BAz^{-k}$, $e\to\frac CA$.

---

## Slide 112 — Example 2: an economic system

**Slide (corrected)**
The system is the "economic world"; $y(t)$ is the stock price of a listed company. Many inputs (some measurable, some not), **none dominant**, **none controllable** → model $y(t)$ as a **time series** (ARMA): $e\to\frac CA\to y$.

---

## Slide 113 — Example 3: an environmental (air) system

**Slide (corrected)**
$y(t)$ = PM$_{10}$ concentration in Milan. Inputs: wind, rain, temperature, pressure, car traffic, heating in houses, ...
Questions: is there a **control variable** (car traffic, via restrictions)? Are some inputs **measurable**? Are there inputs with a **dominant** effect? If yes → **ARMAX**.

---

## Slide 114 — Choice of regressors: ARMAX vs. ARMA

**Slide (corrected)**
- **ARMAX**: the main measurable inputs (rain, wind, car traffic, which is controllable) are modelled explicitly; the non-measurable ones go into one noise model.
- **ARMA**: all inputs are treated as unmeasured noise (disturbances).

**⚠️ Errata**
- Title says "ARMAX vs **ARX**", but the comparison on the slide is **ARMAX vs ARMA**.

---

## Slide 115 — Trade-off between ARMA and ARMAX

**Slide (corrected)**
| | Time series (ARMA) | I/O system (ARMAX) |
|---|---|---|
| Simplicity | **simpler**: no measurement except $y(t)$ | **more complex**: bigger model, more signals to measure |
| Prediction quality | **lower**: less information (only the past of $y$) | **higher**: more measured inputs = more information |
| Control | no | **yes**, if there are controllable inputs |

---

# 📌 Chapter 2 — Key exam questions (theory)
1. Define ARMA$(n,m)$, MA, AR. When is an ARMA process stationary? Give the TF and the spectrum.
2. Define the all-pass filter and prove $|T(e^{j\omega})| = 1$. Define the canonical representation and explain the role of each of its four conditions.
3. **Derive the optimal $k$-step predictor of an ARMA process** (long division, predictor from noise, predictor from data). Give the error and its variance. The case $k = 1$.
4. Properties of the prediction-error variance as a function of $k$; ESR.
5. PEM: definition of $J_N(\theta)$, why one-step prediction, the three types of optimisation problems.
6. **Least squares for AR/ARX**: derive the normal equations and the explicit solution; uniqueness condition.
7. ARMA/ARMAX identification: why it is non-quadratic; Newton and quasi-Newton (Gauss–Newton); local minima.
8. Order selection: why training error alone fails, cross-validation, under-/over-fitting, whiteness test.
9. **Derive the $k$-step predictor of an ARMAX model.** Why is $k = 1$ general enough? When should you use ARMA vs. ARMAX?
