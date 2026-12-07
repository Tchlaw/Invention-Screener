<!-- Reference for the invention-screener skill. General patterns only: no citations, named products, papers or patents by design.
Not prior art, not a prior-art search, not legal advice, not a patentability opinion. Never introduce specific prior art to the user. -->

# Agentic infrastructure

## What counts
- The software around a language model that lets it act: planning loops, tool use and connectors, memory and state, multi-agent coordination, evaluation and tracing, guardrails and permissions, cost control and deployment. Not the model itself, and not a fixed script or prompt template.

## Common or crowded approaches
- An agent that plans, uses tools and remembers.
- A generic reason-and-act loop, or a supervisor plus worker agents.
- Connecting an agent to a system through a standard tool protocol.
- Using a language model to automate a known workflow.
- A dashboard of agent traces.
- Test: if a skilled engineer could build it in a week from standard agent frameworks, a tool protocol and a vector store, it is a common approach; standing out needs a specific mechanism and a measured result.

## Where real advances tend to be
- A specific mechanism for persistent, verifiable agent memory (data structure, indexing, conflict resolution, provenance) with a measured gain.
- An enforcement mechanism outside the model that blocks a class of tool misuse even if the model is manipulated.
- An orchestration method (state representation, checkpoint and recovery, delegation protocol) that measurably improves long-task success.
- An evaluation method that catches a failure mode others miss, with a reproducible test set.

## Questions to ask (adapt into plain language)
- What exact failure mode does it solve, and what improved (task, baseline, number of runs)?
- What happens when a tool returns wrong data, the goal is ambiguous, or context is cut?
- Is the guardrail enforced in code or only by prompting? Prompting alone is not a guarantee.
- Does it depend on one specific model version?
- Could one agent with better tools do the same thing?

## Red flags
- "Fully autonomous" with no human checkpoint or failure analysis.
- Benchmark numbers with no setup, model version or date.
- Protocol compatibility as the only contribution.
- Agent diagrams with no state, memory or error handling.
- Security that relies only on a filter or system prompt.

