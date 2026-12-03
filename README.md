# MIDA 2 — Model Identification and Data Analysis, Part 2

Study material for the **MIDA 2** exam (Politecnico di Milano):

- **`slides/`**: the professor's slides, **corrected** (same slides, same style, only the errors fixed). The list of corrections is in [`slides/README.md`](slides/README.md).
- **`guide/`**: a written **study guide** with the same content organised by topic, with the explanations and derivations needed for the theory questions. Read it on GitHub (formulas render), or open `guide/html/` in a browser.
- **`quiz/`**: one quiz per chapter. **Flashcards**, **multiple choice** and **exam-style exercises** with full solutions (click to reveal).
- **`exams/`**: past exams with official solutions, and a map of which chapter each exercise belongs to.

## Contents

| Chapter | Topic | Slides | Guide | Quiz |
|---|---|---|---|---|
| 0 | Introduction: ABS example, white-box vs. black-box, software sensing, course map | [PDF](slides/00-intro.pdf) | [guide](guide/00-intro.md) | [quiz](quiz/00-intro.md) |
| 2.1 | Non-parametric identification: SS / TF / impulse response, observability & controllability, Hankel matrix, **4SID** | [PDF](slides/01-chapter1.pdf) | [guide](guide/01-chapter1.md) | [quiz](quiz/01-chapter1.md) |
| 2.2 | Parametric identification: ARMA, canonical form, **optimal predictor**, PEM, least squares, ARMAX, model selection | [PDF](slides/02-chapter2.pdf) | [guide](guide/02-chapter2.md) | [quiz](quiz/02-chapter2.md) |
| 2.4 | **Kalman filter**: equations, DRE/ARE, asymptotic theorems, extensions, **EKF**, suspended-seat case study | [PDF](slides/04-chapter4.pdf) | [guide](guide/04-chapter4.md) | [quiz](quiz/04-chapter4.md) |
| 2.5 | Black-box software sensing: LTI case, neural-network architectures, KF vs. black box | [PDF](slides/05-chapter5.pdf) | [guide](guide/05-chapter5.md) | [quiz](quiz/05-chapter5.md) |

Past exams: [`exams/`](exams/README.md) (9 exams, 2023–2026).

Chapters 2.3 (frequency-domain identification) and 2.6 (grey-box) will be added. Some exam theory questions (ETFE, leakage, windowing, coherence) belong to 2.3.

## How to study

1. Read each chapter of the guide; use the corrected slides for a quick review of the formulas.
2. Do the chapter **quiz**: flashcards and multiple choice first, then the exam-style exercises on paper, with full derivations, before opening the solutions.
3. Each guide chapter ends with **Exam theory questions**; the quizzes list which ones were actually asked, and when.
4. Finish with the past exams in `exams/`, under exam conditions (1 h 10 min for MIDA 2: 2 exercises + 2 theory questions).
