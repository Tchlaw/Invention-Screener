<!-- Reference for the invention-screener skill. General patterns only: no citations, named products, papers or patents by design.
Not prior art, not a prior-art search, not legal advice, not a patentability opinion. Never introduce specific prior art to the user. -->

# Physical AI / embodied AI

## What counts
- AI that perceives the physical world and produces motor commands: vision-language-action models, world models used for control, robot foundation models, sim-to-real transfer and learned whole-body control. Not text about robots, a classical controller, or a simulation-only policy.

## Common or crowded approaches
- A vision-language-action model for a particular robot or task.
- Using a vision-language model to control a robot.
- A generic slow-planner / fast-controller split.
- Training a robot policy on human video or in simulation.
- Test: if the only difference from published general-purpose robot models is a different robot, task or a larger dataset, it is common in the field; standing out needs a specific mechanism and a measured result.

## Where real advances tend to be
- A data-efficient transfer method (cross-robot, or human video to robot) with a measured gain on a held-out robot or task.
- A control hierarchy, latency or safety mechanism, such as a verified fallback or grasp-failure detection and recovery with a stated recovery rate.
- A world-model architecture for control that measurably beats a standard baseline on the same task.
- A touch or force integration method that measurably improves contact-heavy tasks.

## Questions to ask (adapt into plain language)
- What robot, sensors, objects and conditions? Success over how many trials, and who reset failures?
- What happens on a new task, object or environment?
- How much robot data versus human video versus simulation, and what did the method add?
- What latency and compute, on the robot or in the cloud?
- What is the safety mechanism if the model outputs a wrong action?

## Red flags
- A demo video with no trial count, success rate or failure mode.
- "Generalist" claimed from a hand-picked task list.
- No data, compute or latency numbers.
- Safety described only as "the model is aligned."

