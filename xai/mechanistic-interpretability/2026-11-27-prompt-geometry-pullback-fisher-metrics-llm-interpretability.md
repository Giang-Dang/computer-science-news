# Prompt Geometry: Pullback Fisher Metrics for LLM Interpretability

**ArXiv ID:** [2611.37472](https://arxiv.org/abs/2611.37472)  
**Submitted:** November 27, 2026  
**Authors:** Harry Cavanagh, Edward Hirst, Guto Leoni Santos, Tomás S. R. Silva  
**Category:** Mechanistic Interpretability, Information Geometry, Prompt Understanding  

## Executive Summary

This paper introduces **Prompt Geometry**, a novel framework for understanding how language models perceive semantic differences between prompts. By pulling back differential geometric metrics from a model's output space into its input embedding space, the authors develop model-aware distance metrics that reveal how frozen LLMs respond to prompt variations. The framework demonstrates dramatically superior prompt similarity correlations compared to naive geometric approaches, providing both theoretical insights and practical tools for prompt robustness testing and interpretability analysis.

## Problem Statement

Understanding how language models interpret and respond to prompt variations is crucial for both interpretability and robustness, yet existing approaches fall short:

- **Model-Agnostic Limitations**: Standard distance metrics (Euclidean, cosine similarity) ignore the model's internal processing. Two prompts might be close in embedding space but produce vastly different model behaviors.
- **Prompt Engineering Challenges**: As models grow more powerful and deployed in critical applications, understanding how subtle word changes affect model outputs is essential for reliability and safety.
- **Interpretability Gap**: Most mechanistic interpretability work focuses on hidden layers or attention heads, leaving prompt-level understanding underexplored—despite prompts being the primary interface between humans and LLMs.
- **Robustness Assessment**: Current methods lack a principled way to quantify how vulnerable a prompt is to adversarial edits or paraphrasing, particularly for understanding which types of changes are most disruptive to model behavior.

## Core Concepts & Theory

### Information Geometry Foundations

The paper grounds its approach in **differential geometry** and **information geometry**, treating a frozen language model as a smooth map from input embeddings to output probability distributions:

$$f: \mathcal{E} \to \mathcal{P}(\mathcal{V})$$

where $\mathcal{E}$ is the prompt embedding space and $\mathcal{P}(\mathcal{V})$ is the simplex of next-token probability distributions.

### Pullback Metrics: The Core Innovation

Rather than measuring distance in embedding space directly, the framework **pulls back** geometric metrics from the model's output distribution space back to the input space. This captures the model's perspective on how different prompts are:

1. **Euclidean Pullback**: Reflects differences in raw next-token logits
2. **Angular Pullback**: Captures relative direction changes in the probability distribution
3. **Fisher Pullback**: Most sophisticated; uses the Fisher-Rao metric from information geometry, measuring how differently the model would behave in expectation under small perturbations

### Three Distance Constructions

For each metric $d$, the authors define three distance functions:

- **Base-Point Distance**: Evaluates the metric at a fixed reference prompt
- **Averaging Distance**: Takes the average metric value at both endpoints
- **Path-Integrated Distance**: Integrates the metric along the geodesic path between prompts, capturing cumulative divergence

The path-integrated formulation is computed via numerical integration with $K=10$ path segments:

$$d_{\text{path}}(p_1, p_2) = \int_0^1 d_f(p_1 + t(p_2 - p_1)) \, dt$$

### Connection to Mechanistic Interpretability

This work bridges two xAI subdisciplines:
- **Information geometry** provides principled tools for understanding model uncertainty and sensitivity
- **Mechanistic interpretability** traditionally focuses on circuit analysis; this extends it to the input-side, understanding how prompt semantics flow through frozen models

## Main Ideas & Key Contributions

### 1. Model-Aware Distance Metrics

The key insight is that prompts should be compared through the lens of the model's behavior, not generic embedding spaces. This transforms prompt similarity from a model-agnostic property into a model-specific one—capturing how the actual LLM perceives semantic change.

### 2. Fisher Distance Superiority

Across all tested scenarios, the **path-integrated Fisher distance** consistently outperforms simpler alternatives:
- Mean within-family Spearman correlation on **Qwen3-0.6B**: 0.84 (vs. 0.21 for Euclidean)
- Mean within-family Spearman correlation on **GPT-2-small**: 0.91 (vs. 0.15 for Euclidean)
- Improvement holds even when controlling for path precision (K=10 integration segments)

### 3. Robustness Insights

The framework reveals that **function words** (articles, prepositions) are the most disruptive single-token edits to model behavior, while content words produce more stable outputs. This insight could inform both adversarial robustness research and prompt engineering best practices.

### 4. Generalization Properties

Results hold across:
- **Different model scales**: Both instruction-tuned (Qwen3) and base models (GPT-2)
- **Diverse prompt types**: Including adversarial and known-fragile prompts, where Fisher distance shows the widest performance gaps
- **Multiple correlation measures**: Spearman correlation confirms stability across ranking-based assessments

## Methodology & Implementation

### Experimental Setup

**Models Tested:**
- Qwen3-0.6B (instruction-tuned, modern architecture)
- GPT-2-small (base model, classic transformer, used as interpretability baseline)

**Dataset:**
- 200 "seed" customer messages from a bank-chatbot domain
- 50 single-token paraphrases per seed (total 10,200 prompts per model)
- Design ensures prompts are semantically similar while testing robustness to surface-level variation

**Evaluation Procedure:**
1. Compute next-token logits for all 10,200 prompts
2. Convert logits to next-token probability distributions
3. Calculate pairwise distances using three metric types (Euclidean, angular, Fisher)
4. Apply three distance constructions (base-point, averaging, path-integrated)
5. Correlate distances with symmetric KL divergence between next-token distributions

### Evaluation Metrics

- **Spearman Correlation**: Within-family correlation between geometric distance and behavioral divergence (KL divergence)
- **Precision Analysis**: Testing K∈{5, 10, 15, 20} path integration segments
- **Adversarial Stability**: Separate evaluation on known-fragile prompt families

### Key Results

**Primary Finding - Fisher Distance Dominance:**
| Model         | Metric        | Euclidean | Angular | Fisher |
|---------------|---------------|-----------|---------|--------|
| Qwen3-0.6B    | Path Integrated | 0.21     | 0.76    | **0.84** |
| GPT-2-small   | Path Integrated | 0.15     | 0.88    | **0.91** |

**Robustness Results:**
- Path-integrated Fisher distance beats Euclidean on **every** message family
- **Largest gaps**: Adversarial and known-fragile prompts (up to 0.65 correlation difference)
- **Smallest gaps**: Straightforward, non-adversarial prompts
- Path precision trade-off: K=10 is near-convergent; moving to K=20 yields diminishing returns (~0.03 improvement)

**Practical Implications:**
- Function-word substitutions are single most disruptive edits
- Content preservation (keeping key nouns/verbs) maintains behavioral stability better than synonym substitution
- Results suggest a universal robustness principle across model families

**Limitations (Explicit by Authors):**
- [Exact figures unavailable — see full paper] on larger models' behavior
- Limited to bank-chatbot domain; generalization to other domains remains open
- Frozen models only; behavior during finetuning unclear
- Only next-token prediction; long-context dependencies not captured

## Practical Applications & Real-World Use Cases

### 1. Prompt Robustness Testing

**Application Domain:** Autonomous systems, customer-facing chatbots, finance  
**Use Case:** Before deploying a critical prompt, test its robustness using Fisher geometry:
- Paraphrase the prompt 50 ways
- Compute distances to baseline
- Identify fragile phrasings where small edits cause large behavioral shifts
- Rewrite prompts to maximize geometric stability

**Example:** A financial chatbot's compliance prompt should not change predictions based on minor word order variations.

### 2. Adversarial Robustness Evaluation

**Application Domain:** Safety, AI alignment, red-teaming  
**Use Case:** Understand how vulnerable a system prompt is to adversarial edits:
- Use Fisher distance to identify edit types with maximum impact
- Focus red-teaming on high-divergence edit patterns
- Discover which paraphrases are most likely to trigger unintended behaviors

**Example:** Testing whether a model's safety instructions can be bypassed through prompt rephrasing.

### 3. Interpretable Prompt Engineering

**Application Domain:** Optimization, few-shot learning, in-context learning  
**Use Case:** Improve prompt design by understanding geometric properties:
- Two equivalent prompts might have different Fisher distances from adversarial variants
- Prefer geometrically "central" prompts that are robust to perturbation
- Use Fisher geometry as a guide for prompt search algorithms

**Example:** Few-shot example selection based on robustness: pick examples whose prompts are most stable to paraphrasing.

### 4. Model Comparison & Selection

**Application Domain:** Model benchmarking, deployment decisions  
**Use Case:** Choose models for critical applications based on prompt-understanding robustness:
- Different models may show different Fisher-distance profiles for the same prompt set
- Prefer models with flatter Fisher geometry for critical tasks
- Use as a proxy for real-world reliability under linguistic variation

**Example:** Comparing whether GPT-2 or Qwen3 is more stable for a customer-support application.

### 5. Regulatory Compliance & Explainability

**Application Domain:** Finance (SEC), healthcare (FDA), EU AI Act  
**Regulatory Challenge:** Demonstrate that model behavior is not brittle to prompt variations.  
**Solution:** Provide Fisher distance profiles as evidence of robustness:
- Document how decision-making changes under paraphrasing
- Identify which prompt components are most critical to decisions
- Support claims that model behavior is semantically meaningful, not superficial

**Feasibility & Challenges:**
- **Computational Cost**: Moderate—requires forward passes for perturbed prompts, tractable for moderate model sizes
- **Scalability Concerns**: Works well for Qwen3-0.6B; behavior on 7B+ models needs empirical validation
- **Domain Generalization**: Bank-chatbot dataset may not transfer to other domains (scientific, legal, creative writing)

## Insights & Implications

### For Mechanistic Interpretability

1. **Input-Space Geometry Matters**: This work shows that understanding how models represent and respond to variations in input space is as important as understanding hidden layers. It opens a new frontier: **prompt geometry** as a mechanistic tool.

2. **Fisher Information is Key**: Among information-geometric tools, the Fisher metric (which captures model uncertainty) is most predictive of behavioral divergence. This suggests that models' uncertainty estimates are well-calibrated for real semantic differences.

3. **Bridges Interpretability and Robustness**: By connecting geometric distance to behavioral divergence, the work provides a principled link between classical interpretability and modern robustness research.

### For Trustworthy AI & Deployment

1. **Practical Robustness Assessment**: Organizations can now assess prompt robustness *before* deployment, reducing the risk of unexpected behavior changes due to minor variations.

2. **Semantic Stability as a Property**: The paper suggests that model robustness to paraphrasing is not arbitrary—there's structure (Fisher geometry) that predicts which edits are dangerous.

3. **Limitations Explicitly Acknowledged**: The authors note results are from small models on a synthetic dataset, calling for future work on larger, more diverse datasets.

### Limitations & Open Questions

1. **Model Scale**: Results on Qwen3-0.6B and GPT-2-small; unclear how Fisher geometry behaves on 7B+ models or vision-language models.

2. **Domain Specificity**: Bank-chatbot dataset may not generalize to scientific, legal, or creative domains with different prompt semantics.

3. **Frozen Models Only**: No analysis of finetuned or instruction-tuned models in the full paper; unclear if robustness patterns hold under adaptation.

4. **Long-Context Effects**: Only evaluates next-token behavior; multi-turn conversations and long-context prompts not addressed.

5. **Efficiency at Scale**: Path integration requires multiple forward passes; real-time robustness testing for large models may be computationally intensive.

## Code & Resources

**Official Implementation:**
- Code planned to be released upon acceptance (status at publication time unclear)
- Expected on authors' institutional repositories or GitHub

**Dependencies & Requirements:**
- PyTorch or JAX for model inference
- Differentiable geometry libraries (potential: JAX's autodiff for Jacobian computation)
- Moderate GPU memory (small models ~1GB, larger models ~8GB+)

**Quick Start Guide (Expected):**
```
1. Load frozen model
2. Prepare prompt pairs
3. Compute embeddings and next-token distributions
4. Compute Fisher-pullback distances
5. Correlate with KL divergence to validate
```

**Interactive Visualization (If Available):**
- Authors may provide Jupyter notebooks demonstrating Fisher distance computation
- Visualization of message families and geometric stability

**Related Tools:**
- [PyTorch](https://pytorch.org/) for model loading
- [Transformers Library](https://huggingface.co/transformers/) for LLM access
- [JAX](https://jax.readthedocs.io/) for autodiff

## Related Work & Context

### Foundations in Information Geometry

This paper builds on classical differential geometry applied to statistics:
- **Fisher-Rao Metric**: The pullback uses information geometry's most important metric for measuring statistical distance
- **Riemannian Geometry**: The paper implicitly assumes that the model's input-output map is smooth, allowing for geometric analysis
- **Related 2021 Work**: "Pulling back information geometry" (arXiv:2106.05367) provided early foundations

### Recent Mechanistic Interpretability Work

**Prompt-Level Understanding:**
- **Finding Interpretable Prompt-Specific Circuits** (arXiv:2602.13483): Traces computational circuits triggered by specific prompts; complements this work by looking inside the model
- **Prompt-Specific Adversarial Attacks**: Orthogonal work on making prompts fail; this paper provides geometric tools to predict which edits will succeed

**Geometric Approaches to LLM Understanding:**
- **A Hyperbolicity Atlas of LLM Hidden States** (arXiv:2609.07053): Uses hyperbolic geometry for hidden layer analysis; parallel to this input-space approach
- **The Intrinsic Dimension of Prompts** (arXiv:2501.10573): Analyzes how many dimensions of variation matter in prompts; complements Fisher distance analysis

**Robustness & Stability:**
- **Bridging Mechanistic Interpretability and Prompt Engineering** (arXiv:2601.02896): Uses gradient ascent to find robust prompts; this paper provides the geometric framework to evaluate stability

### Connections to Broader xAI Subdisciplines

1. **Feature Attribution**: Fisher distance could inform which prompt components contribute most to divergence
2. **Concept-Based Explanations**: Geometric distance might define semantic "concepts" in prompt space
3. **Causal Interpretability**: Prompt edits are interventions; Fisher geometry quantifies causal effects on output

### Future Research Directions

1. **Scaling to Larger Models**: Does Fisher geometry hold for 7B, 70B, or 1T parameter models?
2. **Domain Transfer**: Can Fisher distances learned on bank-chatbots predict robustness on scientific prompts?
3. **Finetuning Dynamics**: How does Fisher geometry change during instruction tuning or domain adaptation?
4. **Multi-Modal Prompts**: Extend to vision-language models with image+text prompts
5. **Temporal Evolution**: Track Fisher geometry changes across model training or deployment updates

## Related Work Citations

| Topic | Key References |
|-------|-----------------|
| Information Geometry | Fisher-Rao metric, differential geometry foundations |
| Mechanistic Interpretability | Circuit tracing, attention analysis, neuron probing |
| Prompt Engineering | In-context learning, few-shot optimization |
| Adversarial Robustness | Adversarial prompts, prompt injection attacks |
| Interpretability Foundations | LIME, SHAP, integrated gradients (complementary approaches) |

## Summary

**Prompt Geometry** introduces a theoretically grounded, empirically validated framework for understanding how language models perceive prompt similarity. By leveraging information geometry—specifically pullback Fisher metrics—the work provides both theoretical insight and practical tools for prompt robustness, model comparison, and interpretability assessment.

The key breakthrough is demonstrating that model-aware distances (Fisher geometry) dramatically outperform model-agnostic ones (Euclidean), with correlations improving from 0.15–0.21 to 0.84–0.91. This suggests that prompt semantics are not abstract but deeply tied to the model's computational structure.

For practitioners, the work offers a systematic approach to prompt robustness testing before deployment. For researchers, it opens a new direction in mechanistic interpretability: understanding models through the lens of their geometric response to input variation.

**Significance for xAI:** This work contributes to building more trustworthy AI systems by providing tools to verify that model behavior is semantically meaningful and robust to natural variation—critical for deployment in high-stakes domains.
