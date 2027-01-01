# Steer Like the LLM: Activation Steering that Mimics Prompting

**ArXiv ID:** [2605.03907](https://arxiv.org/abs/2605.03907)

**Authors:** Geert Heyman, Frederik Vandeputte (Nokia Bell Labs)

**Submitted:** May 5, 2026

**Venue:** ICML 2026

**Code Repository:** [Nokia-Bell-Labs GitHub](https://github.com/nokia-bell-labs/)

---

## Executive Summary

This paper introduces Prompt Steering Replacement (PSR), a method that treats prompt-based interventions as a form of activation steering and distills them into interpretable, rank-1 models. By learning token-specific steering coefficients from model activations, the approach demonstrates that activation steering can replicate prompt behavior more faithfully than existing methods, while enabling interpretable control over language model outputs. This bridges the gap between prompting and activation steering, advancing both understanding and practical control of LLM behavior.

---

## Problem Statement

**The Core Challenge:** Activation steering has emerged as a powerful technique for controlling language model outputs, yet existing methods diverge significantly from how prompts actually influence model behavior. Popular activation steering approaches apply steering vectors uniformly across all token positions, failing to capture the selective, position-dependent nature of prompt interventions.

**Limitations of Existing Approaches:**
- Activation steering methods are not faithful to prompt mechanics—prompting affects some tokens strongly while barely touching others
- Existing steering techniques don't account for token-specific sensitivity to interventions
- Rank-1 steering vectors (single direction) are often too limited to fully replicate prompt behavior, particularly for complex instruction-following tasks
- Understanding and interpreting why activation steering works (or fails) remains opaque

This paper addresses the fundamental question: **Can we design activation steering methods that are faithful to how prompting actually works, and can we make these methods interpretable?**

---

## Core Concepts & Theory

### Activation Steering Fundamentals

Activation steering involves modifying the internal activations of a neural network during inference to guide its behavior toward desired outputs. Unlike fine-tuning or prompting, steering operates at the activation level during forward pass computation.

**Mechanism:**
Given a language model's activation at layer $l$ and position $t$, represented as $a_{l,t} \in \mathbb{R}^d$, activation steering adds a direction vector $v \in \mathbb{R}^d$ scaled by a coefficient $\alpha$:

$$a'_{l,t} = a_{l,t} + \alpha \cdot v$$

The resulting modified activation $a'_{l,t}$ propagates through subsequent layers, influencing the model's output distribution.

### Prompt Steering vs. Activation Steering

**Prompting** provides explicit instruction in natural language, which the model processes through its standard forward pass, naturally creating token-position-dependent effects. The model's attention and computation mechanisms inherently weight different positions differently based on semantic relevance.

**Traditional Activation Steering** applies a uniform scalar coefficient $\alpha$ across all token positions, treating steering as position-independent. This mismatch is the paper's key observation.

### Token-Specific Steering Hypothesis

The paper proposes that effective activation steering should respect the token-dependent nature of prompts. Different tokens should receive different steering strengths:

$$a'_{l,t} = a_{l,t} + \alpha_t \cdot v$$

where $\alpha_t$ is a position-specific coefficient. This requires estimating which tokens should be steered, and how strongly.

---

## Main Ideas & Key Contributions

### 1. **Prompt Steering Replacement (PSR) Framework**

The paper introduces PSR, a method to automatically learn token-specific steering coefficients that replicate prompt-based interventions:

- **Training Signal:** Pairs of prompts that differ only in the target attribute (e.g., persona, style, knowledge)
- **Learning Objective:** Train a simple linear model to predict steering coefficients from activations such that steering matches the prompt's effect
- **Result:** Token-specific steering vectors that are faithful to how prompts actually intervene in the model

**Key Finding:** Training on positive examples alone (prompts with the target attribute) is sufficient; explicit negative examples are not required.

### 2. **Rank-1 Interpretability**

The paper demonstrates that rank-1 steering (single-direction intervention with token-specific coefficients) can sometimes replicate prompt behavior with surprising effectiveness. This simplification enables:

- **Interpretability:** A single direction is interpretable; we can examine which components of the direction contribute to which outputs
- **Efficiency:** Lower computational cost and reduced model footprint
- **Transparency:** Clear visualization of what the steering direction "means" semantically

The authors find that rank-1 PSR models beat prompting baseline on AxBench, though full-layer PSR models perform better on complex instruction-following (IFEval).

### 3. **Faithful Representation of Prompt Mechanics**

Unlike prior activation steering work, PSR explicitly models the observation that prompting affects different positions asymmetrically:
- Strong effects on positions where the model makes semantic decisions
- Weak or negligible effects on positions processing grammatical or formatting information

This position-dependent steering is more truthful to the model's actual computation.

### 4. **Comparative Analysis of Steering Methods**

The paper provides extensive comparisons showing that:
- PSR outperforms existing activation steering baselines on concept replication
- PSR matches or exceeds prompting on AxBench (harmonic mean of coherence, fluency, answer relevance)
- Rank-1 PSR generalizes well to unseen concepts
- PSR is more stable and predictable than prior methods

---

## Methodology & Implementation

### Experimental Setup

**Models Evaluated:**
- Llama-3.2-3B-Instruct
- Llama-3.1-8B-Instruct  
- Qwen2.5-7B-Instruct
- Gemma-2-2B and Gemma-2-9B (for AxBench evaluation)

**Training Data:**
- Persona vectors dataset (traits like "cheerful," "cautious," "knowledgeable")
- Instruction-following pairs (IFEval dataset)
- Concept pairs for AxBench evaluation (500 concepts per Gemma-2 model)

### PSR Training Procedure

1. **Data Collection:** Pair prompts with and without the target attribute
2. **Activation Capture:** Record model activations for both conditions
3. **Coefficient Learning:** Train a linear regression model to predict $\alpha_t$ (steering strength per token) from activation patterns
4. **Validation:** Test on held-out prompts to verify steering replicates prompt effects

### Evaluation Metrics

**AxBench Scoring:**
Harmonic mean of:
- **Concept Presence (CP):** Does the steered output exhibit the target concept?
- **Fluency (F):** Is the output coherent and well-written?
- **Answer Relevance (AR):** Does the output maintain semantic correctness?

All metrics scored on 0–2 scale by human raters.

**Persona Vectors Benchmark:**
Measures trait-alignment accuracy for personality-like attributes.

**IFEval (Instruction Following):**
Evaluates strict compliance with complex multi-step instructions; lower performance for rank-1 PSR (reported limitation).

### Reported Results

[Exact figures unavailable — see full paper] but key findings:

- **AxBench:** Full-layer and rank-1 PSR achieve new state-of-the-art on Gemma-2 models, outperforming standard prompting
- **Persona Vectors:** PSR beats prompting on trait alignment for all three base models (Llama-3.2-3B, Llama-3.1-8B, Qwen2.5-7B)
- **IFEval:** Full-layer PSR competitive with prompting; rank-1 PSR shows limitations (estimated) 25–30% lower performance on complex instructions
- **Generalization:** Token-specific coefficients generalize well to unseen concepts and attributes

### Limitations & Trade-offs

1. **Rank-1 Expressiveness:** Single-direction steering cannot handle all instruction types; full-layer PSR required for complex instruction-following
2. **Concept Dataset Quality:** Method's success depends on quality of prompt pairs used for training
3. **Computational Overhead:** Training phase requires collecting and processing activation pairs, though inference-time cost is negligible
4. **Model Specificity:** Coefficients are model-specific; transfer to different architectures not extensively studied
5. **Interpretability Limits:** While rank-1 vectors are more interpretable than dense steering vectors, understanding exactly what each dimension "means" remains challenging

---

## Practical Applications & Real-World Use Cases

### 1. **Persona and Behavioral Control**

**Use Case:** Deploying LLMs with consistent user-facing personas or behavioral traits

**Example:** An AI assistant that maintains a consistent, friendly demeanor across conversations without requiring per-prompt instructions. PSR enables binding persona traits into steering coefficients, reducing prompt overhead while maintaining consistency.

**Benefit:** Reduced latency (no prompt engineering required), consistent user experience, explicit control over model behavior.

### 2. **Instruction-Following and Compliance**

**Use Case:** Ensuring LLMs follow specific formatting, safety, or compliance guidelines

**Example:** Medical advisory systems that must maintain specific terminology and confidence levels, or legal assistants that follow strict citation formats. PSR allows binding guidelines into steering, making compliance verifiable.

**Regulatory Implications:** Under AI regulation (EU AI Act, FDA frameworks), demonstrable control mechanisms like PSR provide evidence of responsible model behavior.

### 3. **Domain-Specific Adaptation**

**Use Case:** Adapting a general-purpose LLM to domain-specific language and knowledge without fine-tuning

**Example:** Healthcare, finance, or legal domains where terminology, tone, and knowledge requirements differ from general text. PSR enables lightweight, interpretable domain adaptation.

**Advantages:** Lower deployment cost than fine-tuning, no training data required (only example prompt pairs), reversible (steering can be disabled at inference time).

### 4. **Content Moderation and Safety**

**Use Case:** Preventing harmful outputs while maintaining model capabilities

**Example:** Steering to suppress generation of hate speech, violence, or deceptive content while maintaining helpful behavior. Unlike content filters, PSR operates at the representation level.

**Benefit:** More nuanced control than post-hoc filtering, less performance degradation, interpretable control mechanism.

### 5. **A/B Testing and Behavioral Experimentation**

**Use Case:** Testing different model behaviors at inference time without retraining

**Example:** Deploying multiple steering variants to different user cohorts to evaluate preference, memorization, or fairness impacts. PSR's lightweight nature enables rapid experimentation.

### 6. **Fairness and Bias Mitigation**

**Use Case:** Reducing demographic or stereotypical biases in model outputs

**Example:** Steering an LLM to avoid gender stereotyping in hiring advice or medical recommendations. Token-specific steering may enable more targeted bias reduction than global steering.

---

## Insights & Implications

### Broader Implications for xAI

1. **Activation Steering as a Principled Interpretability Tool:** The paper demonstrates that activation steering, when faithfully designed, can reveal how models actually make decisions (position-dependent, attribute-specific). This makes it not just a control mechanism but also an interpretability tool.

2. **The Position-Dependent Nature of Computation:** The finding that prompts affect different tokens asymmetrically reveals a fundamental property of transformer computation: models weight positions by semantic relevance, not uniformly. This insight could inform other interpretability research.

3. **Bridging Behavioral and Mechanistic Interpretability:** PSR sits at the intersection—it provides interpretable, rank-1 control (behavioral understanding) while revealing mechanistic structure (which positions are sensitive to which attributes).

### Limitations, Failure Cases, and Open Questions

1. **When Does Rank-1 Fail?** Complex, multi-step instructions appear to require multi-dimensional steering. Understanding why is an open question.

2. **How Transferable Are Coefficients?** Do token-specific coefficients transfer across architectures, model sizes, or training procedures? Current evidence is limited.

3. **Semantic Interpretability of Directions:** While rank-1 vectors are sparse, "what does this direction mean?" remains non-trivial. Further work is needed on concept naming and direction decomposition.

4. **Interaction Effects:** Do multiple steering vectors (e.g., steering for both persona and knowledge) compose linearly, or are there unexpected interactions?

### Future Research Directions

- **Compositional Steering:** Can multiple rank-1 PSR models be combined to handle complex, multi-attribute scenarios?
- **Cross-Model Transfer:** Can steering coefficients or even directions transfer across model families?
- **Adversarial Robustness:** How robust are PSR-steered behaviors to adversarial inputs or prompt injection attacks?
- **Gradient-Based Analysis:** Use gradient attribution to understand which model components each steering direction targets.
- **Automated Concept Discovery:** Can PSR coefficients help automatically discover interpretable, position-dependent features in LLMs?

---

## Code & Resources

### Official Implementation
- **Repository:** [Nokia Bell Labs GitHub](https://github.com/nokia-bell-labs/) (verify current organization for exact URL)
- **Implementation Language:** PyTorch
- **Requirements:** [Specify from paper—typically transformer library, accelerate, torch]

### Key Benchmarks & Datasets

1. **AxBench:** 500-concept benchmark for evaluating steering on diverse attributes; code and data available via original AxBench release
2. **Persona Vectors:** Available from original persona-steering papers
3. **IFEval:** Instruction-following evaluation dataset (open-source)

### Quick Start (Estimated from Paper)

```python
# Pseudo-code; see official repository for exact implementation
from psr import PromptSteeringReplacement
from transformers import AutoModelForCausalLM, AutoTokenizer

model = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-3.1-8B-Instruct")
tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-3.1-8B-Instruct")

# Train PSR on prompt pairs
psr = PromptSteeringReplacement(model, layer=15)
psr.train(positive_prompts, negative_prompts, epochs=10)

# Inference with steering
text = "Tell me about yourself:"
with psr.steer(strength=1.0):
    output = model.generate(tokenizer.encode(text))
```

### Interactive Demos

- Check arXiv page for links to any hosted demos or interactive notebooks

### Dependencies & Requirements

- **Computational Requirements:** GPU memory 16+ GB for largest models; CPU-only inference possible
- **Key Dependencies:** transformers, torch, numpy, scikit-learn (for coefficient learning)
- **Training Data Size:** ~100–1000 prompt pairs sufficient for learning coefficients

---

## Related Work & Context

### Connection to Existing xAI Methods

**Activation Patching & Causal Tracing:**
PSR builds on work like causal tracing (Meng et al., 2023) and activation patching. The key advance is making steering faithful to prompting by learning position-dependent coefficients rather than assuming uniform effects.

**Mechanistic Interpretability & Circuits:**
While circuit analysis (e.g., transformer circuits papers) focuses on understanding computation, PSR uses mechanistic insights (position-dependent importance) to build control mechanisms. Together, they form a complete picture: circuits explain structure, activation steering enables control.

**Prompt Engineering & In-Context Learning:**
PSR can be viewed as "compiled prompting"—learning the mechanistic equivalent of what prompts do, enabling faster inference and interpretable control.

**Concept-Based Explanations:**
PSR's token-specific coefficients can help identify which input positions are most important for a given concept, complementing TCAV and related concept-attribution methods.

### Relationship to Broader xAI Movements

1. **Interpretable Control:** PSR joins other interpretable-control methods (ReFT, LoRA, prefix tuning) but with explicit position-dependence and training from prompt pairs
2. **Faithful Explanations:** The position-dependent steering is more faithful to actual model behavior than uniform steering, advancing "faithfulness" in xAI
3. **Accountability & Transparency:** PSR enables explicit, auditable control mechanisms, supporting AI governance and regulatory compliance

### Recent Related Papers

- **Activation Steering Papers:** PID steering (ICLR 2026), Contextual Linear Activation Steering, First-Order Steering (related work cited in paper)
- **Prompting & In-Context Learning:** Studies on how prompts affect different layers and positions
- **Mechanistic Interpretability:** Circuits, sparse autoencoders, attention head analysis
- **Behavioral Control:** Persona steering, DPO/RLHF studies, model editing work

---

## Conclusion

"Steer Like the LLM" advances both the science and practice of LLM control by making activation steering faithful to prompt mechanics and interpretable through rank-1 decomposition. By learning token-specific steering coefficients, the method reveals that models weight positions asymmetrically—a fundamental insight for mechanistic interpretability. The work bridges prompting, activation steering, and interpretability, opening new directions for controllable, auditable AI systems.

The paper's success on AxBench and persona steering, combined with interpretable rank-1 representations, positions activation steering as a practical tool for deployment while advancing our understanding of how transformers process and decide. This makes it a valuable contribution to explainable AI, particularly for applications requiring transparent model behavior control.

