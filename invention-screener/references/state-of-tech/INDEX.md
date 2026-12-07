# State-of-technology reference: index

*General patterns by technology area. These files deliberately contain no citations, named products, companies, papers or patents.*

## How to use these files

1. **When to load.** After Round 2 (how it works), pick the **one or two** areas below that match the invention's *mechanism*, not its market. Load only those files. Never load all of them.
2. **No match.** If no area clearly fits (for example consumer products, plumbing, medical devices, fintech, or ordinary SaaS workflows), don't force one. Use the general framework only.
3. **What the area file is for:**
   - **Round 3 questions:** pick the 2–3 most relevant questions from the area's "Questions to ask," rewritten in plain language. Ask them within Rounds 3–4. Don't add a new round.
   - **Ratings:** the area file informs the framework's tests but never overrides them.
     - **Factor 1 (eligibility):** use "What counts" and the red flags about business-only or generic-computer claims.
     - **Factor 2 (difference):** this still rates the founder's comparison. If the founder's stated difference is only a pattern in the area's "common or crowded approaches" list, it can't be Green.
     - **Factor 3 (non-obviousness):** matching "common or crowded approaches" pushes toward Yellow or Red. Matching "where real advances tend to be" counts as one positive signal. Green still needs the framework's measured expected-vs-actual gap plus another strong signal.
   - **Gaps:** use the area's red flags and questions to write specific "details to work out."
   - **Wording:** never say "this reference says it's obvious," and never present these files as the firm's view of what is obvious or unpatentable. Explain the reason in your own plain words, for example: "combining standard search tools that each do their usual job is hard to patent."
4. **Guardrails:**
   - **Not a prior-art search.** These files describe general patterns in a field. A match doesn't prove something exists, and the absence of a match doesn't prove it's new.
   - **Never introduce specific prior art.** Don't name specific products, companies, patents, papers or publications as things the invention may overlap with, whether from these files or from your own knowledge. Ask the founder what *they* know of instead. If they name alternatives themselves, record them in their words. (Reason: the screen shouldn't hand the founder prior art they didn't already know about. Any search is a separate step for their patent attorney.)
   - **No legal conclusions.** The wording rules and the no-verdict rule in `screening-framework.md` still apply.

## Areas and when they match

| File | Area | Matches when the mechanism involves… |
|---|---|---|
| `01-foundation-models-reasoning.md` | Foundation models & reasoning | training or fine-tuning LLMs, reasoning methods, long context, memory in the model, alignment, evaluation of models |
| `02-generative-ai.md` | Generative AI | generating text, images, audio, music, voice, code or 3D assets; control and consistency of generation; watermarking |
| `03-generative-video.md` | Generative video | text- or image-to-video, video editing by prompt, character consistency, synced audio-video generation |
| `04-advanced-search.md` | Advanced search | retrieval, ranking, vector or hybrid search, RAG, chunking, reranking, enterprise search, answer engines |
| `05-agentic-infrastructure.md` | Agentic infrastructure | AI agents, tool use, orchestration, agent memory, multi-agent systems, guardrails, MCP or A2A, agent evaluation |
| `06-physical-ai-embodied-ai.md` | Physical / embodied AI | robot learning, vision-language-action models, sim-to-real, world models for control |
| `07-robotics.md` | Robotics | robot hardware: hands, grippers, actuators, tactile sensors, humanoids, AMRs, industrial or surgical robots |
| `08-ai-assisted-semiconductor-design-manufacturing.md` | AI for chip design & fabs | EDA, RTL or verification with AI, lithography, defect inspection, yield, materials discovery for fabs, packaging design |
| `09-computing-architecture.md` | Computing architecture | accelerators, GPUs and ASICs, memory or KV-cache, interconnect, chiplets and packaging, photonics, neuromorphic, edge NPUs, compilers and kernels |
| `10-quantum-computing-sensing.md` | Quantum computing & sensing | qubits, error correction, quantum algorithms, annealing, atomic clocks, quantum magnetometers or gravimeters |
| `11-synthetic-biology-biotech-platforms.md` | Synthetic biology | DNA synthesis, gene editing, engineered cells or pathways, fermentation, cell-free systems, AI protein design |
| `12-energy.md` | Energy | batteries, BMS, solar or PV, hydrogen, electrolysers, fission or fusion, grid storage, inverters |
| `13-space.md` | Space | launch, satellites, constellations, in-space servicing, in-space manufacturing, lunar systems, debris |
| `14-autonomous-mobility.md` | Autonomous mobility | self-driving, ADAS, robotaxis, autonomous trucks, delivery drones, perception, prediction or planning for vehicles |
| `15-advanced-materials.md` | Advanced materials | composites, alloys, 2D materials, metamaterials, solid electrolytes, additive manufacturing tied to the material |
| `16-spatial-computing.md` | Spatial computing | AR/VR/MR, smart glasses, optics or displays for headsets, SLAM or tracking, 3D capture, digital twins |

Examples: a multimodal video-search pipeline → `04` (plus `03` only if it generates video). A drain insert, a kitchen gadget or a rent-savings app → no match.

## Cross-cutting rules (apply in every area)

- **A lab demo isn't a product.** A paper, benchmark or demo video is early evidence. Ask for trial counts, success over real use, and failure modes.
- **A benchmark isn't deployment.** Scores depend on the test setup and saturate. Ask for real-world results with stated failure modes.
- **Model, scaffold and system are different layers.** Many AI, robotics and search inventions bundle the model, the orchestration around it, and the deployment. Find which layer the new idea actually sits in.
- **Breadth is a warning sign.** An idea that covers every modality, problem or hardware with no specific mechanism tends to be vague or under-described. The strongest inventions are narrow, tied to specific hardware or data, and measured against a named baseline.
- **Safety and verification matter in high-stakes fields.** Look for something checkable (a passing test, a proof, a safety case, a regulatory milestone), not a claim of accuracy.
- **Money isn't technology.** Funding, partnerships, roadmap dates and market forecasts aren't technical evidence.
