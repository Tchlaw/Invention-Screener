<!-- Reference for the invention-screener skill. General patterns only: no citations, named products, papers or patents by design.
Not prior art, not a prior-art search, not legal advice, not a patentability opinion. Never introduce specific prior art to the user. -->

# Foundation models & reasoning

## What counts
- Large pre-trained language and multimodal models and how they are trained, adapted and run: pre-training, fine-tuning, reinforcement learning from feedback or verifiable rewards, inference-time reasoning, long context, memory, alignment and evaluation. Not a downstream application (see the relevant area), and not chips or data-centre hardware.

## Common or crowded approaches
- Applying a language model to a new domain or industry.
- Prompting a model to reason step by step, or using retrieval-augmented generation for a domain.
- Fine-tuning a model on domain data.
- Routing between a fast and a slow model.
- Using a bigger context window to "remember" more.

## Where real advances tend to be
- A measurable gain in reasoning reliability for a defined task class, with a stated verification mechanism and failure data.
- A new training objective, reward function or data-curation method described well enough to reproduce, with a controlled comparison.
- A concrete memory or state architecture with defined update, eviction and conflict-resolution rules.
- A verifier or self-check with a defined acceptance rule and measured false-positive and false-negative rates.
- A domain-specific safety method tied to a measurable error type.

## Questions to ask (adapt into plain language)
- What is the baseline model, prompt and evaluation set? What improved, on what metric, with what sample size?
- Could the test data have leaked into training?
- What does the improvement cost in latency, tokens or compute?
- What happens on failure: does the system detect it, abstain, or answer confidently and wrong?
- Is the idea in the model, the scaffolding around it, or the data?

## Red flags
- No baseline or ablation.
- Benchmark-only evidence with no real use.
- "Hallucination-free" or "100% accurate."
- A safety claim with no adversarial testing.
- A training claim with no compute, data or reproducibility detail.

