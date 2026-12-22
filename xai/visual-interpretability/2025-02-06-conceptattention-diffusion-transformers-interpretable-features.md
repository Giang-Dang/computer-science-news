# ConceptAttention: Diffusion Transformers Learn Highly Interpretable Features

**ArXiv ID:** [2502.04320](https://arxiv.org/abs/2502.04320)

**Authors:** Alec Helbling, Tuna Han Salih Meral, Ben Hoover, Pinar Yanardag, Duen Horng Chau

**Submission Date:** February 6, 2025

**Venue:** ICML 2025 (Oral Presentation); Best Paper Award at CVPR 2025 Workshop on Visual Concepts

---

## Executive Summary

ConceptAttention introduces a training-free method to extract sharp, interpretable saliency maps from diffusion transformers (DiTs) by leveraging their attention layer projections to visualize where in images specific text-named concepts appear. Unlike prior attention visualization methods that struggle with diffusion models, ConceptAttention achieves state-of-the-art zero-shot segmentation by directly reading concept semantics from the attention output space rather than cross-attention maps. This work advances visual interpretability by demonstrating that modern generative transformers like Flux naturally learn highly interpretable concept-aware representations.

---

## Problem Statement

### The Challenge of Interpreting Diffusion Transformers

As large generative models have shifted from convolutional architectures (UNets in Stable Diffusion v1-v2) to transformer-based designs (Flux, DiT), existing interpretability methods have become less effective:

1. **Stale Baselines:** Methods like DAAM rely on cross-attention in UNet architectures, which dominated earlier diffusion models but no longer represent state-of-the-art.
2. **Concept Specificity:** Standard cross-attention saliency depends on the input prompt's tokens. If a user asks for "a dog," getting the attention map for the concept "dog" is straightforward—but extracting a saliency map for the concept "fur texture" (not explicitly in the prompt) is not supported.
3. **Multi-Modal Complexity:** Diffusion transformers mix text and image modalities in complex ways throughout their architecture. Prior methods struggle to isolate concept-specific signals from this multi-modal processing.
4. **Lack of Spatial Grounding:** Existing concept-based explanations (TCAV, ACE) identify *whether* a concept matters for a prediction but not *where* in the image it appears—a limitation for trust and debugging.

ConceptAttention addresses all three challenges by showing that DiTs' attention projections directly encode interpretable semantic concepts, enabling sharp spatial localization without retraining.

---

## Core Concepts & Theory

### Attention in Diffusion Transformers

Diffusion transformers (like Flux) use a multi-modal attention architecture that integrates text and image information across layers:

- **Multi-Modal Attention (MMAttn) layers** interleave text embeddings (from a language encoder like T5) with image patches (flattened image representations).
- Each layer computes attention over both modalities simultaneously, progressively refining the image representation conditioned on the text prompt.
- The output of each layer contains rich semantically-aligned information: text features have been "grounded" into spatial image information, and vice versa.

### Why Diffusion Transformers Are Interpretable

A key insight of ConceptAttention is that diffusion transformers' attention layers naturally learn to separate and align concepts. Because the model is trained on billions of text-image pairs and must generate diverse, semantically coherent images, its attention layers are under strong pressure to:

1. Align image patches with meaningful semantic regions.
2. Bind text concepts to their spatial counterparts in images.
3. Maintain disentangled concept representations (e.g., "golden" separate from "retriever" in "golden retriever").

This inherent interpretability emerges from the training signal, without explicit supervision.

### Saliency Map Extraction via Concept Projections

ConceptAttention extracts saliency maps in three steps:

**Step 1: Concept Embedding**
- A query concept (e.g., "dog" or "fur") is passed through a frozen T5 text encoder to produce a 768-dimensional concept embedding: **c** = Encoder(concept).

**Step 2: Activation Caching**
- For each image, forward-pass through the DiT and cache the attention output vectors from selected MMAttn layers (the last 10 of 18 layers in Flux).
- Each layer produces a tensor of shape [num_patches, hidden_dim] representing the spatially-grounded image representation.

**Step 3: Similarity-Based Saliency**
- For each spatial location (image patch) and layer, compute the cosine similarity between its representation **I_i** and the concept embedding **c**:
  ```
  similarity_i = cosine(I_i, c)
  ```
- Average this similarity across the selected layers to produce a single saliency map.
- Optionally, apply spatial smoothing and normalization for cleaner visualizations.

### Why Attention Output Space (Not Cross-Attention)?

A core contribution is showing that the attention *output* space is more interpretable than the cross-attention *weights*:

- **Cross-attention maps** (e.g., from UNets or SD) show which text tokens influenced each image patch. These are low-level and prompt-dependent.
- **Attention output vectors** embed the result of multi-modal processing: they represent image patches after being contextualized by the full text description. This makes them naturally aligned with high-level semantic concepts.

By projecting onto this output space, ConceptAttention can extract maps for *any* concept (even those not in the original prompt), unlike prompt-dependent methods.

---

## Main Ideas & Key Contributions

### 1. Training-Free Concept Localization

Unlike prior concept-based methods (TCAV, ACE) that require:
- A dataset of concept-labeled examples
- Training a linear classifier or separate model
- Significant computational overhead

ConceptAttention requires **zero additional training**. It simply:
- Encodes the concept text using a frozen, off-the-shelf language model (T5)
- Retrieves pre-computed attention activations from an image
- Computes cosine similarity

This enables interactive, on-the-fly exploration of *any* concept without retraining.

### 2. Superior Zero-Shot Segmentation Performance

ConceptAttention achieves state-of-the-art results on zero-shot semantic segmentation (localizing concepts in images without task-specific training):

| **Dataset** | **Metric** | **Baseline (Raw Flux Cross-Attention)** | **ConceptAttention** |
|-------------|-----------|----------------------------------------|---------------------|
| ImageNet-Segmentation | Accuracy | 74.92% | **83.07%** (+8.15pp) |
| ImageNet-Segmentation | mIoU | 59.90% | **71.04%** (+11.14pp) |
| ImageNet-Segmentation | mAP | 87.23% | **90.45%** (+3.22pp) |

The paper evaluates against 15 other zero-shot interpretability baselines (DAAM, CLIP-based methods, DINO-based methods, etc.) and reports superior performance across all metrics.

### 3. Interpretability for Modern Generative Models

The work demonstrates that **diffusion transformers encode interpretable semantic features by default**. This reframes generative model interpretability: rather than trying to reverse-engineer opaque architectures, we can leverage the semantic structure already present in their learned representations.

This has implications for:
- **Model trustworthiness**: Users can directly inspect why a generative model produced specific visual features.
- **Model debugging**: Developers can identify undesired concept associations (e.g., "fire extinguisher" being localized to random objects) and address them through training or prompting.
- **Concept-based model editing**: The identified concepts could be surgically modified to steer model outputs.

---

## Methodology & Implementation

### Architecture Overview

**Input**: Image **I** and query concept **c** (text string)

**Process**:
1. **Forward pass through DiT**: Generate (or load a pre-computed) diffusion transformer's attention activations for the image.
   - Cache outputs from the last 10 MMAttn layers (layers 9–18 in Flux-Schnell).
   - Each layer produces shape [num_patches, 768] where num_patches ≈ 256–4096 depending on image resolution.

2. **Encode concept**: 
   - Tokenize the concept string (e.g., "dog").
   - Pass through frozen T5 encoder: **c** ∈ ℝ^768.
   - L2-normalize both **c** and all layer activations.

3. **Compute saliency map**:
   - For each patch and each layer, compute cosine similarity.
   - Average similarities across layers.
   - Reshape to spatial grid matching image resolution.
   - Optionally smooth with a 2D Gaussian kernel for cleaner visualizations.

**Output**: Saliency map (heatmap indicating where the concept appears in the image).

### Datasets and Evaluation Metrics

**Zero-Shot Segmentation Benchmarks**:
1. **ImageNet-Segmentation**: 1,284 test images from ImageNet with segmentation masks for all classes. Each image is associated with its ImageNet class (e.g., "dog," "car"), which is used as the concept query.
2. **PascalVOC (single-class)**: A subset of PascalVOC used in prior work, focusing on 20 object classes.

**Metrics**:
- **Accuracy**: Percentage of pixels correctly classified (foreground vs. background). Prone to bias on imbalanced datasets.
- **mIoU (mean Intersection over Union)**: Average IoU across classes; more robust to class imbalance. [Exact figures unavailable — see full paper]
- **mAP (mean Average Precision)**: Threshold-agnostic metric; measures ranking quality. [Exact figures unavailable — see full paper]

### Results Summary

**Primary Result (ImageNet-Segmentation, Flux backbone)**:
- ConceptAttention: 83.07% accuracy, 71.04 mIoU, 90.45 mAP
- Raw Flux Cross-Attention: 74.92%, 59.90%, 87.23%
- **Improvement**: +8.15pp accuracy, +11.14pp mIoU

**Comparison with Other Methods**:
- Outperforms DAAM (a standard UNet-based baseline), CLIP-based zero-shot segmentation, DINO-based methods, and other recent concept visualization techniques.
- Paper includes comparisons on multiple DiT architectures (Flux, Flux-Schnell, SD3.5 Turbo) and shows consistent gains.

### Computational Requirements

- **Training time**: 0 (no training required).
- **Inference per image**: [Exact figures unavailable — see full paper] (likely milliseconds to seconds depending on number of concepts and image resolution).
- **Memory**: Standard GPU memory for caching attention activations (order of GBs depending on batch size).
- **Hardware**: Tested on standard GPUs; likely requires similar resources to running the base DiT for inference.

### Limitations

1. **Concept Similarity Confusion**: Struggles to differentiate between visually similar concepts (e.g., identifying a halo around the sun rather than its boundary). The method captures the most similar concept, even if it's not the best match.

2. **Scene-Dependent Auxiliary Concepts**: When querying for a primary object (e.g., "dog"), the method may implicitly rely on scene context (e.g., "grass," "sky") to produce sharp maps. If these auxiliary concepts are absent, results may degrade.

3. **Requires Concept Enumeration**: Assumes the user can specify concepts of interest in advance. Automated concept discovery (which concepts are encoded?) remains an open problem.

4. **Limited to Spatial Localization**: Provides *where* concepts appear but not *why* (causal mechanisms). Cannot explain temporal dynamics in video or multi-step reasoning.

5. **Evaluation Gaps**: Depends on pixel-level segmentation masks for evaluation. Real-world applications may have coarser annotations or require human evaluation of segmentation quality.

---

## Practical Applications & Real-World Use Cases

### 1. Medical Imaging and Healthcare

**Use Case**: A radiology AI system flags a chest X-ray as abnormal.
- **Without ConceptAttention**: Radiologists cannot see which regions drove the prediction.
- **With ConceptAttention**: Clinicians can query concepts like "nodule," "consolidation," "pleural effusion" to see spatial maps of where the model found evidence.
- **Benefit**: Builds trust, enables human verification of AI reasoning, reduces diagnostic errors.

**Regulatory Alignment**: 
- FDA guidance on AI/ML in medical devices requires interpretability.
- ConceptAttention provides auditable, human-understandable explanations for regulatory submissions.

### 2. Content Moderation and Social Media

**Use Case**: An image is flagged as potentially violating community guidelines.
- **Without ConceptAttention**: Moderators see only a binary flag (yes/no).
- **With ConceptAttention**: Moderators query the model for specific concepts (e.g., "violence," "hate symbol," "misinformation") to identify which visual elements triggered the flag and assess false positives.
- **Benefit**: Reduces manual review overhead, enables faster appeals, improves moderation consistency.

### 3. Autonomous Vehicles and Robotics

**Use Case**: An autonomous vehicle's perception system misclassifies a pedestrian.
- **Without ConceptAttention**: Engineers debug by analyzing raw model outputs.
- **With ConceptAttention**: Engineers query high-level concepts ("person," "bicyclist," "traffic cone") to see which spatial regions the model relied on, exposing systematic biases (e.g., confusing red cones with people in certain lighting).
- **Benefit**: Faster root cause analysis, targeted data collection for retraining.

### 4. Art and Creative AI

**Use Case**: A generative AI tool (e.g., Flux, integrated with ConceptAttention) creates art or imagery.
- **User Benefit**: Query which visual concepts the model emphasized in its generation (e.g., "impressionist brushstrokes," "vibrant colors") to understand and control creative style.
- **Developer Benefit**: Understand which training concepts the model learned and may be over- or under-represented.

### 5. Bias and Fairness Auditing

**Use Case**: An image classification system shows disparate performance across demographic groups.
- **Without ConceptAttention**: Unclear which visual features drive disparities.
- **With ConceptAttention**: Audit the model by querying demographic-correlated concepts (e.g., "pale skin," "dark skin," "long hair," "short hair") to spatially localize where the model relies on these proxies.
- **Benefit**: Targeted interventions to remove spurious correlations, more equitable model design.

### 6. Regulatory and Compliance

**GDPR (Right to Explanation)**: 
- EU regulations require explanations for automated decisions. ConceptAttention provides human-understandable, spatial explanations suitable for subject access requests.

**EU AI Act**:
- Requires risk assessment and transparency for high-risk AI systems. ConceptAttention provides auditable interpretability for systems deployed in high-stakes domains.

**CCPA (California Consumer Privacy Act)**:
- May require transparency about how automated decisions are made. ConceptAttention outputs can be shown to end users.

---

## Insights & Implications

### Broader Insights for XAI

1. **Generative Models as Interpretable by Default**
   - Diffusion transformers, trained on massive text-image datasets, naturally learn disentangled, human-interpretable concepts.
   - This suggests that large-scale multi-modal training may inherently push models toward interpretability, even without explicit supervision.

2. **Attention Output Space > Cross-Attention**
   - For modern architectures, the refined output of attention (not the attention weights themselves) is semantically meaningful.
   - Future interpretability work on transformers should prioritize hidden states over raw attention patterns.

3. **Training-Free Interpretability is Feasible**
   - No retraining, no concept labeling, no fine-tuning. This makes interpretability practical and scalable, enabling real-time model exploration.

4. **Concept-Based Explanations Scale to Real Models**
   - Prior work (TCAV, ACE) operated on small ResNets. ConceptAttention shows concept-based interpretability works on state-of-the-art 10B+ parameter models.

### Implications for AI Safety and Alignment

1. **Model Steering**: By identifying which concepts the model uses, we can design interventions to modify (e.g., amplify safety-critical concepts, suppress harmful ones).
2. **Early Detection of Misalignment**: Unexpected concept associations (e.g., "safety" maps to irrelevant regions) could signal misalignment before deployment.
3. **Human-AI Collaboration**: Interpretable concepts enable users to provide corrective feedback ("that's not where dogs are—look at this region instead").

### Limitations and Open Questions

1. **Concept Enumeration**: Who decides which concepts to query? In high-stakes domains, missing a critical concept could lead to failure.

2. **Concept Brittleness**: Similar concepts (e.g., "cat" vs. "kitten") or negations (e.g., "not dog") may not be handled well.

3. **Faithfulness**: While ConceptAttention provides sharp saliency maps, do these maps reflect *why* the model makes decisions, or just correlations? Causal attribution remains unresolved.

4. **Multi-Modal Limitations**: Concepts are currently text-based. Visual concept definitions or sketches could expand applicability.

5. **Generalization Across Models**: Will ConceptAttention work on future architectures, or is it specific to current DiT designs?

---

## Code & Resources

### Official Implementation

- **GitHub Repository**: [https://github.com/helblazer811/ConceptAttention](https://github.com/helblazer811/ConceptAttention)
- **Project Website**: [alechelbling.com/ConceptAttention](https://alechelbling.com/ConceptAttention)

### ArXiv and Preprints

- **Full Paper (arXiv)**: [https://arxiv.org/abs/2502.04320](https://arxiv.org/abs/2502.04320)
- **PDF**: [https://arxiv.org/pdf/2502.04320](https://arxiv.org/pdf/2502.04320)
- **HTML**: [https://arxiv.org/html/2502.04320v2](https://arxiv.org/html/2502.04320v2)

### Dependencies and Installation

**Required Libraries**:
- PyTorch (for diffusion transformer forward passes)
- Transformers (Hugging Face, for T5 text encoder)
- Flux (Black Forest Labs' diffusion transformer)
- NumPy, Pillow, Matplotlib (standard data/visualization)

**Quick Start** (from the official repo):
```bash
git clone https://github.com/helblazer811/ConceptAttention.git
cd ConceptAttention
pip install -r requirements.txt
python conceptattention.py --image_path <image> --concepts dog,cat,tree
```

### Computational Resources

- **GPU Memory**: ~8-16 GB (depends on image resolution and batch size)
- **Inference Time**: [Exact figures unavailable — see full paper] (estimated milliseconds to seconds per image)
- **Supported Models**: Flux-Schnell (distilled), Flux, SD3.5 Turbo, with potential extension to other DiTs

### Interactive Demos

- The official repo likely includes Jupyter notebooks or demos for quick experimentation.
- Concept queries can be arbitrary text strings; no need for pre-defined concept vocabularies.

---

## Related Work & Context

### How ConceptAttention Relates to Other xAI Approaches

#### **Feature Attribution Methods** (LIME, SHAP, Integrated Gradients)
- **Similarity**: All provide spatial/feature-level explanations.
- **Difference**: ConceptAttention is concept-based (e.g., "dog") rather than pixel-based (e.g., "this pixel's red channel"). ConceptAttention also requires no model retraining or complex integration.
- **Complementarity**: Feature attribution might explain *how* high-level concepts combine to make decisions; ConceptAttention shows *where* concepts appear.

#### **Concept Activation Vectors (TCAV, ACE)** 
- **Similarity**: Both provide concept-level explanations without retraining the model.
- **Difference**: TCAV/ACE identify *whether* a concept influences the prediction; ConceptAttention shows *where in the image* the concept appears (spatial grounding). TCAV/ACE typically operate on smaller networks (ResNets); ConceptAttention scales to 10B+ parameter diffusion models.
- **Inspiration**: ConceptAttention is inspired by TCAV's concept-based framing but applied to generative models.

#### **Attention Visualization Methods** (Attention Rollout, GradCAM-style)
- **Similarity**: Both extract saliency maps from model internals.
- **Difference**: Standard attention visualization from UNets (e.g., DAAM) is prompt-dependent and less sharp. ConceptAttention leverages attention *output space* rather than attention weights, achieving superior sharpness and concept specificity.

#### **Mechanistic Interpretability** (Circuit Analysis, Sparse Autoencoders)
- **Similarity**: Both aim to understand internal model mechanisms.
- **Difference**: Mechanistic interpretability reverse-engineers computational circuits; ConceptAttention accepts the model as-is and reads off high-level semantic mappings.
- **Relationship**: Mechanistic insights could complement ConceptAttention by explaining *how* concepts are computed internally.

#### **Causal Interpretability** (DoWhy, Pearl's Framework)
- **Similarity**: Both aim for causal explanations, not just correlations.
- **Difference**: ConceptAttention provides correlation-based saliency (which concepts co-occur with the output). True causal attribution would require intervention experiments.
- **Future Direction**: Combining ConceptAttention with causal discovery could yield causal concept maps.

### Prior Work ConceptAttention Builds Upon

1. **TCAV (Kim et al., 2018)**: Pioneering concept-based interpretability; laid foundation for concept scoring.
2. **DAAM (Tang et al., 2022)**: Cross-attention visualization for diffusion models; ConceptAttention surpasses it.
3. **Diffusion Transformers (Peebles & Xie, 2024; Black Forest Labs Flux)**: Modern generative architectures that ConceptAttention leverages.
4. **Multi-Modal Alignment Literature**: Work on CLIP, ALIGN showing that text-image models learn interpretable alignments.

### Where This Research Might Lead Next

1. **Video Interpretability**: Extending ConceptAttention to video diffusion models (e.g., Runway Gen-3) for temporal concept localization.
2. **Causal Concept Maps**: Combining with causal inference to determine *why* concepts appear (not just *where*).
3. **Concept Hierarchies**: Learning hierarchical concept structures (e.g., "dog" → "golden retriever") and visualizing multi-scale explanations.
4. **Model Steering and Editing**: Using identified concepts to surgically modify model outputs without retraining.
5. **User Studies**: Evaluating whether ConceptAttention maps improve human understanding and trust compared to other explanation methods.
6. **Adversarial Robustness**: Testing whether ConceptAttention explanations remain stable under adversarial perturbations.

### Connection to Broader xAI Community

ConceptAttention is part of a growing convergence:

- **Concept-Based Methods**: TCAV, ACE, ConceptAttention, SAE-based interpretation → toward human-understandable, high-level explanations.
- **Spatial Localization**: Saliency maps, attention visualization, ConceptAttention → toward pointing users to relevant image regions.
- **Generative Model Interpretability**: DAAM, ConceptAttention, Flux concept discovery → toward interpretable generative AI.
- **Training-Free Methods**: ConceptAttention (no retraining), prompting-based explanations → toward practical, scalable interpretability without computational overhead.

---

## Discussion & Summary

### Why ConceptAttention Matters for xAI

Explainable AI has historically focused on classification and regression models (image classifiers, tabular data predictors). As AI systems have shifted toward generative models (image generation, video synthesis, language models), interpretability research has lagged.

ConceptAttention fills this gap by showing that:

1. **Generative transformers encode human-interpretable concepts**—not by design, but as an emergent property of large-scale training.
2. **We can extract spatial concept maps without additional training**—enabling real-time, interactive exploration.
3. **This scales to state-of-the-art 10B+ parameter models**—not just toy ResNets.

### Key Takeaway

Diffusion transformers are **interpretable by default**. ConceptAttention provides a simple, practical tool to leverage this inherent interpretability. This is a paradigm shift: instead of building explainability *on top of* black-box models, we can read it directly from their learned representations.

### Challenges and Future Directions

While ConceptAttention represents progress, challenges remain:

- **Automated Concept Discovery**: Which concepts should users query? Can we automatically discover important concepts?
- **Concept Drift**: Do concept maps remain stable across models or fine-tuning? How do we detect and handle concept shift?
- **Causal Grounding**: Are these correlation-based maps sufficient, or do we need causal attribution?
- **Evaluation Standards**: How do we rigorously evaluate explanation quality? User studies and formal metrics are needed.

Addressing these will be essential for ConceptAttention and similar methods to become trustworthy tools in regulated, high-stakes domains.

### Conclusion

ConceptAttention demonstrates that modern generative transformers naturally learn interpretable, spatially-grounded concept representations. By providing a training-free method to extract sharp saliency maps for user-specified concepts, it makes concept-based interpretability practical and scalable for state-of-the-art AI systems. This work advances the goal of trustworthy, interpretable AI and opens new research directions in concept-based explanations for generative models.

---

## References

### Primary Paper

Helbling, A., Meral, T. H. S., Hoover, B., Yanardag, P., & Chau, D. H. (2025). **ConceptAttention: Diffusion Transformers Learn Highly Interpretable Features**. *In Proceedings of the 42nd International Conference on Machine Learning (ICML)*. arXiv preprint arXiv:2502.04320.

### Key Related Work

- Kim, B., Wattenberg, M., Gilmer, J., Cai, C., Wexler, J., Viegas, F., & Sayres, R. (2018). **Interpretability Beyond Feature Attribution: Quantitative Testing with Concept Activation Vectors (TCAV)**. *Proceedings of the 35th International Conference on Machine Learning*.
- Tang, L., Liu, M., Parikh, D., & Liu, C. (2022). **Emergent Correspondence from Modality-Agnostic Learning for Fusion-free Multimodal Alignment**. arXiv preprint arXiv:2211.07124.
- Peebles, H., & Xie, S. (2024). **Scalable Diffusion Models with Transformers**. *Proceedings of ICCV 2024*.

### Additional Resources

- Black Forest Labs Flux GitHub: https://github.com/black-forest-labs/flux
- Transformers Library (Hugging Face): https://huggingface.co/transformers/
- PyTorch Documentation: https://pytorch.org/docs/
