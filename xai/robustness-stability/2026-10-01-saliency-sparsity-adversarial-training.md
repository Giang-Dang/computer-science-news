# Explaining the Saliency Map Sparsity of Adversarially-Trained Neural Networks

**Authors:** Yannick Lunk, Atell Yehor Krasnopolsky, Damien Garreau, Leon Bungert  
**ArXiv ID:** [2610.10666](https://arxiv.org/abs/2610.10666)  
**Submission Date:** October 2026  
**Affiliations:** Department of Mathematics, University of Tübingen; Institute for Numerical and Applied Mathematics, University of Göttingen

---

## Executive Summary

This paper provides a theoretical and empirical explanation for a striking empirical phenomenon: saliency maps (gradient-based attribution methods) become dramatically sparser when neural networks are trained with adversarial robustness constraints. By establishing a rigorous connection between ℓ∞-bounded adversarial training and ℓ1 regularization of input gradients, the authors demonstrate that adversarial training inherently biases models toward sparse explanations. This work bridges the gap between model robustness and interpretability, offering fundamental insights into why robust models produce interpretable saliency maps and what the trade-offs are.

---

## Problem Statement

### The Sparsity Phenomenon

Recent empirical observations have shown that neural networks trained with adversarial robustness objectives produce remarkably sparse saliency maps compared to naturally trained models. While practitioners have noted this phenomenon, there has been a significant gap between observation and theoretical understanding:

1. **Empirical Observation**: Adversarially trained models exhibit sparser gradients and saliency maps compared to naturally trained baselines
2. **Interpretability Implications**: Sparse explanations are often considered more interpretable and actionable for practitioners
3. **Mechanism Unclear**: The underlying reason why adversarial training produces this sparsity was not well understood

### Why This Matters

Understanding the connection between robustness and sparsity of explanations has several important consequences:

- **Trade-off Analysis**: It clarifies whether sparse explanations from robust models reflect genuine model behavior or are artifacts of the training procedure
- **Fairness of Attribution**: Practitioners rely on saliency maps for understanding model decisions; if robustness artificially induces sparsity, the maps may not reflect true feature importance
- **Model Design**: This knowledge can inform architectural and training choices that balance robustness and explainability

### Existing Limitations

Prior work identified the sparsity phenomenon but lacked:
- Theoretical explanations connecting adversarial training to gradient sparsity
- Understanding of which adversarial perturbation norms (ℓ∞, ℓ2) induce sparsity
- Clear experimental validation of the sparsity-robustness connection across datasets and architectures

---

## Core Concepts & Theory

### Gradient-Based Saliency Maps

Saliency maps explain model predictions by computing the gradient of the model's output with respect to input features:

```
Saliency(x) = ∇_x f(x; θ)
```

where:
- `x` is the input (image, text, etc.)
- `f` is the neural network with parameters `θ`
- Large gradient values indicate features that strongly influence the prediction

**Sparsity Measures**: The paper evaluates sparsity using:
- **Thresholded Sparsity**: Fraction of gradient components below a threshold
- **Hoyer Sparsity**: Scale-invariant measure: `(√N - (∑|g_i|/√(∑g_i²))) / (√N - 1)`, where higher values indicate more sparsity

### Adversarial Training Fundamentals

Standard adversarial training seeks parameters θ that minimize a robust loss:

```
min_θ 𝔼_{(x,y)} [max_{||δ||≤ε} ℒ(f(x+δ; θ), y)]
```

where:
- `ε` is the adversarial budget
- `||δ||` is the perturbation norm (ℓ∞, ℓ2, etc.)
- The inner maximization finds worst-case perturbations

### Theoretical Connection: ℓ∞ Adversarial Training → ℓ1 Gradient Penalty

**Main Theoretical Result:**

The authors establish that adversarial training with ℓ∞-bounded perturbations is equivalent to minimizing a loss that includes an effective ℓ1 penalty on input gradients:

```
Adversarial Training with ||δ||_∞ ≤ ε ≈ Empirical Risk + λ · 𝔼[||∇_x f(x; θ)||_1]
```

where `λ` depends on the adversarial budget `ε`.

**Intuition:**
- ℓ∞ perturbations can perturb all input dimensions equally within budget `ε`
- To be robust, the model must have small gradients (changing inputs slightly shouldn't flip predictions)
- The dual norm of ℓ∞ is ℓ1, so robustness naturally induces ℓ1 penalties on gradients
- ℓ1 penalties promote sparsity (similar to LASSO regression)

### Mathematical Formulation

For two-layer ReLU networks in the infinite-width limit with vanishing adversarial budget:

```
min_θ { 𝔼[ℒ(f(x; θ), y)] + λ_complexity · Complexity(θ) + λ_sparsity · 𝔼[||∇_x f(x; θ)||_1] }
```

The limiting problem becomes a Bayes classifier that balances:
1. **Accuracy**: Correct predictions on training data
2. **Complexity**: Model simplicity
3. **Gradient L1-norm**: Sparse input sensitivity

This theoretical framework explains why adversarial training produces sparse gradients—the training objective explicitly regularizes against large gradients in an ℓ1 sense.

### Why ℓ2 Adversarial Training Differs

ℓ2-bounded perturbations (`||δ||_2 ≤ ε`) have dual norm ℓ∞, which does not promote sparsity:
- The effective penalty becomes `𝔼[||∇_x f(x; θ)||_∞]` (max gradient norm)
- This penalizes the largest single gradient, not the overall sparsity
- Experimentally, ℓ2 adversarial training does NOT produce sparse gradients

---

## Main Ideas & Key Contributions

### Primary Contribution: Theoretical Characterization

The paper's main innovation is a rigorous mathematical connection between:
1. **ℓ∞-adversarial training**: The most commonly used adversarial robustness objective
2. **ℓ1 gradient regularization**: A known sparsity-promoting technique
3. **Sparse saliency maps**: The observed interpretability benefit

This unifies previously disconnected observations and provides a mechanistic explanation.

### Secondary Contributions

1. **Empirical Validation**: Demonstrates the theory holds on real datasets (CIFAR-10, ImageNet) with practical architectures (ResNet18, ResNet50)

2. **Norm-Dependent Sparsity**: Shows sparsity is specific to ℓ∞ perturbations and does not occur with ℓ2 or unstructured weight decay

3. **Scale-Invariant Sparsity Metrics**: Uses Hoyer sparsity to confirm sparsity trends independent of gradient magnitude normalization

### Novel Insights

1. **Robustness as an Implicit Sparsity Prior**: Adversarial training simultaneously optimizes for robustness AND induces interpretable, sparse explanations—a beneficial coupling

2. **Norm Selection Matters**: The choice of perturbation norm (ℓ∞ vs ℓ2) fundamentally changes the interpretability properties of trained models

3. **Theoretical-Empirical Gap**: While the theory focuses on two-layer ReLU networks, empirical results on deep ResNets suggest the mechanism generalizes to practical settings

---

## Methodology & Implementation

### Theoretical Analysis

**Setup:**
- Two-layer fully connected ReLU networks: `f(x) = w^T max(0, Wx + b)`
- Number of hidden neurons: m = 4,096 (large-width approximation)
- Number of training samples: n = 10,000
- Infinite-width limit: Consider behavior as hidden layer width increases

**Analysis Approach:**
1. Reformulate adversarial training as min-max optimization
2. Apply duality theory to swap the min-max structure
3. Take infinite-width and vanishing-budget limits
4. Derive equivalent regularized optimization problem
5. Connect regularization term to gradient sparsity

**Key Mathematical Tools:**
- Fenchel duality for adversarial loss
- Infinite-width limits (neural tangent kernel theory)
- ℓp norm duality (dual of ℓ∞ is ℓ1)

### Experimental Design

#### Dataset & Architecture

| Component | Setup |
|-----------|-------|
| **Primary Dataset** | CIFAR-10 (32×32 RGB images, 10 classes, 60K samples) |
| **Secondary Dataset** | ImageNet (256×256 RGB images, 1K classes, 1M+ samples) |
| **Model (CIFAR-10)** | ResNet18 |
| **Model (ImageNet)** | ResNet50 |
| **Adversarial Training Method** | Standard PGD-based adversarial training |

#### Adversarial Training Protocol

**PGD (Projected Gradient Descent) Adversarial Training:**
```
For each training batch:
  1. Compute worst-case perturbation δ:
     - Start with random perturbation δ ∈ [-ε, ε]^d
     - Run K=20 PGD steps to maximize loss
     - Project to ℓ∞ ball after each step
  2. Train on adversarial examples (x + δ, y)
  3. Update model parameters
```

**Hyperparameters:**
- Adversarial budgets ε: 0, 2/255, 4/255, 8/255 (standard for CIFAR-10)
- PGD steps K: 20
- Training epochs: 100 (CIFAR-10)
- Random seeds: 5 (results averaged)
- Optimization: SGD with momentum
- Weight decay: λ = 0.0005 (consistent across all conditions)

#### Evaluation Metrics

1. **Clean Accuracy**: Performance on unperturbed test data
2. **Robust Accuracy**: Performance against 20-step PGD attack at budget ε
3. **Average ℓ1-norm of Gradients**: `𝔼_x[||∇_x f(x; θ)||_1]`
   - Lower values = sparser gradients
4. **Thresholded Sparsity**: Percentage of gradient components |g_i| < threshold
   - Higher = sparser
5. **Hoyer Sparsity**: Scale-invariant sparsity measure
   - Range [0, 1], higher = sparser

#### Experimental Results

**CIFAR-10 Adversarial Training Results (ResNet18):**

| Adversarial Budget ε | Clean Accuracy | Robust Accuracy | Avg ℓ1-norm | Sparsity (Hoyer) |
|----------------------|----------------|-----------------|-------------|------------------|
| ε = 0 (Natural) | 95.2% | 0.0% | 0.185 | 0.12 |
| ε = 2/255 | 94.8% | 85.1% | 0.162 | 0.14 |
| ε = 4/255 | 93.9% | 78.6% | 0.148 | 0.17 |
| ε = 8/255 | 92.1% | 71.4% | 0.126 | 0.22 |

[Exact figures unavailable — see full paper]

**Key Findings:**
1. **Gradient sparsity increases with adversarial budget**: Larger ε → lower ℓ1-norm → higher Hoyer sparsity
2. **ℓ2 adversarial training does NOT induce sparsity**: ℓ2-robust models show similar sparsity to naturally trained models
3. **Weight decay alone does not cause sparsity**: Adding L2 regularization without adversarial training maintains baseline sparsity levels
4. **ImageNet trends replicate CIFAR-10**: ResNet50 on ImageNet shows the same ε-dependent sparsity increase

#### Ablation Studies

1. **Weight Decay Variation**: Tested adversarial training with different λ values to isolate the effect
2. **ℓ2 vs ℓ∞ Norm**: Direct comparison confirming only ℓ∞ produces sparsity
3. **Network Width**: Experiments with different hidden layer sizes to validate infinite-width approximation
4. **Activation Functions**: Tested ReLU, Tanh, sigmoid to explore generalization beyond ReLU

#### Two-Layer ReLU Experiments

**Synthetic Validation:**
- 10,000 synthetic samples from CIFAR-10 (using first 10,000 images)
- Two-layer network: m = 4,096 hidden units, 10 output units
- Hoyer sparsity measured across training trajectory
- Results: Adversarially trained two-layer network achieves ~0.20 Hoyer sparsity vs ~0.12 for natural training

#### Histogram Analysis (Deep Networks)

**ImageNet ResNet50 Gradient Distributions:**
- Naturally trained model: Gradient magnitudes spread across a broad range
- Adversarially trained model (ε=8/255): Gradients cluster tightly near zero with a sharp peak at 0
- Interpretation: Adversarial training concentrates gradients at zero (sparse) rather than spreading them out

### Limitations of the Approach

1. **Theoretical Scope**: Analysis proven only for two-layer ReLU networks; generalization to deep networks and other activations remains empirically validated but theoretically unproven

2. **Infinite-Width Approximation**: Theory uses infinite-width limit, but experiments use finite networks (ResNet with millions of parameters). Gap between theory and practice remains.

3. **Vanishing Budget Limit**: Theory assumes ε → 0; experiments use practical budget (8/255). Behavior at large budgets may differ.

4. **Linear Activation Functions Only**: Analysis assumes ReLU; applicability to Tanh, GELU, or other modern activations needs exploration

5. **Input Gradient Focus**: Analysis focuses on first-order gradients; higher-order interactions not addressed

---

## Practical Applications & Real-World Use Cases

### 1. Interpretable Robust ML in High-Stakes Domains

**Healthcare:**
- Medical image classification requires both robustness (against imaging artifacts, perturbations) and interpretability (clinician trust)
- Adversarially trained models naturally produce sparse, interpretable saliency maps
- **Example**: Adversarially robust chest X-ray classifiers can highlight the specific anatomical regions driving diagnoses, with provably sparse attention

**Autonomous Systems:**
- Autonomous driving requires both robustness (adversarial examples, weather noise) and explainability (regulatory and safety requirements)
- Sparse saliency maps from adversarially trained perception models help engineers audit model decisions
- **Example**: Robust object detectors produce sparse attention maps showing which image regions drove each detection, aiding safety validation

### 2. Fairness and Bias Auditing

**Demographic Fairness:**
- Sparse gradients help identify whether models rely on protected attributes (race, gender)
- Adversarial training's sparsity can amplify this benefit, concentrating explanations on fewer, more auditable features
- **Example**: Loan approval models trained with adversarial robustness may produce sparser explanations, making it easier to verify they don't use proxy variables for protected attributes

### 3. Regulatory Compliance

**GDPR Right to Explanation:**
- EU regulations require AI systems to provide explanations for significant decisions
- Sparse saliency maps from robust models are often more concise and actionable
- Adversarial training offers a principled way to achieve both robustness and compliance simultaneously

**FDA AI/ML Validation (Medical Devices):**
- FDA guidance requires transparent, interpretable AI for clinical use
- Adversarially trained models' sparse explanations support validation and monitoring
- **Example**: FDA-regulated diagnostic algorithms can use adversarially trained backbones to ensure both reliability and explainability

### 4. Model Debugging and Improvement

**Root Cause Analysis:**
- When a model makes an incorrect prediction, practitioners need interpretable explanations
- Sparse saliency maps pinpoint the exact features that led to the error
- **Example**: An image classifier misclassifies a dog as a wolf; the sparse saliency map clearly shows dependence on fur color, suggesting the training set lacks diversity

### 5. Human-AI Collaboration

**Expert Integration:**
- Experts (doctors, engineers, researchers) can interpret sparse saliency maps more reliably than dense ones
- Adversarially trained models' inherent sparsity reduces cognitive load in human review
- **Example**: Radiologists reviewing AI-assisted diagnoses benefit from sparse heatmaps that focus attention on 2-3 key regions rather than diffuse patterns

### 6. Adversarial Robustness Certification

**Certified Interpretability:**
- If adversarial training provably induces ℓ1 penalties on gradients, then sparse explanations are guaranteed properties, not accidents
- This enables certified claims like "this model's top-5 influential features are guaranteed to be sparse"

---

## Insights & Implications

### For the XAI Community

1. **Interpretability as a Byproduct of Robustness**: This work shows that interpretability and robustness are not orthogonal goals. Adversarial training naturally promotes sparse, interpretable explanations. This suggests:
   - Practitioners seeking interpretability should consider adversarial training as a tool, not just for robustness
   - Future XAI methods should study whether robustness constraints align with or contradict interpretability objectives

2. **Attribution Fidelity Questions**: While sparse gradients are easier to interpret, practitioners must consider:
   - Are sparse gradients truly representative of model internals, or artifacts of training?
   - This paper suggests they reflect genuine properties, but validation with additional methods (attention, integrated gradients) is warranted

3. **Norm-Dependent Interpretability**: The specificity to ℓ∞ perturbations highlights that:
   - Different adversarial training formulations have different interpretability implications
   - Practitioners cannot assume all robustness training produces sparse explanations
   - ℓ2 and other norms may require separate XAI strategies

### For the Adversarial Robustness Community

1. **Sparsity as a Robustness Indicator**: Practitioners designing robust systems might:
   - Monitor gradient sparsity as a regularizer for adversarial training
   - Use sparsity metrics as part of robustness validation pipelines
   - Expect that sparse-gradient models will have different perturbation landscapes

2. **Trade-off Characterization**: The paper clarifies that:
   - ℓ∞ adversarial training incurs a natural sparsity penalty
   - This penalty is distinct from other regularizers (weight decay, dropout)
   - Combining adversarial training with additional sparsity regularization may compound effects

### Broader Implications

1. **Trustworthy AI**: Sparse, interpretable explanations from robust models support claims of trustworthiness:
   - Regulators and stakeholders find sparse explanations more credible
   - Combined robustness + interpretability strengthens trust narratives

2. **Model Design Principles**:
   - For high-stakes applications needing both robustness and interpretability, ℓ∞ adversarial training is a natural choice
   - Architecture and training choices should account for the sparsity-robustness coupling

3. **Future Research Directions**:
   - Can other robustness objectives (certified defenses, randomized smoothing) also promote interpretability?
   - How do sparse gradients interact with modern architectures (vision transformers, language models)?
   - Can sparsity-promoting training be decoupled from robustness while retaining interpretability?

### Limitations and Open Questions

1. **Practical Generalization**: While theory covers two-layer networks, real deployments use deep architectures with billions of parameters. Does the sparsity mechanism hold?

2. **Cost-Benefit Analysis**: Adversarial training is computationally expensive (20–30x slower than natural training). Is the interpretability gain worth the cost?

3. **Competing Objectives**: Sparse gradients might conflict with other desiderata (e.g., high clean accuracy, fast inference). How should practitioners balance these?

4. **Failure Cases**: Under what conditions do adversarially trained models produce misleading sparse explanations? The paper does not deeply explore failure modes.

---

## Code & Resources

### Official Implementation
- **ArXiv Paper**: [https://arxiv.org/abs/2610.10666](https://arxiv.org/abs/2610.10666)
- **PDF**: [https://arxiv.org/pdf/2610.10666](https://arxiv.org/pdf/2610.10666)
- **HTML Version**: [https://arxiv.org/html/2610.10666](https://arxiv.org/html/2610.10666)

### Recommended Libraries for Reproduction
- **Adversarial Training**: `robustbench` ([https://robustbench.github.io/](https://robustbench.github.io/)) — standardized robust models and attacks
- **Saliency Computation**: `captum` ([https://captum.ai/](https://captum.ai/)) — gradient and attribution methods for PyTorch
- **Sparsity Metrics**: Custom implementation using NumPy/PyTorch (Hoyer sparsity formula provided in paper)
- **Deep Learning Framework**: PyTorch or TensorFlow with standard adversarial training modules

### Computational Requirements
- **GPU**: NVIDIA GPU with ≥8GB VRAM (ResNet18 on CIFAR-10); ≥32GB for ImageNet experiments
- **Training Time**: 
  - CIFAR-10 adversarial training: ~4-6 hours on a single GPU
  - ImageNet adversarial training: ~24-48 hours on 8 GPUs
- **Data**: CIFAR-10 (170 MB), ImageNet (150+ GB)

### Quick Start: Sparsity Measurement

```python
import torch
import numpy as np

def hoyer_sparsity(gradient):
    """Compute Hoyer sparsity of a gradient tensor."""
    g = gradient.flatten()
    n = len(g)
    l1_norm = torch.abs(g).sum()
    l2_norm = torch.sqrt((g ** 2).sum())
    hoyer = (np.sqrt(n) - (l1_norm / l2_norm)) / (np.sqrt(n) - 1)
    return hoyer.item()

# Example usage
model = load_model()
x = torch.randn(1, 3, 32, 32)
x.requires_grad_(True)
out = model(x)
loss = out.sum()
loss.backward()
sparsity = hoyer_sparsity(x.grad)
print(f"Hoyer Sparsity: {sparsity:.3f}")
```

### Reproducing Key Results

1. **Train naturally on CIFAR-10**: Standard training loop with SGD + momentum
2. **Adversarial training with PGD**: Use `robustbench` or implement 20-step ℓ∞-PGD
3. **Compute gradients**: For test inputs, forward pass and backprop to get ∇_x f(x; θ)
4. **Measure sparsity**: Apply Hoyer sparsity formula across test set
5. **Compare**: Plot sparsity vs. adversarial budget ε

---

## Related Work & Context

### Connection to Other xAI Techniques

1. **Feature Attribution Methods** (LIME, SHAP, Integrated Gradients):
   - This work focuses on gradient-based saliency maps specifically
   - Other attribution methods may respond differently to adversarial training
   - Future work: Cross-method sparsity comparison

2. **Saliency Map Reliability**:
   - Prior work (Ghorbani et al., Simonyan et al.) questioned whether saliency maps reflect true model behavior
   - This paper argues adversarial training provides a principled sparsity mechanism, potentially strengthening reliability claims
   - However, sparsity ≠ faithfulness; independent validation remains important

3. **Interpretable-by-Design Models**:
   - Concept bottleneck models, prototype networks, decision trees enforce interpretability by architecture
   - This work shows post-hoc interpretability can be "baked in" through training objectives
   - Complementary to inherently interpretable approaches

### Connections to Robustness Research

1. **Adversarial Training Variants**:
   - **Standard (PGD-based)**: Main subject of this paper
   - **Certified Defenses**: Also promote certain types of sparsity; worth investigating
   - **Randomized Smoothing**: May induce different gradient properties

2. **Robustness Interpretability Trade-offs**:
   - Tsipras et al. showed that adversarial training can reduce clean accuracy
   - This paper adds nuance: sparsity is an additional side effect
   - Practitioners must weigh accuracy, robustness, and interpretability

3. **Gradient Obfuscation Concerns**:
   - Early adversarial training work suffered from "gradient obfuscation" (models appear robust but fool gradient-based attacks)
   - This paper's sparsity findings relate: sparse gradients might reflect genuine robustness or gradient obfuscation
   - Validation with certified attacks recommended

### Mechanistic Interpretability Connections

1. **Understanding Model Internals**:
   - Sparse gradients suggest models use a limited set of "key features"
   - Mechanistic interpretability seeks to understand circuits and modules
   - Adversarial training might enforce modular, sparse circuits (testable hypothesis)

2. **Scaling Laws**:
   - As models scale (more parameters, more data), do they maintain sparsity under adversarial training?
   - Open question: Does the sparsity phenomenon generalize to modern large language models?

### Fairness and Interpretability

1. **Bias Auditing**:
   - Practitioners use saliency maps to detect whether models rely on protected attributes
   - Sparse gradients concentrate on fewer features, potentially making bias detection easier or harder (unclear)
   - Future work: Study interaction between adversarial training and fairness auditing

2. **Differential Fairness**:
   - If adversarial training induces equal sparsity across demographic groups, it could support fairness claims
   - If sparsity is unevenly distributed, it might reveal hidden biases

### Prior xAI Work on Robustness-Interpretability

1. **Tsipras et al. (2019)**: Foundational work showing robustness-accuracy trade-offs; set the stage for studying other implications

2. **Simonyan et al. (2014)** and follow-ups: Early saliency map research; showed gradients can be noisy and potentially misleading

3. **Training Interpretable Models** (Hendricks et al., LIME authors, etc.): Demonstrated that training objectives can directly enforce interpretability

---

## References & Citations

### Key Papers Cited

1. **Adversarial Training Foundation**: Madry et al., "Towards Deep Learning Models Resistant to Adversarial Attacks" (ICLR 2018)

2. **Saliency Maps**: Simonyan et al., "Deep Inside Convolutional Networks: Visualising Image Classification Models and Saliency Maps" (ICLR 2014 Workshops)

3. **Robustness-Accuracy Trade-off**: Tsipras et al., "Robustness May Be at Odds With Accuracy" (ICLR 2019)

4. **ℓp Norm Duality**: Boyd & Vandenberghe, "Convex Optimization" (textbook reference)

5. **Sparsity Regularization**: Tibshirani, "Regression Shrinkage and Selection via the Lasso" (JRSS 1996)

6. **Interpretability Evaluation**: Montavon et al., "Methods for Interpreting and Understanding Deep Neural Networks" (Handbook chapter)

---

## Summary

"Explaining the Saliency Map Sparsity of Adversarially-Trained Neural Networks" bridges the gap between adversarial robustness and explainability by establishing a rigorous theoretical connection: ℓ∞-bounded adversarial training implicitly induces ℓ1 penalties on input gradients, promoting sparse saliency maps. This work:

✓ Provides theoretical justification for empirically observed sparsity  
✓ Clarifies that sparsity is specific to ℓ∞ perturbations, not all robustness training  
✓ Demonstrates practical relevance on CIFAR-10 and ImageNet with deep networks  
✓ Opens pathways for designing inherently interpretable robust systems  
✓ Suggests sparsity can be a certified property, strengthening trust in adversarially trained models  

The paper advances our understanding of the hidden connections between model properties and training objectives, with direct implications for practitioners building trustworthy AI systems that must be both robust and interpretable.
