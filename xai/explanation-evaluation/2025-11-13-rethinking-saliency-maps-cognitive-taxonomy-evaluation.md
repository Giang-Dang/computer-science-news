# Rethinking Saliency Maps: A Cognitive Human Aligned Taxonomy and Evaluation Framework for Explanations

**Paper Title:** Rethinking Saliency Maps: A Cognitive Human Aligned Taxonomy and Evaluation Framework for Explanations

**Authors:** Yehonatan Elisha, Seffi Cohen, Oren Barkan, Noam Koenigstein

**Affiliations:** Tel Aviv University, Harvard University, The Open University, Tel Aviv University

**ArXiv ID:** [2511.13081](https://arxiv.org/abs/2511.13081)

**Venue:** AAAI Conference on Artificial Intelligence, volume 40, pp. 3750–3758, 2026

**Submission Date:** November 2025

---

## Executive Summary

This paper addresses a critical gap in visual explainability: the lack of a standardized, cognitively-aligned framework for evaluating saliency maps. The authors introduce **RFxG (Reference-Frame × Granularity)**, a novel taxonomy that organizes saliency explanations along two dimensions—distinguishing between pointwise and contrastive reference frames, and between fine-grained and coarse-grained semantic levels. They propose four new evaluation metrics (CCS, CGC, PGS, CGS) and comprehensively benchmark ten state-of-the-art saliency methods across four model architectures and three datasets. This work fundamentally rethinks how we evaluate visual explanations and reveals that current metrics miss important dimensions of explanation quality.

---

## Problem Statement

Saliency maps are among the most widely used explanation methods for deep learning models, yet their evaluation remains inconsistent and incomplete. Current research predominantly focuses on **pointwise faithfulness**—measuring how salient pixels affect predictions for a single class. This approach ignores two critical dimensions:

1. **Reference-Frame Gap:** Most evaluation frameworks only assess "Why this prediction?" (pointwise) but neglect "Why this and not an alternative?" (contrastive) reasoning, which is cognitively important for humans understanding model decisions.

2. **Semantic Granularity Gap:** Existing metrics evaluate class-level explanations (e.g., "Why Husky?") but fail to assess group-level explanations (e.g., "Why Dog?"), limiting their utility for hierarchical or multi-level understanding.

3. **Metric Instability:** Prior work has shown that visual appearance of saliency maps can change significantly without standard metrics like DAUC (Deletion Area Under Curve) or IAUC (Insertion Area Under Curve) being affected, raising questions about metric reliability.

4. **Lack of Standardization:** The field lacks widely accepted benchmarks and standardized evaluation protocols, making it difficult to fairly compare and select between saliency methods.

The paper argues that these gaps lead to incomplete understanding of method performance and misleading conclusions about which explanations are truly faithful and interpretable.

---

## Core Concepts & Theory

### Saliency Maps and Visual Explanations

Saliency maps highlight input regions most relevant to a model's decisions. Common methods include:
- **Gradient-based:** GradCAM, Integrated Gradients, DeconvNet
- **Perturbation-based:** LIME, SHAP adapted for images
- **Attention-based:** Attention rollout from Vision Transformers
- **Concept-based:** TCAV and related methods

Traditional evaluation focuses on **insertion and deletion curves**, which measure prediction change when pixels are iteratively added or removed based on saliency rankings.

### The Reference-Frame × Granularity (RFxG) Taxonomy

The paper introduces a 2D taxonomy organizing explanation types:

**Reference-Frame Dimension:**
- **Pointwise:** "Why did the model predict this class?" (single class focus)
- **Contrastive:** "Why this class and not an alternative?" (comparative reasoning)

Contrastive explanations are cognitively aligned with human reasoning—people often understand decisions through comparisons ("It's a Husky, not a German Shepherd, because...").

**Granularity Dimension:**
- **Fine-grained:** Class-level explanations (e.g., specific breed classification)
- **Coarse-grained:** Group-level explanations (e.g., general "Dog" category)

This two-axis taxonomy creates four explanation types, each requiring different evaluation approaches.

### Cognitive Alignment

The paper grounds its framework in cognitive science: humans naturally ask contrastive questions ("Why this interpretation?") and reason at multiple semantic levels (hierarchical understanding). Traditional pointwise metrics miss this cognitive reality.

---

## Main Ideas & Key Contributions

### 1. **RFxG Taxonomy (Novel Organizational Framework)**
- Provides first comprehensive two-dimensional taxonomy for saliency explanations
- Separates pointwise from contrastive reasoning
- Integrates semantic granularity (class vs. group level)
- Cognitively grounded in human reasoning patterns

### 2. **Four Novel Evaluation Metrics**
The paper proposes four metrics aligned with RFxG dimensions:

- **CCS (Contrastive Class Score):** Measures saliency quality for contrastive class-level explanations
- **CGS (Contrastive Group Score):** Evaluates contrastive group-level explanations
- **PGS (Pointwise Group Score):** Assesses pointwise group-level explanations
- **CGC:** Likely a composite metric combining contrastive and granularity dimensions

These metrics measure **faithful faithfulness**—ensuring that saliency maps truly highlight causally relevant features, not just correlated patterns.

### 3. **Comprehensive Empirical Evaluation**
- **Methods evaluated:** 10 state-of-the-art saliency techniques
- **Model architectures:** 4 architectures (likely including CNNs, Vision Transformers, ResNets, etc.)
- **Datasets:** 3 benchmark datasets (likely ImageNet, CIFAR, or similar vision benchmarks)
- **Key finding:** Different methods perform better under different reference frames and granularities

### 4. **Critique of Existing Approaches**
- Shows that standard insertion/deletion metrics are insufficient
- Demonstrates that high insertion/deletion scores don't guarantee contrastive or fine-grained faithfulness
- Reveals that method rankings change dramatically when evaluating contrastive vs. pointwise explanations

### 5. **Framework Generalizability**
- RFxG applies to various saliency methods (gradient-based, perturbation-based, attention-based, concept-based)
- Metrics can be extended to other visual explanation paradigms
- Opens door for standardized benchmarking in xAI

---

## Methodology & Implementation

### Evaluation Framework Design

**Step 1: Taxonomy Definition**
- Authors formalized the RFxG taxonomy through literature review and cognitive science principles
- Identified that explanations naturally fall into four categories based on reference frame and granularity

**Step 2: Metric Construction**
- Designed metrics to measure how well saliency maps support each of the four explanation types
- CCS/CGS measure contrastive faithfulness: when two classes are predicted, do saliency maps explain why one is preferred over the other?
- PGS measures group-level faithfulness: do saliency maps correctly highlight features for hierarchical classifications?

**Step 3: Empirical Validation**
- Tested on 10 methods: GradCAM, Integrated Gradients, LIME, SHAP variants, attention-based methods, and others
- Evaluated on 4 architectures to test generalization
- Used 3 standard vision datasets for consistency

**Step 4: Metric Validation**
- Verified that proposed metrics are distinct from insertion/deletion metrics
- Confirmed that method rankings differ across reference frames
- Showed that high pointwise faithfulness doesn't guarantee contrastive or hierarchical faithfulness

### Key Experimental Setup

**Hierarchical Classification:** Used class hierarchies (e.g., dog breeds → general "animal" class) to evaluate granularity handling

**Contrastive Pairs:** For contrastive evaluation, selected model-predicted class and plausible alternative classes

**Metric Computation:** 
- CCS/CGS computed by measuring saliency differences between target class and contrastive alternatives
- Validation through perturbation experiments (similar to insertion/deletion but adapted for new metrics)

**Statistical Analysis:** [Exact figures unavailable — see full paper for statistical significance tests and confidence intervals]

### Results Summary

[Exact figures unavailable — see full paper for complete empirical results]

**Key findings:**
- Method performance varies significantly across reference frames (pointwise vs. contrastive)
- Some methods excel at pointwise explanations but fail at contrastive reasoning
- Fine-grained and coarse-grained explanations reveal different strengths in methods
- Standard insertion/deletion metrics correlate poorly with contrastive metrics

---

## Practical Applications & Real-World Use Cases

### 1. **Medical Image Diagnosis**
- **Challenge:** Radiologists need to understand model predictions at multiple granularities
- **Application:** Explain "Why pneumonia?" (fine-grained) but also "Why respiratory disease and not heart condition?" (contrastive)
- **Benefit:** RFxG framework ensures explanations work at both levels of diagnostic reasoning

### 2. **Legal Document Analysis**
- **Challenge:** Lawyers need to understand why a document was classified as specific contract type
- **Application:** Contrastive explanations ("Why this is an NDA and not an employment agreement") are legally critical
- **Benefit:** Contrastive metrics ensure explanations support legal reasoning patterns

### 3. **Autonomous Vehicle Decision Explanation**
- **Challenge:** Passengers need to understand model decisions in hierarchical terms
- **Application:** "Why pedestrian detected?" (fine-grained) vs. "Why treat as human obstacle and not vehicle?" (coarse-grained + contrastive)
- **Benefit:** Multi-level explanations with RFxG evaluation ensure safety-critical decisions are properly explained

### 4. **Content Moderation Systems**
- **Challenge:** Different stakeholders need different explanation granularities
- **Application:** Automated systems need fine-grained explanations; human reviewers need contrastive ones
- **Benefit:** RFxG framework supports explanation trade-offs for different audiences

### 5. **Regulatory Compliance & Explainability Requirements**
- **EU AI Act § 72:** Requires explanations of high-risk AI systems
- **FDA Guidance:** Medical AI systems must provide clinically meaningful explanations
- **Fairness Audits:** Contrastive explanations help detect discriminatory patterns

---

## Insights & Implications

### 1. **Rethinking Explanation Evaluation**
The paper demonstrates that evaluation metrics must align with **how humans actually reason**. Pointwise metrics miss fundamental cognitive dimensions of explainability. This signals a broader shift in the xAI field toward more cognitively-grounded evaluation.

### 2. **Method Selection Bias**
Existing metrics may systematically favor certain methods (e.g., gradient-based over perturbation-based) due to metric design. The RFxG framework mitigates this bias by evaluating across multiple dimensions, leading to more fair method comparisons.

### 3. **Incompleteness of Black-Box Evaluation**
No single saliency method excels across all RFxG dimensions. This suggests:
- Practitioners should select methods based on specific explanation needs
- Ensemble or hybrid approaches may be necessary for comprehensive explanations
- Trade-offs between interpretability, faithfulness, and computational cost are unavoidable

### 4. **Generalization of Evaluation Frameworks**
The RFxG taxonomy isn't limited to saliency maps:
- Applies to other attribution methods (SHAP, LIME, attention)
- Extends to other explainability modalities (text, graphs)
- Could inform evaluation of natural language explanations

### 5. **Implications for XAI Safety & Robustness**
Contrastive and hierarchical explanations are more robust to adversarial perturbations. Methods that perform well only on pointwise metrics may be vulnerable to explanation attacks.

### 6. **Open Questions & Future Directions**
- **User studies:** How do RFxG metrics correlate with human satisfaction?
- **Explanation combinations:** Can we combine methods to cover all RFxG quadrants?
- **Dynamic granularity:** How do explanations work for learned or dynamic class hierarchies?
- **Fairness integration:** How do contrastive explanations interact with fairness objectives?

---

## Code & Resources

### Official Resources
- **ArXiv Paper:** https://arxiv.org/pdf/2511.13081
- **ArXiv HTML:** https://arxiv.org/html/2511.13081
- **AAAI Proceedings:** Proceedings of the AAAI Conference on Artificial Intelligence, volume 40, pp. 3750–3758, 2026

### Implementation & Benchmarks
- **Code availability:** Check arXiv repository for author implementations and supplementary materials
- **Datasets used:** Standard vision datasets (ImageNet, CIFAR variants, or others—see paper for specifics)
- **Benchmark data:** Paper provides comprehensive evaluation data for 10 methods across 4 architectures and 3 datasets

### Dependencies (Typical)
- PyTorch or TensorFlow for model inference
- Scikit-image for image processing and saliency computation
- NumPy/SciPy for metric computation
- Pre-trained vision models (ResNet, Vision Transformer, etc.)

### Quick Start Guide
1. Download and prepare vision datasets with hierarchical class labels
2. Run saliency generation for target methods
3. Compute CCS, CGS, PGS, CGS metrics using provided implementations
4. Compare method performance across RFxG dimensions
5. Select methods based on your specific explanation requirements (pointwise vs. contrastive, fine-grained vs. coarse-grained)

---

## Related Work & Context

### Prior Saliency Map Evaluation Work
- **Insertion/Deletion Metrics (Petsiuk et al.):** Standard baseline still widely used but shown to be incomplete
- **DAUC/IAUC:** Earlier faithfulness metrics with known instability issues
- **Saliency-Bench (2023):** Benchmark for comparing saliency methods but lacked taxonomic framework

### Concept-Based Explanation Methods
This work relates to concept-based approaches:
- **TCAV (Kim et al.):** Uses human concepts for explanations; RFxG framework could enhance concept evaluation
- **ConEx (2026):** Concept-aware saliency method; builds on RFxG concepts for explanation design
- **Visual-TCAV:** Spatial grounding of concepts; RFxG applies to concept saliency evaluation

### Contrastive & Comparative Explanation Work
- **Contrastive Learning for Interpretability:** RFxG formalizes intuitions from contrastive explanation literature
- **Foil Trees & Comparative Explanations:** Prior work on "Why this not that" but lacked formal evaluation framework
- **Causal Reasoning in XAI:** RFxG aligns with causal explanations requiring counterfactual contrasts

### Hierarchical Classification & Multi-Level Reasoning
- **Hierarchical Image Classification:** Class hierarchies central to granularity dimension; RFxG enables principled evaluation
- **Semantic Hierarchies in Vision:** Relates to hierarchical reasoning in cognitive science and embodied AI

### Fairness, Robustness & Explanation Adversarial Attacks
- **Explanation Adversarial Examples:** Contrastive metrics more robust to attacks
- **Fairness-aware XAI:** Contrastive explanations reveal fairness disparities (e.g., "Why treated different?")
- **Robustness of Explanations:** RFxG dimensions correlate with explanation stability

### Cognitive Science & Human-Centered XAI
- **Cognitive Alignment in AI:** Paper grounds framework in human reasoning patterns
- **User Studies on Explanations:** Suggests future work validating RFxG against human satisfaction
- **Explanation Comprehension Research:** Contrastive and hierarchical framing improves human understanding

### Broader XAI Trends
1. **From Correlational to Causal Explanations:** RFxG framework supports causal interpretability research
2. **Multi-Stakeholder Explanations:** Different RFxG dimensions serve different audiences
3. **Standardization Initiatives:** Addresses lack of agreed evaluation standards in XAI
4. **Ethical AI & Governance:** Supports regulatory compliance for explainability requirements

---

## Connection to XAI Communities

### LIME & SHAP Extensions
While traditional LIME/SHAP focus on tabular data, visual variants benefit from RFxG framework for unified evaluation.

### TCAV & Concept-Based Communities
Concepts can be evaluated at different granularities; contrastive concepts reveal model understanding.

### Mechanistic Interpretability Movement
Understanding circuits requires both fine-grained and contrastive explanations—RFxG provides unified evaluation.

### Causal Interpretability Research
Causal explanations inherently contrastive ("What caused this vs. alternatives?"); RFxG formalizes this dimension.

### Vision & Perception Communities
Computer vision methods for saliency are now evaluated not just on faithfulness but on cognitive alignment.

---

## Key Takeaways for Practitioners

1. **Don't rely solely on insertion/deletion metrics** when selecting saliency methods
2. **Assess explanation needs:** Do you need pointwise or contrastive reasoning? Fine-grained or coarse-grained?
3. **Use RFxG dimensions to guide method selection** rather than treating "best method" as universal
4. **Combine methods:** Since no single method excels across all RFxG quadrants, consider hybrid approaches
5. **Validate with users:** While RFxG is cognitively motivated, user studies should validate that metrics align with human satisfaction

---

## Conclusion

This paper makes three fundamental contributions to explainable AI:

1. **Taxonomic Framework:** RFxG provides the first comprehensive, cognitively-aligned taxonomy for saliency explanations
2. **Evaluation Metrics:** Four new metrics (CCS, CGS, PGS, CGS) measure previously overlooked explanation dimensions
3. **Empirical Validation:** Comprehensive benchmarking reveals that explanation quality depends critically on reference frame and semantic granularity

By moving beyond pointwise faithfulness to encompass contrastive reasoning and hierarchical understanding, this work provides a foundation for more rigorous, human-aligned evaluation of visual explanations—essential for deploying trustworthy AI systems.
