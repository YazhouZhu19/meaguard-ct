# Implementation status and paper traceability

## Purpose

The paper title describes the target research system. This document identifies
which claims are supported by the current executable baseline and which remain
research work. It should be updated whenever a roadmap component becomes
implemented and independently validated.

## Imported baseline

The initial code snapshot was migrated from the accepted final workflow at
source commit:

```text
d32ecf6 Add identity-safe structure warp fallback
```

Only source code, tests, configuration, and technical documentation were
migrated. Proprietary images, runtime outputs, checkpoints, caches, historical
experiment archives, and the previous Git history were deliberately excluded.

## Claim-to-code matrix

| Paper concept | Current evidence | Status | What remains |
|---|---|---:|---|
| Appearance/evidence role separation | `run_pipeline.py`; raw/guide intensities are not written into the final carrier | Implemented baseline | Independent training/evidence split still required |
| Native-size generation handling | `size_lock.py`; source dimensions and aspect ratio are checked before structure guidance | Implemented | Native high-bit-depth integrated generator |
| Self-supervised measurement guide | `sota_geometry_blind.py` | Implemented baseline | CT covariance-adaptive blind regions and external validation |
| Layer centers and paths | `generative_shape_constraint.py`, `length_optimize.py` | Implemented | Boundary-level uncertainty calibration |
| Width, endpoint, and spacing estimates | Measurement and audit utilities | Partially implemented | Make every quantity a generation, projection, and admission constraint |
| Ordered matching | `native_structure_warp.py` | Implemented baseline | Explicit missing/extra-layer rejection policy |
| Bounded two-axis coordinate correction | `native_structure_warp.py` | Implemented baseline | Stationary-velocity or equivalent diffeomorphic optimizer |
| Protected central/background regions | Write masks and post-warp restoration | Implemented | General semantic/uncertainty-aware protection maps |
| Exact no-warp candidate | Strength-zero candidate and tests | Implemented | Compare under calibrated strict-benefit rule |
| Positive Jacobian and inverse consistency | None | Not implemented | Optimizer, numerical checks, quantized-output topology audit |
| Independent verifier | Current checks reuse shared evidence paths | Not implemented | Separately trained/designed verifier and raw-evidence veto |
| Three-way selective delivery | CLI always emits a final appearance carrier | Not implemented | `CORRECTED`, `APPEARANCE_ONLY`, `ABSTAIN_FOR_MEASUREMENT` |
| Calibrated risk–coverage | No physical truth calibration set | Not implemented | Phantom/high-dose/metrology truth, calibration, external testing |

## Current decision semantics

The structure stage evaluates an exact no-warp generated candidate and several
bounded nonzero warp candidates. If any nonzero candidate passes the current
guardrails, the highest-scoring eligible nonzero candidate is selected. If none
passes, the source-sized generated candidate is returned exactly and the
identity fallback is recorded.

This means:

- `completed=true` indicates successful execution of the configured software
  checks, not physical certification;
- identity fallback means no warp of the generated image, not return of raw CT;
- the existing uint16 output is a storage carrier and may originate from an
  8-bit generated proposal;
- the current bounded mapping is not described as diffeomorphic or formally
  topology-preserving;
- the current output is described as measurement-assist only.

## Conditions for a full paper implementation

The repository should identify the full method as implemented only after all of
the following are present and tested:

1. a reproducible native-resolution residual/few-step generator or a versioned
   open adapter and weights;
2. correlation-aware CT noise measurement and blind-region construction;
3. raw/guide boundary remeasurement with calibrated confidence intervals;
4. a complete measurement graph containing both boundaries, endpoints, length,
   width, gaps, order, and adjacency;
5. confidence-weighted diffeomorphic projection with positive-Jacobian and
   inverse-consistency checks;
6. an independent cascaded verifier and local raw-evidence veto;
7. strict improvement over the corresponding no-warp candidate;
8. three-way delivery and an actual raw/measurement fallback;
9. independent physical measurement truth, hallucination hard cases, and
   risk–coverage calibration;
10. cross-scanner, cross-material, and cross-layout external evaluation.

## Release language

Use:

- `measurement-grounded research baseline`;
- `bounded native-canvas structure guidance`;
- `guarded candidate selection`;
- `exact no-warp fallback`;
- `measurement-assist output`.

Do not use without additional evidence:

- `hallucination-free`;
- `guaranteed geometry preservation`;
- `topology-preserving` or `diffeomorphic`;
- `independent verifier`;
- `true 16-bit/HU-preserving`;
- `universal SOTA blind denoising`;
- `metrology-certified`.
