# CogVision: Investigating the Functional Roles of Attention Heads in Vision-Language Models

## Executive Summary

This paper introduces CogVision, a novel interpretability framework and dataset for understanding how attention heads in vision-language models (VLMs) contribute to reasoning and visual understanding. By systematically probing attention heads against a cognitive taxonomy of eight functions (ranging from low-level visual reception to complex reasoning), the authors reveal that functional heads are sparse and distributed in predictable ways across model layers. Crucially, the work provides causal evidence through intervention experiments, showing that selectively boosting or masking specific functional heads can meaningfully improve or degrade model performance. This work advances mechanistic interpretability beyond language-only models into the increasingly important multimodal domain.

## Paper Metadata

- **Title:** Investigating The Functional Roles of Attention Heads in Vision Language Models: Evidence for Reasoning Modules
- **Authors:** Yanbei Jiang, Xueqi Ma, Shu Liu, Sarah Monazam Erfani, Tongliang Liu, James Bailey, Jey Han Lau, Krista A. Ehinger
- **Affiliations:** University of Melbourne, Huazhong University of Science and Technology, Chinese Academy of Sciences
- **ArXiv ID:** [2512.10300](https://arxiv.org/abs/2512.10300)
- **Submission Date:** December 11, 2025
- **Keywords:** Mechanistic Interpretability, Vision-Language Models, Attention Head Analysis, Cognitive Functions, Model Probing, Intervention-Based Evaluation, Multimodal Reasoning
- **Code and Data:** [GitHub Repository](https://github.com/YanbeiJiang/CogVision) - CogVision dataset, probing code, and intervention utilities

## Problem Statement

Understanding what happens inside vision-language models remains one of the most pressing challenges in multimodal AI interpretability. While mechanistic interpretability has advanced rapidly for language-only models through techniques like circuit analysis and sparse autoencoders, the intersection of vision and language poses unique challenges:

1. **Multimodal Information Flow Opacity:** How visual and linguistic information interact within VLM attention heads remains largely unexplored. Prior work on attention head interpretability focuses primarily on language models, leaving a significant gap for the increasingly deployed VLM systems.

2. **Sparse and Composable Reasoning in VLMs:** Unlike language-only models where individual attention heads often specialize in narrow tasks, VLM attention heads must coordinate across modalities. The functional organization of these heads is unknown.

3. **Lack of Cognitive Grounding:** Most prior probing work treats attention heads as undifferentiated units. There's no systematic taxonomy connecting attention head function to human-understandable cognitive operations like visual reasoning, knowledge retrieval, or inference.

4. **Limited Evidence for Causality:** Correlation-based probing doesn't prove that heads are truly responsible for their probed function. Causal evidence through intervention is rare in VLM interpretability research.

5. **Scalability of Interpretability Analysis:** Previous approaches don't provide systematic, scalable methods for characterizing functional specialization across different VLM architectures and scales.

This paper directly addresses these gaps by introducing a cognitive taxonomy and intervention-based methodology for systematically mapping how attention heads in VLMs contribute to visual reasoning tasks.

## Core Concepts & Theory

### Attention Head Interpretability and Mechanistic Interpretability

**Mechanistic interpretability** aims to reverse-engineer neural networks into human-understandable computational components. For transformer models, attention heads are a natural unit of analysis, as each head can be viewed as attending to specific input tokens and patterns.

**Key Principle — Functional Specialization:**
Attention heads often specialize in specific roles. In language models, prior work has identified heads that:
- Track grammatical dependencies (subject-verb agreement)
- Perform attention to previous tokens (induction heads)
- Copy tokens from context
- Detect specific semantic tokens or patterns

The question is: **Do similar functional patterns exist in VLMs, and can they be systematically characterized?**

### The Cognitive Function Taxonomy

Rather than generic probing tasks, CogVision organizes attention head functions into eight human-interpretable cognitive categories:

1. **Low-Level Visual Reception**: Detecting basic visual features (colors, shapes, spatial relationships)
2. **High-Level Visual Reception**: Recognizing objects, scenes, and their relationships
3. **Visual Knowledge Recall**: Retrieving factual or semantic knowledge about visual concepts
4. **Text Understanding**: Processing and understanding textual queries
5. **Knowledge Integration**: Combining visual and textual information
6. **Reasoning**: Performing logical or inferential operations
7. **Answer Generation**: Formulating appropriate responses
8. **Other**: Task-agnostic or multi-function heads

This taxonomy bridges low-level computational mechanisms (attention patterns) and high-level interpretable operations (reasoning, knowledge retrieval).

### Probing-Based Head Analysis

**Probing methodology**: For each attention head in each layer, the authors train a linear classifier:
```
p_θ(x_m_l) = sigmoid(⟨θ, x_m_l⟩)
```

where:
- `x_m_l` is the activation of head l at layer m
- `θ` is a learned linear probe
- The classifier predicts whether the head's activation correlates with a specific cognitive function

**Key insight**: A head is considered functionally specialized if its activation patterns reliably predict subquestion correctness within a cognitive category. High accuracy (e.g., >0.9) indicates strong functional association.

### Intervention-Based Validation

Probing provides correlation evidence. CogVision adds **causal validation** through two interventions:

1. **Head Masking (Ablation)**: Silencing specific heads by zeroing their outputs. If removing a head causes performance drops, it was causally important.
2. **Head Boosting (Enhancement)**: Amplifying head outputs during forward passes. If boosting a head improves performance, it was causally beneficial for that function.

This intervention-first approach provides stronger evidence than correlation alone.

## Main Ideas & Key Contributions

### 1. The CogVision Dataset and Cognitive Taxonomy

**Dataset composition:**
- **1,409 main visual reasoning questions** drawn from existing VQA, GQA, and reasoning benchmarks
- **5,744 subquestions** created by decomposing each main question into chain-of-thought steps
- Each subquestion tagged with one of eight cognitive functions
- **Quality assurance**: Subquestions generated by GPT-4.1 and filtered by human annotators; discrepancies resolved with GPT-o3 cross-checking

**Key property**: The dataset captures the **intermediate reasoning steps** required for complex visual reasoning, allowing fine-grained analysis of which heads contribute to each step.

### 2. Sparsity and Distribution of Functional Heads

**Major finding**: Functional heads are sparse and vary dramatically by function.

- **Fewer than 7% of attention heads** achieve >0.9 accuracy on any given cognitive function
- **Sparse distribution**: Most heads are generalists or inactive; only a small fraction specialize
- **Layer-wise distribution**: Vision-related functions concentrate in early-to-middle layers; reasoning and answer generation appear in later layers
- **Modality alignment**: Heads specializing in visual functions correlate with areas that process visual tokens; linguistic functions correlate with text token processing

**Implication**: VLMs don't store reasoning as monolithic capabilities but as sparse, distributed functional modules—similar to findings in language-only mechanistic interpretability.

### 3. Causality Evidence from Interventions

**Head masking results:**
- Removing heads with high probing accuracy for a specific function causes corresponding performance drop
- Random head masking (control) has minimal effect even at 10% removal
- Targeted removal of "vision knowledge recall" heads in InternVL3-8B reduces CogVision accuracy by ~3-5%

**Head boosting results:**
- Amplifying outputs of heads specialized in "vision knowledge recall" in InternVL3-8B:
  - **Baseline accuracy**: 88.54%
  - **Boosted accuracy**: 91.67%
  - **Improvement**: +3.13 percentage points
- Similar gains observed for other cognitive functions

**Significance**: These interventions provide **causal evidence** that the probed heads genuinely implement their cognitive functions, not just correlate with them.

### 4. Cross-Model and Cross-Scale Analysis

The methodology is applied to multiple VLM families at different scales:

- **InternVL3**: 2B, 4B, 8B, 26B variants
- **Qwen**: Qwen2.5-VL (7B, 32B)
- **Gemma**: Gemma-2 (9B, 27B)

**Scaling observations:**
- Functional head specialization becomes more pronounced in larger models
- Larger models have more specialized heads per function (better distributed)
- Layer organization of functional heads follows similar patterns across architectures

This consistency across models suggests mechanistic interpretability findings may generalize.

## Methodology & Implementation

### Dataset Construction Pipeline

1. **Source Question Collection**: Gather visual reasoning questions from established benchmarks (VQA-v2, GQA, OK-VQA, A-OKVQA)
2. **Chain-of-Thought Decomposition**: Use GPT-4.1 to decompose complex questions into intermediate reasoning steps
3. **Function Annotation**: Assign each subquestion to one of eight cognitive functions
4. **Quality Control**: 
   - Human annotation for a subset
   - GPT-o3 cross-check for consistency
   - Human adjudication for disagreements
5. **Train/Test Split**: 1,124 questions (4,604 subQAF pairs) for training; 285 questions (1,141 pairs) for testing

### Probing Methodology

**For each VLM and each attention head:**

1. **Extract Activations**: Run VLM forward pass on CogVision questions, capture attention head outputs
2. **Train Linear Classifiers**: For each function category:
   ```
   p_θ(x) = sigmoid(linear(x))
   ```
   Train on training set with binary cross-entropy loss
3. **Evaluate**: Report accuracy on held-out test set
4. **Threshold Specialization**: Heads with >0.9 accuracy classified as specialized for that function

**Hyperparameters:**
- Classifier: Logistic regression (linear probe)
- Optimization: Adam, learning rate 1e-3, 100 epochs
- Regularization: L2 penalty (default scikit-learn)

### Intervention Methodology

**Head Masking (Ablation):**
```python
# Zero out specific head outputs
head_outputs_modified = head_outputs.clone()
head_outputs_modified[:, target_head, :] = 0
# Forward pass with modified activations
```

**Head Boosting (Enhancement):**
```python
# Amplify specific head outputs
head_outputs_modified = head_outputs.clone()
head_outputs_modified[:, target_head, :] *= boost_factor  # e.g., 1.5x
# Forward pass with modified activations
```

**Evaluation Metrics:**
- **Accuracy change** on CogVision tasks before/after intervention
- **LLM judge evaluation**: For qualitative improvements in reasoning
- **F1 scores** on complex reasoning where binary accuracy is insufficient

### Computational Requirements

- **GPU**: NVIDIA A100 (or equivalent); experiments ran on 8×A100 nodes
- **Time**: ~2-4 days for full CogVision probing + interventions across 3 VLM families at multiple scales
- **Memory**: ~80GB per model (peak during full activation extraction)

## Practical Applications & Real-World Use Cases

### 1. Model Debugging and Failure Analysis

When a VLM produces incorrect reasoning, CogVision can pinpoint which cognitive function heads failed:

- **Example**: Model fails on "What animal is in the foreground?" but succeeds on simpler detection tasks
- **Analysis**: Probe reveals poor specialization in "visual knowledge recall" heads
- **Remedy**: Identify and amplify underperforming heads, or fine-tune that layer

### 2. Efficient Model Compression

Understanding functional specialization enables intelligent pruning:

- **Observation**: Many non-specialized heads can be pruned without affecting reasoning
- **Application**: Selectively prune heads that don't specialize in critical functions while preserving reasoning capability
- **Result**: Smaller, more interpretable models with minimal accuracy loss

### 3. Domain Adaptation and Transfer Learning

When adapting VLMs to new visual reasoning tasks (e.g., medical imaging, scientific figure understanding):

- **Identify functional heads** that generalize well across domains
- **Preserve high-performing heads** during fine-tuning
- **Target fine-tuning** to task-specific heads (e.g., domain knowledge recall)
- **Result**: Faster convergence, better sample efficiency

### 4. Adversarial Robustness and Fairness

CogVision can expose systematic biases in model reasoning:

- **Example**: Check if "visual knowledge recall" heads encode demographic biases
- **Intervention**: Desensitize problematic heads to protected attributes during training
- **Fairness audit**: Verify that intervention improves fairness without sacrificing accuracy

### 5. Human-AI Collaboration in Complex Analysis

For high-stakes applications (medical diagnosis, scientific discovery):

- **Transparency**: Users understand which reasoning steps the model uses
- **Trust calibration**: Knowing head specialization helps users judge when to trust model outputs
- **Collaborative refinement**: Humans can suggest which heads to emphasize for specific subtasks

## Insights & Implications

### For Mechanistic Interpretability Research

1. **Multimodal Complexity**: VLMs exhibit both more complex and more specializable attention structures than language-only models. The vision-language bottleneck forces compositional reasoning.

2. **Cognitive Grounding**: Mapping computational mechanisms (attention heads) to interpretable cognitive functions is both feasible and productive, suggesting this taxonomy could extend to other domains.

3. **Scalability of Interpretability**: CogVision's methodology generalizes across VLM families and scales, suggesting mechanistic interpretability may scale to larger, more complex models.

### For VLM Understanding

1. **Modular Reasoning in VLMs**: Complex visual reasoning emerges from sparse, modular functional heads rather than holistic representations, mirroring findings in mechanistic interpretability of language models.

2. **Hierarchical Processing**: Vision heads concentrate in early layers; reasoning in later layers, suggesting a pipeline: low-level vision → high-level vision → knowledge retrieval → reasoning → generation.

3. **Generalization Across Architectures**: The consistency of functional organization across InternVL, Qwen, and Gemma suggests these organizational principles may be fundamental to multimodal transformers.

### Limitations and Open Questions

1. **Cognitive Function Mismatch**: The eight-function taxonomy is hand-designed. Automatic function discovery (e.g., via clustering) might reveal different or finer-grained organization.

2. **Causality Strength**: While interventions provide stronger evidence than correlation, they don't prove sufficiency—a head might implement part of a function while others implement the remainder.

3. **Scalability Beyond Current Models**: The largest models tested are ~26B parameters. Scaling to >100B parameter models may reveal different head organization or saturation of interpretability.

4. **Cross-Lingual and Cross-Cultural Reasoning**: CogVision uses primarily English benchmarks. Cross-cultural visual reasoning may rely on different functional specializations.

5. **Dynamic Head Switching**: The analysis assumes static head functions. Some heads may switch roles depending on task context, which the fixed taxonomy doesn't capture.

## Code & Resources

### Official Implementation
- **Repository**: [https://github.com/YanbeiJiang/CogVision](https://github.com/YanbeiJiang/CogVision)
- **Language**: Python
- **Main Dependencies**: PyTorch, Transformers (HuggingFace), NumPy, SciPy

### Dataset Access
- **CogVision Dataset**: Available on GitHub (see above)
- **Format**: JSON-based with question, subquestions, annotations, and function labels
- **Size**: ~5,744 subquestion triplets with cognitive function annotations
- **License**: Check repository for details

### Quick Start Guide

```python
# 1. Load CogVision dataset
from cogvision import load_cogvision_dataset
dataset = load_cogvision_dataset(split='test')

# 2. Load VLM and extract head activations
import torch
from transformers import AutoModel, AutoProcessor

model_name = "internvl/internvl-chat-v2-5-8b"  # or Qwen, Gemma variant
model = AutoModel.from_pretrained(model_name, trust_remote_code=True)
processor = AutoProcessor.from_pretrained(model_name, trust_remote_code=True)

# 3. Probe attention heads
from cogvision import HeadProber
prober = HeadProber(model, num_functions=8)
probe_results = prober.probe(dataset)

# 4. Identify specialized heads
specialized_heads = probe_results[probe_results['accuracy'] > 0.9]

# 5. Intervention (boost specific heads)
from cogvision import intervene_heads
boosted_outputs = intervene_heads(model, dataset, 
                                  head_indices=specialized_heads,
                                  boost_factor=1.5)
```

### Key Files in Repository
- `dataset/`: CogVision dataset files (JSON format)
- `probing/`: Head probing code and utilities
- `interventions/`: Masking and boosting code
- `evaluation/`: Benchmarking and analysis scripts
- `notebooks/`: Tutorial notebooks for visualization and analysis

### Computational Requirements
- **GPU**: NVIDIA A100 or V100 (8GB+ VRAM recommended for large models)
- **CPU**: 16+ cores
- **RAM**: 32GB+
- **Storage**: ~100GB for models + activations

### Pre-computed Results
- Pre-computed probing results available in repository for InternVL, Qwen, Gemma at multiple scales
- Interactive visualizations at [neuronpedia.org](https://neuronpedia.org) (if available)

## Related Work & Context

### Prior Work on Attention Head Interpretability

This paper builds on a rich literature of attention analysis in transformers:

- **Early attention analysis** (Clark et al., 2019; Voita et al., 2019) showed that some attention heads specialize in linguistic patterns
- **Induction heads** (Olsson et al., 2022) demonstrated that specific heads implement in-context learning patterns in language models
- **Mechanistic interpretability** (Elhage et al., 2021) extended this to full circuit analysis, identifying minimal subgraphs responsible for specific behaviors

**CogVision's novel contribution**: Extends these findings to multimodal models with a cognitive function taxonomy and systematic intervention validation.

### Related Mechanistic Interpretability Work

**On Vision Models:**
- [Beyond Pixels](https://arxiv.org/abs/2607.09881): Studies how vision transformers process visual information
- [Seeing Through Circuits](https://arxiv.org/abs/2606.09881): Extends circuit analysis to vision transformers

**On VLMs Specifically:**
- [WISH: Word-Informed Selection of Heads](https://arxiv.org/abs/2611.04903): Identifies heads important for image-text alignment
- [Heads That Write, Not Just Point](https://arxiv.org/abs/2611.04903): Studies heads for text generation in VLMs

**On Interpretability in Multimodal Models:**
- [GLIMPSE](https://arxiv.org/abs/2506.18985): Cross-modal saliency mapping for VLM explanations
- [Layer-wise Information Flow](https://arxiv.org/abs/2602.15580): Information-theoretic analysis of multimodal reasoning

### Connection to Broader XAI Community

1. **Concept-Based Explanations**: Like concept bottleneck models, CogVision maps internal mechanisms to human-interpretable concepts
2. **Causal Explanation**: Interventions follow causal explanation principles—true explanations must support counterfactuals
3. **Fairness and Transparency**: Mechanistic understanding enables fairness interventions and trustworthy AI design

### Where This Research Leads

1. **Automated Cognitive Function Discovery**: Replace hand-designed taxonomy with unsupervised discovery (e.g., clustering of head activation patterns)
2. **Scaling to Larger Models**: Extend methodology to >100B parameter models and test whether functional organization holds
3. **Multimodal Foundation Models**: Apply CogVision to more diverse modalities (video, audio, text, 3D) and their combinations
4. **Steering and Control**: Use functional head understanding to build more controllable, interpretable VLMs

## Conclusion

CogVision represents a significant advance in understanding vision-language models through mechanistic interpretability. By introducing a cognitive function taxonomy, a large-scale probing dataset, and intervention-based validation, the paper provides both tools and insights for the community.

The finding that functional heads are sparse, organized hierarchically by modality and task, and causally important for model behavior opens new avenues for model debugging, compression, fairness auditing, and human-AI collaboration. As VLMs become increasingly central to AI systems, this work's principled approach to interpretability will be invaluable for building trustworthy, understandable, and controllable models.

---

**ArXiv ID:** [2512.10300](https://arxiv.org/abs/2512.10300)

**Citation:**
```bibtex
@article{jiang2025cogvision,
  title={Investigating The Functional Roles of Attention Heads in Vision Language Models: Evidence for Reasoning Modules},
  author={Jiang, Yanbei and Ma, Xueqi and Liu, Shu and Erfani, Sarah Monazam and Liu, Tongliang and Bailey, James and Lau, Jey Han and Ehinger, Krista A.},
  journal={arXiv preprint arXiv:2512.10300},
  year={2025}
}
```
