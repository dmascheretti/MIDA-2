# Corrected slides

These are the **professor's original slides**, unchanged except for the errors listed below. They were fixed directly on the slide, in the same style. Slide numbers are PDF page numbers.

## [00 · Introduction](00-intro.pdf)

| Slide | Correction |
|---|---|
| 6–9 | Input voltage written consistently as $`V(t)`$ (it was $`v(t)`$, which clashes with the speed $`v`$) |
| 8 | Wheel equation: $`J\cdot\dot\omega = \sum T`$ (was $`R\cdot\dot\omega = V`$) |
| 9 | Estimate written $`\hat v(t)`$ (double hat removed) |
| 10 | Input written $`u`$ (was $`\nu`$) |

## [2.1 · Non-parametric identification (4SID)](01-chapter1.pdf)

| Slide | Correction |
|---|---|
| 1 | Cover Hankel matrix: entries $`\omega(1),\dots,\omega(p+q-1)`$ |
| 6 | Shift operator written $`z^{\pm k}`$ |
| 7 | Transfer-function example written as $`W(z) = y(t)/u(t)`$ (was $`G(t)`$) |
| 14 | $`W(z)`$ (was $`W(t)`$) |
| 16 | Order = degree of the denominator **after cancellations** |
| 21 | FIR: all poles in $`z = 0`$ |
| 22 | $`0`$ instead of $`\varphi`$ |
| 23 | Initial conditions $`x(0) = 0`$, $`y(0) = 0`$ |
| 29 | Entry of $`F`$: $`\tfrac16`$ |
| 33 | Hankel matrix set starts from $`\omega(1)`$ ($`\omega(0)`$ is not in $`\mathcal H`$) |
| 39 | Samples needed: $`\omega(0),\dots,\omega(2n+1)`$, i.e. 10 samples for $`n = 4`$ (was $`2n-1`$) |
| 40 | "'60s–'70s" |
| 46 | Missing transpose on $`\tilde V^\top`$ |
| 52 | "BB-SS model" |
| 57 | Entry of $`\mathcal O_3`$: $`\tfrac1{16}`$; "Controllability"; footer "Savaresi" |
| 58 | $`x_1(t)`$ (was $`x_1(z)`$); footer "Savaresi" |

## [2.2 · Parametric identification (PEM)](02-chapter2.pdf)

| Slide | Correction |
|---|---|
| 8 | White-noise covariance indexed by the lag $`\tau`$ |
| 18, 19 | ARMA(0,1), ARMA(1,0): $`0`$ instead of $`\varnothing`$ |
| 24 | $`\gamma_y(\tau)`$, $`\tau\in\mathbb Z`$ |
| 27 | Optimal prediction $`\hat y(N+k\mid N)`$ |
| 38 | Title: $`k`$-step-ahead prediction error |
| 40 | $`C(z)`$ (was $`C(t)`$) |
| 42 | Error depends on $`e(t),\dots,e(t-K+1)`$ |
| 45 | $`\eta(t) = \tfrac32e(t-1)`$ |
| 50 | $`ESR = 27/28 \approx 0.96`$ (96%) |
| 51 | PSD: $`\lvert\cdot\rvert^{\mathbf 2}\lambda^2`$ (missing square) |
| 52 | "zeros and/or poles **on the** unit circle" |
| 58 | Recursive predictor uses $`\hat y(t-1\mid t-2)`$ |
| 59 | $`0`$ instead of $`\varnothing`$; initial prediction $`\hat y(1\mid0) = 0`$ |
| 61 | $`y(1)`$ |
| 69 | Model class $`\mathcal M(\theta)`$ |
| 77 | $`\tfrac14\sum_{t=2}^{5}`$ |
| 79 | $`\tfrac{39}{128}`$ |
| 90 | Estimate $`\hat\vartheta_{N/2}`$ (hat, not tilde) |
| 107 | $`\hat b_0 = 0`$, $`\hat b_1 = 0`$ |
| 114 | Title "ARMAX vs ARMA" |

## [2.4 · Kalman filter](04-chapter4.pdf)

| Slide | Correction |
|---|---|
| 13 | "prediction" (typo); time-varying matrices $`F(t), G(t)`$ |
| 23 | State estimate output $`\hat x(t\mid t-1)`$ (was $`\tilde x`$) |
| 26 | Model matrices $`\{F, H, G, V_1, V_2, V_{12}\}`$ ($`C_d`$ was undefined) |
| 37 | $`V_{12} = 0`$ |
| 40 | $`F = \begin{bmatrix}a&1\\0&c\end{bmatrix}`$ (second row was wrong); $`V_{12} = 0`$ |
| 43 | Filter gain $`K_0(t) = P(t)H^\top\big(HP(t)H^\top + V_2\big)^{-1}`$ (was $`V_{12}`$ and exponent $`-2`$) |
| 44 | Physical system: true states $`x(t+1)`$, $`x(t)`$ |
| 53 | Sensor measures $`\ddot z_d`$ (cabin bottom) |
| 55 | Input is the acceleration $`u(t) = \ddot z_d(t)`$ |
| 57 | $`D = 0`$ |

## [2.5 · Black-box software sensing](05-chapter5.pdf)

| Slide | Correction |
|---|---|
| 10 | Added the direct branch $`y(t)\to f`$ (the filter uses the current measurement: $`p\,(n_y+1)`$ inputs, as on slide 11) |
