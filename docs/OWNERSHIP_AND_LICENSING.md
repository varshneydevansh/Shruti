# Ownership, Weight Lineage, and Data Licensing

## Code

Shruti code and documentation are Apache-2.0 unless a file states otherwise.

## Model weights

No model weight is automatically Apache-2.0 because the source code is Apache-2.0. Every published checkpoint requires its own model manifest and license.

## Ownership classes

### From-scratch Shruti model

All trainable parameters are initialized and trained by the Shruti pipeline using eligible datasets.

### Shruti derivative

A license-compatible open-weight checkpoint initializes some or all parameters. The manifest must identify the base checkpoint, exact version/hash, license, modifications, training data, and inherited restrictions. It must not be described as a from-scratch model.

### Research baseline

An outside model is measured for comparison only. It is not the product backend, label generator, verifier, or hidden runtime dependency.

## External artifact lock

Open weights are the only external model artifact that may enter Shruti, and only after an approved experiment records license, hash, lineage, role, and inherited restrictions.

Do not import an external model's code, processor implementation, runtime service, generated transcripts, synthetic labels, teacher outputs, or verifier decisions. Architecture ideas may be independently specified and implemented in Shruti; they do not create permission to port an implementation.

## Dataset manifest

Every dataset records:

- source and version;
- license;
- languages;
- speaker-consent basis;
- commercial-use eligibility;
- redistribution eligibility;
- personally identifiable information policy;
- train/dev/test partition rules;
- checksum.

## Weight manifest

Every checkpoint records:

- tier and architecture;
- parameter count;
- initialization lineage;
- source commit;
- preprocessing/tokenizer versions;
- datasets and licenses;
- training configuration;
- evaluation report;
- runtime packages;
- intended use and exclusions.

## Open-Weights Amendment — [ADOPTED 2026-11-29 — lipi/CONSTITUTION.md Art. 20]

**Adopted rule.** Permissively licensed open weights (Apache-2.0, MIT, BSD, OpenMDW-1.1) may be used as declared starting material, bases, or teachers behind `ShrutiTranscript` and our runtime interfaces. Every artifact records its license, hash, lineage, and inherited restrictions in the manifest and passes a per-artifact license check, because ports and conversions can carry different terms. Non-commercial weights (such as CC BY-NC `-Para`/`-Emotion` checkpoints) remain strictly excluded.

**Owned work under the rule:** data curation, evaluation sets, `lipi-core`, verifiers, renderers, System-One Jev connectors, and fine-tunes. See `BLUEPRINT_2026_11.md` §5 and §9, and `lipi/CONSTITUTION.md` Art. 20.
