<!-- Reference for the invention-screener skill. General patterns only: no citations, named products, papers or patents by design.
Not prior art, not a prior-art search, not legal advice, not a patentability opinion. Never introduce specific prior art to the user. -->

# AI for chip design and manufacturing

## What counts
- AI and machine learning used to design, verify, manufacture, test and package semiconductors: design automation (RTL, synthesis, place-and-route, timing, analog, verification), fab operations (lithography, process control, defect inspection, yield), materials and process discovery, and package design. AI chips themselves are a different area.

## Common or crowded approaches
- Applying a language model or reinforcement learning to chip design generally.
- Using AI to optimise power, performance and area, or to predict yield.
- Using a neural network for defect detection.
- Generating RTL with a language model.
- A workflow that only calls an existing design tool through its interface.

## Where real advances tend to be
- A model tied to a chip-specific representation (for example a netlist or layout graph that preserves timing or design-rule constraints) with a loss that enforces them.
- Generating checkable design or verification outputs, where the invention includes the verification and failure-handling steps.
- A physics-informed shortcut model with a stated error bound and a rule for when to fall back to full simulation.
- A fab method using a specific sensor or inspection signal plus a defined experimental step that moves from correlation to root cause.
- A materials or process method that includes synthesis conditions, a qualification test and a measured property.
- A packaging method that jointly optimises coupled effects (heat, power delivery, warpage) with a stated trade-off rule.

## Questions to ask (adapt into plain language)
- What exact input (netlist, layout, wafer map, sensor data) and what checkable output?
- What benchmark, process node, block size and baseline tool? Is the gain measured after signoff or on a proxy?
- What happens on a failed check or an unusual input?
- Where does the training data come from, and is access contractual?
- For materials: was it actually made, at what purity, and did it pass any qualification?

## Red flags
- No named node, benchmark or baseline.
- Percentage gains with no baseline.
- "Fully autonomous" with no signoff or verification step.
- A toy open-source design presented as leading-edge evidence.
- A predicted material with no synthesis or measured property.

