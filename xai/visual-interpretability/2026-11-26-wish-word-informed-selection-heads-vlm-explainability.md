# WISH: Word-Informed Selection of Heads for Vision-Language Explainability

**ArXiv ID:** [2611.35931](https://arxiv.org/abs/2611.35931)

**Authors:** Karim Wahba, Madhav Iyengar, Walid Bousselham, Hilde Kuehne

**Submission Date:** November 26, 2026

**Primary Source:** Wahba, K., Iyengar, M., Bousselham, W., & Kuehne, H. (2026). WISH: Word-Informed Selection of Heads for Vision-Language Explainability. *arXiv preprint arXiv:2611.35931*.

---

## Executive Summary

WISH (Word-Informed Selection of Heads) is a novel method for generating interpretable word-level visual explanations in vision-language models (VLMs) by identifying and ranking the most important attention heads for each generated word. Rather than relying on final-layer activations or aggregated gradients, WISH scores each attention head by measuring how much blocking its visual attention would affect the target word's output logit. This approach enables fine-grained saliency maps that more faithfully reflect which image regions are most critical for specific word predictions in multimodal reasoning tasks.

---

## Problem Statement

Vision-language models have become increasingly powerful at tasks like image captioning, visual question answering (VQA), and scene understanding. However, understanding *which* visual regions contribute to specific word predictions remains challenging. Prior interpretability approaches have significant limitations:

1. **Final-layer aggregation bias**: Methods that only examine final-layer attention may miss important intermediate reasoning pathways
2. **Layer aggregation artifacts**: Averaging gradients across all layers and heads dilutes important signal from critical heads
3. **Word-level granularity gap**: Most existing methods provide image-level or caption-level explanations, but not word-specific visual grounding
4. **Head heterogeneity**: Not all attention heads encode visual information equally; some focus on structural tasks (e.g., next-token prediction) rather than vision
5. **Evaluation limitations**: Previous approaches lack principled metrics to validate whether selected heads actually influence word predictions

The core challenge is: **How can we identify which specific attention heads in which layers are genuinely responsible for grounding each generated word to its visual context?**

---

## Core Concepts & Theory

### Attention in Vision-Language Models

Vision-language models typically follow a transformer architecture with:
- **Visual encoder**: Processes image patches into visual tokens
- **Transformer decoder**: Generates text autoregressively with cross-attention over visual tokens
- **Multi-head attention**: Each head may learn different spatial patterns, semantic concepts, or syntactic roles

The key insight is that **different heads specialize in different tasks**. Some heads may focus on object detection, others on spatial relationships, and still others on linguistic coherence. Standard saliency approaches ignore this heterogeneity.

### Attribution Through Attention Knockouts

The fundamental principle underlying WISH is **causal attribution through intervention**:

1. **Baseline behavior**: Measure how likely a word *y_t* is at step *t* given the full image: *logit(y_t | image)*
2. **Intervention**: Block the visual attention of a specific head *h* in layer *l*
3. **Effect measurement**: Compute the reduction in *logit(y_t | image with attention blocked from head h,l)*
4. **Head importance**: Heads with larger effects are more critical for predicting *y_t*

This approach is grounded in **causal inference**: we directly measure the causal effect of each head on the output, not just correlational associations.

### Mathematical Formulation

Let **A** denote the attention matrix for head *h* at layer *l*, where entry *A[i,j]* is the attention weight from token *i* to visual token *j*.

**Gradient-weighted head score:**
```
Score(h, l) = Σ_i Σ_j |∂logit(y_t) / ∂A[i,j]| · A[i,j]
```

This combines:
- The gradient ∂logit/∂A: how much changing the attention weight affects the output logit
- The attention weight A itself: emphasizing where the model currently attends

**Head ranking:** Sort all *L × H* heads (L layers, H heads per layer) by their scores in descending order, then select the top-K heads. The selection is per-word, so different words may rely on different sets of heads.

---

## Main Ideas & Key Contributions

### 1. Word-Level Head Selection Criterion

WISH introduces a **principled scoring mechanism** that ranks attention heads by their direct causal impact on word logits. Unlike prior work that aggregates over all heads or layers, WISH:
- Computes head importance individually for each generated word
- Accounts for both gradient sensitivity and current attention patterns
- Enables fully customized saliency maps per word

**Innovation**: This is the first work to systematically rank *all heads across all layers* for word-specific visual grounding, rather than selecting heads post-hoc or using fixed layer-based heuristics.

### 2. Spatial Attention-Gradient Heatmap Construction

The saliency map for a word is built by:
1. **Spatial filtering**: For each selected head's attention matrix, spatially smooth the attention maps
2. **Gradient weighting**: Weight each head's attention by its gradient contribution
3. **Aggregation**: Fuse heatmaps from all selected heads into a single explanation

This design ensures that the final saliency map preserves spatial information while reflecting both *where* the model attends and *how much* that attention matters for the output.

### 3. Generalization Across VLMs

WISH is model-agnostic and evaluated on **six diverse VLMs**:
- LLaVA-1.5-7B and LLaVA-1.5-13B (open-source vision-language models)
- Qwen2-VL-7B and Qwen2-VL-32B (Alibaba's multimodal language models)
- GLM-4V-9B and GLM-4.6V-Flash (Chinese GLM series)

The method achieves consistent improvements across this diverse set, suggesting broad applicability to different VLM architectures and scales.

---

## Methodology & Implementation

### Experimental Setup

**Models tested:** 6 VLMs spanning different scales (7B–32B parameters) and architectures (LLaVA, Qwen, GLM)

**Datasets for evaluation:**
1. **ImageNet**: Object-centric images with class labels (single-word captions)
2. **VQAv2**: Visual question answering (variable-length outputs)
3. **PASCAL VOC**: Scene understanding with segmentation masks
4. **COCO Captions**: Complex scene captions with multiple objects and relationships

### Evaluation Metrics

#### 1. Attention Knockout Test (Faithfulness)
- **Procedure**: For each word, block visual attention from heads selected by WISH (and baseline methods), then measure the drop in the target word's logit
- **Interpretation**: Larger logit drops indicate the selected heads are more critical for prediction
- **Result**: WISH-selected heads produce significantly larger logit drops than heads selected by five alternative criteria (random selection, attention-only, gradient-only, Grad-CAM, EAGLE)

#### 2. Object Localization Metrics (Spatial Accuracy)

For images with ground-truth object masks, evaluate how well saliency maps localize relevant objects:

- **Obj-IoU** (Object Intersection-over-Union): Measures spatial overlap between top-50%-brightest pixels in the saliency map and ground-truth object masks
  - WISH improvements on PASCAL VOC: +1.1 to +10.3 points over baselines (approximate values)
- **Soft-IoU**: A continuous variant accounting for saliency intensity gradations
  - WISH achieves higher Soft-IoU scores on all six models tested

**Result summary from search data**: 
- PASCAL VOC object localization: WISH outperforms all baseline methods on all 6 tested VLMs
- VQAv2: Improvements in ground-truth object alignment for question-relevant entities
- COCO Captions: Better localization of objects mentioned in generated captions

#### 3. Comparison Against Baselines
- **Attention-gradient weighted**: Weights each attention weight by its gradient
- **Attention-only**: Uses only the attention row for the target token (gradient-free)
- **Grad-CAM**: Visual explanation method from computer vision
- **EAGLE**: Earlier explainability method for VLMs
- **Random selection**: Selects random heads as a sanity check

**Key finding**: WISH-selected heads consistently outperform all five baseline selection criteria across all six models.

### Limitations of Current Approach

1. **Computational overhead**: Computing gradients and head scores for every word adds inference cost
2. **Scalability**: Method becomes computationally expensive for very large models (>100B parameters)
3. **Limited analysis on failure modes**: Paper doesn't extensively discuss when WISH explanations may be misleading
4. **Interaction effects**: Current approach treats heads independently; ignores potential synergies between heads

---

## Practical Applications & Real-World Use Cases

### 1. Medical Imaging & Healthcare
- **Application**: Explaining why a vision-language medical diagnosis model predicts specific pathologies or anatomical findings
- **Example**: For caption "pneumonia detected in left lung," WISH highlights which image regions the model examined, enabling clinicians to verify consistency with their own findings
- **Regulatory value**: Supports FDA explanations of AI-assisted diagnosis systems

### 2. Visual Question Answering (VQA) Systems
- **Application**: For question "What color is the dog?" and answer "brown," show which image regions contributed to the color identification
- **Real-world use**: Interactive Q&A systems for accessibility (describing images to visually impaired users) can verify that the model's reasoning aligns with human expectations

### 3. Autonomous Driving & Vision Systems
- **Application**: Explain why a VLM describes a scene as "pedestrian crossing ahead"; highlight relevant image regions
- **Safety benefit**: Engineers can audit whether the model's visual reasoning aligns with critical safety features

### 4. E-commerce Product Understanding
- **Application**: For product caption "Red cotton shirt with buttons," trace which image regions contributed to each attribute prediction
- **Business value**: Identify misalignments (e.g., model focusing on background rather than product) to improve training data

### 5. Content Moderation & Misinformation Detection
- **Application**: When a VLM generates text about an image, trace visual evidence for each claim
- **Example**: Detect hallucinations by comparing saliency maps to actual image content

### Regulatory & Compliance Implications

- **EU AI Act**: Transparency requirements for high-risk AI systems; WISH provides auditable explanations
- **GDPR Right to Explanation**: Users can request why a system made a decision about their content; word-level saliency maps support this
- **Algorithmic Auditing**: Regulators can verify whether VLMs are using relevant visual features rather than spurious correlations

---

## Insights & Implications

### Broader Implications for Trustworthy AI

1. **Head heterogeneity matters**: Not all attention heads contribute equally to output predictions. Prior work treating heads uniformly misses important signal.

2. **Word-level vs. image-level explanations**: Most prior VLM explanations are at the image or caption level. WISH shows that word-level grounding is both feasible and valuable, offering finer-grained interpretability.

3. **Multimodal reasoning transparency**: As vision-language models become critical decision-making tools, understanding which visual regions ground specific outputs is essential for trust and accountability.

4. **Gradient-based head scoring is effective**: The combination of gradient sensitivity and attention patterns provides a principled, interpretable way to identify important heads across diverse models.

### Limitations & Open Questions

1. **Why do different heads matter for different words?** The paper doesn't deeply analyze what linguistic or visual properties determine head importance. Is it syntax vs. semantics? Object vs. relation properties?

2. **Head selection generalization**: Will head importance transfer across domains? E.g., if model is trained on COCO and tested on medical images, do the same heads remain important?

3. **Adversarial robustness**: Can adversarial examples fool WISH into selecting unreliable heads? The paper doesn't evaluate adversarial scenarios.

4. **Scalability beyond 32B**: Most experiments use ≤32B models. How does the method scale to frontier models (100B+)?

5. **Multi-word interactions**: Current approach treats each word independently. How do selected heads interact when explaining multi-word phrases or complex reasoning?

### Future Research Directions

- **Dynamic head pruning**: Use WISH to prune less important heads and maintain model efficiency
- **Domain adaptation**: Study transfer of head importance across datasets
- **Mechanistic analysis**: Conduct detailed ablations to understand *why* specific heads are important for specific words (connecting to mechanistic interpretability)
- **User studies**: Evaluate whether word-level saliency maps improve human understanding vs. image-level explanations
- **Integration with concept-based explanations**: Combine head-level saliency with concept-activation vectors for richer explanations

---

## Code & Resources

### Official Implementations & Repositories
- **Project page**: https://karim-wahba.github.io/wish/
- **Paper PDF**: https://arxiv.org/pdf/2611.35931
- **HTML Version**: https://arxiv.org/html/2611.35931

### Key Links
- **ArXiv**: https://arxiv.org/abs/2611.35931
- **Submission venue**: CVPR27 (pending review/acceptance as of Nov 2026)

### Quick Start
1. Clone or download the WISH implementation from the project page
2. Install dependencies (likely PyTorch, transformers, vision-language model APIs)
3. For inference: provide an image and VLM, run WISH head selection per word
4. Visualize saliency maps for each generated caption word

### Computational Requirements
- **GPU memory**: ~24GB for 13B-parameter VLMs (approximate)
- **Inference cost**: Gradient computation for head scoring adds computational overhead (exact cost not specified in search results)
- **Supported models**: LLaVA, Qwen, GLM families; likely extensible to other transformer-based VLMs

---

## Related Work & Context

### How WISH Relates to Other xAI Methods

#### 1. **Gradient-Based Saliency Methods** (e.g., Integrated Gradients, SmoothGrad)
- **Similarity**: WISH uses gradients to weight attention contributions
- **Difference**: WISH scores *individual heads* across *all layers*, whereas saliency methods typically produce pixel-level or token-level maps without explicit head attribution

#### 2. **Attention Visualization** (e.g., Attention Rollout, Attention Maps)
- **Similarity**: Both examine attention patterns
- **Difference**: WISH weighs attention by gradient impact; plain attention visualization doesn't distinguish important from spurious patterns

#### 3. **Layer-wise Attribution** (e.g., LayerCAM, Grad-CAM variants)
- **Similarity**: Both study layer/head contributions
- **Difference**: WISH is per-word and uses gradient-weighted scoring; layer-based methods often aggregate across spatial or temporal dimensions

#### 4. **Vision-Language Model Interpretability**
- **Prior work** (e.g., EAGLE, attention-trajectory methods): Analyze VLM reasoning but often operate at image or caption granularity
- **WISH advance**: Word-level head selection is more precise and actionable

### Prior Work WISH Builds Upon

1. **Mechanistic Interpretability in Transformers**: Understanding how individual heads contribute to outputs (circuits, feature attribution)
2. **Vision Transformer (ViT) Analysis**: Head heterogeneity and specialization in vision models
3. **Gradient-based Feature Attribution**: Principles from SHAP, Integrated Gradients adapted to multimodal context
4. **Attention Analysis in NLP**: Methods for identifying important attention heads in language models

### Connection to Broader xAI Communities

- **Feature Attribution**: WISH attributes output logits to individual heads, similar to how SHAP/LIME attribute predictions to features
- **Mechanistic Interpretability**: WISH performs fine-grained causal analysis of model components (heads), aligning with circuits research
- **Fairness & Transparency**: Word-level explanations support accountability by showing what visual regions ground predictions
- **Concept-Based Explanations**: Could be extended by clustering head activations into human-interpretable concepts

### Where This Research May Lead

1. **Head-based model editing**: Use WISH to identify heads to modify for bias correction or behavior steering
2. **Efficient VLMs**: Prune heads identified as unimportant by WISH
3. **Cross-model head alignment**: Compare WISH-selected heads across different VLMs to find universal visual reasoning patterns
4. **Interactive explanation systems**: Build user-facing tools that dynamically show word-level saliency maps in real-time VLM applications

---

## Summary

WISH advances vision-language model interpretability by introducing a principled, word-level method for identifying and visualizing which attention heads ground specific predicted words to image regions. By scoring heads based on their causal impact on output logits, WISH provides more faithful and granular explanations than prior layer-wise or image-level approaches. Extensive evaluation on six VLMs across four datasets demonstrates consistent improvements in both faithfulness (attention knockout tests) and spatial accuracy (object localization). The work addresses a critical gap in multimodal interpretability and has implications for trustworthy AI in safety-critical domains like medicine and autonomous systems.

---

## References

1. Wahba, K., Iyengar, M., Bousselham, W., & Kuehne, H. (2026). WISH: Word-Informed Selection of Heads for Vision-Language Explainability. *arXiv preprint arXiv:2611.35931*.

2. Related work on VLM interpretability:
   - [Interpreting Attention Heads for Image-to-Text Information Flow](https://arxiv.org/pdf/2509.17588)
   - [Do Vision-Language-Action Models Understand Instructions?](https://arxiv.org/pdf/2610.10178)
   - [Investigating The Functional Roles of Attention Heads in Vision Language Models](https://arxiv.org/pdf/2512.10300)
   - [Role-Break in Attention Heads: Understanding and Detecting Hallucinations in VLMs](https://arxiv.org/pdf/2607.29412)

3. Foundational gradient-based attribution methods:
   - Lundberg, S. M., & Lee, S. I. (2017). A Unified Approach to Interpreting Model Predictions. *Advances in Neural Information Processing Systems*, 30.
   - Sundararajan, M., Taly, A., & Yan, Q. (2017). Axiomatic Attribution for Deep Networks. *International Conference on Machine Learning*, 70, 3319–3328.

4. Mechanistic interpretability and attention analysis:
   - Vig, J., & Belinkov, Y. (2019). Analyzing the Structure of Attention in a Transformer Language Model. *arXiv preprint arXiv:1906.04341*.
   - Voita, E., Sinha, S., Titov, I., & Jansen, V. (2019). Analyzing Multi-Head Self-Attention: Specialized Heads Do the Heavy Lifting, the Rest Can Be Pruned. *Association for Computational Linguistics*, 2019–5017.
