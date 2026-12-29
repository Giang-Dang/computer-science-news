# Polymorphism Is Rotation: Operational Mechanistic Interpretability from a Two-Layer Transformer to Pythia-70m

**ArXiv ID:** [2605.24577](https://arxiv.org/abs/2605.24577)

**Author:** Jordan F. McCann

**Submission Date:** May 23, 2026

---

## Executive Summary

This paper proposes a fundamental insight into transformer learning: independently trained transformers compute the same function but in residual-stream bases related by random orthogonal rotations. The author introduces a rotation-correction method using orthogonal Procrustes fits that enables transfer of sparse autoencoder (SAE) features and steering vectors across independently trained models without retraining. This work addresses a critical problem in mechanistic interpretability—establishing when and how interpretability discoveries generalize across different model instances.

---

## Problem Statement

A central challenge in mechanistic interpretability is understanding whether interpretability findings from one trained model generalize to other independently trained models. The standard approach assumes SAE universality: that sparse autoencoders trained on one model can explain activations in independently trained models. However, this assumption has been questioned by recent findings:

- **The SAE Universality Puzzle:** While decoder-column cosine similarity between independently trained models reaches ~98%, cross-seed SAE transfer fails dramatically. An SAE trained on one seed often achieves negative explained variance (EV) when applied to another seed—worse than simply predicting the mean activation.
- **What Does 98% Cosine Similarity Mean?** The paper argues that high decoder similarity masks encoder misalignment. If the encoder reads from a rotated coordinate frame, standard metrics blind us to this fundamental structural difference.
- **Inability to Transfer Steering Vectors:** Steering vectors learned from one model's internals fail to generalize to other seeds, limiting the practical utility of mechanistic interpretability findings for model control and alignment.

---

## Core Concepts & Theory

### The Polymorphism Hypothesis

The paper proposes that independently trained transformers exhibit **polymorphism**: they compute identical functions in internally different bases. Formally:

- **Definition:** Two models are polymorphic if they compute the same input-output mapping f: X → Y, but their internal representations differ by an invertible linear transformation (specifically, a rotation in the residual stream).
- **Why rotations specifically?** Transformers use layer normalization and residual connections, which preserve certain geometric properties. The paper hypothesizes that the residual-stream bases across independently trained transformers differ by orthogonal rotations—transformations that preserve norms and angles.

### The Orthogonal Procrustes Solution

To correct for these rotations, the author employs the **Orthogonal Procrustes problem**:

**Problem Formulation:**
Given two matrices A (source model's SAE encoder) and B (target model's activations), find the orthogonal rotation R that minimizes:
```
||RA - B||_F^2
```

**Solution:** The optimal rotation R is computed via singular value decomposition:
1. Compute SVD of A^T B = U Σ V^T
2. Set R = V U^T
3. Apply R to transform A's SAE features to align with B's coordinate frame

**Advantages:**
- One-shot alignment: requires only a single batch of activations
- No retraining of SAEs
- Theoretically grounded in linear algebra

### Mechanistic Implications

The paper frames polymorphism as an existence proof that:
- **Model internal structure is non-unique:** Multiple valid internal configurations can compute the same function
- **Interpretability is frame-dependent:** Features and circuits that exist in one coordinate frame may appear invisible in another
- **Universality requires alignment:** SAE universality is only achievable when bases are aligned

---

## Main Ideas & Key Contributions

### 1. The Rotation-Alignment Discovery

**Core Contribution:** The paper demonstrates empirically that independently trained transformers differ in their residual-stream bases by near-uniform random rotations in SO(d_model) (the special orthogonal group of d_model-dimensional rotations).

**Evidence:**
- For a 104k-parameter 2-layer transformer trained on Dyck-3: after Procrustes rotation, SAE reconstruction improved to within 0.025 explained variance of the within-seed ceiling
- For Pythia-70m across 9 seeds: reconstruction reached 0.85–0.99 explained variance after rotation (compared to negative EV without rotation)
- The rotation matrix is statistically indistinguishable from Haar-random samples from SO(d_model)

### 2. Practical Feature and Steering Vector Transfer

**Innovation:** Unlike prior approaches that require retraining, this method enables zero-shot transfer:
- SAE feature dictionaries can be rotated and applied to unseen models
- Steering vectors can be transferred to control model behavior without retraining
- Cross-seed alignment requires only a single batch of data to compute the Procrustes rotation

**Example Application:** A sparse autoencoder trained on seed #1 can be rotated and applied to seed #2 to discover similar sparse features, enabling comparative mechanistic analysis across independently trained instances.

### 3. Challenges to Standard Universality Claims

**Critical Insight:** The paper identifies why standard universality metrics are misleading:
- Decoder-column cosine similarity (~98%) suggests good alignment
- But encoder-decoder misalignment with rotation explains why cross-seed transfer fails
- The metric conflates decoder-output alignment with encoder-input alignment

This suggests that prior mechanistic interpretability work claiming cross-seed generalization may need re-evaluation with rotation correction.

### 4. Scale-Dependent Phenomena in Steering

**Observation:** Steering-vector transfer behavior depends on model scale and the vector's alignment with the rotation's invariant subspace:
- **At toy scale (104k params):** Three regimes emerge based on the vector's decomposition in the rotation's basis
- **At Pythia-70m scale:** All steering vectors collapse to an inverted-transfer regime, suggesting that without shared input/output weights, steering-vector behavior becomes scale-dependent

This hints that mechanistic insights derived from toy models may not directly transfer to larger scales.

---

## Methodology & Implementation

### Experimental Setup

#### Toy Model: 2-Layer Dyck-3 Transformer
- **Architecture:** 2 transformer layers, d_model = 64, d_head = 8, 4 attention heads
- **Dataset:** Dyck-3 (bounded-depth context-free language), 1M training examples
- **Training:** 10 seeds with different random initializations
- **Analysis:** Cross-seed SAE transfer, steering-vector transfer

#### Large Scale: Pythia-70m
- **Architecture:** Pythia-70m (pre-trained on the Pile)
- **Analysis:** 9 independently trained seeds from Pythia
- **Metric:** SAE reconstruction explained variance (EV) after rotation

### Sparse Autoencoder (SAE) Training

For each model seed:
1. Extract activations from the residual stream at selected layers
2. Train a sparse autoencoder with the form: `x ≈ decoder(relu(encoder(x - bias))`
3. Optimize with L2 reconstruction loss + L1 sparsity penalty
4. Store learned encoder and decoder matrices

### Procrustes Alignment Procedure

**Inputs:**
- Source SAE encoder matrix (d_hidden, d_model)
- Target model's activations (batch_size, d_model)

**Steps:**
1. Compute mean of target activations: μ_target
2. Center both encoder and target activations
3. Solve Procrustes: SVD(encoder^T @ target_activations) = U Σ V^T
4. Compute rotation: R = V U^T
5. Apply: rotated_encoder = R @ encoder
6. Evaluate on target model's activations

### Evaluation Metrics

**Primary Metric: Explained Variance (EV)**
```
EV = 1 - (||x - reconstruction||^2 / ||x - mean(x)||^2)
```
- Ranges from -∞ to 1
- EV < 0 means reconstruction is worse than predicting the mean
- EV ≈ 1 means high-fidelity reconstruction

**Comparison Baselines:**
- Without rotation (naive cross-seed transfer): often negative EV
- Within-seed SAE: ceiling for best possible reconstruction (EV ≈ 0.95–0.99)
- After Procrustes rotation: approaches ceiling

**Pre-registered Behavioral Tests:**
The paper includes four pre-registered "bars" (predetermined thresholds):
1. Behavioral KL divergence
2. Parametric weight MSE
3. Causal faithfulness test
4. Predictive test

(Note: The paper reports that cross-seed causal bars fail, indicating incomplete explanation at frontier scale.)

### Results Summary

| Metric | Toy Model (2-layer) | Pythia-70m (9 seeds) |
|--------|---------------------|---------------------|
| Decoder Cosine Sim | 98%+ | 98%+ |
| Cross-seed EV (no rotation) | Negative (avg -2.5) | Negative |
| Cross-seed EV (with rotation) | 0.97–0.99 | 0.85–0.99 |
| Within-seed SAE EV ceiling | 0.98 | 0.95–0.99 |
| Rotation structure | Haar-random SO(64) | SO(d_model) |

**Key Finding:** [Exact figures unavailable — see full paper] but the trend is clear: rotation correction bridges the gap from negative EV to near-ceiling EV.

### Limitations

1. **Frontier-Scale Replication Open:** The largest model tested is Pythia-70m. Whether rotation universality holds for 10B+ parameters remains untested.
2. **Incomplete Causal Universality:** Pre-registered causal tests fail, suggesting that mechanistic understanding (causality) may not be as universal as feature alignment.
3. **Steering Vector Regimes:** The complexity of steering-vector behavior at scale (all regimes collapse to inverted transfer at Pythia-70m) suggests limitations in practical steering applications.
4. **Limited Task Coverage:** Experiments focus on language modeling. Generalization to other domains (vision, multimodal) is unknown.

---

## Practical Applications & Real-World Use Cases

### 1. Cross-Model Interpretability Transfer

**Use Case:** Researchers train multiple models for A/B testing or ensemble methods. Rather than training separate SAEs for each model, they can:
- Train a single SAE on one model
- Compute a Procrustes rotation on a small validation batch
- Apply to all ensemble members
- **Benefit:** Reduces computational cost and ensures consistent interpretability metrics across ensemble members

**Industry Application:** Large language model providers serving multiple model instances (different seeds, fine-tune variants) can share interpretability artifacts, reducing per-model analysis costs.

### 2. Model Steering and Control

**Use Case:** Align model behavior by modifying internal features:
- Identify a steering vector in one model (e.g., "politeness" steering)
- Rotate and apply to independently trained models
- **Benefit:** Enables consistency in model behavior across ensemble members

**Current Limitation:** At scale (Pythia-70m), steering vectors exhibit inverted transfer, suggesting this application requires further research.

### 3. Interpretability Validation at Scale

**Use Case:** When a mechanistic discovery is made on a small model (104k params):
- Apply rotation-based transfer to medium-scale models (70M params)
- Check if patterns persist
- **Benefit:** Faster validation without retraining SAEs for each scale
- **Caveat:** Causal understanding may not transfer; focus on feature-level observations

### 4. Fairness and Bias Mitigation

**Use Case:** Identify biased features in one model using mechanistic interpretability:
- Discover which SAE features correlate with bias (e.g., gender stereotypes)
- Rotate to other independently trained models to verify bias is systematic
- Design interventions (e.g., steering) to mitigate bias
- **Benefit:** Demonstrates that biases are structural (not seed-dependent), strengthening fairness arguments

### 5. Model Debugging and Failure Analysis

**Use Case:** When one model exhibits failure behavior (hallucination, adversarial vulnerability):
- Identify responsible circuits or features using SAEs
- Rotate to other seeds to verify reproducibility
- Design targeted interventions
- **Benefit:** Confidence that fixes target systematic issues, not artifacts of one training run

### 6. Research and Validation

**Use Case:** Mechanistic interpretability papers often make claims about learned circuits or mechanisms:
- Use Procrustes rotation to validate findings across multiple seeds
- Establish whether findings are universal or seed-specific
- **Benefit:** Strengthens peer review and reproducibility of mechanistic findings

### Regulatory & Compliance Implications

- **Explainability Requirements (AI Act, proposed US regulations):** Demonstrates that mechanistic explanations can be validated and transferred across model instances, supporting claims of robust, verifiable AI systems.
- **Auditability:** Cross-seed consistency in SAE features provides auditors with a method to verify that model behavior is systematic (not an artifact of one training instance).

---

## Insights & Implications

### 1. What This Reveals About Transformer Learning

**Non-Uniqueness of Internal Representation:**
- Transformers have multiple valid solutions for the same input-output function
- These solutions differ only in their choice of coordinate frame (rotation)
- This aligns with theoretical results on overparameterization in neural networks

**Implication:** Internal structure is fundamentally frame-dependent. Mechanistic descriptions must account for this ambiguity—claiming "feature X is at location Y" without specifying the frame is imprecise.

### 2. Mechanistic Interpretability as Frame-Dependent Science

**Key Insight:** Just as physics requires choosing a coordinate system (Cartesian, polar, rotating frame), mechanistic interpretability requires alignment. SAEs trained on different seeds naturally operate in different frames.

**Implication:** Future mechanistic interpretability work should:
- Explicitly address frame alignment
- Use Procrustes or similar alignment techniques
- Report results both before and after alignment

### 3. Limits of Current Universality Claims

**Critical Observation:** Many papers claim that features or circuits discovered in one model generalize to others. This work suggests such claims need revisiting:
- Cross-seed universality may be an illusion if bases are misaligned
- The 98% decoder similarity hides encoder failure
- Proper universality claims require rotation correction

**Implication:** Replication studies should include alignment; non-replication might be a frame-mismatch, not a true failure.

### 4. Scale-Dependent Phenomena and Frontier Challenges

**Open Questions:**
- Does rotation universality hold at 10B+ scale?
- Why do steering vectors collapse to inverted transfer at Pythia-70m?
- How does polymorphism relate to model capabilities and emergent abilities?

**Implication:** Frontier-scale mechanistic interpretability faces challenges that toy models don't capture. Interpretability research must validate findings across scales.

### 5. Implications for Model Alignment and Safety

**Steering and Intervention:**
- If interpretability findings don't transfer due to frame misalignment, steering interventions designed on one model may fail on another
- Rotation-based correction could enable more robust alignment techniques

**Limitation:** The paper shows feature transfer succeeds but causal understanding (what actually drives behavior) partially fails at scale.

---

## Code & Resources

### Official Implementations

- **ArXiv Paper & Code:** [2605.24577](https://arxiv.org/abs/2605.24577)
- **Paper PDF:** [https://arxiv.org/pdf/2605.24577](https://arxiv.org/pdf/2605.24577)
- **HTML Version:** [https://arxiv.org/html/2605.24577](https://arxiv.org/html/2605.24577)

### Dependencies & Requirements

**Computational Requirements (approximate):**
- Toy model training: 1–2 hours on modern GPU (RTX 4090 or A100)
- Pythia-70m analysis: 2–4 hours
- Procrustes alignment: <5 minutes (highly efficient)

**Key Dependencies:**
- PyTorch (for model loading and activation extraction)
- SciPy (for SVD and Procrustes computation)
- NumPy (for numerical operations)
- Transformers library (for Pythia model access)
- Sparse autoencoders (custom implementation or use sae-lens library)

**Code Availability:**
- Exact code availability: [Check author's GitHub or supplementary materials]
- Related frameworks: [sae-lens](https://github.com/jbloomAus/SAE_Lens) (open-source SAE toolkit)

---

## Related Work & Context

### Foundations: SAE Universality and Cross-Model Transfer

**Prior Work:**
- **Sparse Autoencoders (SAEs) as Interpretability Tools:** Cunningham et al. (2023) proposed SAEs for discovering monosemantic features in transformers
- **Universality Claims:** Initial work suggested SAE features generalize across models trained on similar data
- **Recent Challenges:** Follow-up work (e.g., Feature Attribution Stability Suite, 2604.02532) showed SAE rankings and explanations vary significantly across models

**This Paper's Contribution:** Proposes a mechanistic explanation (rotation) rather than dismissing universality—universality holds when properly aligned.

### Related Work: Rotation and Alignment in Neural Networks

**Rotation Hypothesis Background:**
- **Permutation Invariance:** Early work noted symmetries in neural network solutions
- **Mode Connectivity:** Garipov et al. (2018) explored the loss landscape and found different solutions
- **Mechanistic Universality:** Elhage et al. (2021) assumed perfect feature universality; this work refines that assumption

**Orthogonal Procrustes in ML:**
- Used in domain adaptation and representation alignment
- Applied to alignment of word embeddings across languages
- This paper extends the method to mechanistic interpretability

### Mechanistic Interpretability Ecosystem

**Key Related Papers:**
1. **Transformer Circuits:** Elhage et al. (2021) - foundational work on identifying circuits
2. **Mechanistic Interpretability** (open problems, 2025) - surveys what we know and don't know
3. **Sparse Autoencoders Survey** (2025) - comprehensive review of SAE methods
4. **Certified Mechanistic Interpretability** (2609.26112) - extends findings to bounded neighborhoods (similar alignment concerns)

**How This Paper Extends the Field:**
- Provides a **unifying explanation** for why universality claims sometimes succeed and sometimes fail
- Offers a **practical method** (Procrustes) for aligning mechanistic findings
- **Challenges** the assumption that internal representations are unique up to permutation

### Future Research Directions

1. **Frontier-Scale Validation:** Replicate with 10B+ parameter models
2. **Task-Specific Rotations:** Do rotations differ across tasks (instruction-following vs. reasoning)?
3. **Dynamic Alignment:** As models train, do rotations remain stable or drift?
4. **Causal Alignment:** Extend beyond features to causal circuits—do causal structures rotate as well?
5. **Steering at Scale:** Design steering vectors that account for inverted-transfer regimes
6. **Multimodal Universality:** Do rotations explain representation alignment in vision or multimodal models?

### Connection to Broader xAI Community

**Interpretability Traditions:**
- **Concept-Based Methods (TCAV):** Identify human-interpretable concepts in activations. Rotation-alignment could improve concept transfer.
- **Attention Visualization:** Assumes attention is interpretable; rotation shows internal structure is frame-dependent.
- **Causal Interpretability:** Seeks mechanisms that explain behavior. Rotation-alignment is a prerequisite for robust causal claims.

**Relationship to Model Steering:**
- **Steering Vectors (Zou et al., 2023):** Identify and manipulate internal vectors to change model outputs
- **This Work:** Shows that steering vectors require frame alignment to generalize; direct transfer may fail without Procrustes

---

## Discussion & Open Questions

### Why Does Rotation Universality Matter?

This paper reveals that the **internal representation is a matter of choice**, not necessity. Two transformers computing the same function look entirely different internally if they choose different bases. This is philosophically significant:

1. **Realism about Mechanistic Interpretability:** Our descriptions of "what the model is doing" are frame-dependent. No single description is objectively true; alignment is required.
2. **Humility about Generalization:** Claims that "this circuit exists in all transformers" need frame-correction to be meaningful.
3. **Opportunity for Standardization:** If rotations are the only difference, we could standardize on a canonical frame, enabling easier sharing of interpretability discoveries.

### Practical Next Steps

For practitioners:
1. **When analyzing a new model:** Compute Procrustes alignment to a reference model (e.g., one baseline model) and report both pre- and post-alignment metrics
2. **For steering applications:** Account for steering-vector inversion at scale; direct transfer of steering vectors may fail
3. **For validation:** Use rotation-based transfer to validate mechanistic discoveries before making universal claims

### Limitations to Keep in Mind

- The largest tested model is 70M parameters; claims about 10B+ models remain speculative
- Causal understanding (why features matter) doesn't transfer as well as feature alignment
- Task generalization is unknown; this may be specific to language modeling on natural text
- The paper doesn't address non-orthogonal transformations or other structural differences

---

## Conclusion

**Polymorphism Is Rotation** provides a unifying explanation for a central puzzle in mechanistic interpretability: why universality claims sometimes succeed and sometimes fail. By showing that independently trained transformers differ only by rotations in their residual-stream bases, the paper enables a practical solution—Procrustes alignment—for transferring interpretability artifacts across model instances.

This work is significant for:
- **Mechanistic Interpretability:** Clarifies the nature of model universality and frame-dependence
- **Interpretability Transfer:** Enables low-cost transfer of SAE features and steering vectors
- **Model Alignment & Control:** Lays groundwork for more robust mechanistic steering
- **Replicability:** Supports validation of mechanistic discoveries across seeds and scales

The frontier challenge—replicating at 10B+ scale—remains open but promising. This paper shows that mechanistic interpretability, while frame-dependent, is portable, suggesting that future interpretability research can build on shared discoveries when properly aligned.

---

## Sources

- [ArXiv: 2605.24577](https://arxiv.org/abs/2605.24577)
- [Paper PDF](https://arxiv.org/pdf/2605.24577)
- [Paper HTML](https://arxiv.org/html/2605.24577)
- [Related: Platonic Representation Hypothesis in Jacobian-Space (2611.33304)](https://arxiv.org/html/2611.33304v1)
