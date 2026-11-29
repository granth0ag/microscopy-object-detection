# Microscopy Object Detection

A PyTorch research project on localizing **small cell patches and foci** in microscopy images. It asks whether combining local features at different receptive-field sizes improves bounding-box localization when annotated images are limited.

The baseline uses a pretrained **ViT-S/16**, a **Simple Feature Pyramid**, and a **YOLOv8 detection head**. The neck ablations compare a single receptive field with multi-receptive-field refinement (MRFP), including variants that use switchable atrous convolution (SAC) to mix features from different dilation rates. [Detector architecture](docs/ARCHITECTURE.md) · [MRFP variants and commands](docs/MRFP_ABLATIONS.md)

## Validation results

| Task | Evaluation | Baseline AP@0.50 | MRFP AP@0.50 | Change |
| --- | --- | ---: | ---: | ---: |
| Cell patches | Seed 42, 5 validation images, best checkpoints | 45.30% | 47.59% | +2.29 pp |
| Foci | Mean over seeds 42, 43, and 44 | 78.84% | 80.47% | +1.63 pp |

The cell-patch comparison kept the ViT backbone fixed and added the original dense residual MRFP neck. Its best-checkpoint COCO AP rose by 0.04 percentage points, while AR@100 fell by 0.23 points. The foci comparison improved mean AP@0.50:0.95 by 0.83 points, while mean AP for small objects fell by 0.83 points. Both are preliminary validation results.

[Cell run settings and full metrics](docs/CELL_NOTEBOOK_RESULTS.md) · [Kaggle notebook](https://www.kaggle.com/code/granthag/vit-foci?scriptVersionId=374856046) · [Foci per-seed results](docs/EXPERIMENTS.md#virus-patch-detection)

## Run the experiments

```bash
git clone https://github.com/granth0ag/microscopy-object-detection.git
cd microscopy-object-detection
python -m pip install -r requirements.txt
```

The microscopy images are available separately from the code. Prepare the task you want to run using the corresponding raw data.

| Task | Dataset flag | Preparation |
| --- | --- | --- |
| Cell patches | `--dataset foci_cell` | Run `python prepare_foci_cell.py --raw-root /path/to/Foci_Dataset --val-size 5 --seed 42` on the folder containing `cell_Pic1/` and `Xml_cell/`. |
| Foci | `--dataset foci` | Place `JPEGImages/JPEGImages/` and `Virus_anno/Annotations/` under `data/foci_raw/`, then run `python prepare_foci.py`. |

After preparing the data, run the matching profile. Each profile trains its variants and evaluates the saved checkpoints.

```bash
# Cell baseline and original dense residual MRFP, seed 42
python run_isolated.py --profile cell-notebook

# Foci baseline and three dense neck ablations, seeds 42, 43, and 44
python run_isolated.py --profile foci-current
```

Use `--dry-run` to preview a profile or `--eval-only` to evaluate existing checkpoints. The FOCI runner uses the prepared split when invoked with `--skip-prepare`. [Run profiles and inference examples](docs/ISOLATED_RUNS.md) · [Kaggle setup for cell ablations](docs/MRFP_ABLATIONS.md#complete-kaggle-cell-run)

## Data and prior work

The microscopy datasets and task definitions are credited to A. Singh et al., *Automatic Detection of Virus Infection Patterns in Foci Images Using Switchable Convolutions* (IEEE Access, 2024), and A. Singh and S. Mukherjee, [*Detection of Virus and Small Cell Patches in Foci Images Using Switchable Convolution and Feature Pyramid Networks*](https://arxiv.org/abs/2605.22290).

Earlier general detection experiments are documented in the [VOC and African Wildlife benchmarks](docs/LEGACY_BENCHMARKS.md).
