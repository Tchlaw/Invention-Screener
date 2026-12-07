<!-- Reference for the invention-screener skill. General patterns only: no citations, named products, papers or patents by design.
Not prior art, not a prior-art search, not legal advice, not a patentability opinion. Never introduce specific prior art to the user. -->

# Quantum computing and sensing

## What counts
- Gate-model quantum computing, quantum annealing and analog simulation, and quantum sensing (time, magnetic fields, gravity, rotation, single photons). Not classical simulation, "quantum-inspired" classical algorithms, or post-quantum cryptography. Distinguish physical qubits, encoded logical qubits (errors detected, runs may be discarded) and error-corrected logical qubits (errors fixed in operation).

## Common or crowded approaches
- Scaling a known error-correcting code to a larger size on known hardware.
- Applying a known quantum algorithm to a new molecule, portfolio, route or dataset with no new circuit, encoding or hardware adaptation.
- "Quantum plus AI, finance or drug discovery" with no encoding, training method or benchmark.
- Swapping one qubit type for another in a known circuit.
- A generic quantum computer of qubits and a controller.

## Where real advances tend to be
- A specific error-correction implementation: a new code with a proved overhead, a decoder with measured latency and accuracy, or a counted resource budget.
- Hardware engineering: control electronics, fabrication with measured yield or coherence gains, or interconnects with measured fidelity and loss.
- Photonic components (sources, detectors, switches) made in a standard process with measured efficiency and yield.
- Sensor packaging and calibration that achieves stated field accuracy and drift.
- Compilation or error-mitigation tied to a specific noise model with a measured improvement and disclosed cost.
- An algorithm with a proved speed-up and a full resource estimate for a specific problem.

## Questions to ask (adapt into plain language)
- Physical or logical qubits: how many, at what fidelity, measured how?
- Are logical qubits truly error-corrected, or were failed runs thrown away? What fraction?
- What is the best classical baseline, and was it a fair comparison?
- What is the full resource estimate, and what breaks first at scale?
- For sensors: field accuracy, drift and uptime versus a classical sensor, at what size, weight, power and cost?
- Is there a working device and measured result, or only a simulation?

## Red flags
- No comparison with classical methods.
- No logical-qubit count or noise model.
- "Quantum advantage" with no verification method.
- A roadmap date presented as a delivered capability.
- A claim that covers any qubit type, any problem and any hardware.
- A purely mathematical method run "on a quantum computer" with no technical improvement.

