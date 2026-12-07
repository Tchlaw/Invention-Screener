<!-- Reference for the invention-screener skill. General patterns only: no citations, named products, papers or patents by design.
Not prior art, not a prior-art search, not legal advice, not a patentability opinion. Never introduce specific prior art to the user. -->

# Autonomous mobility

## What counts
- Systems that perform the driving task within a defined operating domain: robotaxis, autonomous trucks, driver-assistance and conditional automation, low-speed shuttles and delivery pods, and delivery or inspection drones, plus the stack itself (sensing, localisation, perception, prediction, planning, control, simulation and validation, remote assistance, fleet operations). Not routing or dispatch with "autonomous" added.

## Common or crowded approaches
- Adding a camera, lidar or radar to a known stack.
- Using a neural network or large model for perception, prediction or planning with no specific architecture, loss or data improvement.
- Map-plus-GPS localisation as such.
- Lane-keeping or adaptive cruise with a larger operating domain.
- Remote monitoring of a fleet, or delivering a parcel with a known drone.
- Combining two known driver-assistance features.

## Where real advances tend to be
- Sensor fusion or calibration methods (cross-sensor timing, calibration under vibration or heat, sensor-failure detection) with a quantified effect.
- Localisation robust to stale maps or GPS loss, with a specified fallback.
- A planner that handles a named hard case (hidden pedestrians, construction zones, emergency vehicles) with a testable rule.
- A specific minimal-risk manoeuvre or redundancy architecture with failure analysis.
- Simulation, scenario-generation or coverage methods tied to a safety metric.
- Truck- or drone-specific methods: trailer control, hub handover, detect-and-avoid, gust compensation.

## Questions to ask (adapt into plain language)
- What exact operating domain (roads, speed, weather, area)? What happens outside it?
- What sensors, and what happens when one fails?
- What hard case does it solve, and what improved (interventions, collisions, latency, false alarms) — in simulation, on a closed course or on public roads?
- Who is responsible for monitoring the road at each automation level claimed?
- For large-model claims: what model size, latency and on-vehicle compute?

## Red flags
- "Full self-driving" or "all conditions" with no operating domain.
- "Safer than humans" with no miles or fault attribution.
- Benchmark numbers with no dataset or closed-loop testing.
- Marketing names used as technical definitions.
- No failure modes, fallback or regulatory path where public roads or airspace are needed.
- Purely business claims ("optimising a route," "providing a ride") on generic computers.

