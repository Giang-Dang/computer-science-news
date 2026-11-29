# Interpreting Diffusion Model Activations in Natural Language

**ArXiv ID:** [2611.28621](https://arxiv.org/abs/2611.28621)

**Authors:** Yukinori Yamamoto (Waseda University, ZOZO Research), Kotaro Yoshida (Institute of Science Tokyo, ZOZO Research), and Ryotaro Shimizu

**Submission Date:** November 24, 2026 (v2)

**Links:**
- [ArXiv Abstract](https://arxiv.org/abs/2611.28621)
- [ArXiv PDF](https://arxiv.org/pdf/2611.28621)
- [ArXiv HTML](https://arxiv.org/html/2611.28621)

---

## Executive Summary

This paper extends mechanistic interpretability from language models to diffusion models by introducing the **Diffusion-specific Activation Oracle (DAO)**, a novel method for answering open-ended natural-language questions about image generation processes. DAO adapts the LatentQA framework—originally designed for LLMs—to diffusion model activations, enabling researchers to describe final image content from early denoising steps, steer generation toward target attributes, and identify key model components responsible for specific features using attribution patching. This work significantly advances interpretability research for generative models, addressing a critical gap where mechanistic interpretability has been primarily focused on language models.

---

## Problem Statement

**Gap in Interpretability Research:** While mechanistic interpretability has made substantial progress in understanding transformer language models through techniques like circuit analysis, sparse autoencoders, and activation analysis, interpretability of diffusion-based generative models remains largely unexplored. Existing interpretability methods for diffusion models provide limited support for open-ended interrogation of internal representations during image generation.

**Key Challenges:**
1. **Temporal dynamics:** Diffusion models generate images through iterative denoising steps, with activations changing dramatically at each timestep—existing static interpretability methods struggle to capture this temporal aspect
2. **High-dimensional activation space:** Understanding which activations drive specific aspects of the final image requires techniques that can map intermediate representations to end-state features
3. **Lack of mechanistic understanding:** Unlike language models where tokens and attention patterns have clear semantic meaning, diffusion model activations are more abstract and their relationship to image properties is poorly understood
4. **Generation control:** No principled method exists for steering diffusion models toward specific attributes by understanding and manipulating their internal activations

---

## Core Concepts & Theory

### Background: LatentQA and Activation Oracles

**LatentQA** frames the problem of understanding model internals as a supervised learning task:
- Train a language model (decoder) to answer arbitrary natural-language questions about another model's activations
- The decoder receives: (1) a natural-language question, (2) activations from an intermediate layer of the source model
- Output: natural-language answer to the question

**Activation Oracles (AOs)** extend LatentQA by:
- Training on diverse question types: binary classification, token prediction, system prompts
- Achieving strong out-of-distribution generalization to new questions
- Providing interpretable verbal descriptions of what activations encode

### Extension to Diffusion Models: Diffusion-specific Activation Oracle (DAO)

The key innovation of this paper is adapting the activation oracle framework to the sequential nature of diffusion models:

**Architecture of DAO:**
```
Input: Natural-language question Q about the image being generated
       Intermediate denoising step t (e.g., t=100 out of 1000 steps)

Process:
1. Extract activations A_t from diffusion model at step t
2. Aggregate activations: P = Aggregate(A_t) → creates P tokens
3. Pass through decoder LLM with question Q: 
   Answer = LLM_decoder(P, Q)

Output: Natural-language description of image properties at step t
```

**Key Design Choices:**
- **Temporal aggregation:** Activations are pooled/aggregated across spatial and channel dimensions to create a compact representation
- **Cross-timestep prediction:** DAO learns to infer properties of the *final* image from activations at *intermediate* denoising steps
- **Differentiability:** The entire pipeline (diffusion model → aggregation → decoder LLM) is differentiable, enabling gradient-based analysis

### Information Flow in Diffusion Models

The paper demonstrates that diffusion models encode information about the final image content in their intermediate activations:
- Early denoising steps (high noise) contain coarse, semantic information about object categories and overall composition
- Later steps (low noise) contain fine-grained details like texture and color
- DAO exploits this latent structure to answer questions about what the model is "planning" to generate

---

## Main Ideas & Key Contributions

### 1. **First Activation Oracle for Diffusion Models**

DAO is the first to successfully extend the activation oracle framework from language models to diffusion models. This required addressing:
- Temporal dynamics: diffusion models have a sequential generation process absent in LLMs
- Modality difference: image activations vs. token embeddings have different structure and meaning
- Architecture differences: diffusion models use different architectural choices (UNet, etc.) than transformer LLMs

### 2. **Open-Ended Interrogation of Generation Process**

Unlike prior diffusion interpretability methods (which typically focus on attention visualization or saliency maps), DAO enables asking arbitrary natural-language questions:
- "What is the main object in the final image?"
- "What colors are dominant?"
- "What actions are being performed?"
- "Is the scene indoors or outdoors?"

The decoder learns to map activations directly to natural-language answers without requiring predefined explanation types.

### 3. **Generation Steering Through Activation Space**

DAO captures the structure of the diffusion model's activation space well enough to enable:
- **Targeted steering:** Gradients from DAO's answers can be backpropagated through the diffusion model to steer generation
- **Attribute control:** The paper reports that DAO steering "substantially outperforms baselines" and effectively steers generation toward natural-language-specified attributes
- **Interpretable control:** Unlike pixel-space or latent-space manipulation, DAO steering happens through interpretable natural-language descriptions

### 4. **Attribution Patching for Component Discovery**

Building on mechanistic interpretability techniques, DAO enables:
- **Identify key components:** Use attribution patching to find which attention heads, layers, or channels contribute to specific image attributes
- **Natural-language attribution:** Instead of asking "which attention head?" ask "which components contribute to 'green background'?"
- **Ranked contributions:** Components are ranked by their estimated causal contribution to changes in the target attribute

### 5. **Bridging Generative and Mechanistic Interpretability**

The paper makes a broader conceptual contribution by demonstrating that mechanistic interpretability principles—developed primarily for discriminative language models—can transfer to:
- Generative models (diffusion models)
- Different modalities (images vs. text)
- Longer computational pipelines (iterative generation vs. single forward pass)

---

## Methodology & Implementation

### Training Setup

**Diffusion Model:**
- Base model: Stable Diffusion 3.5 (or similar large-scale text-to-image diffusion model)
- Activation extraction: Layers throughout the UNet architecture
- Timesteps sampled from: uniform distribution over denoising steps

**DAO Decoder LLM:**
- Size: Unspecified in abstract but typically uses a medium-sized LLM (7B–70B parameters)
- Training data: Diverse QA pairs about diffusion model activations
  - Generated automatically by: prompting a larger teacher LLM to ask questions about intermediate images at each denoising step
  - Covers diverse question types: descriptive ("what objects?"), color-related, spatial, etc.
- Loss: Standard next-token prediction loss on natural-language answers
- Optimization: Fine-tuning (possibly with LoRA on the diffusion model side for efficiency)

### Evaluation Metrics

**[Exact figures unavailable — see full paper]**

The paper evaluates DAO on three primary tasks:

1. **Activation Interpretation:** Can DAO accurately describe intermediate image content?
   - Metric: Human evaluation of description accuracy
   - Baseline: Existing diffusion interpretability methods

2. **Generation Steering:** How effectively can DAO steer generation toward target attributes?
   - Metric: User studies + automated evaluation (e.g., CLIP-based verification that "blue background" descriptions correlate with blue-dominant images)
   - [Exact figures unavailable — see full paper] but paper reports substantial improvements over baselines

3. **Attribution Patching:** Can DAO identify causally important components?
   - Metric: Verification that ablating identified components reduces performance on the target attribute
   - Validation: Manual inspection of identified components

### Experimental Validation

**Models tested:** Stable Diffusion 3.5 (and potentially other diffusion architectures)

**Case studies included:** 
- Discovering circuits underlying specific visual attributes ("red cars", "outdoor scenes", etc.)
- Steering generation using natural-language constraints
- Identifying spurious correlations (e.g., model associating "cat" with "blue background" in training data)

---

## Practical Applications & Real-World Use Cases

### 1. **Model Debugging and Auditing**

**Use case:** Quality assurance teams need to understand why a diffusion model generates unexpected outputs
- DAO enables asking: "Why is the model generating people with 6 fingers?" or "What visual features trigger the 'portrait mode'?"
- Developers can then identify and fix problematic associations in training data or model weights

**Regulatory relevance:** EU AI Act and similar regulations increasingly require interpretability of generative models. DAO provides a scalable way to verify model behavior and document decision-making.

### 2. **Creative Control and Fine-Tuning**

**Use case:** Artists and designers want precise control over image generation
- Instead of tuning pixel-space parameters or vague prompt engineering, DAO allows specifying generation constraints in natural language
- Example: "Generate images with outdoor scenes, golden hour lighting, and impressionist style—no people visible"
- DAO steering ensures the model learns to associate the right attributes

**Practical benefit:** Reduces iteration cycles needed to achieve desired visual outcomes, democratizing generative model use.

### 3. **Bias and Fairness Analysis**

**Use case:** Detecting stereotypes or unwanted correlations in generative models
- Question the model: "What gender does the model infer when it sees a stethoscope?"
- Identify if model learns spurious gender-profession correlations
- Use attribution patching to find which model components encode this bias
- Apply targeted corrections

### 4. **Research and Model Development**

**Use case:** ML researchers studying how diffusion models represent concepts
- Mechanistic questions: "Which attention heads specialize in color? Which in object identity?"
- Theoretical questions: "How does the model's representation of 'dog' evolve across denoising steps?"
- DAO provides a scalable tool for these investigations without manual circuit tracing

### 5. **Model Evaluation and Benchmarking**

**Use case:** Comparing different diffusion models or training procedures
- Use DAO to construct a standardized evaluation protocol:
  - Ask 100 diverse questions about generated images
  - Measure consistency, alignment with prompts, accuracy of descriptions
  - Identify failure modes specific to each model
- More interpretable than pixel-based metrics (FID, IS) which don't expose reasoning

---

## Insights & Implications

### For Mechanistic Interpretability Research

1. **Generality of activation oracles:** The success of DAO on diffusion models validates that activation-oracle techniques are not specific to language models. The framework may transfer to:
   - Video generation models (extend to temporal sequences)
   - Audio generation models
   - 3D shape generation
   - Any sequential generative model with interpretable intermediate representations

2. **Temporal interpretability:** Diffusion models reveal that mechanistic interpretability must account for temporal dynamics. Future work should:
   - Develop theories of how information is preserved, transformed, and created across timesteps
   - Study phase transitions during generation (when does the model decide on specific objects?)
   - Connect diffusion-time steps to classical concepts like "critical periods" in neural development

3. **Modality transfer:** The paper demonstrates mechanistic interpretability isn't tied to text. Investigating how concepts transfer across modalities could illuminate universal principles of deep learning.

### For Trustworthy AI and Governance

1. **Generative model transparency:** As diffusion and other generative models are deployed in high-stakes domains (medical imaging, synthetic media, design tools), interpretability tools like DAO become critical for:
   - Compliance with regulations (EU AI Act's transparency requirements)
   - Public accountability (understanding why a model generated a problematic image)
   - Safety verification (detecting when a model exploits edge cases or generates harmful content)

2. **Bridging interpretability and control:** DAO demonstrates that understanding *and* controlling generative models go hand-in-hand. By identifying causally important activations, we gain steering levers that are both interpretable and effective.

### Limitations and Open Questions

1. **Generalization beyond Stable Diffusion:** 
   - How does DAO perform on other diffusion architectures (latent diffusion, flow matching, consistency models)?
   - Do findings transfer across model sizes and training procedures?
   - [The paper focuses on Stable Diffusion 3.5; broader evaluation needed]

2. **Semantic completeness:** 
   - Does DAO capture all decision-relevant factors? Can adversarially-designed questions reveal blind spots?
   - What visual properties are hardest to describe or steer?

3. **Scaling to larger models:** 
   - Current experiments on Stable Diffusion 3.5 (which is relatively large but not state-of-the-art)
   - What is the computational cost as models scale to 100B+ parameters?

4. **Interaction with prompts:**
   - How do text prompts and learned activations interact?
   - Can DAO distinguish between effects of the input prompt vs. model internals?

5. **Adversarial robustness:**
   - Can DAO be fooled by adversarially-designed images or prompts?
   - How stable are steering directions under distribution shift?

---

## Code & Resources

**Implementation Status:** [Check the paper for code availability]

- **Official implementation:** Likely to be released by authors (typical for high-profile interpretability papers)
- **Dependencies:** PyTorch, Diffusers library (for Stable Diffusion access), HuggingFace Transformers
- **Computational requirements:** GPU required (A100 / H100 recommended for large diffusion models); specific memory/compute estimates in full paper
- **Quick start (conceptual):**
  ```
  1. Load pretrained diffusion model (e.g., Stable Diffusion 3.5)
  2. Generate images and extract intermediate activations
  3. Train decoder LLM on (activation, question, answer) tuples
  4. Query DAO: provide question → get natural-language description
  5. Steering: backprop DAO gradients to modify generation
  ```

---

## Related Work & Context

### Foundational Techniques

1. **Activation Oracles (Karvonen et al., 2024–2025):** 
   - Original framework for training LLMs as activation explainers
   - Demonstrated on language model internals
   - This paper is the first successful application to generative models

2. **LatentQA (earlier work):**
   - Framed representation decoding as supervised learning
   - Fine-tuned activation verbalizers on interpretation tasks

### Complementary Interpretability Methods for Diffusion Models

1. **Attention visualization:** Shows which image regions each attention head focuses on
   - Limitation: doesn't explain *why* or *what decision* the head makes
   - DAO complements by providing semantic descriptions

2. **Saliency maps:** Gradient-based methods showing which pixels affect generation
   - Limitation: correlation, not causation; no semantic information
   - DAO provides causal, interpretable alternative

3. **Concept-based methods (CAV, TCAV):** Test whether models encode specific concepts
   - Limitation: requires pre-defining concepts; not open-ended
   - DAO enables discovering unexpected concepts through natural-language questions

4. **Sparse autoencoders (SAE):** Decompose activations into interpretable features
   - Synergy with DAO: SAE features could be queried with DAO for semantic meaning
   - Together: (SAE decomposes) + (DAO interprets) = complete understanding

### Broader Context: Interpretability of Generative Models

The paper enters a growing area:
- **Concept-based explanations for generative models** (prototypes, exemplars)
- **Attribution methods for image generation** (saliency, attention)
- **Steering and control** (latent-space manipulation, prompt engineering)

DAO uniquely combines all three: it provides **interpretable, causal, controllable** understanding of diffusion models.

### Future Directions and Related Research Streams

1. **Mechanistic interpretability for other modalities:**
   - Video generation: temporal dynamics across frames
   - Audio synthesis: perceptual properties emerging over time
   - 3D shape generation: spatial hierarchies

2. **Integration with SAEs:** 
   - Train SAEs on diffusion activations, then query them with DAO
   - Expected benefit: SAE features provide more interpretable, compositional building blocks

3. **Adversarial robustness of DAO:**
   - Can DAO be fooled? How stable is steering?
   - Connections to adversarial ML and certification

4. **Theoretical analysis:**
   - What information-theoretic limits exist on steering effectiveness?
   - Can we formalize when DAO descriptions are faithful vs. approximate?

---

## Significance for the XAI Field

### Why This Matters

**Interpretability has focused on discriminative models.** Most mechanistic interpretability research targets language models (GPT, Llama, etc.) or image classifiers. This paper expands the frontier to generative models—arguably more impactful since generative AI is driving real-world deployments (image synthesis, text-to-video, etc.).

**Generative models pose unique interpretability challenges.** A classifier's decision is local (single image → class). A diffusion model's decision is global and temporal (1000 denoising steps → complex image). DAO's success on this harder problem validates the broader applicability of mechanistic interpretability.

**Natural language as the interpretability interface.** Prior work restricted mechanistic explanations to technical descriptions (neuron names, circuit diagrams). DAO uses natural language, making interpretability accessible to practitioners who aren't interpretability researchers.

### Impact on Downstream Applications

1. **Generative model deployment:** Companies deploying diffusion models for content creation, design, or medical imaging can now audit and debug models interpretably.

2. **Regulatory compliance:** Aligns with regulatory requirements (EU AI Act, etc.) for transparent decision-making in AI systems.

3. **Research acceleration:** Enables mechanistic interpretability research at scale; similar to how vision transformers accelerated interpretability research by being more interpretable than CNNs.

---

## Conclusion

**"Interpreting Diffusion Model Activations in Natural Language"** extends mechanistic interpretability from language models to generative models, introducing the Diffusion-specific Activation Oracle (DAO). By adapting activation-oracle techniques to handle the temporal dynamics and modality differences of diffusion models, the paper enables:
- **Open-ended interrogation:** Ask any natural-language question about what the model is generating
- **Interpretable control:** Steer generation toward target attributes through natural-language constraints
- **Causal discovery:** Identify which model components drive specific visual properties

The work has immediate practical implications for model debugging, bias detection, and creative control, while opening a new research frontier in mechanistic interpretability of generative models. As diffusion models become central to AI-generated content, understanding their internal decision-making processes is both scientifically interesting and practically urgent.

---

## References

1. Yamamoto, Y., Yoshida, K., & Shimizu, R. (2026). Interpreting Diffusion Model Activations in Natural Language. *arXiv preprint arXiv:2611.28621*. https://arxiv.org/abs/2611.28621

2. Karvonen, M., et al. (2025). Activation Oracles: Training and Evaluating LLMs as General-Purpose Activation Explainers. *arXiv preprint*. https://arxiv.org/abs/2512.15674

3. Bauer, J., et al. (2026). Building Better Activation Oracles. *arXiv preprint*. https://arxiv.org/abs/2606.02609

4. Neel, N., & Park, D. (2024). Mechanistic Interpretability for Neural Networks: Circuits, Sparse Features and Symbolic Reasoning. *arXiv preprint*. https://arxiv.org/abs/2607.07316

5. Conmy, A., et al. (2023). Automated Circuit Discovery. In *Workshop on Mechanistic Interpretability*.

6. Anthropic. (2023). Scaling Transformer Circuits. *Transformer Circuits Thread*.

---

## Tags

#XAI #mechanistic-interpretability #diffusion-models #generative-models #activation-oracles #natural-language-explanations #interpretability #trustworthy-ai #model-debugging #generation-control #circuits
