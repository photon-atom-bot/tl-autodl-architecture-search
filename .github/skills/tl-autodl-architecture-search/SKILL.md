---
name: tl-autodl-architecture-search
description: Use when editing or reviewing this repository’s consumer workflow or documentation for the tl-autodl-architecture-search validator, including its upstream reusable-workflow reference and validation readiness.
---

# tl-autodl-architecture-search consumer workflow

## Repository purpose

This repository is a consumer for one validator in a reusable Transfer-Learning validation suite: `tl-autodl-architecture-search`. The README identifies its upstream source as `Transfer-Learning/python/autodl/architecture_search.py`. This repository’s shallow inventory lists `.github/workflows/` and `README.md`; treat the README as the stated source of consumer intent.

## Workflow

1. Read the README and the specific workflow file involved before proposing changes. Keep changes focused on this consumer’s call, readiness notes, and evidence; do not expand into an upstream implementation audit.
2. For a reusable-workflow reference, verify from available repository documentation or public metadata that the referenced workflow exists at the chosen ref. The README says `@main` is provisional: before dispatch, use the immutable commit SHA of the upstream owner commit that contains the suite. Do not guess the SHA or claim that publication has happened.
3. Preserve the documented manual-caller intent unless the user explicitly asks to change it. Do not dispatch validation just to test a proposed edit.
4. Review changed YAML and documentation statically. Use an available YAML syntax/lint check if appropriate; report precisely which check was performed. Do not imply that syntax validation executes the workflow or validator.

## Boundaries and safe verification

- Do not invent workflow inputs, outputs, permissions, interfaces, or runtime behavior that are not documented in this repository or verified from the referenced public workflow.
- Do not modify or infer changes to the upstream validator from this consumer repository.
- Treat `python -m py_compile` as a syntax/bytecode check only. The README explicitly says it does not run architecture search or training; do not present it as functional, runtime, or hardware validation.
- For syntax-only requests, keep verification static. Do not execute architecture search, training, or other runtime workloads.
- For benchmark or performance requests, avoid expensive or hardware-affecting workloads unless the user explicitly authorizes them. If authorized, explain expected cost/resource impact and report environment and scope; never fabricate benchmark results.

## Reporting

Summarize the exact consumer files changed or inspected, the public documentation or metadata used as evidence, and checks actually run. Separate static checks from execution. State unresolved dependencies—especially whether the upstream reusable workflow is published at the selected immutable ref—and clearly disclose any unverified runtime or hardware behavior.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
