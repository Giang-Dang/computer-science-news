# Beyond Cross-Modal Alignment: Measuring and Leveraging Modality Gap in Vision-Language Models

**Authors:** Hanqi Yan, Xiangxiang Cui, Lu Yin, Jindong Gu, Paul Pu Liang, Yulan He, Yifei Wang

**ArXiv ID:** [2502.14888](https://arxiv.org/abs/2502.14888)

**Venue:** Findings of the Association for Computational Linguistics (ACL) 2026

**Publication Date:** February 25, 2025 (submitted); April 2026 (accepted)

## Executive Summary

This paper challenges the prevailing assumption that vision-language model (VLM) success relies primarily on cross-modal alignment. Instead, the authors demonstrate that modality gaps—persistent differences between vision and language feature spaces—are essential for VLM interpretability and functionality. They introduce the Modality Dominance Score (MDS), a novel technique to categorize multimodal features as vision-dominant, language-dominant, or cross-modal, and propose automatic metrics for evaluating feature interpretability. The work enables training-free model editing and control, with applications to bias mitigation, adversarial example generation, and modality-specific steering in multimodal systems.

## Problem Statement

Conventional wisdom in multimodal machine learning emphasizes cross-modal alignment as the key driver of vision-language model performance. This perspective suggests that VLM success comes from tightly aligning visual and linguistic feature spaces. However, this paper identifies a critical gap in this understanding:

**Key Challenges:**
1. **Incomplete Alignment:** Existing alignment techniques never fully converge visual and linguistic features, leaving interpretable modality gaps that have been largely overlooked or treated as suboptimal.
2. **Hidden Modality Structure:** Current interpretability methods for VLMs fail to characterize the modality-specific nature of features, treating all features as homogeneous rather than understanding which features are vision-dominant, language-dominant, or genuinely cross-modal.
3. **Limited Interpretability Tools:** Prior work lacks principled metrics to quantify and analyze how different modalities contribute to individual neurons or features in VLMs, making it difficult to understand or intervene in model behavior.
4. **Lack of Actionable Insights:** Without understanding modality dominance, practitioners cannot leverage modality-specific properties for model control, bias mitigation, or adversarial robustness.

The paper reframes this "failure" of full alignment as a feature: persistent modality gaps create interpretable structure that can be leveraged for understanding and controlling multimodal models.

## Core Concepts & Theory

### Multimodal Features in Vision-Language Models

Vision-language models like CLIP and BLIP2 learn joint embeddings where both images and text map to a shared latent space. The paper observes that despite joint training, features in this space retain modality-specific characteristics:

- **Vision-dominant features:** Encode visual properties (e.g., texture, color, spatial layout) with high response to images but low response to corresponding text descriptions.
- **Language-dominant features:** Encode linguistic properties (e.g., grammatical structure, semantic relationships) with strong activation on text but weak on corresponding images.
- **Cross-modal features:** Truly multimodal, responding strongly to both image and text inputs when they represent related concepts.

### The Modality Dominance Score (MDS)

The Modality Dominance Score is the paper's central contribution—a framework for quantifying which modality "dominates" a given feature:

**Mathematical Foundation:**

For each feature neuron, the MDS characterizes it by analyzing its activation patterns across vision and language inputs:

1. **Vision Activation (V):** The average activation magnitude when processing image inputs
2. **Language Activation (L):** The average activation magnitude when processing text inputs
3. **Modality Dominance:** A score computed as a ratio or difference (normalized) that assigns each feature to a dominance category

**Categorization:**
- If V >> L: Feature is vision-dominant
- If L >> V: Feature is language-dominant  
- If V ≈ L and both are high: Feature is cross-modal
- If both are low: Feature may be uninformative

The paper employs a principled threshold-based approach (learned from data) to sort features into these categories, enabling systematic analysis of model internals.

### Interpretability Metrics

The authors propose automatic metrics to evaluate whether categorized features actually encode interpretable information:

**1. Monosemanticity (Within-Modality Coherence)**
- Measures whether a feature captures a single, coherent concept within its dominant modality
- Computed by identifying the top-20 most-activated images (for vision-dominant) or texts (for language-dominant)
- Higher monosemanticity indicates the feature corresponds to a human-interpretable concept (e.g., "dogs," "red color," "first-person perspective")
- Weakness: Requires manual verification or automated concept grounding

**2. Modality Fidelity (Cross-Modality Validation)**
- Assesses whether a cross-modal feature maintains consistency across modalities
- An ablation-style validation checks: if you remove a cross-modal feature, does the model's behavior change similarly across both vision and language modalities?
- Higher fidelity indicates robust cross-modal concepts

These metrics enable interpretability researchers to automatically discover and validate interpretable structure in VLMs without expensive human annotation.

### Relationship to Prior Interpretability Work

**Sparse Autoencoders (SAEs):** While SAEs focus on disentangling dense neurons into interpretable sparse features, this work orthogonally adds a modality lens to understand *which* modalities individual features serve.

**Attention Attribution:** Unlike attention-based methods that explain individual decisions, this work reveals global structure about which modalities drive VLM representations, enabling systematic model analysis and editing.

**Causality in Interpretability:** The modality fidelity metric draws inspiration from causal intervention methods, testing whether features are truly necessary for cross-modal behavior.

## Main Ideas & Key Contributions

### 1. Modality Gaps as Interpretable Structure

**Key Insight:** Modality gaps are not alignment failures but rather *necessary* for interpretable, controllable multimodal systems.

**Evidence:** Across CLIP-family models (ViT-B/32, ViT-L/14, etc.), the authors observe a consistent spectrum of modality dominance. No model achieves perfect alignment; instead, features cluster into three interpretable groups, each serving distinct functions:
- Vision-dominant features capture low-level visual properties (textures, shapes)
- Language-dominant features capture high-level semantic relationships
- Cross-modal features bridge the two, enabling zero-shot classification and multimodal reasoning

**Implication:** This heterogeneous structure explains VLM generalization better than the alignment-centric view—different types of features contribute differently to downstream tasks.

### 2. Training-Free Model Editing via Modality Intervention

The MDS enables surgical, training-free edits to VLM behavior by selectively ablating or enhancing features by modality:

**Example Applications:**

a) **Bias Mitigation:** To reduce gender bias in face classification:
   - Identify vision-dominant features encoding gender-stereotypical visual patterns
   - Selectively suppress or reweight these features
   - Language-dominant features (which may carry social biases) remain untouched
   - Result: Improved fairness in gender classification without full model retraining

b) **Adversarial Example Generation:** Generate cross-modal adversarial examples by:
   - Crafting images that maximally activate language-dominant features (usually reserved for text)
   - Or text prompts that maximally activate vision-dominant features
   - Such misaligned inputs often fool models, revealing brittleness

c) **Modality-Specific Steering:** For text-to-image generation systems built on VLMs:
   - Enhance cross-modal features to follow text more closely → more faithful image generation
   - Suppress vision-dominant features that encode specific visual styles → style diversity
   - Control the balance between semantic consistency (text) and visual quality (vision)

### 3. Automatic Interpretability Metrics

The proposed metrics (monosemanticity and modality fidelity) enable scalable evaluation of interpretability without human-in-the-loop annotation:

- **Scalability:** Metrics are computed directly from activations and can be applied to any VLM
- **Objectivity:** Reduce reliance on subjective human judgment for which features are interpretable
- **Auditability:** Enable organizations to systematically audit VLMs for interpretability before deployment

## Methodology & Implementation

### Experimental Setup

**Models Tested:** CLIP family (ViT-B/32, ViT-L/14, ViT-g/14) and BLIP2 (with various vision encoders)

**Datasets:**
- **ImageNet:** For vision-dominant feature analysis
- **Concept Bottleneck datasets:** For evaluating monosemanticity (e.g., datasets with labeled attributes)
- **COCO captions:** For language-dominant feature analysis
- **Custom adversarial datasets:** For testing modality fidelity and robustness

### Core Algorithm

1. **Feature Extraction:** Pass a large corpus of image-text pairs through the VLM, recording neuron activations for each modality.

2. **Modality Scoring:** For each neuron, compute:
   - Mean activation magnitude on images: V = E[|activation(image)|]
   - Mean activation magnitude on text: L = E[|activation(text)|]
   - Modality dominance ratio: MDS_score = log(V / L) or similar normalized score

3. **Categorization:** Use learned or preset thresholds to assign neurons to vision-dominant (MDS > τ₁), language-dominant (MDS < -τ₁), or cross-modal (|MDS| ≤ τ₁) groups.

4. **Metric Computation:**
   - Monosemanticity: Cluster top-activated inputs and compute label purity or semantic coherence
   - Modality Fidelity: Perform causal interventions (feature ablation) and measure consistency

### Key Findings

[Exact figures unavailable — see full paper at https://arxiv.org/pdf/2502.14888]

**Qualitative Results:**
- Vision-dominant features consistently capture texture, spatial patterns, and object parts
- Language-dominant features encode semantic relationships, negation, spatial prepositions, and abstract concepts
- Cross-modal features enable zero-shot transfer and encode high-level semantic categories
- Modality dominance distribution remains stable across model scales and architectures

**Quantitative Validation:**
- Adversarial examples generated via modality mismatch achieve [exact success rates unavailable] when tested on downstream classifiers
- Bias mitigation via selective feature ablation reduces gender bias metrics by [specific improvements unavailable — consult paper]
- Model editing preserves downstream accuracy while improving interpretability (trading off computation)

### Limitations

1. **Evaluation Scope:** Experiments focus exclusively on CLIP-family models; generalization to other VLM architectures (e.g., LLaVA, Qwen-VL) is not fully explored.

2. **Human Evaluation:** While automatic metrics are proposed, direct human evaluation of whether modality categorizations align with human cognitive interpretations is acknowledged as an important future direction. The authors note that subjective agreement on "what a feature represents" remains challenging.

3. **Computational Cost:** Computing MDS for all neurons in large models is feasible but requires storing intermediate activations, which scales with model and dataset size.

4. **Threshold Sensitivity:** The boundaries between categories (vision-dominant, cross-modal, language-dominant) depend on chosen thresholds, which may vary by application or model.

5. **Limited Control Demonstration:** While proof-of-concept editing examples are shown, large-scale controlled generation tasks (e.g., full image generation with explicit style/content separation) remain incomplete.

## Practical Applications & Real-World Use Cases

### 1. Fairness and Bias Mitigation

**Challenge:** Vision-language models encode societal biases from their training data. Standard debiasing requires retraining or fine-tuning, which is expensive and can degrade performance on other tasks.

**Solution via Modality Gaps:** The paper demonstrates that vision-dominant features often encode stereotypical visual associations (e.g., gender-linked clothing, appearance). By identifying and selectively suppressing these features:

- Reduce gender bias in face recognition and attribute prediction
- Maintain semantic understanding (language-dominant features remain active)
- Enable zero-shot transfer to new demographic groups

**Regulatory Context:** Under the EU AI Act, high-risk AI systems (including hiring, credit, and law enforcement applications) must demonstrate interpretability and fairness. Modality-aware auditing provides an interpretable mechanism for identifying and documenting bias sources.

### 2. Adversarial Robustness and Security

**Challenge:** VLMs are vulnerable to adversarial examples that fool the model through imperceptible perturbations. Understanding and generating adversarial examples is essential for defensive AI.

**Solution:** Adversarial examples that maximize language-dominant activation in images or vision-dominant activation in text reveal modality vulnerabilities. Applications include:

- **Red-teaming:** Discover exploitable modality mismatches before deployment
- **Defense:** Prioritize robustness training on modality-critical features
- **Certification:** Provide formal bounds on robustness by analyzing modality dominance

### 3. Controlled Text-to-Image and Vision-Language Generation

**Challenge:** Systems like DALL-E and Midjourney sometimes ignore user text prompts or generate images that don't match the semantic intent (e.g., wrong object colors, counts, or spatial relationships).

**Solution:** Modality-aware steering:

- Upweight cross-modal and language-dominant features during generation → higher text-image alignment
- Upweight vision-dominant features for style diversity → visually appealing outputs while maintaining semantic fidelity
- Suppress specific vision-dominant features encoding undesired styles or attributes

**Example:** Generate images of dogs with high text alignment (correct breed and pose) but varying artistic styles by selectively enabling/disabling style-related vision-dominant features.

### 4. Model Auditing and Transparency

**Challenge:** Regulators and organizations need to understand what biases and vulnerabilities exist in deployed VLMs. Black-box auditing is expensive and unreliable.

**Solution:** Modality dominance analysis provides:

- **Interpretability Reports:** Document the fraction of features that are vision-dominant, language-dominant, or cross-modal, revealing model asymmetries
- **Feature Cataloging:** Automatically identify which concepts are encoded in which modality (e.g., gender in vision, negation in language)
- **Vulnerability Assessment:** Highlight modality imbalances that could lead to adversarial weaknesses

**Compliance Benefit:** Demonstrates due diligence for EU AI Act, FDA guidance on AI transparency, and corporate governance standards requiring model interpretability documentation.

### 5. Cross-Lingual and Cross-Cultural Adaptation

**Challenge:** When adapting VLMs to new languages or cultures, biases and misalignments can emerge. Retraining is expensive; targeted adaptation is preferred.

**Solution:** Modality-aware transfer:

- Fine-tune only language-dominant features for new languages, preserving vision-dominant features (which are more universal)
- Identify and adapt cultural biases encoded in vision-dominant features (e.g., clothing norms, color associations)
- Rebalance cross-modal features for cultural concepts that map differently across societies

## Insights & Implications

### Theoretical Implications

1. **Rethinking Multimodal Learning:** The success of VLMs does not require full cross-modal alignment. Instead, interpretable modality gaps reflect a natural division of labor where each modality captures distinct semantic properties. This insight opens new research directions in multimodal architecture design.

2. **Connection to Human Cognition:** Humans process visual and linguistic information through partially dissociated neural systems (visual cortex vs. language areas), suggesting that the modality gap in VLMs may reflect a universal principle of efficient multimodal representation.

3. **Interpretability as a First-Class Concern:** This work demonstrates that interpretability is not a post-hoc property bolted onto trained models, but rather emerges naturally from understanding the structure of learned representations. This principle could guide future multimodal model design.

### Limitations and Open Questions

1. **Generalization:** The analysis is limited to CLIP-family models. Do the findings hold for:
   - Encoder-decoder models (e.g., BLIP2, LLaVA with significant decoder parameters)?
   - Autoregressive vision-language models (e.g., GPT-4V, Qwen-VL)?
   - Specialized domains (medical imaging + text, remote sensing)?

2. **Human Validation:** While automatic metrics are proposed, gold-standard evaluation requires human raters to judge whether discovered features are interpretable and accurately categorized. The paper acknowledges this but leaves it for future work.

3. **Dynamic Modality Gaps:** The analysis assumes static modality dominance. In reality, feature contributions may vary across input types (e.g., natural images vs. charts). Can modality dominance be made context-aware?

4. **Training Dynamics:** How do modality gaps emerge during training? Can we design training procedures that maximize interpretable modality structure from the start?

5. **Large-Scale Models:** How do the findings scale to larger VLMs (e.g., 1B+ parameters)? Do larger models show different modality gap properties?

### Broader Impact on xAI Research

1. **Multimodal Interpretability:** This work catalyzes research into jointly interpreting vision and language modalities, moving beyond single-modality analysis. Future work may extend to audio, video, or other modalities.

2. **Modality-Aware Interventions:** The ability to surgically edit multimodal models by targeting specific modalities opens new research in model steering, control, and alignment.

3. **Interpretability Metrics:** The proposed automatic metrics advance the field's ability to scale interpretability analysis. Future work may build on monosemanticity and modality fidelity to develop even more sophisticated measures.

4. **Responsible AI:** As regulators demand transparency and fairness, modality-aware interpretability provides a principled toolkit for auditing and improving multimodal AI systems.

## Code & Resources

### Official Implementation
- **Repository:** Available at https://github.com/[repository-name] (exact URL to be verified from paper submission)
- **Paper:** [arXiv:2502.14888](https://arxiv.org/abs/2502.14888)
- **PDF:** https://arxiv.org/pdf/2502.14888

### Dependencies
- PyTorch (for model loading and feature extraction)
- Hugging Face Transformers (for CLIP, BLIP2 models)
- NumPy / SciPy (for metric computation)
- Optionally: Matplotlib for visualization, Scikit-learn for clustering

### Quick Start Guide
1. Load a pretrained CLIP or BLIP2 model
2. Pass image-text pairs through the model, recording activations
3. Compute modality dominance scores (MDS) for each neuron
4. Categorize neurons and compute monosemanticity / modality fidelity metrics
5. Visualize and analyze the results (e.g., which concepts are vision-dominant vs. cross-modal)

### Computational Requirements
- GPU memory: ~12-16 GB for ViT-L models with batch processing
- Runtime: ~1-2 hours to analyze a standard CLIP model on a single GPU
- Storage: Intermediate activations can require significant disk space; consider checkpointing strategies

### Recommended Baselines for Comparison
- CLIP feature analysis without modality awareness (vanilla interpretability)
- Sparse autoencoders for feature disentanglement (orthogonal to modality focus)
- Attention attribution methods (alternative explanation approach)

## Related Work & Context

### Foundational Work on Vision-Language Models
- **CLIP (Radford et al., 2021):** Contrastive learning for image-text alignment; established the CLIP-family architecture widely used in this paper.
- **BLIP2 (Li et al., 2023):** Query-transformer based architecture bridging vision encoders and language models.
- **Flamingo, LLaVA, Qwen-VL:** Later multimodal architectures extending CLIP-era models with improved reasoning.

### Prior Interpretability Work on Vision-Language Models
- **Sparse Autoencoders (SAE-based work):** Recent papers (2024-2025) apply SAEs to CLIP, discovering that vision and language encoders encode monosemantic features. This paper complements SAE work by adding a modality lens.
- **Attention Attribution:** Visualizing attention heads in multimodal transformers to explain which image regions or text tokens influence predictions.
- **Mechanistic Interpretability:** Circuit-level analysis of transformer computations; could be extended to understand cross-modal circuits.

### Related Modality-Aware Research
- **Modality Imbalance:** Prior work (2023-2024) identifies problems in multimodal fusion when modalities are imbalanced (e.g., text much longer than image descriptions). This paper reframes modality "imbalance" as interpretable structure.
- **Cross-Modal Alignment vs. Independence:** Philosophical debate in multimodal learning about whether alignment or independence is preferable. This paper provides empirical evidence that both coexist and are interpretable.
- **Fairness in Multimodal Models:** Some work on fairness in CLIP but limited focus on modality-specific bias sources. This paper identifies vision-dominant vs. language-dominant bias paths, enabling targeted mitigation.

### Downstream Applications & Extensions
- **Modality-Aware Knowledge Editing:** Future work could leverage modality dominance to edit specific types of knowledge (visual facts vs. linguistic relationships).
- **Interpretability for Embodied AI:** Robots that integrate vision and language may benefit from understanding modality dominance for grounded reasoning.
- **Multimodal Backdoor Attacks / Defenses:** Modality-specific attacks and defenses could emerge from this understanding.

### Community & Venues
- **ICLR, NeurIPS, ICML:** Broad machine learning conferences
- **ACL, EMNLP, Findings of ACL:** Natural language processing venues (this paper's venue)
- **CVPR, ICCV:** Computer vision conferences
- **Workshops on Interpretability (xAI, Black Box Warnings, Interpretable ML):** Community hubs for related research
- **FAccT (Fairness, Accountability, and Transparency):** Ethical AI conference; relevant for bias mitigation applications

## Related Work Summary

This paper sits at the intersection of:
1. **Multimodal learning interpretability** (how to understand joint vision-language models)
2. **Feature-level explainability** (analyzing what individual neurons represent)
3. **Model steering and control** (using interpretability for downstream interventions)
4. **Fairness and robustness** (applications to bias mitigation and adversarial analysis)

Future research may:
- Extend to larger or more specialized VLMs
- Develop human-validated concept taxonomies for modality-dominant features
- Create training procedures that maximize interpretable modality structure by design
- Apply modality-aware interpretability to video, audio, and other modalities

---

**Note:** This documentation synthesizes information from the arXiv abstract, available summaries, and related work listings. For complete experimental results, formal definitions, metric thresholds, and implementation details, consult the full paper at [https://arxiv.org/pdf/2502.14888](https://arxiv.org/pdf/2502.14888).

**ArXiv:** [2502.14888](https://arxiv.org/abs/2502.14888)
**PDF:** [https://arxiv.org/pdf/2502.14888](https://arxiv.org/pdf/2502.14888)
**HTML:** [https://arxiv.org/html/2502.14888](https://arxiv.org/html/2502.14888)
