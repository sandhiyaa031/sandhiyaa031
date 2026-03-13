# 🧠 Extremely Low-Bit Neural Networks: Squeeze the Last Bit Out with ADMM

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-red.svg)](https://pytorch.org/)
[![MATLAB](https://img.shields.io/badge/MATLAB-R2025b-orange.svg)](https://www.mathworks.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Group-D4 | Mathematics for Computing – 4 | Amrita Vishwa Vidyapeetham**

</div>

---

## 👥 Team Members

| Name | Roll Number |
|------|------------|
| Abdul Azhar Jamesh | CB.SC.U4AIE24301 |
| Deepak Prabhu R | CB.SC.U4AIE24312 |
| Pranesh M | CB.SC.U4AIE24345 |
| Sandhiya D | CB.SC.U4AIE24353 |

---

## 📋 Table of Contents

1. [Introduction & Motivation](#1-introduction--motivation)
2. [Problem Statement](#2-problem-statement)
3. [Insights into Quantization (QAT vs PTQ)](#3-insights-into-quantization-qat-vs-ptq)
4. [Straight-Through Estimator (STE)](#4-straight-through-estimator-ste)
5. [Solving with ADMM](#5-solving-with-admm)
6. [Optimization Problem Formulation](#6-optimization-problem-formulation)
7. [Augmented Lagrangian](#7-augmented-lagrangian)
8. [ADMM Update Equations](#8-admm-update-equations)
9. [Dataset Description](#9-dataset-description)
10. [🎯 Toy Example: ADMM Ternary Projection Step-by-Step](#10--toy-example-admm-ternary-projection-step-by-step)
11. [Case Study: CNN Architecture on MNIST](#11-case-study-cnn-architecture-on-mnist)
12. [Results](#12-results)
13. [Final Summary & Comparison Tables](#13-final-summary--comparison-tables)
14. [Raspberry Pi Deployment](#14-raspberry-pi-deployment)
15. [Conclusion](#15-conclusion)
16. [Execution Time & Platform Info](#16-execution-time--platform-info)
17. [Repository Structure](#17-repository-structure)
18. [References](#18-references)

---

## 1. Introduction & Motivation

Modern deep neural networks are accurate but **extremely heavy** in memory and computation, making them impractical for edge devices, embedded systems, and low-power hardware.

### The Core Idea

> Compress neural networks by forcing weights to use only **1 or 2 bits** (binary or ternary) instead of 32-bit floating point numbers.

If weights are only $\{-1, 0, +1\}$ or $\{-1, +1\}$, then:

- ✅ Multiplications → replaced by **additions and bit operations**
- ✅ Memory usage drops by **16× to 32×**
- ✅ Inference becomes **much faster and energy-efficient**

### Why Not Just Round Weights?

Naively rounding weights **destroys accuracy** because training neural networks with discrete constraints is a hard **non-convex combinatorial optimization** problem.

The problem is reformulated as:

$$\min_W f(W) \quad \text{subject to: } W \in \{-1, 0, +1\}$$

This is **NP-hard** if solved directly. We need smarter math — enter **ADMM**.

---

## 2. Problem Statement

```
32-bit Floating Point Weights
         ↓
  High memory usage
  High bandwidth cost
  High energy consumption
         ↓
  NOT suitable for edge devices
```

### The Challenge

- Edge devices, embedded systems, and specialized accelerators **cannot afford** 32-bit FP arithmetic.
- Restricting weights to binary/ternary introduces **discrete constraints** into training.
- Training with discrete-valued parameters makes the optimization **non-differentiable** (the `sign()` function has zero gradient almost everywhere).

---

## 3. Insights into Quantization (QAT vs PTQ)

There are two main approaches to quantizing a neural network:

```
                    ┌──────────────────┐
                    │  Pre-trained Model│
                    └────────┬─────────┘
                   ┌─────────┴──────────┐
                   ↓                    ↓
              QAT Path              PTQ Path
          ┌──────────┐           ┌──────────┐
          │ Quantize │           │Calibration│
          │  Model   │           │   Data   │
          └────┬─────┘           └────┬─────┘
               ↓                      ↓
          ┌──────────────┐     ┌──────────────┐
          │ Retrain with │     │  Calibrate   │
          │ fake rounding│     │  (minutes)   │
          └──────┬───────┘     └──────┬───────┘
                 ↓                    ↓
          ┌──────────────┐     ┌──────────────┐
          │  QAT Model   │     │  PTQ Model   │
          │ (high acc)   │     │(slight drop) │
          └──────────────┘     └──────────────┘
```

### QAT vs PTQ Comparison

| Feature | QAT (Quantization Aware Training) | PTQ (Post Training Quantization) |
|---------|----------------------------------|----------------------------------|
| **How it works** | Introduces "fake rounding" during training/fine-tuning. Model sees errors and adjusts weights to compensate. | Takes a fully trained model and forcefully rounds weights to 8-bit. Tiny calibration batch used. |
| **Pros** | Excellent accuracy — the final quantized model performs almost identically to the full-precision one. | Takes **minutes**, requires almost no compute or data. |
| **Cons** | Takes hours/days — requires a full training loop over the entire dataset. | Model cannot adjust to sudden rounding errors → often **loses accuracy**. |
| **When to use** | When maximum accuracy is needed and time/data is available. | When rapid deployment is needed and a slight accuracy drop is acceptable. |

> **Note:** *Calibration* is the process of determining the optimal clipping range (min/max values) for converting activations from floating-point to lower-precision integers.

---

## 4. Straight-Through Estimator (STE)

### The Zero Gradient Problem

When you quantize a network, you use a `round()` function to turn decimals into whole numbers (e.g., 3.14 → 3). The derivative of a stair-step rounding function is **exactly zero** almost everywhere.

```
Forward Pass:        Backward Pass (STE trick):
                     
  w=2.7              Gradient of loss
    ↓                   ↓
 round()            "Pretend no rounding happened"
    ↓                   ↓
  ŵ=3               Pass gradient straight through
    ↓                   ↓
[prediction]        Update original w=2.7, not ŵ=3
```

### STE Diagram

```
(a) Forward Pass              (b) Backward Pass
                              
  w →[staircase]→ ŵ          ∂L/∂ŵ →[identity]→ ∂L/∂w
                              
  w_min to w_max              Gradient = 1 inside [w_min, w_max]
  staircase function          Gradient = 0 outside
```

**Key Insight:** STE uses the rounded value to **predict**, but the original smooth value to **learn**.

---

## 5. Solving with ADMM

ADMM (Alternating Direction Method of Multipliers) converts one impossible problem into **three easy subproblems**:

```
┌─────────────────────────────────────────────────────────────────┐
│                        ADMM Loop                               │
│                                                                 │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────┐  │
│  │   W-step     │    │   G-step     │    │   λ-step         │  │
│  │              │    │              │    │                  │  │
│  │ Train normal │ →  │ Quantize W   │ →  │ Penalize diff    │  │
│  │ FP weights   │    │ to ternary   │    │ between W and G  │  │
│  │ (gradient)   │    │ (projection) │    │ (dual update)    │  │
│  └──────────────┘    └──────────────┘    └──────────────────┘  │
│         ↑                                        │              │
│         └────────────────────────────────────────┘              │
│                   Repeat until W ≈ G                           │
└─────────────────────────────────────────────────────────────────┘
```

### Ternary Approximation

The projection (quantization) step uses a **mathematically optimal ternary approximation**:

$$W \approx \alpha \cdot Q, \quad \text{where } Q \in \{-1, 0, +1\}$$

You don't just round randomly — you optimize the **scale factor** $\alpha$.

### Scaling Factor Visualization

```
(a) Discrete points only          (b) With scaling factor α
                                  
   •    •                              /  |  \
 •   •    •                          /   |   \
     0                              /    |    \
 •   •    •                        /     |     \
   •    •                        -1      0      +1
                                  
   {-1, 0, +1} only              Lines through origin
                                  (expanded search space)
```

> The scaling factor expands the constrained space from (a) fixed discrete points to (b) rays in the space, giving ADMM much more flexibility during optimization.

---

## 6. Optimization Problem Formulation

### Original Constrained Problem

$$\min_W f(W) \quad \text{s.t.} \quad W \in \mathcal{C} = \{-1, 0, +1\}^d$$

More generally for $N$-bit quantization:

$$\mathcal{C} = \{-2^N, \cdots, -2^1, -2^0, 0, +2^0, +2^1, \cdots, +2^N\}$$

where:
- $W$ = network weights
- $f(W)$ = training loss (cross-entropy)
- The constraint makes the problem **discrete and non-differentiable** → **NP-hard**

### Reformulation via Auxiliary Variable

Introduce $G$ (auxiliary variable = quantized ternary weights):

$$\min_{W,G} \quad f(W) + I_{\mathcal{C}}(G) \quad \text{s.t.} \quad W = G$$

where $I_{\mathcal{C}}(G) = 0$ if $G \in \mathcal{C}$, else $+\infty$.

---

## 7. Augmented Lagrangian

The Augmented Lagrangian is formed as:

$$\boxed{L_\rho(W, G, \lambda) = f(W) + I_{\mathcal{C}}(G) + \frac{\rho}{2}\|W - G + \lambda\|^2 - \frac{\rho}{2}\|\lambda\|^2}$$

**Variables:**
- $\lambda$ = dual variable (enforces the constraint $W = G$)
- $\rho$ = penalty parameter (controls strictness of enforcement)

---

## 8. ADMM Update Equations

### W-Update (Continuous Optimization)

$$W^{k+1} := \arg\min_W \; L_\rho(W, G^k, \lambda^k)$$

The gradient of the Lagrangian w.r.t. $W$:

$$\partial_W L = \partial_W f + \rho(W - G^k + \lambda^k)$$

Solved via gradient descent / backpropagation:

$$W^{k+1} = \arg\min_W \left[ f(W) + \frac{\rho}{2}\|W - G^k + \lambda^k\|^2 \right]$$

---

### G-Update (Discrete Projection)

$$G^{k+1} := \arg\min_G \; L_\rho(W^{k+1}, G, \lambda^k)$$

Substitute $G = \alpha Q$ where:
- $Q \in \{0, \pm1, \ldots\}$ → sign & sparsity
- $\alpha$ → scaling factor (initially set as average magnitude of weights)

Let $V = W + \Lambda$, solve:

$$\min_{\alpha, Q} \|V - \alpha Q\|^2$$

**Optimal scaling factor derivation:**

$$\frac{d}{d\alpha}\|V - \alpha Q\|^2 = 0 \implies \boxed{\alpha_i = \frac{V_i^T Q_i}{Q_i^T Q_i}}$$

With $\alpha$ fixed, update $Q$:

$$Q_i = \Pi_{\{0, \pm1, \pm2, \ldots, \pm2^N\}}\left(\frac{V_i}{\alpha_i}\right)$$

---

### λ-Update (Dual Variable)

$$\lambda^{k+1} := \lambda^k + W^{k+1} - G^{k+1}$$

**Intuition:**
- If $W^{k+1}$ and $G^{k+1}$ are **close** → small $\lambda$ update
- If they are **far apart** → $\lambda$ increases
- Larger $\lambda$ forces **stronger penalty** in the next W-update

---

## 9. Dataset Description

### MNIST

| Property | Value |
|----------|-------|
| Instances | 70,000 images |
| Image Size | 28×28 pixels |
| Channels | 1 (Grayscale) |
| Classes | 10 (Digits 0–9) |
| Training Images | 60,000 |
| Test Images | 10,000 |
| Pixel Range | 0 to 255 (intensity) |
| Class Labels | Digits: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 |

### CIFAR-10

| Property | Value |
|----------|-------|
| Instances | 60,000 images |
| Image Size | 32×32 pixels |
| Channels | 3 (RGB) |
| Classes | 10 |
| Training Images | 50,000 |
| Test Images | 10,000 |
| Training Batches | 5 (10,000 images each) |
| Test Batch | 1 (1,000 images per class) |
| Class Labels | Airplane, Automobile, Bird, Cat, Deer, Dog, Frog, Horse, Ship, Truck |

### CIFAR-100

| Property | Value |
|----------|-------|
| Instances | 60,000 images |
| Image Size | 32×32 pixels |
| Channels | 3 (RGB) |
| Classes | 100 |
| Training Images | 50,000 |
| Test Images | 10,000 |
| Training Batches | 5 (10,000 images each) |
| Test Batch | 1 (100 images per class) |

---

## 10. 🎯 Toy Example: ADMM Ternary Projection Step-by-Step

> **The Big Picture:** Imagine you have a 32-bit HD photograph. It contains billions of colors, requiring massive storage.
>
> - **Full Precision (FP32):** This is your HD photo. Every "color" (weight) is measured to the microgram.  
> - **The Goal:** Display this photo on a tiny screen that only understands three "colors": **Pure Black (−α)**, **Pure White (+α)**, and **Neutral Gray (0)**.  
> - **The Problem:** If you just "round" the colors (simple quantization), you get a grainy, unrecognizable mess.  
> - **The Solution (ADMM):** We maintain a continuous, auxiliary weight variable $W$ to facilitate gradient flow during backpropagation, while simultaneously applying a quadratic ADMM penalty to steer these continuous values toward the discrete ternary version.

---

### Example: G-Step Ternary Projection (Numerical Walkthrough)

Suppose our pre-projected tensor is:

$$V = \begin{bmatrix} 1.1 \\ -2.3 \\ 0.8 \\ 6.1 \end{bmatrix}$$

---

**Step 1: Initialize Q (compute sign)**

$$Q = \text{sign}(V) = \begin{bmatrix} +1 \\ -1 \\ +1 \\ +1 \end{bmatrix}$$

---

**Step 2: Compute optimal scaling factor $\alpha$**

$$V^T Q = (1.1)(1) + (-2.3)(-1) + (0.8)(1) + (6.1)(1) = 1.1 + 2.3 + 0.8 + 6.1 = 10.3$$

$$Q^T Q = 1 + 1 + 1 + 1 = 4$$

$$\alpha = \frac{V^T Q}{Q^T Q} = \frac{10.3}{4} = \mathbf{2.575}$$

---

**Step 3: Update Q by projecting $V/\alpha$ to nearest ternary value**

$$\frac{V}{\alpha} = \begin{bmatrix} 1.1/2.575 \\ -2.3/2.575 \\ 0.8/2.575 \\ 6.1/2.575 \end{bmatrix} = \begin{bmatrix} 0.43 \\ -0.89 \\ 0.31 \\ 2.37 \end{bmatrix}$$

Projecting to nearest value in $\{-1, 0, +1\}$ (threshold at $\pm 0.5$):

| $V_i / \alpha$ | Rounded to $Q_i$ |
|----------------|-----------------|
| $0.43$ | $0$ (between $-0.5$ and $+0.5$) |
| $-0.89$ | $-1$ |
| $0.31$ | $0$ |
| $2.37$ | $+1$ (clipped to max) |

$$Q^{\text{new}} = \begin{bmatrix} 0 \\ -1 \\ 0 \\ +1 \end{bmatrix}$$

---

**Step 4: Recompute $\alpha$ with updated $Q$**

$$V^T Q^{\text{new}} = (1.1)(0) + (-2.3)(-1) + (0.8)(0) + (6.1)(1) = 0 + 2.3 + 0 + 6.1 = 8.4$$

$$Q^T Q = 0 + 1 + 0 + 1 = 2$$

$$\alpha^{\text{new}} = \frac{8.4}{2} = \mathbf{4.2}$$

---

**Final Ternary Representation:**

$$G = \alpha \cdot Q = 4.2 \times \begin{bmatrix} 0 \\ -1 \\ 0 \\ +1 \end{bmatrix} = \begin{bmatrix} 0 \\ -4.2 \\ 0 \\ +4.2 \end{bmatrix}$$

**Summary:** The original continuous weights $[1.1, -2.3, 0.8, 6.1]$ are now represented as ternary $\{-4.2, 0, +4.2\}$ — stored as just one scale value $\alpha = 4.2$ and three integers $\{0, -1, 0, +1\}$.

---

### Code Snippet: Ternary Projection in PyTorch

```python
def project_ternary(V, iters=5, eps=1e-8):
    """
    ADMM G-step: projects continuous tensor V onto ternary set {-α, 0, +α}
    
    Args:
        V   : continuous tensor (W + Lambda)
        iters: number of alternating optimization iterations
        eps  : numerical stability constant
    
    Returns:
        G = alpha * Q  (quantized tensor)
        alpha          (learned scale factor)
    """
    # Initialize alpha as mean absolute value
    alpha = V.abs().mean() + eps
    Q = torch.zeros_like(V)

    for _ in range(iters):
        # Update Q: project V/alpha to {-1, 0, +1}
        Q.zero_()
        Q[V / alpha >  0.5] =  1.0
        Q[V / alpha < -0.5] = -1.0

        # Update alpha: closed-form optimal solution
        alpha = (V * Q).sum() / (Q.pow(2).sum() + eps)

    return alpha * Q, alpha
```

---

### Full ADMM Training Loop Pseudocode

```
ADMM Training Algorithm:
═══════════════════════════════════════════════════════════
Initialize:
    W ← pre-trained FP32 weights
    G ← copy of W
    λ ← zeros (same shape as W)
    ρ ← 0.01  (penalty parameter)

For epoch = 1 to N:
    ┌─────────────────────────────────────────────────┐
    │  W-STEP (Extragradient Proximal Update)         │
    │                                                  │
    │  For each mini-batch (x, y):                    │
    │    loss = CrossEntropy(model(x), y)             │
    │          + (ρ/2) * ||W - G + λ||²               │
    │    Backpropagate and update W via Adam           │
    └─────────────────────────────────────────────────┘
    ┌─────────────────────────────────────────────────┐
    │  G-STEP (Ternary Projection)                    │
    │                                                  │
    │  V = W + λ                                       │
    │  G, α = project_ternary(V)   ← closed-form      │
    └─────────────────────────────────────────────────┘
    ┌─────────────────────────────────────────────────┐
    │  λ-STEP (Dual Variable Update)                  │
    │                                                  │
    │  λ = λ + (W - G)                                │
    └─────────────────────────────────────────────────┘
    
    Log: Accuracy, ||W - G|| (convergence gap)

Convergence when ||W - G|| → 0
═══════════════════════════════════════════════════════════
```

---

## 11. Case Study: CNN Architecture on MNIST

### Architecture Overview

```
Input Image (1 × 28 × 28)
        ↓
 [Conv1: 32 filters, 3×3] → ReLU → MaxPool(2×2)
        ↓
 Output: 32 × 14 × 14
        ↓
 [Conv2: 64 filters, 3×3] → ReLU → MaxPool(2×2)
        ↓
 Output: 64 × 7 × 7
        ↓
 Flatten → 3136
        ↓
 [FC1: 3136 → 128] → ReLU
        ↓
 [FC2: 128 → 10]
        ↓
 Class Probabilities (10 digits)
```

---

### 11.1 FP32 Baseline — Layer-wise Parameter Table

| Layer/Flow & Output Shape | Values | Total Weights | Biases | Total Parameters (weights + bias) | Activation Memory (bytes) | Parameter Memory (32-bit) in bytes |
|---------------------------|--------|--------------|--------|-----------------------------------|--------------------------|-----------------------------------|
| X (input) – 1 × 28 × 28 | 0 | 0 | 0 | 0 | 1 × 28 × 28 × 4 = 3,136 | 0 |
| self.conv1 & self.ReLU1 – 32 × 28 × 28 | 32 × 1 × 3 × 3 | 288 | 32 | 320 | 32 × 28 × 28 × 4 = 100,352 | 320 × 4 = 1,280 |
| self.pool1 (MaxPool) – 32 × 14 × 14 | 0 | 0 | 0 | 0 | 32 × 14 × 14 × 4 = 25,088 | 0 |
| self.conv2 & self.ReLU2 – 64 × 14 × 14 | 64 × 32 × 3 × 3 | 18,432 | 64 | 18,496 | 64 × 14 × 14 × 4 = 50,176 | 18,496 × 4 = 73,984 |
| self.pool2 (MaxPool) – 64 × 7 × 7 | 0 | 0 | 0 | 0 | 64 × 7 × 7 × 4 = 12,544 | 0 |
| Flattening & self.fc1, self.relu3 – 128 | 128 × 3,136 | 401,408 | 128 | 401,536 | 128 × 4 = 512 | 401,536 × 4 = 1,606,144 |
| self.fc2 – 10 | 10 × 128 | 1,280 | 10 | 1,290 | 10 × 4 = 40 | 1,290 × 4 = 5,160 |
| **Totals** | | **421,408** | **234** | **421,642** | **191,848 bytes** | **1,686,568 bytes ≈ 1.68 MB** |

---

### 11.2 After ADMM Quantization — Layer-wise Parameter Table

> In ADMM ternary quantization, each weight is stored as an `int8` value (±1 or 0) plus one `FP32` scaling factor $\alpha$ per layer.

| Layer/Flow & Output Shape | Values | Total Weights | Biases | Weight Memory (int8 C + fp32 α) | Activation Memory (bytes) | Parameter Memory (bytes) |
|---------------------------|--------|--------------|--------|----------------------------------|--------------------------|--------------------------|
| X (input) – 1 × 28 × 28 | 0 | 0 | 0 | 0 | 1 × 28 × 28 × 4 = 3,136 | 0 |
| self.conv1 & self.ReLU1 – 32 × 28 × 28 | 32 × 1 × 3 × 3 | 288 | 32 | 292 | 32 × 28 × 28 × 4 = 100,352 | 420 |
| self.pool1 (MaxPool) – 32 × 14 × 14 | 0 | 0 | 0 | 0 | 32 × 14 × 14 × 4 = 25,088 | 0 |
| self.conv2 & self.ReLU2 – 64 × 14 × 14 | 64 × 32 × 3 × 3 | 18,432 | 64 | 18,436 | 64 × 14 × 14 × 4 = 50,176 | 18,692 |
| self.pool2 (MaxPool) – 64 × 7 × 7 | 0 | 0 | 0 | 0 | 64 × 7 × 7 × 4 = 12,544 | 0 |
| Flattening & self.fc1, self.relu3 – 128 | 128 × 3,136 | 401,408 | 128 | 401,412 | 128 × 4 = 512 | 401,924 |
| self.fc2 – 10 | 10 × 128 | 1,280 | 10 | 1,284 | 10 × 4 = 40 | 1,324 |
| **Totals** | | **421,408** | **234** | **421,642** | **191,848 bytes** | **422,360 B ≈ 422 KB** |

---

### 11.3 MNIST: FP32 vs ADMM Ternary — Key Metrics

| Metrics | FP32 Baseline | ADMM Ternary Quantized |
|---------|--------------|------------------------|
| Training time | 352.01 secs | 1,326.04 secs |
| Memory Footprint | 1.68 MB (1,686,568 bytes) | 422 KB (422,360 bytes) |
| Accuracy | **99.06%** | **98.92%** |

> ✅ **~4× memory compression with only 0.14% accuracy drop.**

---

## 12. Results

### 12.1 MNIST — Weight Distributions (Before vs After ADMM)

```
BEFORE ADMM (Full Precision):          AFTER ADMM (Ternary):
                                        
Frequency                              Frequency
  80k ┤       ██                          250k ┤        ██
  60k ┤      ████                          200k ┤        ██
  40k ┤     ██████                         150k ┤        ██
  20k ┤   ██████████                       100k ┤        ██
      └──────────────                        50k ┤  ██        ██
       -0.2  0.0  0.2                              └───────────────
       (Gaussian spread)                            -α  0  +α
                                                 (Ternary spikes)
```

The weights **collapse** from a continuous Gaussian distribution onto three discrete peaks at $\{-\alpha, 0, +\alpha\}$.

---

### 12.2 MNIST — Test Accuracy Convergence (ADMM Ternary)

```
Test Accuracy (%)
  99.2 ┤ •
  99.0 ┤    •
  98.8 ┤              •  •  •  •        •  •  •
  98.6 ┤        •  •                    
  98.4 ┤                                
  98.2 ┤               •                  
  98.0 ┤   •                                      
       └─────────────────────────────────────────
        0   2   4   6   8  10  12  14  16  18  20
                        Epoch
```

Accuracy stabilizes around **98.7–99.0%** after initial adjustment period.

---

### 12.3 MNIST — ADMM Constraint Convergence

```
‖W - G‖
  16 ┤ ••
  14 ┤
  12 ┤
  10 ┤
   8 ┤
   6 ┤    •
   4 ┤      •  •  •  •  •  •  •  •  •  •  •  •  •
     └────────────────────────────────────────────
      0    2    4    6    8   10   12   14   16   18
                         Epoch
```

The gap $\|W - G\|$ drops sharply from **~16** to **~4** within 2-3 epochs and then slowly approaches zero, confirming convergence.

---

### 12.4 CIFAR-10 — Accuracy During ADMM Training

```
Accuracy (%)
  82.0 ┤ •
  81.5 ┤          •           •
  81.0 ┤    •  •        •  •     •  •
  80.5 ┤                   •           •  •  •
  80.0 ┤        •   •
  79.5 ┤                •
  79.0 ┤   •
       └─────────────────────────────────────────
        0   2   4   6   8  10  12  14  16  18  20
                        Epoch
```

CIFAR-10 accuracy maintains **~80-81%** throughout ADMM training (FP32 baseline: 81.74%).

---

### 12.5 CIFAR-10 — Constraint Convergence

```
‖W - G‖
  70 ┤ ••
  65 ┤
  50 ┤
  40 ┤
  25 ┤    •
  20 ┤      •  •  •
  17 ┤              •  •  •  •  •  •  •  •  •  •
     └────────────────────────────────────────────
      0    2    4    6    8   10   12   14   16   18
                         Epoch
```

CIFAR-10 shows a steeper initial drop (from ~70 to ~17) due to larger network size.

---

## 13. Final Summary & Comparison Tables

### 13.1 MNIST — Complete Framework Comparison

> **Note:** MATLAB's Deep Learning Toolbox automatically uses single precision (32-bit) for neural networks.

| Dataset | Metrics | PyTorch (FP32 Baseline) | MATLAB (FP32 Baseline) | PyTorch (ADMM Ternary) | MATLAB (ADMM Ternary) |
|---------|---------|------------------------|----------------------|----------------------|---------------------|
| **MNIST** (Digits dataset) | Bits | 32 | 32 | 2 | 3 |
| | No. of parameters | 421,642 | 32,666 | 421,642 | 101,770 |
| | Weight | 421,402 | 32,584 | 421,408 | 101,632 |
| | Activation | 191,848 bytes | 47,080 bytes | 191,848 bytes | 7,376 bytes |
| | **Memory footprint** | **1.68 MB** | **~130.6 KB** | **422 KB** | **102.7 KB** |
| | Training time | 352.01 secs | 108 secs | 1,326.04 secs | 21.56 secs |
| | Layers | CNN (4 layers) | CNN (3 layers) | CNN (4 layers) | MLP (2 layers) |
| | **Accuracy** | **99.06%** | **97.03%** | **98.92%** | **88.82%** |
| | Hardware | GPU (cuda) | GPU | GPU (cuda) | CPU |

---

### 13.2 CIFAR-10 — Complete Framework Comparison

| Dataset | Metrics | PyTorch (FP32 Baseline) | MATLAB (FP32 Baseline) | PyTorch (ADMM Ternary) | MATLAB (ADMM Ternary) |
|---------|---------|------------------------|----------------------|----------------------|---------------------|
| **CIFAR-10** | Bits | 32 | 32 | 2 | — |
| | No. of parameters | 1,147,466 | 620,810 | 1,147,466 | 620,810 |
| | Weight | 1,146,720 | 619,872 | 1,146,720 | 619,872 |
| | Activation | ~301,096 bytes | 287,784 bytes | ~301,096 bytes | 287,784 bytes |
| | **Memory footprint** | **~4.59 MB** | **~2.48 MB** | **~1.15 MB** | **~0.62 MB** |
| | Training time | 390.264 secs | ~350 secs | 464.04 secs | N/A (PTQ) |
| | Layers | CNN (5 Layers) | CNN (5 Layers) | CNN (5 Layers) | CNN (5 Layers) |
| | **Accuracy** | **81.74%** | **79.30%** | **80.09%** | **79%** |

**CIFAR-10 Quantized Memory Breakdown (PyTorch):**
- Weights: 1,146,720 weights × 1 byte (int8) = **1,146,720 bytes**
- Alphas: 5 layers × 4 bytes (FP32) = **20 bytes**
- Biases: 746 biases × 4 bytes (FP32) = **2,984 bytes**
- **Total = 1,149,724 bytes ≈ 1.15 MB**

---

### 13.3 Full Quantization Results Table

| Model | Dataset | Training | W (bits) | A (bits) | Quant | Opt | Size (bits) | Acc (%) | Time (s) | Hardware |
|-------|---------|----------|----------|----------|-------|-----|-------------|---------|----------|----------|
| MLP | MNIST | Scratch | 32 | 32 | Floating-point | SGD | 3,440,640 | 98.63 | 32.53 | GPU |
| MLP | MNIST | Scratch | 1 (Binary) | 32 | Binary | ADMM | 212,992 | 93.82 | 66.93 | GPU |
| CNN | MNIST | Scratch | 32 | 32 | Floating-point | SGD | 13,508,608 | 99.10 | 84.98 | GPU |
| CNN | CIFAR-10 | Scratch | 32 | 32 | Floating-point | SGD | 79,204,352 | 81.74 | 397 | GPU |
| CNN | CIFAR-10 | Scratch | 1 (Binary) | 32 | Binary | ADMM | 9,899,008 | 75.75 | 461 | GPU |
| CNN | CIFAR-10 | Pretrained | 1 (Binary) | 32 | Binary | ADMM | 9,899,008 | 80.54 | 468 | GPU |
| PINV | MNIST | — | 1.58 (Ternary) | 32 | Ternary | PINV | 125,824 | 95.30 | 638.64 | CPU |

> **CNN:** 3 Convolutional Layers + 2 Fully Connected Layers | **MLP:** 2 Fully Connected Layers

---

## 14. Raspberry Pi Deployment

Edge devices like the Raspberry Pi have **limited RAM, power, and compute**, making standard 1.68 MB FP32 models slow and inefficient to run.

### Deployment Pipeline

```
 MATLAB Training                    Raspberry Pi
 ─────────────                      ─────────────
 ADMM Ternary                       
 Quantized Model                    
       │                            
       ↓                            
 classify_mnist_int8.m              
 (Integer-only forward pass)        
       │                            
       ↓                            
 MATLAB Coder                       
 codegen -config cfg ...     ────→  Standalone C++ Binary
       │                                    │
       ↓                                    ↓
 Optimized C++ code             Integer-only execution
                                (bypasses slow FPU)
                                Uses int32 accumulators
                                + bit-shifting for scaling
```

### Why Integer-Only Inference?

| Feature | FP32 Model | Quantized INT8 Model |
|---------|-----------|---------------------|
| Memory | 1.68 MB | 422 KB (~4× smaller) |
| Computation | Floating point (slow on Pi) | Integer only (fast) |
| FPU Usage | Yes (slow on Pi) | Bypassed entirely |
| Inference speed | Slow | Fast |
| Accuracy | 99.06% | 98.92% |

---

## 15. Conclusion

✅ **ADMM enables stable training** of neural networks with ternary weights.

✅ The optimization is **cleanly decomposed** into continuous (W-step) and discrete (G-step) subproblems.

✅ **High accuracy is preserved** despite extreme weight quantization (only 0.14% drop on MNIST).

✅ **~4× memory compression** on MNIST; **~4× compression** on CIFAR-10.

✅ The ternary model is **suitable for low-end devices** like Raspberry Pi.

✅ The approach **reduces computational complexity**: multiplications become additions and bit-shifts.

---

## 16. Execution Time & Platform Info

### MNIST (PyTorch)

| Phase | Platform | Hardware | Time |
|-------|----------|---------|------|
| FP32 Baseline Training (5 epochs) | Local Laptop / Kaggle | GPU (CUDA) | **352.01 seconds** |
| ADMM Ternary Training (20 epochs) | Local Laptop / Kaggle | GPU (CUDA) | **1,326.04 seconds** |

### MNIST (MATLAB)

| Phase | Platform | Hardware | Time |
|-------|----------|---------|------|
| FP32 Baseline Training | Local Laptop | GPU | **108 seconds** |
| ADMM Ternary Training | Local Laptop | CPU | **21.56 seconds** |

### CIFAR-10 (PyTorch)

| Phase | Platform | Hardware | Time |
|-------|----------|---------|------|
| FP32 Baseline Training | Local Laptop / Kaggle | GPU (CUDA) | **390.264 seconds** |
| ADMM Binary Training (scratch) | Local Laptop / Kaggle | GPU (CUDA) | **461 seconds** |
| ADMM Binary Training (pretrained) | Local Laptop / Kaggle | GPU (CUDA) | **468 seconds** |

### CIFAR-10 (MATLAB)

| Phase | Platform | Hardware | Time |
|-------|----------|---------|------|
| FP32 Baseline Training | Local Laptop | GPU | **~350 seconds** |

### PINV (MATLAB)

| Phase | Platform | Hardware | Time |
|-------|----------|---------|------|
| PINV Ternary (MNIST) | Local Laptop | CPU | **638.64 seconds** |

### How Timing is Measured

**Python (PyTorch):**
```python
import time

start_time = time.time()
# ... training loop ...
end_time = time.time()
print(f"Training Time: {end_time - start_time:.2f} seconds")
```

**MATLAB:**
```matlab
tic;
% ... training loop ...
elapsed = toc;
fprintf('Training Time: %.2f seconds\n', elapsed);
```

---

## 17. Repository Structure

```
D4_MFC4_LowBitNNs/
├── 00_base_papers/           # Base and reference research papers
├── 01_docs/                  # Project PPT and documentation
├── 02_PyTorch/
│   └── FP32/                 # Floating Point PyTorch implementations
├── admm_mnist.py             # MNIST Ternary ADMM training script
├── admm_cnn_mnist.ipynb      # Full MNIST notebook (FP32 + ADMM with toy example)
├── admm_cnn.ipynb            # CIFAR-10 ADMM training from scratch
├── admm_cnn_pretrained.ipynb # CIFAR-10 ADMM using pretrained FP32 weights
├── pinv_MNIST.ipynb          # PINV-based ternary quantization on MNIST
├── experiments/              # Saved experiment logs & results
├── requirements.txt          # Python dependencies
└── README.md                 # This file
```

### Framework vs Dataset Coverage

| Dataset | Python (FP) | Python (Quantized) | MATLAB (FP) | MATLAB (Quantized) |
|---------|------------|-------------------|------------|-------------------|
| MNIST | ✅ | ✅ | ✅ | ✅ |
| CIFAR-10 | ✅ | ✅ | ✅ | ✅ |

---

## 18. References

1. **[Extremely Low Bit Neural Network: Squeeze the Last Bit Out with ADMM](https://arxiv.org/abs/1707.09870)** — Cong Leng et al., AAAI 2018 *(Main Base Paper)*

2. **[Ternary Weight Networks (TWN)](https://arxiv.org/abs/1605.04711)** — Li et al.

3. **[Quantized Neural Networks: Training Neural Networks with Low Precision Weights and Activations](https://www.jmlr.org/papers/volume18/16-456/16-456.pdf)** — Hubara et al., JMLR 2018

4. **[BinaryConnect: Training Deep Neural Networks with Binary Weights during Propagations](https://arxiv.org/abs/1511.00363)** — Courbariaux et al., NeurIPS 2015

5. **[1-bit LLM: The Era of 1-bit Large Language Models (BitNet b1.58)](https://arxiv.org/abs/2402.17764)** — Ma et al., 2024

6. **[MNIST Dataset](https://www.kaggle.com/datasets/hojjatk/mnist-dataset)** — Kaggle

---

<div align="center">

**Group-D4 | Amrita Vishwa Vidyapeetham | MFC-4 | 2024–2025**

*"Squeeze the last bit out — and still get the right answer."*

</div>
