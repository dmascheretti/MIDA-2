# Past exams (MIDA 2, with solutions)

Official exam texts with solutions. Each exam has 2 exercises and 2 theory questions (theory solutions say "see lecture notes": use the guide).

The quizzes in [`quiz/`](../quiz) contain exercises modelled on these exams (each one says which exam it imitates).

| Exam | Exercises | Theory questions |
|---|---|---|
| [2023-09-07](2023-09-07_MIDA2_solutions.pdf) | Stochastic processes: stationarity, canonical form, PSD (**2.2**) · PEM with a wrong model class (**2.2**) | Grey-box identification with the KF (**2.4/2.6**) · Realization TF → SS (**2.1**) |
| [2024-01-16](2024-01-16_MIDA2_solutions.pdf) | MA process: canonical form, PSD, 1-step predictor and its PSD (**2.2**) · KF matrices, ARE, theorem 2, predictor with input (**2.4**) | Coherence function (**2.3**) · ARMAX $`k`$-step predictor, full proof (**2.2**) |
| [2024-02-12](2024-02-12_MIDA2_solutions.pdf) | Scalar KF, TF $`y\to\hat x`$, coloured noise via state extension (**2.4**) · PEM identification (**2.2**) | ETFE and cross-PSD TF estimate (**2.3**) · Factorisation of the Hankel matrix (**2.1**) |
| [2024-06-19](2024-06-19_MIDA2_solutions.pdf) | 4SID from impulse response + PEM on ARX (**2.1, 2.2**) · Stochastic process: covariance, reading a plot, canonical form, PSD (**2.2**) | Grey-box identification with the KF (**2.4/2.6**) · ARMA/ARMAX prediction (**2.2**) |
| [2024-07-17](2024-07-17_MIDA2_solutions.pdf) | Non-stationary process → KF predictor (**2.4**) · Stochastic process: mean, variance, PSD (**2.2**) | SS → TF and SS → IR formulas (**2.1**) · ARMA/ARMAX prediction (**2.2**) |
| [2025-01-09](2025-01-09_MIDA2_solutions.pdf) | Process variance, canonical form, 1-step predictor (**2.2**) · KF matrices, theorems, steady-state predictor (**2.4**) | ESR($`k`$) (**2.2**) · Black-box SW-sensing architectures (**2.5**) |
| [2025-02-13](2025-02-13_MIDA2_solutions.pdf) | 4SID: Hankel matrix, order, TF, hidden modes (**2.1**) · PEM from a covariance function, PSD (**2.2**) | KF extensions: multi-step, exogenous input, time-varying (**2.4**) · ETFE and leakage (**2.3**) |
| [2026-01-21](2026-01-21_MIDA2_solutions.pdf) | 4SID realization + output process class (**2.1**) · Single-noise description, PSD, PEM model comparison (**2.2**) | Windowing in frequency-domain identification (**2.3**) · EKF algorithm (**2.4**) |
| [2026-02-11](2026-02-11_MIDA2_solutions.pdf) | KF with an unobservable state; DRE graphical convergence (**2.4**) · Process with non-zero mean from a plot; Hankel order reduction (**2.2, 2.1**) | Black-box SW-sensing architectures #2/#3 (**2.5**) · $`k`$-step error variance and ESR (**2.2**) |

## Most frequent topics

- **Kalman filter** (in almost every exam): matrices $`F, H, G, D, V_1, V_2, V_{12}, \Gamma`$; which theorem applies; solve the ARE; $`\bar K`$; steady-state predictor; unobservable / unexcited states; DRE convergence plot; non-stationary processes; coloured noise.
- **Stochastic processes and prediction**: stationarity, canonical form (all-pass filter, delays, monic), PSD sketch, mean and variance (also with non-zero mean), 1-step and $`k`$-step predictors, error variance, ESR.
- **PEM**: identification with a model class that does (or doesn't) contain the system; compare $`\hat\lambda^2`$.
- **4SID**: Hankel matrix, order, realization; order lower than expected because of hidden (unreachable/unobservable) modes.
- **Theory**: ARMAX $`k`$-step proof, ESR, EKF, KF extensions, grey-box with KF, SW-sensing architectures, SS↔TF↔IR, Hankel factorisation.

Frequency-domain identification (ETFE, leakage, windowing, coherence) belongs to chapter **2.3**, which is not in this repo yet.
