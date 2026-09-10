<div align="center">

# MeaGuard-CT

**Only Enhance What Can Be Verified**<br>
Measurement-Grounded Selective Generative Restoration for Industrial CT

*Cleaner appearance. Native-size output. Auditable structure guidance.*

[![Tests](https://github.com/YazhouZhu19/meaguard-ct/actions/workflows/ci.yml/badge.svg)](https://github.com/YazhouZhu19/meaguard-ct/actions/workflows/ci.yml)
![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Status: research baseline](https://img.shields.io/badge/Status-research_baseline-0F766E)

[Quick start](#quick-start) · [Pipeline](#how-it-works) · [Usage guide](docs/USAGE.md) · [中文指南](docs/USAGE_ZH.md) · [Paper methodology](docs/PAPER_PROBLEM_AND_METHOD_ZH.md)

</div>

---

MeaGuard-CT enhances industrial CT images containing thin, measurable lamella
structures. It combines an externally generated restoration candidate with
measurements from a blind-denoised guide, applies bounded coordinate corrections,
and exports source-sized images with a record of every selection decision.

> **Current release:** the reproducible engineering baseline behind the accepted
> project result. Supply a generated candidate with `--generated`; the generator,
> its weights, and industrial CT data are not bundled. The full paper method is
> in development. [See implementation status →](docs/IMPLEMENTATION_STATUS.md)

## Why this project?

A cleaner CT image can still have shifted boundaries, shortened layers, or
incorrect gaps. Those changes matter when the image is used to inspect lengths
and widths.

The project asks: **How can generative restoration improve appearance while
keeping structural changes grounded in evidence from the input?**

| Capability | What the released baseline does |
|---|---|
| **Native-size output** | Locks the generated candidate to the source canvas before geometry processing; rejects aspect-ratio mismatch above 1% by default. |
| **Measurement-guided correction** | Measures ridge paths, endpoints, widths, and spacing; matches layers in order and evaluates small two-axis warps. |
| **Protected regions** | Keeps the configured central block and pixels outside the writable mask unchanged from the size-locked generation. |
| **Auditable selection** | Records candidate metrics, overlays, masks, and hashes; returns the exact no-warp generation when no nonzero candidate passes. |

## Quick start

You need a **raw CT image** and a **generated restoration candidate** showing the
same complete field of view. An existing native-size measurement guide is
optional. See the [generator input contract](docs/GENERATOR_INTERFACE.md).

### 1. Install

Python **3.11** is recommended. The following installs the CPU environment:

```bash
git clone https://github.com/YazhouZhu19/meaguard-ct.git
cd meaguard-ct

python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements-cpu.txt
```

For Windows activation and other environments, see the
[installation guide](docs/USAGE.md#local-installation).

### 2. Prepare your inputs

```text
input/
├── source_16bit.tif              # Raw single-channel CT image
├── generative_candidate.png     # External restoration, same field of view
└── measurement_guide_16bit.tif   # Optional: same dimensions as the source
```

The default geometry profile targets **two approximately vertical lamella
stacks separated by a central block**, with a `2200 × 1600` reference canvas.
For a different acquisition layout, [configure the geometry profile](#new-acquisition-layouts)
before running.

### 3. Run

**Build a measurement guide automatically** from the current image:

```bash
python app/run_pipeline.py \
  --source input/source_16bit.tif \
  --generated input/generative_candidate.png \
  --outdir output/run_001 \
  --blind-iterations 600 \
  --blind-device auto \
  --seed 29
```

`auto` selects CUDA, then Apple MPS, then CPU when available. Automatic guide
training runs per image; reusing a reviewed guide for the same source image
avoids that training step.

<details>
<summary><strong>Already have a measurement guide? Use this faster path.</strong></summary>

The guide must have exactly the source dimensions; the pipeline never resizes it.

```bash
python app/run_pipeline.py \
  --source input/source_16bit.tif \
  --generated input/generative_candidate.png \
  --guide input/measurement_guide_16bit.tif \
  --outdir output/run_001
```

</details>

<details>
<summary><strong>Prefer Docker? Run the CPU workflow.</strong></summary>

With all three recommended input files in place:

```bash
docker compose build enhance
docker compose run --rm enhance
```

To train the guide automatically from the source and generated candidate:

```bash
docker compose --profile train-guide run --build --rm enhance-auto-guide
```

Compose writes to `output/` and enables `--overwrite` for pipeline-managed
outputs. See the [Docker guide](docs/USAGE.md#docker) for the CUDA container.

</details>

Use a new output directory for each run. For intentional reruns, `--overwrite`
replaces pipeline-managed outputs while preserving unrelated files.

### 4. Review the result

| Artifact | Use |
|---|---|
| `FINAL_enhanced_<W>x<H>.png` | View the final enhancement at the source dimensions. |
| `FINAL_enhanced_<W>x<H>_16bit.tif` | Store the normalized uint16 measurement-assist image. |
| `RUN_MANIFEST.json` | Check dimensions, input/output hashes, selected strength, and fallback status. |
| `03_structure_guidance/AUDIT_*.png` | Inspect measured structures and the writable mask, especially for new layouts. |

A uint16 export of an 8-bit generated image does not recover original detector
dynamic range. A successful run reports software checks, not certified physical
accuracy. [Output definitions and manifest fields →](docs/USAGE.md#outputs)

## How it works

```mermaid
flowchart TD
    raw["Raw CT · native canvas"] --> guide["Blind-denoised measurement guide"]
    proposal["External generated candidate"] --> lock["Immediate source-size lock"]
    lock -.->|"Weak low-frequency prior for automatic guide"| guide
    guide --> measure["Measure ridges, paths, endpoints, widths and gaps"]
    lock --> candidates["No-warp + bounded two-axis warp candidates"]
    measure --> candidates
    candidates --> select["Check appearance, ridge alignment and writable region"]
    select --> output["Selected image + metrics + provenance"]

    classDef evidence fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E;
    classDef appearance fill:#F0FDFA,stroke:#0D9488,color:#134E4A;
    classDef decision fill:#FFF7ED,stroke:#EA580C,color:#7C2D12;
    class raw,guide,measure evidence;
    class proposal,lock,candidates appearance;
    class select,output decision;
```

The size-locked generated image carries the final appearance. The raw image and
guide supply coordinate evidence. A precomputed guide bypasses guide training.

Default warp strengths are `0.12, 0.16, 0.20, 0.24`, with a reference displacement
cap of `5 px` per axis **before** multiplication by strength. The current selector
chooses the highest-scoring eligible nonzero candidate. If none qualifies, it
returns the exact size-locked generation.

**No-warp fallback** means retaining the generated image without structure
warping; it does not return the raw CT. The current checks do not yet require
strict improvement over the no-warp result on every measurement axis.

[Method details →](docs/METHOD.md) · [Validation protocol →](docs/VALIDATION.md)

## New acquisition layouts

Resolution changes are handled by coordinate scaling. Changes in pose, framing,
or object topology require a reviewed geometry profile.

1. Copy [reference_geometry.json](config/reference_geometry.json), or start from
   the [open](config/open_layout_2200x1600.example.json) /
   [framed](config/framed_layout_2200x1600.example.json) layout examples.
2. Set the body ROIs, endpoint ranges, and central-block protection region.
3. Pass `--geometry-config config/my_station_geometry.json` and review the
   measurement overlay and write mask on representative samples.

Example profiles are starting points. Keep one reviewed profile for each stable
acquisition layout. [Configuration walkthrough →](docs/USAGE.md#geometry-configuration)

## Hardware at a glance

| Workflow | Suggested setup |
|---|---|
| Reuse a precomputed guide | Modern CPU, 8 GB+ RAM |
| Train the guide on CPU | 8 modern CPU cores, 16 GB RAM |
| Train the guide on CUDA | NVIDIA GPU with 8 GB+ VRAM, 16 GB RAM |
| Train the guide on Apple Silicon | Local MPS-capable PyTorch; experimental backend |

Docker Desktop on Apple Silicon uses the CPU workflow. The external generator
has its own requirements. These are planning suggestions, not measured minimums.
[Environment and hardware details →](docs/USAGE.md#hardware-guidance)

## Research status

The manuscript is **in preparation**. This release is a measurement-assist
research baseline.

| Available now | Planned for the full paper |
|---|---|
| External candidate input and native-size lock | Integrated high-bit-depth generator |
| Per-image blind guide and geometric measurements | Correlation-aware blind regions and calibrated boundary uncertainty |
| Bounded warp, protected regions, and no-warp fallback | Diffeomorphic projection and strict improvement over no-warp candidates |
| Metrics, overlays, masks, and run manifests | Independent verification, risk–coverage calibration, and three-way delivery |

The current geometry checks share measurement code; the automatic guide also
uses a weak generated-image prior. They are not an independent verifier.
Widths, gaps, and endpoints are measured, but are not all hard acceptance gates.
A bounded warp cannot establish the truth of invented or missing structures,
and no topology or physical measurement guarantee is claimed.

[Full implementation matrix →](docs/IMPLEMENTATION_STATUS.md) ·
[Known limitations →](docs/USAGE.md#limitations)

## Documentation

| I want to… | Read |
|---|---|
| Install, run, configure, or troubleshoot | [English usage guide](docs/USAGE.md) · [中文使用指南](docs/USAGE_ZH.md) |
| Understand the released algorithm | [Method and implementation](docs/METHOD.md) |
| Prepare or integrate a generator | [Generator interface](docs/GENERATOR_INTERFACE.md) |
| Reproduce and audit a result | [Validation](docs/VALIDATION.md) · [Reproducibility](docs/USAGE.md#reproducibility) |
| Check which paper components are implemented | [Implementation status](docs/IMPLEMENTATION_STATUS.md) |
| Explore the research formulation | [Problem and proposed method · 中文](docs/PAPER_PROBLEM_AND_METHOD_ZH.md) |
| Plan experiments and ablations | [Full paper methodology · 中文](docs/PAPER_METHODOLOGY_ZH.md) |
| Review related work | [Restoration research trends · 中文](docs/RELATED_WORK_TRENDS_ZH.md) |

## Development

```bash
# Local regression tests
python -m unittest discover -s tests -v

# The same suite in Docker
docker compose build tests
docker compose run --rm tests
```

The suite checks native dimensions, aspect-ratio rejection, geometry scaling,
ordered matching, bounded maps, protected regions, and exact no-warp fallback.

Code lives in [app/](app/), acquisition profiles in [config/](config/), and
regression tests in [tests/](tests/).
See [CONTRIBUTING.md](CONTRIBUTING.md) before contributing.

## Citation and license

<details>
<summary><strong>Cite the research software (BibTeX)</strong></summary>

```bibtex
@misc{meaguardct2026,
  title  = {Only Enhance What Can Be Verified: Measurement-Grounded Selective
            Generative Restoration for Industrial CT},
  year   = {2026},
  note   = {Manuscript in preparation and research software},
  url    = {https://github.com/YazhouZhu19/meaguard-ct}
}
```

Publication and author metadata will be updated with the manuscript.

</details>

**License:** not yet selected; all rights reserved until a license is added.
Industrial images, generated candidates, checkpoints, and runtime outputs are
excluded from Git. [Data and model policy →](docs/USAGE.md#data-and-model-policy)
