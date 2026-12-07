<!-- Reference for the invention-screener skill. General patterns only: no citations, named products, papers or patents by design.
Not prior art, not a prior-art search, not legal advice, not a patentability opinion. Never introduce specific prior art to the user. -->

# Generative video

## What counts
- Generating and editing moving images from text, images or clips, including synchronised audio, camera and motion control, character consistency across shots, and scene extension.

## Common or crowded approaches
- Generating video from text or an image.
- Adding audio to generated video.
- Using a reference image for character consistency.
- Extending a clip or editing video by prompt.

## Where real advances tend to be
- A consistency, memory or conditioning method that measurably reduces drift across shots, with a defined drift metric.
- A physics or motion-control method with a defined constraint and a measured improvement.
- Joint audio-video generation with a defined synchronisation mechanism.
- Shot planning or scene extension with a defined continuity rule.
- A reproducible edit operation (for example object replacement with occlusion handling) with a measured artefact rate.

## Questions to ask (adapt into plain language)
- What clip length, resolution and consistency metric?
- How much do characters or objects drift across shots, and how is that measured?
- What is the physics test, and how often does it fail?
- How are likeness rights and consent handled?

## Red flags
- A demo reel with no failure cases.
- "Hollywood quality" with no blind comparison.
- Long-form claims with no shot-by-shot continuity data.
- A "world model" claim with no action conditioning or prediction error.

