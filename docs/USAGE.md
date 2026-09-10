# Usage guide

[← Project overview](../README.md) · [中文使用指南](USAGE_ZH.md)

Complete installation, execution, configuration, and troubleshooting reference
for the released MeaGuard-CT baseline. Run the commands below from the repository
root after cloning it. The external restoration candidate must be prepared
before running the pipeline.

**On this page:** [Requirements](#requirements) · [Inputs](#input-contract) ·
[Installation](#local-installation) · [Run](#quick-start) · [Docker](#docker) ·
[CLI](#command-line-reference) · [Geometry](#geometry-configuration) ·
[Outputs](#outputs) · [Tests](#testing) · [Reproducibility](#reproducibility) ·
[Hardware](#hardware-guidance) · [Troubleshooting](#troubleshooting) ·
[Limitations](#limitations)

## Requirements

### Software

- Python `3.11` recommended;
- NumPy `2.1.3`;
- SciPy `1.14.1`;
- scikit-image `0.25.2`;
- tifffile `2025.5.10`;
- Pillow `11.1.0`;
- PyTorch `2.7.1` for the CPU environment.

### Execution modes

- **CPU:** complete pipeline, including optional guide training;
- **NVIDIA CUDA:** recommended for repeated automatic-guide experiments;
- **Apple MPS:** available through local Python when PyTorch reports MPS
  support;
- **Docker Desktop on Apple Silicon:** runs the CPU image and does not expose
  NVIDIA CUDA.

The external generator has separate hardware and software requirements and is
outside this repository.

## Input contract

| Input | Required | Contract |
|---|---:|---|
| Raw source | Yes | Two-dimensional, single-channel integer CT image |
| Generated candidate | Yes | PNG, JPEG, or integer TIFF with the same complete field of view |
| Measurement guide | No | Single-channel integer image with exactly the raw source dimensions |
| Geometry profile | No | JSON schema version 1; defaults to `config/reference_geometry.json` |

Recommended filenames:

```text
input/
├── source_16bit.tif
├── generative_candidate.png
└── measurement_guide_16bit.tif    # optional
```

The generated candidate must not be cropped, padded, rotated, annotated, or
reframed. It should retain the complete central block, layer ordering, layer
count, and overall composition. Prompt instructions alone are not a geometry
guarantee; see [`docs/GENERATOR_INTERFACE.md`](GENERATOR_INTERFACE.md).

## Local installation

```bash
git clone https://github.com/YazhouZhu19/meaguard-ct.git
cd meaguard-ct

python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements-cpu.txt
```

Windows PowerShell activation:

```powershell
.venv\Scripts\Activate.ps1
```

## Quick start

### Option A: use a precomputed native-size guide

This is the fastest and most reproducible execution mode:

```bash
python app/run_pipeline.py \
  --source input/source_16bit.tif \
  --generated input/generative_candidate.png \
  --guide input/measurement_guide_16bit.tif \
  --outdir output
```

The guide is never resized. A guide-size mismatch is an error.

### Option B: train the guide for the current image

```bash
python app/run_pipeline.py \
  --source input/source_16bit.tif \
  --generated input/generative_candidate.png \
  --outdir output \
  --blind-iterations 600 \
  --blind-device auto \
  --seed 29
```

`--blind-device auto` selects CUDA first, then Apple MPS when available, and
otherwise CPU.

### Use a custom acquisition profile

```bash
python app/run_pipeline.py \
  --source input/source_16bit.tif \
  --generated input/generative_candidate.png \
  --guide input/measurement_guide_16bit.tif \
  --geometry-config config/my_station_geometry.json \
  --outdir output
```

### Replace pipeline-managed outputs

The output directory must otherwise be empty:

```bash
python app/run_pipeline.py \
  --source input/source_16bit.tif \
  --generated input/generative_candidate.png \
  --guide input/measurement_guide_16bit.tif \
  --outdir output \
  --overwrite
```

`--overwrite` removes only paths managed by this pipeline. Unrelated files are
preserved.

## Docker

### CPU with a precomputed guide

Docker Compose expects the recommended filenames under `input/`:

```bash
docker compose build enhance
docker compose run --rm enhance
```

Compose writes to `output/` and enables `--overwrite` for pipeline-managed
outputs. Archive results you want to retain before starting another Compose run.

### CPU with automatic guide training

```bash
docker compose --profile train-guide run --build --rm enhance-auto-guide
```

### CUDA with automatic guide training

Requirements:

- Linux host;
- NVIDIA GPU and a driver compatible with the CUDA 12.8 runtime;
- NVIDIA Container Toolkit;
- working Docker GPU access.

```bash
docker build -f Dockerfile.cuda -t meaguard-ct:cuda .

docker run --rm --gpus all \
  -v "${PWD}/input:/data/input:ro" \
  -v "${PWD}/output:/data/output" \
  meaguard-ct:cuda \
  --source /data/input/source_16bit.tif \
  --generated /data/input/generative_candidate.png \
  --outdir /data/output \
  --geometry-config /workspace/config/reference_geometry.json \
  --blind-iterations 600 \
  --blind-device cuda \
  --seed 29 \
  --overwrite
```

The CUDA image is based on
`pytorch/pytorch:2.7.1-cuda12.8-cudnn9-runtime`.

## Command-line reference

| Option | Required | Default | Meaning |
|---|---:|---:|---|
| `--source` | Yes | — | Native raw CT image |
| `--generated` | Yes | — | External generated candidate |
| `--guide` | No | — | Precomputed native-size measurement guide |
| `--outdir` | Yes | — | Run output directory |
| `--geometry-config` | No | `config/reference_geometry.json` | Acquisition-layout profile |
| `--blind-iterations` | No | `600` | Per-image guide-training iterations |
| `--blind-device` | No | `auto` | One of `auto`, `cpu`, `cuda`, or `mps` |
| `--seed` | No | `29` | Automatic-guide training seed |
| `--max-generated-aspect-ratio-error` | No | `0.01` | Relative aspect-ratio rejection threshold |
| `--overwrite` | No | Off | Replace only pipeline-managed outputs |

## Geometry configuration

ROI coordinates use `[y0, y1, x0, x1]`; row ranges use `[start, stop]`.
When `scale_coordinates_to_input` is enabled, coordinates and displacement caps
scale independently in x and y from the reference canvas.

Before processing a new scanner layout:

1. copy `config/reference_geometry.json`;
2. set the correct reference width and height;
3. place the left and right body ROIs inside straight, measurable layer bodies;
4. make the top and bottom ranges cover the true endpoints without capturing
   the scanner frame;
5. make `central_lock_roi` cover the complete central block;
6. run representative samples;
7. inspect `AUDIT_measured_structure_overlay.png`;
8. inspect `AUDIT_native_warp_write_mask.png`;
9. verify layer identities, endpoints, borders, and protected regions manually;
10. keep one reviewed profile per stable acquisition station or layout.

The two `*.example.json` profiles document previously observed open and framed
layouts. They are starting points, not universally validated detector presets.
Do not increase displacement caps or bypass aspect-ratio rejection merely to
force a mismatched candidate to run.

## Outputs

```text
output/
├── 01_source_sized_generation/
│   ├── GENERATION_source_sized_<W>x<H>.png
│   ├── GENERATION_source_sized_<W>x<H>_16bit.tif
│   └── size_lock_manifest.json
├── 02_blind_guide/
│   ├── MEASUREMENT_blind_guide_16bit.tif        # when --guide is supplied
│   ├── MEASUREMENT_sota_geometry_blind_16bit.tif # when --guide is omitted
│   └── ... additional automatic-guide artifacts
├── 03_structure_guidance/
│   ├── STRUCTURE_WARP_GUIDED_generated_<W>x<H>.png
│   ├── STRUCTURE_WARP_GUIDED_generated_<W>x<H>_16bit.tif
│   ├── STRUCTURE_WARP_GUIDED_comparison.png
│   ├── AUDIT_measured_structure_overlay.png
│   ├── AUDIT_native_warp_write_mask.png
│   └── native_structure_warp_metrics.json
├── FINAL_enhanced_<W>x<H>.png
├── FINAL_enhanced_<W>x<H>_16bit.tif
└── RUN_MANIFEST.json
```

When the guide is trained automatically, its directory also contains residual
and uncertainty maps, audit images, a model checkpoint, a preview, and the
automatic-guide manifest.

### Output semantics

- `FINAL_enhanced_*.png`: display and visual review;
- `FINAL_enhanced_*_16bit.tif`: normalized uint16 measurement-assist carrier;
- `RUN_MANIFEST.json`: run-level provenance and hashes;
- `native_structure_warp_metrics.json`: candidate and geometry audit evidence;
- overlays and masks: mandatory visual QA for a new geometry profile.

If the external candidate was 8-bit, exporting it to a uint16 container does
not recover detector dynamic range, calibrated attenuation values, or new
physical intensity information.

### Reading the run decision

Inspect these `RUN_MANIFEST.json` fields:

```text
completed
dimensions
guide_origin
size_lock
structure_selection.selected
structure_selection.identity_fallback_used
geometry_audit
invariants
sha256
measurement_warning
```

A completed run means that the software finished its configured checks. It does
not certify physical dimensional accuracy.

## Testing

### Local tests

```bash
python -m unittest discover -s tests -v
```

### Container tests

```bash
docker compose build tests
docker compose run --rm tests
```

The suite covers native-size locking, aspect-ratio rejection, geometry-profile
scaling, blind-guide primitives, monotonic matching, bounded coordinate maps,
protected central/background regions, structure audits, and exact no-warp
fallback behavior.

See [`docs/VALIDATION.md`](VALIDATION.md) for the validation checklist and
private golden-sample hashes.

## Reproducibility

For paper-quality regression experiments:

1. use a pinned CPU or CUDA container;
2. archive the exact raw source, generated candidate, and precomputed guide;
3. preserve the exact geometry profile;
4. preserve all stage manifests and `RUN_MANIFEST.json`;
5. record the source, candidate, guide, configuration, and output hashes;
6. use a separate output directory for every source image;
7. report the selected strength and whether the no-warp fallback was used;
8. retain the audit overlay and writable mask with every reported result.

The automatic-guide path is seed-controlled, but bit-identical neural training
across CPU, CUDA, and MPS is not guaranteed. A frozen precomputed guide is
preferred for exact paper regression experiments.

`config/golden_sample_reference.json` records hashes for the internal accepted
sample. The corresponding industrial data are intentionally not distributed,
so this file is a private-data regression record, not a self-contained public
benchmark.

## Hardware guidance

| Workflow | Suggested hardware | Notes |
|---|---|---|
| Precomputed guide | Modern CPU, 8 GB+ RAM | Deterministic post-generation path |
| Automatic guide on CPU | 8 modern CPU cores, 16 GB RAM | Supported but compute-intensive |
| Automatic guide on CUDA | NVIDIA GPU with 8 GB+ VRAM, 16 GB RAM | Recommended for repeated runs |
| Automatic guide on Apple Silicon | Local MPS-capable PyTorch | Experimental local backend |
| External generator | Model-dependent | Not included in this repository |

For the current `2200 × 1600` project images, observed CPU automatic-guide runs
were approximately 8–15 minutes per image in the previous development
environment. That environment did not record complete hardware metadata, so
this range is historical context, not a benchmark guarantee. Publish measured
hardware, software, median, and percentile timings for paper experiments.

## Troubleshooting

### Generated candidate is rejected for aspect ratio

It probably does not contain the same complete field of view. Regenerate the
candidate with the original composition. Raising the threshold is not a safe
fix for a crop, rotation, or perspective change.

### Guide dimensions do not match

Do not resize the guide. Rebuild it from the same native source image.

### Automatic guide produces no admissible candidate

Check the target ROI, body ROIs, endpoint ranges, source normalization, and
generator composition. The guide stage intentionally fails instead of silently
accepting a candidate that violates its checks.

### Structure stage selects strength zero

This is an expected safety outcome. No configured nonzero warp passed the
current alignment guardrails. The output is the source-sized generated
candidate without structure warping, not the raw image.

### CUDA was requested but is unavailable

Check the NVIDIA driver, NVIDIA Container Toolkit, `--gpus all`, and
`torch.cuda.is_available()`. Apple Silicon cannot run the CUDA image natively.

### Audit mask covers the wrong object

The input layout is outside the current profile. Create and review a new
acquisition-specific geometry profile before interpreting the result.

## Limitations

- The external generator can invent or remove structures.
- Geometry correction cannot make hallucinated content truthful.
- The automatic guide uses a fixed sub-lattice mask and a global image-domain
  noise approximation; it does not model the full CT reconstruction covariance.
- The automatic guide uses a weak low-frequency term from the generated image,
  so it is not an entirely independent verifier.
- Selection uses global SSIM, appearance correlation, and ridge summaries; it
  is not yet a calibrated measurement-risk certificate.
- The current warp has displacement and ordering constraints but no enforced
  positive Jacobian, inverse consistency, or full topology proof.
- Width, spacing, endpoint, and confidence measurements are not all hard
  acceptance constraints in the final warp selector.
- The default geometry assumes two approximately vertical stacks and a central
  block.
- No sinogram, system matrix, detector model, PSF/MTF, or reconstruction
  operator is used.
- No physical `mm/pixel` calibration is provided.
- The output is not validated for medical diagnosis.
- Current evidence comes from a limited project dataset and must not be
  described as universal state-of-the-art performance.
- A result originating from an 8-bit generated candidate remains an 8-bit-origin
  appearance carrier even when stored in a uint16 TIFF container.

## Data and model policy

- No industrial CT image is redistributed by this repository.
- No external generator weights or credentials are included.
- Users are responsible for the license and permitted use of their generator,
  model weights, images, and measurement data.
- Do not commit run manifests containing confidential absolute paths or product
  filenames to a public repository without sanitization.

The historical module name `sota_geometry_blind.py` is retained for workflow
compatibility; it is not a universal SOTA claim. The complete proposed paper
method and remaining work are described in
[Implementation status](IMPLEMENTATION_STATUS.md).

[← Back to the project overview](../README.md)
