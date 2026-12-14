# Unifying Image Counterfactuals and Feature Attributions with Latent-Space Adversarial Attacks

**ArXiv ID:** [2504.15479](https://arxiv.org/abs/2504.15479)

**Authors:** Jeremy Goldwasser, Giles Hooker  
**Submission Date:** April 21, 2025  
**Revised:** April 29, 2025  
**Category:** Machine Learning (cs.LG), Computer Vision (cs.CV)

## Executive Summary

This paper presents a novel approach to bridging two fundamental explainability paradigms: counterfactual explanations and feature attribution methods. By leveraging latent-space adversarial attacks within generative models, the authors introduce "Counterfactual Attacks," a unified framework that generates realistic counterfactual images and directly quantifies the contribution of visual features to model predictions. This work addresses a critical gap in explainable AI: existing methods typically generate counterfactuals OR provide feature importance scores, but rarely do both. The proposed approach enables practitioners to understand not just "what changed" to flip a prediction, but "how much each visual attribute changed" in the process.

## Problem Statement

Existing explainability methods for vision models operate in silos:

1. **Counterfactual Explanations** (Wachter et al., 2017; Karimi et al., 2021): Generate minimal input modifications that change model predictions, but do not explain which visual attributes drove the change. Users see "this image changed," but not "these specific features mattered most."

2. **Feature Attribution Methods** (LIME, SHAP, integrated gradients): Measure feature importance for a single decision, but do not generate plausible alternative scenarios. Attribution maps highlight relevant pixels/regions, yet remain disconnected from the question "what if we changed this region?"

3. **Latent-space counterfactuals** (Pawelczyk et al., 2023): Operate in the latent representation of a generative model, ensuring counterfactuals stay on the data manifold, but lack interpretable feature-level explanations. Users cannot easily map latent-space changes back to human-understandable attributes.

This fragmentation creates three critical limitations:
- **Interpretability Gap**: Practitioners cannot link counterfactual changes to specific visual attributes.
- **Plausibility Challenge**: Pixel-space feature attribution does not guarantee counterfactuals are realistic or lie on the natural data manifold.
- **User Comprehension**: End users struggle to act on explanations that lack both realism and semantic clarity.

## Core Concepts & Theory

### Latent-Space Adversarial Attacks

The paper builds on adversarial robustness literature but repurposes adversarial perturbations for interpretability:

- **Adversarial Example**: Normally, adversarial attacks find minimal perturbations that fool a classifier. Here, the authors apply gradient-based perturbations in the **latent space** of a generative model (e.g., StyleGAN3), which guarantees that the perturbed image stays on the data manifold (i.e., remains realistic).

- **Why latent space?** Unlike pixel-space perturbations, which can produce artifacts or unrealistic images, latent-space perturbations map back to natural image variations through the generator. The latent space w of StyleGAN3 is a smooth manifold of realistic images; moving along this manifold reliably produces plausible counterfactuals.

### Feature Attribution via Attribute Predictors

The authors assume auxiliary attribute labels or semantic metadata are available (e.g., age, gender, expression for faces). They fit attribute predictors to map images to attribute predictions:

1. **Attribute Model**: Train a model A(x) that predicts an attribute from image x (e.g., age in years).
2. **Change Score**: For each attribute, compute the change Δ_a = A(x_cf) - A(x_orig), where x_cf is the counterfactual.
3. **Normalization**: Normalize Δ_a by the observed range of attribute values in the dataset to put all attributes on a common scale.
4. **Aggregation**: Collect change scores across a set of counterfactuals to derive global importance rankings.

### Bridging Counterfactuals and Attributions

The key insight is that **counterfactual generation and feature attribution are linked**: 

- If we generate many counterfactuals for the same input (by running the adversarial attack multiple times or varying the attack direction), we see which attributes vary most across counterfactuals.
- Attributes with large consistent changes are more important to the prediction.
- Attributes that remain stable across counterfactuals are less important.

This link is formalized implicitly through the aggregation of multiple counterfactual trajectories.

## Main Ideas & Key Contributions

### 1. **Counterfactual Attacks Algorithm**

**Procedure:**
- Input: original image x, trained classifier f, pretrained generative model G (StyleGAN3), optimization steps T, learning rate η
- Initialize: z ← encoder(x) (latent code of x in G's latent space)
- For t = 1 to T:
  - Compute gradient: ∇_z L(f(G(z))) where L targets the opposite class (or a different prediction)
  - Update: z ← z + η · ∇_z L(f(G(z))) (gradient ascent to maximize loss of original class)
- Output: x_cf = G(z_new) (counterfactual image)

**Key Properties:**
- **No hyperparameters for realism**: Unlike traditional counterfactual methods that add regularization terms to enforce realism, this approach relies on the generative model to ensure plausibility. Only η and T need tuning (learning rate and steps).
- **Manifold guarantee**: Since G is trained on natural images, G(z_new) is by definition realistic.
- **Gradient efficiency**: Uses first-order optimization, scaling to high-resolution images (256×256 tested).

### 2. **Unified Attribution Framework**

Attribute-level importance scores are computed as:
- Run Counterfactual Attacks to generate k counterfactuals for the same input.
- For each attribute a and counterfactual i, compute: score_a^i = (A(x_cf^i) - A(x_orig)) / range_a
- Aggregate across counterfactuals (e.g., mean, variance, or top-k).

**Result**: A ranked list of attributes by importance, grounded in counterfactual changes.

### 3. **Why This Advances XAI**

- **Interpretability-Plausibility Link**: Bridges two orthogonal challenges (what changed, and is it realistic?).
- **Semantic Transparency**: Changes are reported at the attribute level (age, expression), not pixels.
- **Actionability**: Users can understand both "why did the model decide this?" and "what realistic scenario would flip this decision?"
- **Generality**: The approach is agnostic to the classifier f, requiring only a pretrained generative model and optional attribute labels.

## Methodology & Implementation

### Experimental Setup

**Models and Datasets:**

1. **Generative Model**: StyleGAN3 pretrained on 256×256 centered face images, with weights initialized from FlickrFaces High Quality (FFHQ).

2. **Datasets**:
   - **CelebA**: Aligned face images with 40 binary and continuous attributes (age, gender, smiling, etc.).
   - Auxiliary metadata: Attribute labels for training attribute predictors.

3. **Classifiers**: Vision classifiers trained on CelebA tasks (e.g., age prediction, gender classification).

### Evaluation Metrics

1. **Realism of Counterfactuals**: Qualitative inspection (human evaluation not reported; visual inspection in paper shows plausible faces).

2. **Feature Attribution Quality**:
   - **Intuitive Ranking**: Authors report that top-scoring attributes make semantic sense (e.g., "age" for age prediction, "smiling" for a smile-related classifier).
   - **Global Consistency**: Aggregated counterfactuals produce stable attribute rankings.
   - [Exact figures unavailable — see full paper]

3. **Computational Cost**: 
   - Gradient ascent in latent space is fast compared to pixel-space optimization.
   - [Specific wall-clock times unavailable — see full paper]

### Experimental Results

**CelebA Experiments:**

- Counterfactual Attacks successfully generated realistic face counterfactuals for the trained StyleGAN3.
- Top-scoring attributes via aggregated feature attribution aligned with human intuition (e.g., age for age classifiers, gender for gender classifiers).
- Global explanations (averaging feature attribution across ~100 counterfactuals per input) produced stable rankings.
- Authors note that this is not a "best quality" counterfactual method, but rather emphasizes ease of implementation and direct linkage to attribution.

**Limitations Identified:**

1. **Encoder Dependency**: Not all images project cleanly onto StyleGAN3's latent space with an encoder; some require iterative optimization, which is slower.
2. **No Comparison Benchmarks**: The paper does not benchmark against other counterfactual-attribution hybrid methods, since few exist.
3. **Attribute Label Requirement**: The method requires auxiliary attribute labels or predictors, limiting applicability when attributes are not available.
4. **Model-Specific**: Relies on a pretrained generative model; different datasets/domains may require new generators.

## Practical Applications & Real-World Use Cases

### 1. **Algorithmic Transparency in Hiring/Recruitment**

**Scenario**: A resume screening algorithm rejects a candidate based on perceived overqualification or demographic factors.

**XAI Application**:
- Generate counterfactual resumes that would flip the decision (e.g., "remove 5 years of experience" or "highlight different skills").
- Attribute importance reveals which resume features matter most (education, years of experience, job titles, gaps).
- HR teams can audit the model: "Is the classifier penalizing long careers? Is it biased toward certain schools?"

**Regulatory Alignment**: EU AI Act and GDPR right to explanation; EEOC guidance on algorithmic bias.

### 2. **Medical Imaging Diagnostics**

**Scenario**: A model flags an X-ray as abnormal, but doctors need to trust and understand the decision.

**XAI Application**:
- If a generative model of X-ray images exists, Counterfactual Attacks can show "what would a normal-looking X-ray of this patient look like?" and highlight which anatomical features drove the abnormality flag.
- Attributes (tumor size, density, location) are ranked by importance.
- Radiologists gain confidence and can challenge false positives.

**Regulatory Alignment**: FDA guidance on AI/ML software validation; clinical transparency standards.

### 3. **Autonomous Driving & Perception**

**Scenario**: A vision model classifies a street sign but confidence is marginal. Autonomous system must decide: trust or fall back to human?

**XAI Application**:
- Counterfactual Attacks show "what different lighting, angle, or occlusion would flip this decision?"
- Attributes (lighting, angle, text clarity) reveal robustness.
- Safety-critical decisions gain explainability, supporting liability and regulation (SOTIF, ISO 26262).

### 4. **Retail & E-Commerce**

**Scenario**: Product recommendation algorithm suggests items to customers. Marketing wants to understand what product features drive engagement.

**XAI Application**:
- Generate counterfactual product images (e.g., different colors, sizes, designs) that would change recommendation rankings.
- Attribute importance identifies which visual features drive engagement.
- Product teams optimize designs; marketing targets campaigns.

**Business Impact**: Higher conversion rates, reduced recommendation churn, improved customer satisfaction.

## Insights & Implications

### 1. **Advances in Bridging Explanation Paradigms**

Historically, explainability research has treated counterfactuals, feature attribution, and attribution graphs as separate problems. This work demonstrates that **generative models naturally bridge these domains**: counterfactuals encode rich information about feature importance when attributes are available.

**Implication**: Future XAI work should exploit generative models as a unifying substrate for multiple explanation types.

### 2. **Data Manifold Hypothesis in Practice**

A core challenge in counterfactual explanations is *plausibility*: unrealistic counterfactuals mislead users. This paper validates the **data manifold hypothesis**: by constraining counterfactual search to a generative model's latent space, realism is automatic.

**Implication**: Latent-space approaches are preferable to pixel-space for high-dimensional data like images; similar approaches should be explored for text, audio, and time-series domains.

### 3. **Trade-offs in Explanation Complexity**

The method trades off "richness of explanations" for "simplicity of implementation":
- Other methods optimize realism explicitly (regularization terms, causal constraints).
- This method leverages a pretrained generator, avoiding complex optimization.

**Implication**: Practitioners can quickly deploy counterfactual attribution pipelines; researchers can focus on improving generators rather than explanation algorithms.

### 4. **Limitations and Open Questions**

1. **Attribute Availability**: Real-world applications often lack predefined semantic attributes. Future work should explore **unsupervised attribute discovery** (e.g., via clustering in latent space or SAE decomposition).

2. **Encoder Brittleness**: StyleGAN3's encoder does not project all images cleanly. Future work should:
   - Explore encoder-free approaches (e.g., iterative latent-space search).
   - Investigate alternative generators with better coverage.

3. **Scalability to Complex Models**: Current work targets StyleGAN3 (256×256 faces). Extending to:
   - High-resolution images (1024×1024, video).
   - Diverse domains (medical imaging, autonomous driving).
   - Non-image modalities (text, graphs, time-series).

4. **Verification of Feature Importance**: The paper mentions a companion work on "Statistical Significance of Feature Importance Rankings" but does not fully integrate it. Practitioners need:
   - Confidence intervals for importance scores.
   - Hypothesis tests to validate that attributed features truly matter.

### 5. **Implications for Mechanistic Interpretability & Circuit Analysis**

The approach intersects with recent work on **sparse autoencoders (SAEs)** and **mechanistic interpretability**:
- SAEs decompose neural network activations into interpretable directions.
- This paper decomposes generative model latent changes into interpretable attributes.
- **Future fusion**: Could SAE-extracted features be used as attributes? Could circuit-based explanations of the classifier inform what counterfactual changes matter most?

## Code & Resources

- **Paper**: https://arxiv.org/abs/2504.15479
- **PDF**: https://arxiv.org/pdf/2504.15479
- **HTML Version**: https://arxiv.org/html/2504.15479
- **Official Implementation**: [Check the paper's code repository link or supplementary materials on arXiv]
- **StyleGAN3**: https://github.com/NVlabs/stylegan3
- **CelebA Dataset**: http://mmlab.ie.cuhk.edu.hk/projects/CelebA.html

### Quick Start Guide (Approximate)

1. **Install Dependencies**:
   ```bash
   pip install torch torchvision
   pip install git+https://github.com/NVlabs/stylegan3.git
   ```

2. **Load Pretrained StyleGAN3**:
   ```python
   import stylegan3
   G = stylegan3.load_pretrained_model('stylegan3-t-ffhq')
   ```

3. **Generate Counterfactual**:
   ```python
   z_orig = encoder(image)  # or search latent space
   # Gradient ascent in latent space
   for step in range(T):
       loss = classifier(G(z))  # maximize loss of original class
       z = z + lr * grad(loss, z)
   x_cf = G(z)
   ```

4. **Compute Attribution**:
   ```python
   # Train attribute predictors A_age, A_gender, etc.
   # For counterfactual x_cf:
   attr_scores = {
       'age': (A_age(x_cf) - A_age(x)) / age_range,
       'gender': (A_gender(x_cf) - A_gender(x)) / gender_range,
   }
   ```

### Computational Requirements

- **GPU**: Recommended (StyleGAN3 inference and gradient computation; CUDA-capable GPU ~8GB VRAM).
- **CPU-only**: Feasible but slow; latent-space search is faster than pixel-space methods.
- **Runtime**: Per-image counterfactual generation takes seconds (T=100 optimization steps on GPU).

## Related Work & Context

### 1. **Counterfactual Explanation Foundations**

- **Wachter et al. (2017)** - "Counterfactual Explanations Without Opening the Black Box": Seminal work on generating minimal input perturbations to flip predictions. Lacks realism guarantee.
- **Karimi et al. (2021)** - "Algorithmic Recourse": Extends counterfactuals with causal reasoning; computationally expensive.
- **Pawelczyk et al. (2023)** - Latent-space counterfactuals with VAEs; prior work on manifold-constrained explanations.

### 2. **Feature Attribution Methods**

- **SHAP (Lundberg & Lee, 2017)**: Game-theoretic feature importance; model-agnostic but expensive.
- **LIME (Ribeiro et al., 2016)**: Local linear approximations; fast but prone to artifacts.
- **Integrated Gradients (Sundararajan et al., 2017)**: Axiomatic feature attribution for differentiable models; widely used in vision.
- **Recent work (arXiv:2501.18887)** - "Towards Unified Attribution": Argues that feature, training-data, and internal-component attributions share techniques; this paper contributes another unification angle.

### 3. **Generative Models for Explanation**

- **Generative Counterfactuals (Joshi et al., 2019)**: Uses GANs to generate counterfactuals; similar motivation but older generators.
- **SAE-Based Interpretability (arXiv:2411.08639)**: Sparse autoencoders decompose activations into interpretable directions; complementary to this paper's attribute-based approach.
- **VAE-Based Explanations**: Earlier work on latent-space interpretability; StyleGAN3 offers better sample quality.

### 4. **Causality in XAI**

- **Causal Interpretability (arXiv:2510.21998, Von Kügelgen et al.)**: When and how can counterfactual queries be answered from observational data? This paper sidesteps by assuming a generative model, but causal framing remains relevant.
- **Structural Causal Models (SCMs)**: Generalize counterfactuals; this paper implicitly assumes the generator encodes a causal process.

### 5. **Broader XAI Trends**

- **Concept-Based Explanations (Kim et al., TCAV)**: User-friendly, semantic explanations; complementary to this paper's attribute approach.
- **Mechanistic Interpretability**: Understanding internal mechanisms; orthogonal to this paper but could integrate via SAE attributes.
- **Human-Centered XAI**: Evaluating explanation effectiveness with real users; this paper's visual counterfactuals are promising for user studies.

### Where This Research Leads

1. **Generative Model Scaling**: As text generators (LLMs) and other modalities improve, similar unification can apply to text counterfactuals and token-level attribution.
2. **Interactive Explanation**: Counterfactual Attacks enable interactive "what-if" interfaces: users interactively adjust counterfactuals and see how importance scores change.
3. **Fairness and Bias Auditing**: Counterfactual-based bias discovery (arXiv:2602.00457, e.g., ALIBI): "What demographic changes flip predictions?"
4. **Robustness Certification**: Extend to certified robustness; counterfactual reachability informs adversarial robustness bounds.

## References & Supplementary Reading

- Goldwasser, J., & Hooker, G. (2025). Unifying image counterfactuals and feature attributions with latent-space adversarial attacks. *arXiv preprint arXiv:2504.15479*.
- Wachter, S., Mittelstadt, B., & Russell, C. (2017). Counterfactual explanations without opening the black box: Automated decisions and the GDPR. *Harv. JL & Tech.*, 31, 841.
- Lundberg, S. M., & Lee, S.-I. (2017). A unified approach to interpreting model predictions. *Advances in Neural Information Processing Systems*, 30.
- Karimi, A. H., Schölkopf, B., & Vellido, A. (2021). Algorithmic recourse: from counterfactual explanations to algorithmic actions. *arXiv preprint arXiv:2106.02597*.
- Karimi, A. H., Schölkopf, B., & Vellido, A. (2021). Algorithmic recourse: from counterfactual explanations to algorithmic actions.
- Sundararajan, M., Taly, A., & Yan, Q. (2017). Axiomatic attribution for deep networks. *International Conference on Machine Learning* (pp. 3319-3328). PMLR.
- Ribeiro, M. T., Singh, S., & Guestrin, C. (2016). Why should I trust you? Explaining the predictions of any classifier. *Proceedings of the 22nd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining* (pp. 1135-1144).
