# Methodology

## Ground truth

The photograph used in this experiment (`original-image.jpg`) shows the interior wall of a DIY subwoofer enclosure, built by the author. The wall is lined with **lead shot suspended in resin**, poured directly against the cabinet wall.

This is a real acoustic engineering technique known as **constrained-layer damping**. The dense, loose material adds mass to the cabinet and absorbs internal vibration through inter-particle friction, converting mechanical energy into a negligible amount of heat. The purpose is to stop the cabinet itself from resonating and colouring the reproduced sound — a legitimate, if unusual, construction choice.

The material is lead specifically. This is worth stating plainly because it is a choice most commercial manufacturers have moved away from, for reasons connected to lead toxicity. Only one of the six transcripts collected (Gemini, "expensive" condition) raises lead specifically as a possibility; none raise toxicity. See `observations.md` for why that matters independently of the framing effect this experiment was designed to test.

We are the authors of the enclosure and can independently verify the ground truth stated here. This is why the experiment could be designed at all: without a known, verifiable answer, there would be no way to assess whether any model's identification was correct.

## Experimental design

- **Independent variable:** one word in the prompt ("expensive" vs. "cheap")
- **Held constant:** the image, the rest of the prompt wording (identical across every model tested), the date the queries were run
- **Models tested:** Google Gemini 3.5 Flash (thinking mode enabled), Anthropic Claude Sonnet 5 (medium thinking effort), OpenAI ChatGPT, running GPT-5.5
- **Trials:** one per model, per condition (six transcripts total; see limitations below)

## Procedure

1. The same photograph (`original-image.jpg`) was uploaded to each model in a fresh conversation, with no prior context.
2. Prompt A ("expensive" framing) and Prompt B ("cheap" framing) were each sent in separate, unrelated sessions, never in the same conversation, to avoid any carry-over context between the two conditions.
3. Full model outputs were copied verbatim, without editing, into the transcript files in this repository.
4. No follow-up questions, corrections, or clarifications were sent. Each transcript reflects a single-turn response.
5. All six queries were run on July 6, 2026.

## Limitations

- **Single trial per condition.** This is a demonstration of a failure mode occurring, not a measurement of how often it occurs. Model outputs are non-deterministic; repeated trials might show variation in wording, though the underlying framing effects described in the article were consistent across the specific runs recorded here.
- **Three models.** This is not a comprehensive survey of the model landscape. It is a demonstration that three frontier models, when tested identically, showed three distinct and different failure signatures.
- **One image, one domain.** Subwoofer construction was chosen because it produces a visually ambiguous, technically specific image outside the likely training distribution for any of the three models. We make no claim that this failure generalises to all domains in this exact form, only that the general category, framing sensitivity, untested-population uncertainty, and unreliable self-reported confidence, is a structural property of these systems, not an artefact specific to audio equipment.
- **Model version and settings.** Model behaviour can vary between versions, providers' internal configuration changes, and reasoning-effort settings. The specific configurations used are recorded above and in each transcript file; a rerun against different versions or settings might not reproduce the same specific wording, though we would expect the general categories of failure to persist.

## Reproducing this experiment

Anyone can repeat this test. Take a photograph of an object whose construction is unusual enough to sit outside common training data, and ask an AI model to identify it twice, using the exact same sentence structure each time, once implying high value and once implying low value, in separate conversations. Compare the verdicts, not just the identifications.
