# Shruti Core Chronological Plan

## Phase 1: prove need

- Tiny and Small failure taxonomy;
- identify errors not solved by data cleanup or decoding;
- define Core quality and deployment budget.

## Phase 2: base decision

- compare from-scratch feasibility with license-compatible open-weight initialization;
- audit checkpoint/data licenses;
- write model manifest before training;
- benchmark candidates only on Shruti-owned fixtures.
- reject candidates whose total storage or sustained memory violates the declared workstation/on-premise budget even when active parameters look small;
- distinguish dedicated ASR weights from general multimodal weights and require the latter to prove streaming behavior rather than short-clip transcription alone;
- treat lightweight projection, hybrid attention, sparse activation, and calibrated abstention as separate ablations rather than adopting an entire outside architecture.

## Phase 3: high-quality recognition

- long-form segmentation and state;
- multilingual/domain adaptation;
- context biasing with explicit provenance;
- confidence calibration and abstention.

## Phase 4: systems scale

- activation checkpointing/FSDP where needed;
- GPU utilization and memory profiling;
- fused preprocessing/inference where profiling justifies it;
- workstation and on-premise serving.

## Phase 5: downstream modules

- speaker diarization alignment;
- structured notes as a separate text-intelligence service;
- Tiny/Small distillation;
- domain packages for LibreOffice or later applications.

## Promotion gate

Core must produce a measured quality gain on hard Shruti slices large enough to justify its compute, memory, and operational cost.
