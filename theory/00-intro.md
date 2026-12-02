# 0 — Introduction to MIDA Part 2

> Original slides: [`slides/original/00-intro.pdf`](../slides/original/00-intro.pdf) (12 slides)
>
> Each slide below has three parts: **Slide (corrected)** is the cleaned-up content, **⚠️ Errata** lists what is wrong in the original, and **Explanation** is the written study material.

---

## Slide 1 — Title: *MIDA – Model Identification and Data Analysis, Part 2*

**Slide (corrected)**
- Subtitle: *Black-box approaches for modeling and variable estimation.*
- Picture: a car with sensors produces measured signals $s(t)$, which feed a **black-box (data-driven) model** that outputs an estimate $\hat y(t)$ of a variable of interest.
- The black-box model is trained by **supervised learning** on recorded input/output data $u(t), y(t)$.

**Explanation**
The whole course is about two closely related things:
1. **Building models from data** (system identification): find a mathematical model of a dynamic system using measured inputs and outputs instead of physics.
2. **Estimating variables that are not measured** (state sensing, *virtual sensing*, *software sensing*): compute $\hat y(t)$ from signals $s(t)$ that *are* measured.

"Black-box" means we do not care about the physics inside the box. We only want the input→output behaviour to be reproduced well.

---

## Slide 2 — Course organisation and exam

**Slide (corrected)**
| | Content |
|---|---|
| **MIDA 1** | General introduction to statistical learning, with a focus on dynamic systems |
| **MIDA 2** | Focus on **control-oriented learning**: (i) system identification/modeling with a black-box approach; (ii) variable estimation (state sensing / virtual sensing) |

Together, MIDA 1 and MIDA 2 form one machine-learning course (lecturers: Sergio Savaresi, Giulio Panzani).

**Exam: two parts**, MIDA 1 (1 h 10 min) and MIDA 2 (1 h 10 min). Each part has **2 exercises + 2 theory questions**.

**Explanation**
This repo covers MIDA 2 only. Because each part has two theory questions, you need to be able to *derive* and *explain* the main results, not only apply them. The theory chapters here are written with that in mind: every important derivation is spelled out.

---

## Slide 3 — Reference example: ABS for a car (block diagram)

**Slide (corrected)**
$$
u(t) = V(t)\ \longrightarrow\ \boxed{\text{Car dynamics (vehicle + wheels)}}\ \longrightarrow\ y(t) = \lambda(t)
$$
- **Input** $u(t) = V(t)$: voltage applied to the electric motor of the brake actuator.
- **Output** $y(t) = \lambda(t)$: longitudinal **wheel slip**.

**Explanation**
The ABS (Anti-lock Braking System) is the running example of the course. The thing we can act on is the voltage of the brake actuator's e-motor. The thing we want to control is the wheel slip. Everything between them (motor, hydraulics, wheel, tyre, vehicle) is "the system".

---

## Slide 4 — Longitudinal wheel slip

**Slide (corrected)**
$$
\lambda(t) = \frac{v(t) - \omega(t)\,R}{v(t)}, \qquad 0 \le \lambda(t) \le 1
$$
- $v(t)$: longitudinal speed of the vehicle (wheel centre); $\omega(t)$: angular speed of the wheel; $R$: wheel radius.
- $F_x(t)$: longitudinal friction force between tyre and ground, which brakes the car.
- $\lambda$ is **dimensionless**: $\lambda = 0$ means the wheel is **free-rolling** ($\omega R = v$); $\lambda = 1$ means the wheel is **locked** ($\omega = 0$ while $v > 0$).

**Explanation**
$\omega R$ is the speed of the tyre's contact point relative to the wheel centre. If it equals the vehicle speed, there is no sliding. When you brake, the wheel slows down more than the car, so $\omega R < v$ and the slip grows. The definition above is the **braking** slip. In braking, $0 \le \omega R \le v$, which is why $\lambda \in [0,1]$.

---

## Slide 5 — Longitudinal tyre force vs. slip

**Slide (corrected)**
- The curve $F_x(\lambda)$ grows from 0, reaches a **peak** at $\lambda = \bar\lambda$, then decreases towards $\lambda = 1$.
- **Stable region** $0 \le \lambda < \bar\lambda$: more slip gives more braking force.
- **Unstable region** $\bar\lambda < \lambda \le 1$: more slip gives *less* braking force, so the wheel tends to lock.
- $\bar\lambda$ is the **best performance point**: maximum braking force, on the boundary between stability and instability.

**Explanation**
This is why ABS exists. Beyond the peak there is positive feedback: more brake torque → more slip → less friction force → the wheel decelerates even faster → it locks. A locked wheel gives less braking force *and* no lateral force, so the car can't be steered. Typical $\bar\lambda$ on dry asphalt is about 0.1–0.2.

---

## Slide 6 — ABS: control when the driver overshoots the peak

**Slide (corrected)**
$$
\bar\lambda\ (\text{desired slip}) \to \boxed{\text{ABS control algorithm}} \xrightarrow{\ V(t)\ } \boxed{\text{System (vehicle + wheels)}} \to \lambda(t)
$$
with feedback of $\lambda(t)$ to the controller.
- **Why ABS is needed**: if the driver asks for more slip than the optimum (overshoots the peak of $F_x$), the tyre enters the unstable region and the wheel locks.
- **Model-based design**: to design the ABS controller we need a model of the system. **Key question: how do we model the dynamics from $V(t)$ to $\lambda(t)$?**

**⚠️ Errata**
- The original calls the control input $v(t)$. That clashes with the vehicle speed $v(t)$ in the slip formula. The input is the actuator voltage $V(t)$ (or, equivalently, the brake pressure/torque). The same mix-up appears on slides 7 and 8.

**Explanation**
This slide motivates the first half of the course: you need a **model** to design a controller. The rest of the intro shows the two ways to get one.

---

## Slide 7 — Multi-domain modeling of vehicle dynamics

**Slide (corrected)**
The chain from $V(t)$ to $\lambda(t)$ crosses several physical domains:

| Block | Dynamics | Domain |
|---|---|---|
| Electric motor | current dynamics in the e-motor | **E** (electrical) |
| Motor position / gears | mechanical dynamics of the drivetrain | **M** (mechanical) |
| Braking hydraulics | hydraulic dynamics of the actuator (pressure) | **H** (hydraulic) |
| Wheel | rotational dynamics of the wheel | **M** |
| Tyre | tyre force dynamics (relaxation) | **M** |
| Vehicle body | longitudinal dynamics of the vehicle | **M** |

It is a **multi-domain (E, H, M) modeling problem**. There are at least two ways to solve it: detailed physical (white-box) modeling, or data-driven (black-box / grey-box) modeling.

**⚠️ Errata**
- Input labelled $v(t)$; it should be $V(t)$ (see slide 6).

**Explanation**
Writing a first-principles model for every block is possible, but slow. It needs many parameters (motor constants, hydraulic volumes, tyre stiffness...), which are hard to measure. This motivates the black-box alternative.

---

## Slide 8 — Two modeling approaches: white-box vs. black-box

**Slide (corrected)**

**1. White-box modeling**: the model comes from first principles, e.g.
$$
\begin{cases}
m\,\dot v = \sum F = -F_x \quad &\text{(vehicle longitudinal dynamics, Newton)}\\
J\,\dot\omega = R\,F_x - T_b \quad &\text{(wheel rotational dynamics, } T_b \text{ = brake torque)}\\
\ \vdots & \text{(motor, hydraulics, ...)}
\end{cases}
$$

**2. Black-box modeling**: run an **experiment** → collect **data** → **learn** the model from the data.
- Input $u(t) = V(t)$ (e.g. brake voltage/pressure), usually a rich random-like signal. Output $y(t) = \lambda(t)$.
- Samples $t = 1, 2, \dots, N$, sampling time $\Delta$ (e.g. 5 ms), number of data points $N$.

**⚠️ Errata**
- The original writes "$R\cdot\dot\omega = V$". That is not a physical law. The rotational dynamics of the wheel are $J\dot\omega = R F_x - T_b$ (inertia × angular acceleration = tyre torque − brake torque).
- "$m\cdot a = \sum F$" is fine. For braking, $\sum F = -F_x$ (ignoring aerodynamic drag and rolling resistance).
- Input called $v(t)$; it should be $V(t)$ or $u(t)$.

**Explanation**
| | White-box | Black-box |
|---|---|---|
| Based on | physics, first principles | measured data |
| Needs | knowledge of the system + parameter values | an experiment that is "informative" enough |
| Result | physically interpretable model | input-output model, parameters have no physical meaning |
| Typical cost | long modeling time | quick, but needs data and validation |

Grey-box (chapter 2.6) is the mix of the two: a physical structure with some parameters estimated from data.

---

## Slide 9 — Second problem: state sensing / variable estimation

**Slide (corrected)**
- The slip $\lambda(t) = \dfrac{v(t) - \omega(t)R}{v(t)}$ needs $\omega(t)$ (easy: wheel **encoder**) and $v(t)$ (hard: from **GPS** or optical sensors).
- **Limits of direct measurement**: GPS is not always available (tunnels, urban canyons, low coverage). Optical ground-speed sensors are not always available (dirt, weather, occlusions), and they are expensive.
- **So we must estimate** $v(t)$ (and hence $\lambda(t)$), using a model and the signals that *are* measured, e.g. wheel speeds $\omega_1,\dots,\omega_4$, longitudinal acceleration $a_x$, steering angle $\delta$, GPS when available, IMU...
- Block diagram: $V(t) \to$ System $\to \lambda(t)$ (not measurable). The measured signals go into a **state estimator / sensor-fusion** block, which outputs $\hat v(t)$ and therefore $\hat\lambda(t)$.
- **Goal**: estimate the unmeasurable wheel slip $\lambda(t)$ with a model-based observer or a data-driven estimator (sensor fusion).

**⚠️ Errata**
- The estimator output is drawn as "$\hat{\hat v}(t)$" (double hat). It should be $\hat v(t)$, from which $\hat\lambda(t) = (\hat v(t) - \omega(t)R)/\hat v(t)$.
- Input labelled $v(t)$; it should be $V(t)$.

**Explanation**
This is the second big topic of MIDA 2: **software (virtual) sensing**. A variable that we can't measure cheaply or reliably is computed from other measurements. There are two families of solutions, both in the course:
- **model-based** (e.g. the Kalman filter, chapter 2.4): needs a model of the system;
- **black-box** (chapter 2.5): learn the map from measured signals to the variable directly from data, using a training set where the variable *was* measured (e.g. with an expensive sensor during testing).

---

## Slide 10 — Summary of a general control architecture (e.g. ABS)

**Slide (corrected)**
$$
\underbrace{\text{Reference calculation \& planning}}_{\text{e.g. desired slip}} \xrightarrow{\bar\lambda} \text{Control algorithm} \xrightarrow{u = V} \text{System (vehicle + wheels)} \xrightarrow{\lambda} \text{output}
$$
**Sensors** measure some variables (e.g. wheel speeds). An estimator turns them into $\hat\lambda$, which is fed back to the controller.

This course focuses on:
1. **System modeling**: modeling the vehicle and its subsystems.
2. **State sensing / variable estimation**: estimating relevant variables from available sensors.

Approaches: model-based (Kalman filter, observers) and black-box / machine learning (data-driven models).

**⚠️ Errata**
- The control input is written as the Greek letter $\nu$. It should be $u$ (= $V$, the actuator voltage). Also, the fed-back signal $\hat\lambda$ comes from an *estimation* block that uses the sensor measurements, not straight from the sensors.

**Explanation**
Every modern control system has these blocks: **planning** (what we want), **control** (how to get it), **plant**, **sensing/estimation** (what is happening). MIDA 2 gives you the tools for the *model* of the plant, which control design needs, and for the *estimation* block.

---

## Slide 11 — End-to-end AI for control: main idea

**Slide (corrected)**
- **Goal**: use AI to learn *end-to-end* the map from sensor measurements $s(t)$ to the control action $u(t)$, replicating an existing (good) controller.
- **Training (data collection)**: record sequences while the system works correctly (e.g. with a well-designed controller). Dataset: $\{s(t), u(t), y(t)\}$ with good control performance.
- **Supervised learning (end-to-end)**.
- **Deployment**: the trained model maps $s(t)$ directly to $u(t)$ and replaces the controller.

**Explanation**
This is the extreme form of the black-box idea: learn the controller itself, not the plant model or the estimator. It is powerful, but:
- it can only be as good as the controller it imitates (or the behaviour in the data);
- closed-loop **stability guarantees** are hard to obtain;
- the training data must cover every operating condition the controller will meet.

This is why the course focuses on the *components* (model identification, state estimation), which are better understood and easier to certify.

---

## Slide 12 — Course outline

**Slide (corrected)**
| # | Topic | Approach | Model domain | Signal domain |
|---|---|---|---|---|
| 2.1 | Black-box system identification | Non-parametric | State-space (SS) | Time |
| 2.2 | Black-box system identification | Parametric | Transfer function (TF) | Time |
| 2.3 | Black-box system identification | Parametric | Transfer function (TF) | Frequency |
| 2.4 | State sensing (model-based, in feedback) | Model-based (e.g. Kalman filter) | State-space (SS) | Time |
| 2.5 | State sensing | Black-box, including AI and Transformers | State-space (SS) | Time |
| 2.6 | Grey-box modeling and state sensing | | | |

**Explanation**
How the chapter files in this repo map onto the outline:
- `01-chapter1.md` → **2.1** (subspace / state-space identification from data)
- `02-chapter2.md` → **2.2** (parametric identification in the time domain)
- `04-chapter4.md` → **2.4** (Kalman filter)
- `05-chapter5.md` → **2.5** (black-box software sensing)
- Chapter 2.3 (frequency domain) and 2.6 (grey-box) are not in the slide set yet.
