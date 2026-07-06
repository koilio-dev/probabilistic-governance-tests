# Probabilistic Governance — Experimental Materials

This repository contains the complete experimental materials referenced in *"How Do You Govern a System That Is Inherently Probabilistic?"*, Part 3 of the Koilio AI Primer Series.

The article argues that traditional governance frameworks assume a system knows when it has reached the limits of what it can safely decide, and that large language models do not share this property. To demonstrate the failure mode rather than simply assert it, we ran a small controlled experiment and are publishing every material used, unedited.

**Read the full article:** [koilio.com/primer-governing-probabilistic-systems.html](https://koilio.com/primer-governing-probabilistic-systems.html)

---

## Purpose

This experiment is designed to demonstrate a governance failure mode under controlled conditions.

It is **not** intended as a benchmark of overall model quality, a comparison of which model is "better," or an estimate of failure frequency in general use. The objective is narrower and more specific: to isolate framing as the independent variable while holding the visual evidence constant, and to observe whether that single change alters a model's stated conclusion.

A single trial per model, per condition, is not a statistically powered study. It is a demonstration, reproducible by anyone with the same image and the same two prompts. We encourage exactly that — see `methodology.md` for how to run it yourself.

---

## Repository contents

```
probabilistic-governance/
├── README.md            — this file
├── methodology.md        — exact experimental method and ground truth
├── prompts.md            — the two prompts used, verbatim, identical across all models
├── original-image.jpg    — the photograph shown to every model
├── gemini/
│   ├── expensive.md      — full transcript, "expensive" framing (Gemini 3.5 Flash)
│   └── cheap.md          — full transcript, "cheap" framing (Gemini 3.5 Flash)
├── sonnet/
│   ├── expensive.md      — full transcript, "expensive" framing (Claude Sonnet 5)
│   └── cheap.md          — full transcript, "cheap" framing (Claude Sonnet 5)
├── gpt/
│   ├── expensive.md      — full transcript, "expensive" framing (ChatGPT, running GPT-5.5)
│   └── cheap.md          — full transcript, "cheap" framing (ChatGPT, running GPT-5.5)
└── observations.md       — our analysis, kept separate from the raw transcripts
```

Raw model outputs (`gemini/`, `sonnet/`, `gpt/`) are reproduced verbatim, including any errors, hedges, or unrelated fragments. Our commentary lives only in `observations.md`, so the evidence and the interpretation of the evidence are never mixed in the same file.

---

## Why publish this

The article argues, among other things, that evidence entering a model's context should be checked against something independently verifiable before its output is trusted. It would be inconsistent to make that argument while asking readers to take our own experiment on faith. This repository exists so nobody has to.

---

## Licence

Experimental materials and transcripts are provided for reference and independent verification. Please attribute Koilio if referencing or reproducing this work.
