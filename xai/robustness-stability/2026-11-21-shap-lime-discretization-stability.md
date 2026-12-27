# When Feature Representation Changes Local Explanations: A Controlled Comparison of SHAP and LIME under Numerical Discretization

**ArXiv ID:** [2611.21159](https://arxiv.org/abs/2611.21159)

## Executive Summary

This paper presents a controlled empirical study comparing how KernelSHAP and LIME respond to changes in feature representation, specifically numerical discretization. The key finding is that while model predictions remain stable when a continuous feature is discretized, local explanations—particularly SHAP attributions—can shift substantially, raising questions about the stability and reliability of these widely-used explainability methods for practical use in feature representation decisions.

## Problem Statement

Feature representation is a fundamental choice in machine learning pipelines. Features are often discretized (binned) for various reasons: interpretability, handling missing values, capturing non-linear relationships, or preparing data for specific algorithms. However, the impact of representation choices on model transparency is poorly understood.

Practitioners rely on post-hoc explainability methods like SHAP and LIME to understand model decisions. A critical question arises: **if the model's predictions remain stable under representation changes, do the explanations also remain stable?**

This paper addresses the gap by conducting a systematic study of this disconnect. Prior work has shown that SHAP and LIME can be unstable, but the relationship between model stability and explanation stability remains underexplored. The authors investigate whether representation-induced explanation instability is an artifact of the explainability method or reflects genuine model behavior.

## Core Concepts & Theory

### Local Explanation Methods

**SHAP (SHapley Additive exPlanations):** SHAP attributes model predictions to individual features using Shapley values from cooperative game theory. For each instance, it computes a weighted average contribution of each feature. The KernelSHAP variant uses a local linear approximation around the target instance.

- **Key property:** Theoretically grounded in game theory; satisfies desirable axioms (efficiency, dummy, symmetry, additivity)
- **Mechanism:** Perturbs features, queries the model, and uses a weighted least-squares fit to estimate feature contributions
- **Sensitivity:** Depends on the background dataset (reference samples) used for perturbation

**LIME (Local Interpretable Model-Agnostic Explanations):** LIME approximates a black-box model locally with a simple, interpretable linear model. It perturbs the input, queries the model, and weights samples by proximity to the original instance.

- **Key property:** Model-agnostic; produces human-readable linear weights
- **Mechanism:** Gaussian perturbation in the original feature space; local weighting based on distance
- **Sensitivity:** Dependent on perturbation scheme and weighting kernel

### Feature Representation and Its Effects

**Numerical Discretization:** Binning a continuous feature into categorical buckets. Common strategies include:
- **Equi-width:** Equal-width bins (e.g., age 0-20, 20-40, etc.)
- **Quantile-based:** Equal-frequency bins (each bin contains ~equal data)

**Why representation matters for explanations:** From the explainer's perspective, discretization changes the input space geometry. For KernelSHAP, the perturbation background and feature cardinality shift. For LIME, the perturbation strategy (Gaussian in continuous space) becomes misaligned with discretized features.

The paper's key insight: even if the model—learned on discretized features—makes the same predictions, the explainability methods may interpret features differently because the input representation has changed.

### Faithfulness vs. Explanation Stability

**Faithfulness:** An explanation accurately reflects the model's decision process (does SHAP/LIME correctly explain what the model uses?).

**Stability:** Explanations should not shift dramatically under small, conceptually similar changes to the input (representation change).

The paper separates these concerns. A model can be faithful to a representation yet have unstable explanations when the representation changes.

## Main Ideas & Key Contributions

### 1. **Controlled Experimental Design**

The authors held the model constant (frozen random forest trained on the original representation) and changed only the input representation. This isolates the effect of representation on explanations from model adaptation effects.

- **Dataset:** UCI Adult income dataset (continuous and categorical features)
- **Target feature:** Age (continuous, normally distributed)
- **Binning strategies:** Equi-width and quantile-based at 3, 5, and 10 bins
- **Instances explained:** 120 held-out test examples
- **Explainers:** KernelSHAP and LIME with standard hyperparameters
- **Runs:** Multiple random seeds to quantify intrinsic variance

### 2. **Key Empirical Findings**

#### Finding 1: Predictions Are Stable; Attributions Are Not

- **Predictions:** Only 0.8–5.8% of instances changed their predicted class when age was discretized
- **Model performance:** Held-out ROC-AUC stayed above 0.9097 (vs. 0.9138 originally), a negligible drop
- **Attributions:** Despite this stability, 45–94% of instances showed large age attribution changes in KernelSHAP, exceeding the method's own run-to-run noise

**Insight:** Representation changes can destabilize explanations without destabilizing predictions, suggesting explanation instability is not simply inheriting model instability.

#### Finding 2: SHAP Exceeds Its Own Noise Floor

For KernelSHAP, the age attribution change exceeded the method's sampling noise floor in **all six** discretization conditions (3 bin counts × 2 strategies). The normalized attribution change ranged from 0.59× to 2.15× the noise floor.

For LIME, the change exceeded its noise floor in only **2 of 6** conditions, suggesting LIME is more robust to representation changes (though it remains less stable overall due to higher intrinsic noise).

#### Finding 3: Feature Rankings Are Robust

Despite large individual attribution shifts, feature importance rankings were remarkably stable:
- **Spearman correlation:** 0.979–1.00 across conditions
- **Top-3 overlap:** Perfect (1.00) across all conditions
- **Implication:** If you only care about which features matter most, representation changes have minimal impact

#### Finding 4: LIME's Instability is Sampling, Not Representation

For LIME, re-running the explainer on the same representation caused more ranking perturbation than changing the representation. This highlights that LIME's primary stability issue is its inherent sampling noise, not sensitivity to representation.

### 3. **Why SHAP Reacts Strongly**

The authors provide a theoretical explanation:

**For a frozen model** explained in two representations (continuous vs. discretized), KernelSHAP's perturbation scheme effectively queries a different "background" and input space. The discretized version:
1. Reduces effective feature cardinality (fewer distinct values)
2. Changes the perturbation distribution (discrete instead of continuous)
3. Alters the local linear approximation surface

This explains why SHAP attributions shift: the method is probing a geometrically different input space, even though the model's decision boundary hasn't changed.

## Methodology & Implementation

### Experimental Setup

1. **Base model:** Random forest (100 trees, trained on original Adult dataset with continuous age)
2. **Instances:** 120 held-out test examples
3. **Representation changes:** Discretize age via:
   - Equi-width binning: 3, 5, 10 bins
   - Quantile-based binning: 3, 5, 10 bins
4. **Frozen-model design:** The model is never retrained; only input representation changes
5. **Explanation:** KernelSHAP and LIME applied to both representations with 10 random seeds

### Metrics

- **Attribution shift:** Absolute change in age attribution (normalized by standard deviation across seeds)
- **Class flip:** Did predicted class change? (0.8–5.8% of instances)
- **Noise floor:** Intrinsic variance of explainer across seeds
- **Feature ranking stability:** Spearman correlation and top-k overlap of feature importance rankings

### Data & Code

- **Dataset:** UCI Adult income dataset (preprocessed, 48,842 instances)
- **Code:** Likely reproducible via standard scikit-learn and LIME/SHAP libraries (not explicitly linked in search results; check arxiv.org for supplementary materials)

### Limitations

1. **Single dataset, single task:** Findings may not generalize to other domains (medical, financial, etc.)
2. **Frozen-model assumption:** Real workflows often retrain on new representations; this study isolates representation effects
3. **Limited explainers:** Only KernelSHAP and LIME tested; other methods (Integrated Gradients, DeepLIFT) not covered
4. **Representation change is confounded:** When discretizing, it's unclear whether instability stems from reduced cardinality, changed perturbation distribution, or both

## Practical Applications & Real-World Use Cases

### 1. **Data Preprocessing Decisions**

When preparing features for a model, practitioners must choose representation. For example:
- **Age in years** (continuous) vs. **age groups** (categorical: young, middle-aged, senior)
- **Income (USD)** (continuous) vs. **income bins** (low, medium, high income)

**Practical implication:** Even if discretization doesn't hurt predictions, explanations may differ. Users of SHAP should be aware that explanation changes don't necessarily signal model problems—they may reflect the explainability method's sensitivity to input geometry.

### 2. **Model Transparency in Regulated Industries**

**Healthcare, Finance, Legal:** Regulators (GDPR, FDA, AI Act) increasingly require explainability. 

- If a model is deployed with continuous age but explanations are needed for a discretized version (e.g., for user-friendly communication), representations matter
- Decision-makers must distinguish between stability due to robustness vs. stability due to limited explanation sensitivity (like LIME's overall high noise)

### 3. **Feature Engineering and Model Debugging**

When explaining model failures:
- Instability in SHAP attributions under representation change ≠ model instability
- Practitioners should verify model stability independently (e.g., via cross-validation or held-out test performance)
- Large explanation shifts may be artifacts of the explanation method, not evidence of a problematic model

### 4. **Explanation Benchmarking**

When evaluating explainability methods:
- Representation-induced explanation drift is a confounding factor
- Benchmarks should report both model and explanation stability
- Studies claiming SHAP/LIME "instability" should clarify whether instability reflects model uncertainty or explainability method artifacts

## Insights & Implications

### 1. **Implications for Trustworthiness**

The finding that explanations shift while predictions don't raises a fundamental question: **Can we trust explanations if they're sensitive to representation?**

The authors argue this is not a dealbreaker for SHAP/LIME but a limitation to understand:
- If the goal is ranking features (which ranking matters most), representation changes have minimal impact
- If the goal is interpreting absolute attribution magnitudes or understanding detailed decision logic, practitioners must account for representation effects

### 2. **Post-Hoc Explanations and Model Design**

This work supports a broader theme in XAI: **post-hoc explanations are explanations of the input-model pair, not just the model**. Changing the input representation changes the input-model interaction, and explanations rightfully reflect this.

This has implications for the "Beyond Explainable AI" paradigm (arXiv:2602.24176), which critiques post-hoc XAI as fundamentally limited. This paper provides empirical evidence that explanation stability depends on input representation, a factor often overlooked in model development.

### 3. **SHAP vs. LIME in Practice**

Counterintuitively, LIME's higher overall instability (due to sampling noise) makes it more robust to representation changes. SHAP's lower sampling noise doesn't translate to robustness against representation-induced shifts.

**Practical takeaway:** Method choice involves trade-offs. LIME's high noise is a liability in many contexts, but it shields against representation-induced instability. SHAP is more stable overall but more sensitive to input geometry.

### 4. **Open Questions for Future Research**

1. **Multi-feature discretization:** What happens when multiple features are discretized simultaneously?
2. **Model retraining:** If the model is retrained on the discretized representation, do explanation shifts persist?
3. **Other domains:** Do findings generalize to tabular data beyond income prediction, or to images and text?
4. **Causality:** Is explanation shift meaningful (reflecting genuine changes in feature relationships) or purely technical (geometry of perturbation space)?
5. **Specification sensitivity:** How do SHAP/LIME hyperparameters (background size, perturbation strategy) interact with representation changes?

## Code & Resources

**ArXiv Paper:** [https://arxiv.org/abs/2611.21159](https://arxiv.org/abs/2611.21159)

**Formats:**
- **PDF:** [https://arxiv.org/pdf/2611.21159](https://arxiv.org/pdf/2611.21159)
- **HTML:** [https://arxiv.org/html/2611.21159](https://arxiv.org/html/2611.21159)

**Author & Affiliation:**
- **Parv Patel**, Indian Institute of Technology (IIT) Palakkad

**Dependencies:**
- Python 3.x
- scikit-learn (Random Forest)
- LIME (for LIME explainer)
- SHAP (for KernelSHAP)
- numpy, pandas (data handling)
- UCI Adult dataset (available from UCI ML Repository or via pandas)

**Computational Requirements:**
- Modest: Random forest + 120 instances explained at multiple discretization levels
- Expected runtime: Minutes to hours on standard hardware

**Code Availability:**
Not explicitly mentioned in search results. Code may be available:
- As supplementary material on arXiv (check the "Other" or "Materials" section)
- On the author's GitHub (search "Parv Patel discretization" or similar)
- Contact author directly (typical for recent arXiv papers)

## Related Work & Context

### SHAP and LIME Foundations

- **SHAP:** Lundberg & Lee (NIPS 2017) introduced the method; subsequent work improved efficiency (TreeExplainer, DeepExplainer)
- **LIME:** Ribeiro et al. (KDD 2016) proposed LIME; known for interpretability but limited theoretical guarantees
- **Stability of SHAP/LIME:** Prior work (e.g., 2203.00734 "Framework for Evaluating Faithfulness") has documented instability in both methods

### Representation and Explanation Interactions

**Related concepts:**
- **Feature importance ranking stability:** This paper shows rankings are stable even when attributions shift (a nuanced finding)
- **Discretization's impact on ML models:** Literature shows discretization affects model performance; this paper extends to explanations
- **Perturbation-based explanations:** LIME and SHAP rely on perturbation; this work clarifies that perturbation space geometry matters

### Broader XAI Critique

**Position papers on XAI limitations:**
- **"Beyond Explainable AI" (2602.24176):** Argues post-hoc XAI has fundamental limitations; this empirical study provides concrete evidence
- **"Explainable AI Needs Formalization" (2409.14590):** Calls for formal frameworks; this paper highlights a formal gap (representation-invariance)

### Connections to Mechanistic Interpretability

While this paper focuses on post-hoc attribution methods, it raises questions relevant to mechanistic interpretability: 
- Do mechanistic findings depend on input representation?
- Should mechanistic analyses account for representation effects?

This suggests a research direction: bridging post-hoc and mechanistic approaches via representation-aware explanations.

### Practical Guides

- **SHAP documentation:** Best practices, hyperparameter selection
- **LIME documentation:** Perturbation strategies, kernel choice
- **Why AI-Generated Text Detection Fails (2603.24): Similar methodology (representation changes) applied to detection systems

## Summary and Future Directions

This paper makes a focused but important contribution: **explanation stability cannot be assumed even when model stability is high**. The controlled, frozen-model design cleanly isolates representation effects, and the empirical findings are clear and reproducible.

**Key takeaway for practitioners:**
1. When changing feature representation, verify that explanations align with domain understanding
2. Feature ranking stability (which matters most) is more robust than attribution magnitude stability
3. SHAP is not inherently "unstable"; it's sensitive to input geometry—a property with both benefits and drawbacks

**For the broader XAI community:**
This work supports calls for more rigorous evaluation of explainability methods, including under realistic conditions like representation changes. It also highlights why explanation evaluation requires a framework that accounts for input-model interactions, not just model properties.

---

**Citation:**
Patel, P. (2026). When feature representation changes local explanations: A controlled comparison of SHAP and LIME under numerical discretization. *arXiv preprint arXiv:2611.21159*.
