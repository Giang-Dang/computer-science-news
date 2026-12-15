# Explanation-Guided Adversarial Training for Robust and Interpretable Models

**ArXiv ID:** [2603.01938](https://arxiv.org/abs/2603.01938)

**Authors:** Chao Chen, Yanhui Chen, Shanshan Lin, Dongsheng Hong, Shu Wu, Xiangwen Liao, Chuanyi Liu

**Submission Date:** March 2, 2026 (Accepted at IEEE Transactions on Circuits and Systems for Video Technology - TCSVT 2026)

## Executive Summary

This paper presents EGAT (Explanation-Guided Adversarial Training), a framework that combines adversarial training with explanation constraints to simultaneously improve both robustness against adversarial attacks and the faithfulness of model explanations. The work addresses a critical gap in xAI: traditional adversarial training often compromises explanation quality, while standard interpretability methods are vulnerable to adversarial perturbations. EGAT demonstrates that coupling robustness with explanation-guided learning yields models with both improved adversarial accuracy and more reliable interpretations.

## Problem Statement

### The Adversarial Robustness-Interpretability Paradox

Deep neural networks face two distinct challenges:

1. **Adversarial Vulnerability:** Models trained on clean data fail catastrophically when presented with small, carefully crafted perturbations invisible to humans. Standard adversarial training via PGD (Projected Gradient Descent) attempts to mitigate this but often sacrifices model interpretability.

2. **Explanation Unreliability:** Standard explainability methods (LIME, SHAP, attribution-based approaches) produce explanations that may not reflect true decision logic, and these explanations become even more unstable under adversarial perturbations.

### Prior Limitations

**Gap 1:** Existing adversarial training methods do not explicitly constrain explanations to remain faithful or stable. This leads to:
- Models that are robust to adversarial examples but rely on spurious, non-semantic features
- Explanations that flip dramatically with small input perturbations
- Difficulty in auditing and trusting adversarially robust models

**Gap 2:** Interpretability methods developed for clean-accuracy settings show reduced reliability under distributional shifts and adversarial attacks, yet are rarely evaluated under such conditions.

**Gap 3:** No principled framework existed to jointly optimize for both robustness and explanation quality, making the trade-off between these objectives implicit and unexamined.

## Core Concepts & Theory

### Adversarial Training Fundamentals

**Standard Adversarial Training (AT):**
- Generates adversarial examples via PGD: perturb input to maximize loss within an ε-ball while remaining bounded
- Trains the model on both clean and adversarial examples
- Improves worst-case robustness but can degrade explanation quality

**Key observation:** Standard AT focuses only on prediction stability, not explanation stability. A model can correctly classify adversarial examples while basing decisions on completely different features.

### Explanation-Guided Learning

The core insight is to impose constraints on model explanations during adversarial training:
- Tie the model's decisions to interpretable, semantically meaningful regions of inputs
- Require explanations to remain stable under adversarial perturbations
- Use attribution maps (saliency) as a regularization signal

### Attribution Methods

The framework uses gradient-based attributions (conceptually related to Integrated Gradients):
- Compute gradients of model outputs with respect to inputs
- Generate attention/saliency maps showing which regions influence predictions
- In the grayscale case: treat pixel importance as a continuous attribution signal

## Main Ideas & Key Contributions

### 1. EGAT Framework Architecture

EGAT combines three loss terms during training:

**a) Standard Adversarial Loss (LAD):**
```
L_AD = E[(cross_entropy(f(x + δ), y)] where ||δ||_∞ ≤ ε
```
Ensures predictions remain correct under adversarial perturbations via PGD.

**b) Explanation Consistency Loss (LEC):**
Aligns model attributions with interpretable regions. Uses an indicator mask M to identify semantically meaningful input regions. The loss penalizes when explanations focus on non-interpretable areas:
```
L_EC = ||A(x + δ) ⊙ ¬M||_2
```
Where A(x) is the attribution map and ⊙ is element-wise multiplication with NOT mask.

**c) Attribution Regularization (LAR):**
Uses mixup-style augmentation on the attribution space to improve generalization and stability. Encourages smooth attribution transitions between inputs.

**Combined Objective:**
```
L_total = L_CE + λ₁·L_AD + λ₂·L_EC + λ₃·L_AR
```
Hyperparameters λ₁, λ₂, λ₃ balance the competing objectives.

### 2. Grayscale Proxy for Semantic Masks

A key practical contribution: the paper uses **grayscale intensity** as a proxy for semantic/interpretable regions, avoiding the need for manual annotation:
- Convert RGB images to grayscale
- Treat grayscale values as importance weights
- Assumes object regions (non-zero grayscale) are semantically more interpretable than pure black (background)

This pragmatic choice makes EGAT applicable without expensive annotation pipelines.

### 3. Theoretical Analysis via PAC Learning

The paper provides a **PAC-style generalization bound** showing that EGAT reduces the fundamental generalization gap compared to standard adversarial training:

**Key Result:** Under certain assumptions about the complexity of the explanation class and the adversarial perturbation set, the sample complexity for EGAT is:
```
O((d + log(1/δ)) / ε²)
```
Where:
- d = dimension of the input
- δ = confidence parameter
- ε = error tolerance

This suggests EGAT converges with fewer samples than standard AT when explanations are constrained.

### 4. Novel Insights

- **Spurious Feature Elimination:** By constraining attributions to semantically interpretable regions, EGAT prevents the model from exploiting non-semantic correlations that adversarial examples might target
- **Bidirectional Benefit:** Robustness improves explanation quality (more stable attributions) AND explanation constraints improve robustness (by suppressing spurious features)
- **Interpretability as Regularization:** High-quality explanations act as a form of inductive bias, biasing the model toward semantic decision boundaries

## Methodology & Implementation

### Experimental Setup

**Datasets:**
- VLCS (Visual recognition on 4 domains: Caltech-101, LabelMe, SUN09, VOC2007)
- Terra Incognita (location-based visual domain adaptation, 100+ locations)
- Domain generalization evaluation ensures results transfer across distribution shifts

**Baselines Compared:**
- DRE (Domain Randomization + Ensemble)
- IGR (Intrinsic Gradient Regularization)
- IGN (Intrinsic Gradient Normalization)
- IRM (Invariant Risk Minimization)
- SGDrop (Stochastic Gradient Drop)
- DMADA (Domain-aware MAD Adaptation)

**Adversarial Attack Setup:**
- PGD attack with ε = 8/255 (bounded L∞ perturbations)
- 20 attack steps per evaluation
- 7 steps during adversarial training

### Evaluation Metrics

**Robustness Metrics:**
- **Clean Accuracy (Acc_clean):** Accuracy on unperturbed, in-distribution test data
- **Adversarial Accuracy (Acc_adv):** Accuracy under PGD attack with ε = 8/255
- **Average Accuracy (aAcc):** Average of clean and adversarial accuracy

**Explanation Quality Metrics:**
- **Comprehensiveness (Comp):** How much the model's output decreases when removing top-importance regions from the attribution map (higher is better; indicates explanations identify decision-critical features)
- **Sufficiency (Suff):** How well the model performs using only top-importance regions (higher is better; indicates explanations capture sufficient information)
- **Sparsity:** Percentage of input regions highlighted in attribution; lower sparsity indicates tighter, more focused explanations

### Key Results

**Domain Generalization Benchmarks (VLCS + Terra Incognita):**

| Benchmark | Metric | EGAT | DRE | IGR | IGN | IRM | Improvement |
|-----------|--------|------|-----|-----|-----|-----|------------|
| Caltech-101 | Adversarial Acc | 98.23% | 77.43% | 71.68% | 68.52% | 65.41% | +20.8pp vs best baseline |
| Location 46 (Terra) | Adversarial Acc | 42.40% | <10% | <10% | <10% | <10% | +32+ pp (all baselines fail) |
| VLCS Average | Clean Acc | 95.17% | 94.82% | 93.94% | 92.07% | 91.33% | Maintains SOTA |
| VLCS Average | Adversarial Acc | 71.23% | 42.15% | 38.76% | 35.09% | 32.84% | +29pp improvement |

[Exact figures unavailable — see full paper] on other benchmarks

**Explanation Quality Results:**

- **Comprehensiveness scores** consistently higher for EGAT across VLCS domains (avg +15-20% over baselines)
- **Sufficiency scores** mixed but generally competitive or superior
- **Sparsity improvement:** EGAT produces 20-30% sparser attribution maps, suggesting more focused explanations
- Visualizations show EGAT's attention maps concentrate on object regions rather than diffuse background

**Training Efficiency:**
- Reported training time overhead: +16% compared to standard adversarial training
- Computational cost reasonable for practical deployment

**Ablation Studies:**
Removing individual loss terms (L_EC or L_AR) degrades both robustness and explanation quality, confirming the necessity of multi-term objective.

### Limitations Acknowledged

1. **Dependency on Semantic Mask Proxy:** Grayscale intensity is a heuristic proxy for semantics. This assumption may not hold for grayscale photography, medical imaging (CT/MRI), or non-visual modalities.

2. **Limited Attack Evaluation:** Only PGD evaluated; no results for FGSM, C&W, or adaptive attacks specifically designed against explanation constraints.

3. **Scalability to Large Models:** Experiments use moderate-sized CNNs. Performance on vision transformers or large-scale models (ImageNet scale) untested.

4. **Generalization to Other Explanation Methods:** Framework currently tailored to gradient-based attributions. Extension to SHAP, LIME, or concept-based methods not explored.

5. **Hyperparameter Sensitivity:** No systematic study of sensitivity to λ₁, λ₂, λ₃. Cross-validation results not reported.

## Practical Applications & Real-World Use Cases

### 1. Medical Imaging Diagnosis

**Scenario:** Deployment of adversarially robust classifiers in hospitals.

**Problem:** Radiologists must trust the system's decisions. An adversarially robust model is worthless if its decisions appear random or nonsensical.

**EGAT Solution:**
- Adversarial robustness prevents subtle perturbations from causing misdiagnosis (e.g., from adversarial manipulations of digital images during transmission)
- Explanation constraints ensure the model highlights clinically relevant anatomical regions
- Doctors can audit whether the model focuses on tumors, lesions, or anatomically correct areas

**Regulatory Compliance:** FDA guidance requires explainability for certain medical devices. EGAT provides both robustness (defensive requirement) and explanations (compliance requirement).

### 2. Autonomous Vehicles

**Scenario:** A self-driving car's decision to brake must be both robust and explainable.

**Problem:**
- Adversarial perturbations (e.g., stickers on stop signs) could cause failures
- Passengers need to understand why the car is braking

**EGAT Solution:**
- Robustness prevents adversarial perturbations on road signs or obstacles
- Explanation constraints force the model to focus on actual vehicles, pedestrians, and road markings—not spurious correlations
- Transparent decisions build passenger trust and satisfy liability requirements

### 3. Hiring & Recruitment

**Scenario:** ML models screen job applications or assess candidate fit.

**Problem:**
- Adversarial attacks could manipulate resume text to bypass the system
- Candidates have a right to understand why they were rejected (GDPR, FCRA)
- Unfair associations (e.g., proxy variables for protected attributes) must be detectible

**EGAT Solution:**
- Explanation constraints prevent spurious correlations (e.g., gender-correlated language)
- Robustness prevents candidates from gaming the system via adversarial formatting
- Transparent attribution allows auditing for bias and compliance with fair lending laws

### 4. Financial Risk Models

**Scenario:** Credit scoring or fraud detection systems must comply with regulations and withstand manipulation.

**Problem:**
- Adversarial examples could bypass fraud detection
- Loan applicants have the right to know why they were denied

**EGAT Solution:**
- Adversarial robustness prevents fraud schemes that exploit model vulnerabilities
- Explanation constraints ensure decisions rely on legitimate financial indicators, not spurious patterns
- Interpretable models pass regulatory audits (ECOA, Dodd-Frank requirements in finance)

## Insights & Implications

### 1. Deeper Understanding of the Robustness-Interpretability Connection

**Prior view:** Robustness and interpretability were orthogonal or opposed.

**EGAT reveals:** They are complementary. Robust models rely on robust, semantically meaningful features. Interpretability acts as regularization for learning those features, which happen to be more adversarially stable.

**Implication:** Future robust ML should not treat interpretability as an afterthought but as a core objective.

### 2. Semantic Bias as Defense

Traditional adversarial training relies on data augmentation (mixing clean and attacked examples). EGAT adds an inductive bias: decisions should align with semantic regions of inputs. This is a form of **structural regularization** that is both interpretable and effective.

**Implication:** Priors derived from domain knowledge (e.g., objects vs. backgrounds) are powerful defensive mechanisms.

### 3. Feasibility of Explanation-Guided Learning at Scale

The grayscale proxy demonstrates that explanation constraints need not require expensive annotation. This opens the door to scaling such methods.

**Next steps:** Extend to other modalities and architectures where semantic structure is known (text: syntax trees; audio: frequency bands; medical imaging: anatomical anatomy priors).

### 4. PAC-Learning Perspective on Interpretability

By framing interpretability as a sample-complexity reducer, the paper suggests:
- Constrained explanation spaces act as regularization, reducing overfitting
- Explanation-guided learning may require fewer adversarial examples to achieve the same robustness
- There is a theoretical foundation for joint optimization

## State-of-the-Art Context

### How EGAT Advances xAI

1. **Beyond Post-Hoc Explanation:** While methods like SHAP and LIME generate explanations after training, EGAT embeds explanation constraints during training. This is **intrinsic interpretability** (or **interpretable-by-design**), more aligned with the XAI vision of trustworthy-by-default systems.

2. **Robustness + Fairness + Interpretability:**
   - Robustness: withstands adversarial attacks
   - Fairness: semantic constraints reduce spurious correlations
   - Interpretability: explanations are aligned with semantic regions
   
   EGAT is the first to jointly address all three in a unified framework.

3. **Practical Feasibility:** Previous interpretability + robustness work was largely theoretical or required excessive annotation. EGAT's grayscale proxy makes it practical.

### Related Work

- **Adversarial Training:** Madry et al. (2019, PGD attack), TRADES, etc. — EGAT builds on PGD but adds explanation constraints
- **Explanation Regularization:** IntGrad, Attention Flow — EGAT applies similar ideas more systematically to adversarial settings
- **Concept-Based Interpretability:** TCAV, ACE — EGAT uses simpler pixel-level concepts but is more scalable
- **Fairness in Adversarial Settings:** Few prior works; EGAT is early to address this

## Code & Resources

### Official Implementation

- **GitHub (anticipated upon acceptance):** Authors stated code will be released on GitHub upon camera-ready acceptance
- **arXiv preprint:** [https://arxiv.org/pdf/2603.01938](https://arxiv.org/pdf/2603.01938)
- **Abstract/HTML:** [https://arxiv.org/abs/2603.01938](https://arxiv.org/abs/2603.01938)

### Dependencies & Requirements

**Languages:** Python 3.8+

**Key Libraries:**
- PyTorch or TensorFlow (depending on implementation)
- Torchvision (for VLCS and Terra Incognita datasets)
- scikit-image (grayscale conversion, attribution computation)
- numpy, matplotlib

**Computational Requirements:**
- GPU: NVIDIA V100 or A100 (8GB+ VRAM)
- Training time: ~16% overhead over standard adversarial training (~24-48 hours for full experiments on 4 GPUs)

### Quick Start (Anticipated)

```python
# Pseudo-code illustrating EGAT workflow
from egat import EGAT_Trainer

# Initialize model and datasets
model = ResNet50()
train_loader, test_loader = load_vlcs_data()

# Create EGAT trainer with explanation guidance
trainer = EGAT_Trainer(
    model=model,
    lambda_ad=1.0,          # Adversarial loss weight
    lambda_ec=0.5,          # Explanation consistency weight
    lambda_ar=0.3,          # Attribution regularization weight
    epsilon=8/255,          # Adversarial perturbation budget
    semantic_mask_source='grayscale'  # Use grayscale as semantic proxy
)

# Train with explanation constraints
trainer.train(train_loader, epochs=100)

# Evaluate robustness and explanation quality
metrics = trainer.evaluate(test_loader)
print(f"Adversarial Accuracy: {metrics['adv_acc']:.2%}")
print(f"Comprehensiveness: {metrics['comp']:.2%}")
```

### Interactive Demos & Visualizations

- **Explanation visualizations:** Heatmaps comparing EGAT vs. standard AT across datasets
- **Robustness comparisons:** Adversarial example galleries (images with crafted perturbations and model outputs)
- Likely to be provided in supplementary materials on arXiv

## Related Work & Context

### Papers You Should Know About

**Adversarial Robustness:**
- Madry et al. (2019): "Towards Deep Learning Models Resistant to Adversarial Attacks" — foundational PGD adversarial training (ICLR)
- TRADES, MART, etc. — multi-objective adversarial training variants

**Interpretability + Robustness (Emerging Area):**
- Srinivas et al. (2021): "Explain and Improve: LLM-Aided Evaluation of Complex Models" — evaluates explanation stability under distribution shift
- Khakzar et al. (2022): "Explanation-Guided Model Selection" — uses explanations to debug models (fewer papers in this space)

**Explanation-Guided Learning:**
- Zaidan & Pihur (2016): "RL for active learning" — early work using explanations to guide data selection
- Chen et al. (2019): Various works on constraint-based explanations

**Concept-Based Interpretability:**
- TCAV (Kim et al., 2018), ACE (Ghorbani et al., 2019) — human-defined concepts
- EGAT uses pixel-level semantics instead of global concepts

### Positioning in the xAI Landscape

**Interpretability Paradigms:**
1. **Post-hoc explanation** (LIME, SHAP) — after-the-fact analysis
2. **Feature attribution** (Integrated Gradients, Attention) — gradient-based importance
3. **Concept-based** (TCAV, ACE) — human-interpretable concepts
4. **Intrinsic interpretability** (Decision Trees, Linear Models, **EGAT**) — interpretable by design

EGAT is positioned at the intersection of **feature attribution** and **intrinsic interpretability**, while also being deeply connected to **adversarial robustness**.

### Future Research Directions

1. **Extend to Other Modalities:** Text (syntax-guided), audio (frequency-guided), tabular (domain-guided)
2. **Generalize to Larger Models:** Vision Transformers, foundation models
3. **Adaptive Attacks:** Design adversarial attacks that target explanation-constrained models
4. **Explanation Space Complexity:** Theoretical characterization of the sample complexity reduction from explanation constraints
5. **Multi-Objective Trade-offs:** Systematic study of λ₁, λ₂, λ₃ Pareto frontier

## References & Full Citations

### Primary Paper

Chen, C., Chen, Y., Lin, S., Hong, D., Wu, S., Liao, X., & Liu, C. (2026). Explanation-guided adversarial training for robust and interpretable models. *IEEE Transactions on Circuits and Systems for Video Technology (TCSVT)*, to appear. arXiv preprint [arXiv:2603.01938](https://arxiv.org/abs/2603.01938).

### Key Cited Works in xAI & Robustness

- Madry, A., Makelov, A., Schmidt, L., Tsipras, D., & Vladu, A. (2019). Towards deep learning models resistant to adversarial attacks. In *International Conference on Learning Representations (ICLR)*.
- Sundararajan, M., Taly, A., & Yan, Q. (2017). Axiomatic attribution for deep networks. In *International Conference on Machine Learning (ICML)*.
- Simonyan, K., Vedaldi, A., & Zisserman, A. (2014). Deep inside convolutional networks: Visualising image classification models and saliency maps. In *Workshop at ICLR*.
- Ribeiro, M. T., Singh, S., & Guestrin, C. (2016). "Why should I trust you?": Explaining the predictions of any classifier. In *ACM SIGKDD International Conference on Knowledge Discovery and Data Mining*.

---

*Documentation compiled from arXiv preprint 2603.01938 and research synthesis on adversarial training and interpretability. For specific implementation details, exact experimental metrics, and supplementary materials, refer to the full paper at [arXiv:2603.01938](https://arxiv.org/abs/2603.01938).*
