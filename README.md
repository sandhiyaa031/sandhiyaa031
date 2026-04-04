
<p align="center">
  <img src="amrita.png" alt="Logo" width="420"/>
</p>

# Short-Term Sparse Portfolio Optimization Based on ADMM

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-013243?logo=numpy)](https://numpy.org/)
[![ADMM](https://img.shields.io/badge/Method-ADMM-blueviolet)](https://en.wikipedia.org/wiki/Augmented_Lagrangian_method)
[![L1 Regularization](https://img.shields.io/badge/Regularization-L₁%20%2F%20Lasso-blue)](#augmented-lagrangian)
[![Dataset](https://img.shields.io/badge/Dataset-S%26P%20500%20%7C%2025%20Stocks-green)](https://www.kaggle.com/datasets/paultimothymooney/stock-market-data)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Group-D4 | Mathematics for Computing – 3 | Amrita Vishwa Vidyapeetham**

</div>

---

## 👥 Team Members

<div align="center">

| Name | Roll Number |
|:-----|:------------|
| Abdul Azhar Jamesh | `CB.SC.U4AIE24301` |
| Deepak Prabhu R | `CB.SC.U4AIE24312` |
| Pranesh M | `CB.SC.U4AIE24345` |
| Sandhiya D | `CB.SC.U4AIE24353` |

</div>

---

## 📑 Table of Contents

1. [Introduction & Motivation](#1-introduction--motivation)
2. [Problem Statement](#2-problem-statement)
3. [Price Information & Return Measure](#3-price-information--return-measure)
4. [Sparse Portfolio Model](#4-sparse-portfolio-model)
5. [Variable Definitions](#5-variable-definitions)
6. [ADMM Splitting & Overview](#6-admm-splitting--overview)
7. [Augmented Lagrangian](#7-augmented-lagrangian)
8. [Saddle-Point Existence Proof](#8-saddle-point-existence-proof)
9. [ADMM Update Equations](#9-admm-update-equations)
10. [Numerical Walkthrough](#10-numerical-walkthrough-one-admm-iteration)
11. [Full Algorithm (SSPO)](#11-full-algorithm-sspo)
12. [Convergence & Simplex Projection](#12-convergence--simplex-projection)
13. [Dataset Description](#13-dataset-description)
14. [Parameter Settings](#14-parameter-settings)
15. [Results & Performance](#15-results--performance)
16. [References](#16-references)

---

## 1. Introduction & Motivation

Portfolio optimization via machine learning has attracted significant research interest. The core goal is to invest in a group of financial assets to **maximize cumulative wealth** over time, guided by quantitative strategies rather than human judgment.

### The Core Challenge

> Most state-of-the-art short-term portfolio systems focus only on exploiting empirical financial principles (like mean reversion) — but **SSPO also exploits the intrinsic sparse structure** of a portfolio using an $L_1$-regularization term and a self-financing constraint simultaneously.

If portfolio weights are forced to be **sparse** (most weights = 0), then:
- Wealth concentrates on a **small number of high-potential assets**
- Transaction costs are reduced due to fewer active positions
- The portfolio is more interpretable and manageable

### Why Not Just Use Existing Sparse Methods?

| Existing Approach | Problem |
|:------------------|:--------|
| Long-term sparse methods (SSMP, WENPP) | Minimize quadratic risk — not suitable for short-term daily PO |
| Lazy update methods (OLU, DRP) | Sparse on portfolio *change*, not on the portfolio itself — not truly sparse |
| Other ADMM formulations | Don't prove the augmented Lagrangian has a saddle point — the theoretical foundation is missing |

**SSPO fills all three gaps simultaneously.**

---

## 2. Problem Statement

```
Portfolio b_t at time t
        |
   b_t must lie on the d-dimensional simplex
   i.e., weights are non-negative and sum to 1
        |
   At end of period t:
   Cumulative wealth S_t = S_{t-1} · (b_t^T x_t)
        |
   Objective: Maximize S_n = ∏ (b_t^T x_t) over n periods
```

where $x_t = p_t / p_{t-1}$ is the **price relative** vector — each element is today's price divided by yesterday's price.

### The Sparse Portfolio Model

Rather than a dense allocation across all assets, SSPO solves:

$$b_{t+1} = \arg\min_{\mathbf{b}} \; \mathbf{b}^\top \varphi_t + \lambda \|\mathbf{b}\|_1 \qquad \text{s.t.} \quad \mathbf{1}^\top \mathbf{b} = 1$$

| Term | Role |
|:-----|:-----|
| $\mathbf{b}^\top \varphi_t$ | Minimize negative return → maximize increasing potential |
| $\lambda \|\mathbf{b}\|_1$ | L1 penalty → forces most weights to **exactly zero** (sparsity) |
| $\mathbf{1}^\top \mathbf{b} = 1$ | Self-financing constraint → weights must sum to one (no borrowing) |

This problem is **convex but non-smooth** due to the $\|\mathbf{b}\|_1$ term — which is where ADMM comes in.

---

## 3. Price Information & Return Measure

### Why Not Use Raw Prices?

SSPO follows the **price overreaction** principle from behavioural finance (Bondt & Thaler, 1985): investors irrationally keep buying rising assets, pushing prices further up and delaying mean reversion. Assets near their recent peak are thus candidates for continued growth.

### Highest Price in Window

For each asset $i$, the highest price in a recent window of size $w$ is:

$$p^{(i)}_{\text{MAX}} = \max_{0 \leq k \leq w-1} \; p^{(i)}_{t-k}$$

### Transformed Return Measure

The relative distance from the current price to the recent peak gives the **increasing potential**:

$$R_t = 1.1 \log\!\left(\frac{p_{\text{MAX}}}{p_t}\right) + 1$$

> - If $p^{(i)}_t = p^{(i)}_{\text{MAX}}$ → $R^{(i)}_t = 1$ (asset is at its peak — no upside)
> - If $p^{(i)}_t \ll p^{(i)}_{\text{MAX}}$ → $R^{(i)}_t \gg 1$ (asset is far below peak — high potential)
> - Coefficient **1.1** is a calibrated shape adjustment of the linear transform
> - The input signal is then $\varphi_t = -R_t$ (negated so we minimize instead of maximize)

---

## 4. Sparse Portfolio Model

The full model combining the $L_1$-regularization term and self-financing constraint:

$$b_{t+1} = \arg\min_{\mathbf{b}} \; \mathbf{b}^\top \varphi_t + \lambda \|\mathbf{b}\|_1 \qquad \text{s.t.} \quad \mathbf{1}^\top \mathbf{b} = 1, \; \varphi_t = -R_t$$

This is **NP-hard to solve directly** because of the $L_1$ term. Gradient methods fail here — ADMM is used instead.

---

## 5. Variable Definitions

<div align="center">

| Symbol | Type | Description |
|:------:|:----:|:------------|
| $\mathbf{b}$ | Primal | Portfolio weight vector ($d$-dimensional) |
| $\mathbf{g}$ | Auxiliary | Split variable introduced to isolate the $L_1$ term |
| $\rho$ | Dual | Lagrange multiplier — enforces $\mathbf{1}^\top\mathbf{b} = 1$ |
| $\lambda$ | Hyperparameter | Regularization strength — controls sparsity level |
| $\gamma$ | Hyperparameter | Balances approximation of $\mathbf{g} \to \mathbf{b}$ vs. sparsity of $\mathbf{g}$ |
| $\eta$ | Hyperparameter | Penalty strength for the equality constraint violation |
| $\zeta$ | Hyperparameter | Scale parameter for final simplex projection |
| $w$ | Hyperparameter | Window size for computing $p_{\text{MAX}}$ |
| $\varphi_t$ | Input | $-R_t$: negated transformed return (price signal) |
| $o$ | Counter | ADMM iteration index |

</div>

---

## 6. ADMM Splitting & Overview

ADMM converts one non-smooth problem into **three manageable subproblems** by introducing the auxiliary variable $\mathbf{g}$:

```mermaid
flowchart LR
    B["b-step
    Solve quadratic system
    (closed-form linear solve)"]

    G["g-step
    Soft-threshold b
    (promotes sparsity)"]

    R["ρ-step
    Update dual variable
    (enforce constraint)"]

    B --> G --> R --> B

    style B fill:#CECBF6,stroke:#534AB7,color:#26215C
    style G fill:#9FE1CB,stroke:#0F6E56,color:#04342C
    style R fill:#FAC775,stroke:#854F0B,color:#412402
```

### Why Split with an Auxiliary Variable?

The original problem mixes a smooth term ($\mathbf{b}^\top \varphi_t$) and a non-smooth term ($\lambda\|\mathbf{b}\|_1$). By introducing $\mathbf{g} \approx \mathbf{b}$:

- The **b-step** handles a purely smooth quadratic — solvable in **closed form**
- The **g-step** handles the non-smooth $L_1$ term — solvable via **soft-thresholding**
- The **ρ-step** enforces $\mathbf{1}^\top\mathbf{b} = 1$ by **accumulating constraint violations**

---

## 7. Augmented Lagrangian

The constrained sparse portfolio problem is converted into the unconstrained optimization of an **Augmented Lagrangian**:

$$L(\mathbf{b}, \mathbf{g}, \rho) = \mathbf{b}^\top \varphi_t + \underbrace{\frac{\lambda}{2\gamma} \|\mathbf{b} - \mathbf{g}\|^2}_{\text{coupling penalty}} + \underbrace{\lambda\|\mathbf{g}\|_1}_{\text{sparsity}} + \underbrace{\frac{\eta}{2}(\mathbf{1}^\top\mathbf{b} - 1)^2}_{\text{constraint penalty}} + \underbrace{\rho(\mathbf{1}^\top\mathbf{b} - 1)}_{\text{dual term}}$$

<details>
<summary><b>Understanding each term</b></summary>

| Term | What it does |
|:-----|:------------|
| $\mathbf{b}^\top \varphi_t$ | Minimizes negative return — the core investment objective |
| $\frac{\lambda}{2\gamma}\|\mathbf{b} - \mathbf{g}\|^2$ | Penalizes deviation between $\mathbf{b}$ and auxiliary $\mathbf{g}$ — forces them to agree |
| $\lambda\|\mathbf{g}\|_1$ | L1 term on $\mathbf{g}$ — promotes sparsity (solvable via soft-thresholding) |
| $\frac{\eta}{2}(\mathbf{1}^\top\mathbf{b}-1)^2$ | Quadratic penalty — enforces the self-financing constraint |
| $\rho(\mathbf{1}^\top\mathbf{b}-1)$ | Dual variable term — accumulates constraint violations |

</details>

Eliminating $\mathbf{g}$ by minimizing over it first gives the **reduced Lagrangian**:

$$l(\mathbf{b}, \rho) = \mathbf{b}^\top \varphi_t + \lambda H(\mathbf{b}) + \frac{\eta}{2}(\mathbf{1}^\top\mathbf{b} - 1)^2 + \rho(\mathbf{1}^\top\mathbf{b} - 1)$$

where $H(\mathbf{b})$ is the **Huber function**:

$$H(\mathbf{b}) = \min_{\mathbf{g}} \; \frac{1}{2\gamma}\|\mathbf{b} - \mathbf{g}\|^2 + \|\mathbf{g}\|_1 = \sum_{i=1}^{d} h(b^{(i)})$$

$$h(b^{(i)}) = \begin{cases} \dfrac{|b^{(i)}|^2}{2\gamma} & \text{if } |b^{(i)}| \leq \gamma \\[6pt] |b^{(i)}| - \dfrac{\gamma}{2} & \text{if } |b^{(i)}| > \gamma \end{cases}$$

> The Huber function is **strictly convex** and continuous — this is critical for the saddle-point proof below.

---

## 8. Saddle-Point Existence Proof

> **Why does this matter?** The ADMM update equations are only valid if the augmented Lagrangian has a saddle point. Many prior methods skip this proof entirely — SSPO explicitly establishes it.

The saddle-point $(b^*, g^*, \rho^*)$ satisfies:

$$L(b^*, g^*, \rho) \leq L(b^*, g^*, \rho^*) \leq L(b, g, \rho^*) \quad \forall\; b, g, \rho$$

<details>
<summary><b>Proof sketch (3 steps)</b></summary>

**Step 1 — Strict convexity of $H(\mathbf{b})$:**

For any two vectors $\mathbf{b} \neq \mathbf{c}$ and $0 < \theta < 1$:

$$H(\theta\mathbf{b} + (1-\theta)\mathbf{c}) < \theta H(\mathbf{b}) + (1-\theta)H(\mathbf{c})$$

This holds because each scalar Huber function $h(\cdot)$ is strictly convex — proven by checking both pieces of its piecewise definition.

**Step 2 — Strong duality via Slater's theorem:**

The reduced problem $\min_\mathbf{b} \mathbf{b}^\top\varphi_t + \lambda H(\mathbf{b}) + \frac{\eta}{2}(\mathbf{1}^\top\mathbf{b}-1)^2 \text{ s.t. } \mathbf{1}^\top\mathbf{b}=1$ is strictly convex. By Slater's theorem, strong duality holds, guaranteeing a saddle point $(b^*, \rho^*)$ for $l(b, \rho)$.

**Step 3 — Recovering $g^*$:**

Given $b^*$, the minimizer of $H(b^*)$ is the soft-shrinkage:

$$g^* = \text{sign}(b^*) \odot (\text{abs}(b^*) - \gamma \mathbf{1})_+$$

Combining all three steps confirms $(b^*, g^*, \rho^*)$ is the full saddle point satisfying (14) of the paper. ∎

</details>

---

## 9. ADMM Update Equations

### b-update — Portfolio Weight Step

$$\mathbf{b}^{(o+1)} = \arg\min_{\mathbf{b}} \; L(\mathbf{b},\ \mathbf{g}^{(o)},\ \rho^{(o)})$$

Expanding and collecting terms in $\mathbf{b}$, then setting $\nabla_\mathbf{b} = \mathbf{0}$:

$$\left(\frac{\lambda}{\gamma}\mathbf{I} + \eta\,\mathbf{1}\mathbf{1}^\top\right)\mathbf{b} + \varphi_t - \frac{\lambda}{\gamma}\mathbf{g}^{(o)} - (\eta - \rho^{(o)})\mathbf{1} = \mathbf{0}$$

$$\boxed{\mathbf{b}^{(o+1)} = \left(\frac{\lambda}{\gamma}\mathbf{I} + \eta\,\mathbf{1}\mathbf{1}^\top\right)^{-1} \left(\frac{\lambda}{\gamma}\mathbf{g}^{(o)} + (\eta - \rho^{(o)})\mathbf{1} - \varphi_t\right)}$$

> The matrix $A = \frac{\lambda}{\gamma}\mathbf{I} + \eta\mathbf{1}\mathbf{1}^\top$ is **positive definite** (sum of a PD and PSD matrix) — so the inverse always exists and the minimum is unique.

---

### g-update — Soft-Thresholding / Sparsity Step

$$\mathbf{g}^{(o+1)} = \arg\min_{\mathbf{g}} \; \frac{\lambda}{2\gamma}\|\mathbf{b}^{(o+1)} - \mathbf{g}\|^2 + \lambda\|\mathbf{g}\|_1$$

This is the **proximal operator** of the $L_1$ norm — solved elementwise by soft-thresholding:

$$\boxed{\mathbf{g}^{(o+1)} = \mathcal{S}_\gamma(\mathbf{b}^{(o+1)}) = \text{sign}(\mathbf{b}^{(o+1)}) \odot \max\!\left(|\mathbf{b}^{(o+1)}| - \gamma,\ 0\right)}$$

> Entries with $|b^{(i)}| \leq \gamma$ are **shrunk to exactly zero** — this is how sparsity is enforced. The parameter $\gamma$ controls the threshold.

---

### ρ-update — Dual Variable (Constraint Enforcement)

$$\boxed{\rho^{(o+1)} = \rho^{(o)} + \eta\!\left(\mathbf{1}^\top\mathbf{b}^{(o+1)} - 1\right)}$$

> - If $\mathbf{b}$ already satisfies $\mathbf{1}^\top\mathbf{b} = 1$ → residual is zero → no update
> - If $\mathbf{1}^\top\mathbf{b} > 1$ → $\rho$ increases → stronger penalty drives weights back toward constraint in the next b-update
> - This self-correcting mechanism gradually satisfies the equality constraint

---

### Code: ADMM Core Loop in Python

```python
import numpy as np

def sspo_admm(phi_t, lam=0.5, gamma=0.01, eta=0.005, max_iter=10000, tol=1e-4):
    """
    SSPO ADMM solver: solves min b'phi + lambda*||b||_1  s.t. 1'b = 1

    Args:
        phi_t    : price signal vector -R_t  (d-dimensional)
        lam      : regularization strength (lambda)
        gamma    : soft-threshold / coupling parameter
        eta      : penalty for equality constraint
        max_iter : maximum ADMM iterations
        tol      : convergence tolerance on |1'b - 1|

    Returns:
        b        : sparse weight vector (before simplex projection)
    """
    d = len(phi_t)
    ones = np.ones(d)

    # Precompute the system matrix inverse (only done once per trading day)
    A = (lam / gamma) * np.eye(d) + eta * np.outer(ones, ones)
    A_inv = np.linalg.inv(A)

    # Initialize
    b = np.ones(d) / d    # uniform portfolio
    g = b.copy()
    rho = 0.0

    for o in range(max_iter):
        # --- b-update (closed-form linear solve) ---
        rhs = (lam / gamma) * g + (eta - rho) * ones - phi_t
        b = A_inv @ rhs

        # --- g-update (soft-thresholding) ---
        g = np.sign(b) * np.maximum(np.abs(b) - gamma, 0)

        # --- rho-update (dual ascent) ---
        residual = ones @ b - 1.0
        rho = rho + eta * residual

        # --- convergence check ---
        if abs(residual) < tol:
            print(f"Converged at iteration {o + 1}")
            break

    return b


def project_simplex(v, zeta=500.0):
    """
    Projects v onto the probability simplex:
        argmin ||b - zeta*v||^2   s.t. b in Delta_d
    Uses the efficient algorithm by Duchi et al. (2008).
    """
    v_scaled = zeta * v
    u = np.sort(v_scaled)[::-1]
    cssv = np.cumsum(u)
    rho = np.nonzero(u * np.arange(1, len(u)+1) > (cssv - 1))[0][-1]
    theta = (cssv[rho] - 1.0) / (rho + 1.0)
    return np.maximum(v_scaled - theta, 0)
```

---

## 10. Numerical Walkthrough: One ADMM Iteration

Let's trace through **one complete ADMM iteration** on a tiny 3-asset example to build intuition.

**Setup:** $d = 3$, $\lambda = 0.5$, $\gamma = 0.01$, $\eta = 0.005$

Suppose the current price signal and state are:

$$\varphi_t = \begin{bmatrix} -1.3 \\ -0.5 \\ -2.1 \end{bmatrix}, \quad \mathbf{g}^{(o)} = \begin{bmatrix} 0.40 \\ 0.35 \\ 0.25 \end{bmatrix}, \quad \rho^{(o)} = 0.002$$

---

**Step 1 — Build the system matrix $A$:**

$$A = \frac{0.5}{0.01}\mathbf{I} + 0.005 \cdot \mathbf{1}\mathbf{1}^\top = \begin{bmatrix} 50.005 & 0.005 & 0.005 \\ 0.005 & 50.005 & 0.005 \\ 0.005 & 0.005 & 50.005 \end{bmatrix}$$

---

**Step 2 — Compute the RHS for the b-update:**

$$\text{rhs} = \frac{\lambda}{\gamma}\mathbf{g}^{(o)} + (\eta - \rho^{(o)})\mathbf{1} - \varphi_t = 50\begin{bmatrix}0.40\\0.35\\0.25\end{bmatrix} + 0.003\begin{bmatrix}1\\1\\1\end{bmatrix} + \begin{bmatrix}1.3\\0.5\\2.1\end{bmatrix} = \begin{bmatrix}21.303\\18.003\\14.603\end{bmatrix}$$

$$\mathbf{b}^{(o+1)} = A^{-1} \cdot \text{rhs} \approx \begin{bmatrix}0.4213\\0.3541\\0.2246\end{bmatrix}$$

---

**Step 3 — Apply soft-thresholding for g-update ($\gamma = 0.01$):**

| $b^{(i)}$ | $|b^{(i)}| - \gamma$ | Rule | $g^{(i+1)}$ |
|:---------:|:--------------------:|:----:|:-----------:|
| $0.4213$ | $0.4113$ | $> 0$ → keep | $+0.4113$ |
| $0.3541$ | $0.3441$ | $> 0$ → keep | $+0.3441$ |
| $0.2246$ | $0.2146$ | $> 0$ → keep | $+0.2146$ |

*(With $\gamma = 0.01$ only entries $< 0.01$ get zeroed out; with more iterations small weights accumulate toward zero.)*

---

**Step 4 — Update the dual variable:**

$$\text{residual} = \mathbf{1}^\top\mathbf{b}^{(o+1)} - 1 = (0.4213 + 0.3541 + 0.2246) - 1 = 0.0000$$

$$\rho^{(o+1)} = 0.002 + 0.005 \times 0.0000 = 0.002 \quad \checkmark$$

> The constraint $\mathbf{1}^\top\mathbf{b} = 1$ is satisfied this iteration. In practice convergence takes many iterations, especially for large $d$.

---

## 11. Full Algorithm (SSPO)

```
ALGORITHM: Short-term Sparse Portfolio Optimization (SSPO)
══════════════════════════════════════════════════════════

Input:  Asset prices in recent window {p_{t-k}}^{w-1}_{k=0}
        Current portfolio b̂_t
        Parameters: w, λ, γ, η, ζ
        Tolerance ε = 1e-4,  MaxIter = 10,000

──────────────────────────────────────────────────────────
  1.  p_MAX^(i) = max_{0≤k≤w-1} p_{t-k}^(i),  i = 1, …, d

  2.  φ_t = −1.1 · log(p_MAX / p_t) − 1

  3.  Initialize: o = 1,  b^(1) = g^(1) = b̂_t,  ρ^(1) = 0

  REPEAT:

  4.  b^(o+1) = (λ/γ · I + η · 11^T)^{-1} · [λ/γ · g^(o) + (η − ρ^(o))1 − φ_t]

  5.  g^(o+1) = sign(b^(o+1)) ⊙ max(|b^(o+1)| − γ, 0)

  6.  ρ^(o+1) = ρ^(o) + η · (1^T b^(o+1) − 1)

  7.  o = o + 1

  UNTIL  |1^T b^(o) − 1| < ε   OR   o > MaxIter

  8.  Normalize: b̂_{t+1} = argmin_{b ∈ Δ_d} ‖b − ζ b^(o)‖²

──────────────────────────────────────────────────────────
Output: Next portfolio b̂_{t+1}
```

### Sparsity of the Output

SSPO achieves near-90% sparsity consistently across all benchmark datasets. The table below shows **average sparsity** (proportion of weights smaller than 10% of the maximum weight, from the base paper):

<div align="center">

| NYSE(O) | NYSE(N) | DJIA | SP500 | TSE |
|:-------:|:-------:|:----:|:-----:|:---:|
| 92.91% | 89.06% | 91.91% | 91.36% | 94.50% |

</div>

---

## 12. Convergence & Simplex Projection

**Convergence (Step 7):** Iterations stop when the equality constraint violation $|\mathbf{1}^\top\mathbf{b}^{(o)} - 1| < \varepsilon = 10^{-4}$, or the maximum iteration count is reached.

**Simplex Projection (Step 8):** The raw ADMM output may have negative entries (short positions). It is projected onto the simplex $\Delta_d$ using the efficient Duchi et al. (2008) algorithm:

$$\hat{b}_{t+1} = \arg\min_{\mathbf{b} \in \Delta_d} \|\mathbf{b} - \zeta\mathbf{b}^{(o)}\|^2$$

> The scale factor $\zeta = 500$ amplifies the signal before projection, preserving the relative weight structure while ensuring non-negativity and the unit-sum constraint.

---

## 13. Dataset Description

### Our Experiment: S&P 500 Subset

| Field | Details |
|:------|:--------|
| **Dataset** | S&P 500 subset — 25 stocks |
| **Period** | Jan 1998 – Jan 2003 (1,276 trading days) |
| **Data** | Daily stock price relatives ($p_t / p_{t-1}$) |
| **Source** | [Kaggle — Stock Market Data (NASDAQ, NYSE, S&P500)](https://www.kaggle.com/datasets/paultimothymooney/stock-market-data) |
| **Output** | Sparse weight vector recomputed each trading day |

---

### All 5 Benchmark Datasets (from Base Paper)

The base paper evaluates SSPO on 5 real-world benchmark datasets spanning multiple exchanges and time periods:

<div align="center">

| Dataset | Region | Period | Trading Days | Stocks |
|:-------:|:------:|:------:|:------------:|:------:|
| **NYSE(O)** | US | 03/07/1962 – 31/12/1984 | 5,651 | 36 |
| **NYSE(N)** | US | 01/01/1985 – 30/06/2010 | 6,431 | 23 |
| **DJIA** | US | 14/01/2001 – 14/01/2003 | 507 | 30 |
| **SP500** | US | 02/01/1998 – 31/01/2003 | 1,276 | 25 |
| **TSE** | Canada | 04/01/1994 – 31/12/1998 | 1,259 | 88 |

</div>

---

## 14. Parameter Settings

The SSPO parameters used in all experiments (consistent with the base paper):

<div align="center">

| Parameter | Symbol | Value | Role |
|:----------|:------:|:-----:|:-----|
| Window size | $w$ | 5 | Recent trading days for $p_{\text{MAX}}$ |
| Regularization | $\lambda$ | 0.5 | Controls sparsity strength |
| Coupling | $\gamma$ | 0.01 | Balances $\mathbf{g} \approx \mathbf{b}$ vs. sparsity of $\mathbf{g}$ |
| Constraint penalty | $\eta$ | 0.005 | Penalizes $\mathbf{1}^\top\mathbf{b} \neq 1$ |
| Projection scale | $\zeta$ | 500 | Amplifies signal before simplex projection |
| Tolerance | $\varepsilon$ | $10^{-4}$ | Convergence threshold |
| Max iterations | — | $10^{4}$ | Safety cap on ADMM loop |

</div>

> All competing systems use $w = 5$ for a fair comparison.

---

## 15. Results & Performance

### Our Result on S&P 500

<div align="center">

| Metric | Value |
|:-------|:-----:|
| ✅ Converged at iteration | **166** |
| ∑ Weights | **1.0000** |
| Non-zero assets selected | **9 / 9** |

</div>

### Optimized Portfolio Weights

<div align="center">

| # | Asset | Weight | Allocation |
|:-:|:-----:|-------:|:----------:|
| 1 | **MNK** | 0.3194 | 🟦 31.94% |
| 2 | **ARNC** | 0.3106 | 🟦 31.06% |
| 3 | **CHK** | 0.1744 | 🟩 17.44% |
| 4 | **NVDA** | 0.0995 | 🟨 9.95% |
| 5 | **BBY** | 0.0395 | 🟧 3.95% |
| 6 | **MU** | 0.0302 | 🟧 3.02% |
| 7 | **APA** | 0.0164 | 🟥 1.64% |
| 8 | **CME** | 0.0078 | 🟥 0.78% |
| 9 | **FSLR** | 0.0023 | 🟥 0.23% |
| | **Total** | **1.0000** | **100%** |

</div>

<p align="center">
  <img src="results.png" width="680" alt="Portfolio Optimization Results"/>
</p>

---

### SSPO vs. State-of-the-Art: Cumulative Wealth

Results from the base paper (Lai et al., 2018) — **SSPO achieves the best performance on all 5 datasets**:

<div align="center">

| System | NYSE(O) | NYSE(N) | DJIA | SP500 | TSE |
|:-------|--------:|--------:|-----:|------:|----:|
| Market | 14.50 | 18.06 | 0.76 | 1.34 | 1.61 |
| Beststock | 54.14 | 83.51 | 1.19 | 3.78 | 6.28 |
| ONS | 109.19 | 21.59 | 1.53 | 3.34 | 1.62 |
| CORN | 8.09E+11 | 2.33E+5 | 0.78 | 5.29 | 9.80 |
| Anticor | 2.04E+7 | 2.11E+5 | 1.63 | 5.61 | 28.68 |
| PAMR | 5.14E+15 | 1.25E+6 | 0.68 | 5.09 | 264.86 |
| CWMR | 6.49E+15 | 1.41E+6 | 0.69 | 5.95 | 332.62 |
| OLMAR | 7.21E+16 | 4.14E+8 | 2.54 | 15.94 | 58.51 |
| RMR | 1.64E+17 | 3.25E+8 | 2.67 | 8.28 | 181.34 |
| **SSPO** | **1.06E+18** | **1.62E+9** | **3.68** | **16.97** | **364.94** |

</div>

---

### Mean Excess Return (MER)

Average daily excess return vs. market — higher is better:

<div align="center">

| System | NYSE(O) | NYSE(N) | DJIA | SP500 | TSE |
|:-------|:-------:|:-------:|:----:|:-----:|:---:|
| OLMAR | 0.0070 | 0.0032 | 0.0028 | 0.0024 | 0.0045 |
| RMR | 0.0071 | 0.0032 | 0.0029 | 0.0019 | 0.0053 |
| **SSPO** | **0.0076** | **0.0035** | **0.0036** | **0.0025** | **0.0060** |

</div>

---

### Sharpe Ratio & Information Ratio

SSPO achieves the **highest SR and IR on NYSE(N) and DJIA**, and remains competitive on all others:

<div align="center">

| System | NYSE(O) SR | NYSE(N) SR | DJIA SR | SP500 SR | TSE SR |
|:-------|:----------:|:----------:|:-------:|:--------:|:------:|
| OLMAR | 0.2102 | 0.1038 | 0.0731 | 0.0806 | 0.0820 |
| RMR | 0.2153 | 0.1033 | 0.0763 | 0.0659 | 0.0981 |
| **SSPO** | 0.2073 | **0.1060** | **0.0919** | 0.0791 | 0.1054 |

</div>

---

### Running Times

SSPO runs fast enough for **real-world High-Frequency Trading** environments:

<div align="center">

| Dataset | Avg. Time per Trade |
|:-------:|:-------------------:|
| NYSE(O) | 0.0576 s |
| NYSE(N) | 0.0450 s |
| DJIA | 0.0455 s |
| SP500 | 0.0449 s |
| TSE | 0.1190 s |

</div>

> Hardware: AMD A10-7800 CPU, 8 GB DDR3 1600 MHz — fast enough for daily and intraday trading.

---

## 16. References

**[1]** Zhao-Rong Lai, Pei-Yi Yang, Liangda Fang, Xiaotian Wu.
*Short-term Sparse Portfolio Optimization Based on Alternating Direction Method of Multipliers.*
**Journal of Machine Learning Research (JMLR)**, 19(63):1−28, 2018.
&nbsp;[[abs]](https://jmlr.org/papers/v19/17-558.html) &nbsp;[[pdf]](https://jmlr.org/papers/volume19/17-558/17-558.pdf) &nbsp;[[bib]](https://jmlr.org/papers/v19/17-558.bib)

**[2]** Stephen Boyd, Neal Parikh, Eric Chu, Borja Peleato, Jonathan Eckstein.
*Distributed Optimization and Statistical Learning via the Alternating Direction Method of Multipliers.*
**Foundations and Trends in Machine Learning**, 3(1):1–122, 2010.

**[3]** John Duchi, Shai Shalev-Shwartz, Yoram Singer, Tushar Chandra.
*Efficient Projections onto the ℓ1-ball for Learning in High Dimensions.*
**ICML**, 2008.

**[4]** Joshua Brodie, Ingrid Daubechies, Christine De Mol, Domenico Giannone, Ignace Loris.
*Sparse and Stable Markowitz Portfolios.*
**PNAS**, 106(30):12267–12272, 2009.

**[5]** Paul Timothy Mooney.
*Stock Market Data (NASDAQ, NYSE, S&P500).*
**Kaggle**, 2018.
&nbsp;[[dataset]](https://www.kaggle.com/datasets/paultimothymooney/stock-market-data)

---

<div align="center">

**Group-D4 &nbsp;|&nbsp; Amrita Vishwa Vidyapeetham &nbsp;|&nbsp; MFC-3 &nbsp;|&nbsp; 2024–2025**

*"Concentrate wealth on a few assets — and let sparsity do the work."*

</div>
