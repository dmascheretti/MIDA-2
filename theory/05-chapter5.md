# Chapter 5 (2.5) — Black-box variable estimation and SW-sensing

> Original slides: [`slides/original/05-chapter5.pdf`](../slides/original/05-chapter5.pdf) (14 slides)
>
> Format per slide: **Slide (corrected)** · **⚠️ Errata** (only where the original has mistakes) · **Explanation**.

---

## Slide 1 — Chapter title

**Slide (corrected)**
*Chapter 5 — Black-box variable estimation and SW-sensing.* Measured data $y(t)$ (and $u(t)$) → **black-box estimator** → estimated variable $\hat x(t)$.

---

## Slide 2 — Recap of the KF approach (chapter 2.4)

**Slide (corrected)**
In chapter 2.4 we built a SW sensor based on a **given** system model. Main features of the KF approach:
- a **white-box model** is needed as a prerequisite;
- **no training dataset** is needed (in principle);
- it is a **constructive** method using **feedback** on the model;
- in principle it can estimate **totally unmeasurable** states.

---

## Slide 3 — Can we estimate $\hat x(t)$ in a different way?

**Slide (corrected)**
**Yes**: with a **black-box** approach we can entirely **reuse** system-identification theory and methods (identification applied to a SW-sensing problem). This chapter focuses only on **schemes/architectures**: the basic algorithm is the same as for black-box system identification.

---

## Slide 4 — Start with LTI systems

**Slide (corrected)**
The system ($u\to G\to(+)\to z^{-1}\to x\to H\to(+)\to y$, with feedback $F$ and noises) is **not available as a model**. We can only measure $u(t)$ and $y(t)$. The SW-sensing algorithm takes $u$, $y$ and returns $\hat x(t)$. We solve this as a **black-box system identification problem**.

---

## Slide 5 — SW-sensing with LTI systems: structure

**Slide (corrected)**
If $\mathcal S$ is LTI, the SW sensor has the structure
$$
\hat x(t\mid t) = \underbrace{S_{ux}(z)}_{\text{TF } u(t-1)\to\hat x(t\mid t)}u(t-1) + \underbrace{S_{yx}(z)}_{\text{TF } y(t)\to\hat x(t\mid t)}y(t)
$$
**Problem**: estimate these TFs from data.
**Training dataset**: $\{u(1..N)\}$, $\{y(1..N)\}$ **and $\{x(1..N)\}$**. This is **supervised learning**: in the training phase we need a dataset that **includes the state measurement** (with physical sensors, e.g. expensive ones used only on a test vehicle). In the **production** phase, the state sensors can be **removed**.

**Explanation**
Why this structure: the steady-state KF in filter form is itself an LTI system with inputs $u$ and $y$ and output $\hat x(t\mid t)$. So the *optimal* estimator does have this form. The black-box approach estimates it directly from data instead of computing it from $F, G, H, V_1, V_2$.

The essential difference from the KF: **here $x$ must be measurable, at least during training.** The KF can estimate states that are never measured.

---

## Slide 6 — Parametric models with system identification

**Slide (corrected)**
$$
\hat x(t\mid t) = S_{ux}(z;\theta)\,u(t-1) + S_{yx}(z;\theta)\,y(t)
$$
$S_{ux}(z;\theta)$ and $S_{yx}(z;\theta)$ are parametric models (e.g. TFs of ARX/ARMAX type) estimated from data with the methods of chapter 2 (PEM, least squares...). It is a **MIMO** identification problem: **2 (vector) inputs**, $u(t)$ and $y(t)$; the **output is the state vector** $x(t)$.

**Explanation — simplest concrete choice (ARX/FIR type)**: for each state component $x_i$,
$x_i(t) = \sum_{k=1}^{n_u}\beta_ku(t-k) + \sum_{k=0}^{n_y}\gamma_ky(t-k) + \text{error}$. This is linear in the parameters, so it is solved by **least squares** exactly as in chapter 2 (the target is $x_i(t)$ instead of $y(t)$).

---

## Slide 7 — From linear to nonlinear systems; graphical notation

**Slide (corrected)**
Now the system is **nonlinear** (with states and disturbances); the SW sensor takes its input and output and gives $\hat x(t\mid t)$.
Graphical notation: plain box = **linear dynamic**; double-border box = **nonlinear static**; hatched double-border box = **nonlinear dynamic** system.

---

## Slide 8 — Architecture #1: recurrent (dynamic) neural networks

**Slide (corrected)**
The most general option: a **recurrent (dynamic) neural network**, with inputs $u(t)$, $y(t)$ and output $\hat x(t\mid t)$.
- **Neuron of a static NN**: $\sigma\big(\sum_ia_i\,\text{in}_i + b\big)$, a nonlinear **static** function.
- **Neuron of a dynamic NN**: the neuron's output is fed back through a delay $z^{-1}$ with weight $c$ and added to the weighted sum: $o(t) = \sigma\big(\sum_ia_i\,\text{in}_i(t) + b + c\,o(t-1)\big)$, a nonlinear **dynamic** function.

**Explanation**
The internal feedback gives the network **memory** (an internal state), so it can represent dynamic systems by itself, without being fed delayed signals explicitly. Modern variants: LSTM, GRU. In the course outline, Transformers (attention over a time window) are the latest alternative.

---

## Slide 9 — Parameters of the dynamic NN

**Slide (corrected)**
The parameters are all the parameters of all the neurons ($a$, $b$, $c$...). They're estimated with the classical supervised parametric pipeline: **dataset → parametric model $\mathcal M(\theta)$ → performance index $J_N(\theta)$ → optimisation**.
A very general and flexible architecture, but **not the most used**, because:
- **training complexity**: the optimisation is very computationally demanding ("optimisation through time", i.e. back-propagation through time);
- **convergence** of training and **asymptotic stability** of the resulting NN are **not guaranteed**.

---

## Slide 10 — Architecture #2: cascade (FIR-like) scheme

**Slide (corrected)**
Split the nonlinear dynamic system into a **cascade** of:
1. a **linear dynamic, fixed** part: tapped delay lines $u(t-1),\dots,u(t-n_u)$ and $y(t), y(t-1),\dots,y(t-n_y)$ (no parameters to learn);
2. a **nonlinear static parametric** function $f(\cdot;\theta)$ (e.g. a static NN), giving $\hat x(t\mid t) = f\big(u(t-1),\dots,u(t-n_u),\ y(t),\dots,y(t-n_y);\ \theta\big)$.

Training focuses on $f(\cdot;\theta)$ only.

**⚠️ Errata**
- The block diagram feeds $f$ with $y(t-1),\dots,y(t-n_y)$ only, but slide 11 counts **$p(n_y+1)$** output inputs. That means **$y(t)$ is included** too, which is correct for a *filter* $\hat x(t\mid t)$ (it should use the current measurement, as in slide 5). The diagram should also show the direct branch $y(t)\to f$.

**Explanation**
This is the nonlinear generalisation of an **FIR / NARX** model (no feedback of the estimate). "Linear dynamic (fixed)" = just delays.

---

## Slide 11 — Training, stability and scalability (Architecture #2)

**Slide (corrected)**
- **Training** only on the nonlinear static part: a standard static regression problem (e.g. a feed-forward NN), simple.
- **Stability is guaranteed by construction**: an FIR-like architecture with **no recursive elements** (bounded inputs → bounded output, if $f$ is bounded/continuous).
- **MIMO**: $u\in\mathbb R^m$, $y\in\mathbb R^p$, $x\in\mathbb R^n$ ⇒
$$
f(\cdot;\theta):\ \mathbb R^{m\,n_u + p\,(n_y+1)}\to\mathbb R^n
$$
- ⚠️ **Critical aspect**: the input dimension of the NN can be **very high**. To capture slow dynamics without feedback you need long delay lines ($n_u, n_y$ large), so you need many parameters and much more data (curse of dimensionality).

---

## Slide 12 — Architecture #3: cascade with a recursive (IIR-like) scheme

**Slide (corrected)**
As in #2, but the static function is **also** fed with **past values of the state**: $x(t-1),\dots,x(t-n_x)$:
$$
\hat x(t\mid t) = f\big(u(t-1..t-n_u),\ y(t..t-n_y),\ x(t-1..t-n_x);\ \theta\big)
$$
- **Training**: the **measured** states are used as inputs (available in the training set). This is a static regression ("teacher forcing" / series-parallel configuration).
- **In production**: the state sensors are gone, so the loop must be **closed** and $f$ is fed with its own past estimates $\hat x(t-1\mid t-1), \hat x(t-2\mid t-2),\dots$ (parallel configuration). That makes the scheme **recursive** (IIR-like).

**Explanation**
This is the nonlinear generalisation of an **ARX / IIR** model (NARX with output feedback). The mismatch between training (true past states) and production (estimated past states) is the source of the stability issue on the next slide: errors can accumulate through the loop.

---

## Slide 13 — Advantages of Architecture #3

**Slide (corrected)**
- **#3 vs. #2**: the delays $n_u$, $n_y$ can be **much smaller** (the memory is carried by the fed-back states), so the input of $f(\cdot;\theta)$ is smaller.
- **#3 vs. #1**: **training is much simpler**: it is the training of a **static** NN.
- **But** #3 can have **stability issues** (like #1) in production.

**Best? It depends...**

**Explanation — summary table**
| | #1 Recurrent NN | #2 FIR-like cascade | #3 IIR-like cascade |
|---|---|---|---|
| Training | hard (through time) | easy (static) | easy (static, teacher forcing) |
| Stability in production | not guaranteed | **guaranteed** | not guaranteed |
| Input dimension | small | **large** | small |
| Linear analogue | state-space / IIR | FIR | ARX / IIR |

---

## Slide 14 — Final comparison: model-based (KF) vs. black-box sensing

**Slide (corrected)**
| | KF (model-based, ch. 2.4) | Black box (ch. 2.5) |
|---|---|---|
| White-box model of $\mathcal S$ needed as a prerequisite | **Yes** | **No** |
| Training dataset needed | (No) in principle; in practice yes, to tune $V_1$, $V_2$ | **Yes** (including measurements of $x$) |
| Interpretability of the SW sensor | **Yes** | **No** |
| Easy re-tuning for similar systems | **Yes** (change the physical parameters) | **No** (a new dataset and re-training are needed) |
| Accuracy of the estimated variable | Good (depends on the quality of the model) | Very good (if the data are representative) |
| Can estimate **physically unmeasurable** variables | **Yes** | **No** (the variable must be measured in the training set) |

**Best? There is no absolute best**: it depends on the specific problem.

**Explanation**
Mixed approaches (**grey-box**, chapter 2.6) combine the two: e.g. a physical model whose unknown parameters are learned from data, or a KF whose model is identified with 4SID.

---

# 📌 Chapter 5 — Key exam questions (theory)
1. How do you build a SW sensor with a black-box approach for an LTI system? Structure $\hat x = S_{ux}u(t-1) + S_{yx}y(t)$; why a training set with measured states is needed.
2. Describe the three nonlinear architectures (recurrent NN, FIR-like cascade, IIR-like cascade), with pros and cons (training, stability, dimension).
3. Compare KF and black-box SW-sensing (the final table): when would you use each?
