# Contributing to Shruti

Shruti is currently specification-led and learning-driven. Contributions should make the speech pipeline more understandable, measurable, reproducible, or deployable.

## Required contribution shape

Every model or systems change must state:

- hypothesis;
- model tier;
- dataset slice and license;
- fixed training or profiling budget;
- baseline;
- metrics;
- hardware and runtime;
- expected failure mode;
- promotion or rejection gate.

## Reproducibility

Record:

- source commit;
- configuration;
- random seed;
- dataset manifest and exclusions;
- preprocessing version;
- precision and device;
- checkpoint lineage;
- measured CER, WER, real-time factor, latency, and memory.

Do not publish a model-quality claim from one convenient audio clip.

## Privacy

- Do not commit private recordings.
- Do not train on recordings without documented consent and dataset eligibility.
- Remove personal identifiers unless the evaluation explicitly needs them and consent allows them.
- Keep raw audio, derived features, transcripts, and corrections separately classified.

## External material

Code, datasets, and weights must have a manifest. Research papers may inspire independent implementations, but copied code must retain its required license and attribution.

