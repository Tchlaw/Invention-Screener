<!-- Reference for the invention-screener skill. General patterns only: no citations, named products, papers or patents by design.
Not prior art, not a prior-art search, not legal advice, not a patentability opinion. Never introduce specific prior art to the user. -->

# Computing architecture

## What counts
- Hardware that runs AI and general computing: GPUs, custom accelerators, numeric formats and sparsity, memory and caching, die-to-die and rack interconnect, networking, packaging and chiplets, photonics, neuromorphic and in-memory computing, edge processors, compilers and kernels, and data-centre power and cooling.

## Common or crowded approaches
- A faster AI chip described generally.
- Using high-bandwidth memory or chiplets with an accelerator.
- Using photonics or in-memory computing for neural networks, generally.
- An edge AI processor described generally.
- A faster clock, bigger die or smaller process node with no architectural change.

## Where real advances tend to be
- A dataflow, tiling or scheduling mechanism for a defined workload phase (for example prefill versus decode, or cache management) with a stated memory-traffic or latency reduction.
- A memory-hierarchy mechanism, such as cache compression or eviction with a stated accuracy and latency trade-off.
- An interconnect mechanism (routing, flow control, error handling) with a stated benefit over a standard baseline.
- A packaging mechanism addressing warpage, heat or bond yield.
- A photonic mechanism addressing precision, drift or conversion overhead, with system-level power stated.
- A low-precision number format or sparsity scheme with a stated accuracy bound on a named model.
- A compiler or kernel method with a measured speed-up on existing hardware.

## Questions to ask (adapt into plain language)
- What workload, phase, model, batch size and precision? Compared with what hardware and software?
- Is the gain in speed, cost per output, or energy, and is power measured at the chip or the whole system?
- Does it need a new compiler or programming model? Who writes the kernels?
- What happens when the model and its cache don't fit in memory?
- For new physics (photonic, neuromorphic, in-memory): what effective precision and total system power?

## Red flags
- Peak throughput with no precision, batch or power.
- A toy model or single matrix size presented as general performance.
- "Beats the market leader" with no named part, software or workload.
- A chip with no compiler, cooling or interconnect story.

