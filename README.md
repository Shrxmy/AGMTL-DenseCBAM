# AGML-DenseCBAM

**Attention-Guided Multi-task Learning for Temporomandibular Disorder Classification in Panoramic Radiographs under Simulated Clinical Artifacts**

Undergraduate thesis, Department of Computer Science, College of Information and Computing Sciences, University of Santo Tomas, Manila, Philippines (2026).

## Authors

- Aasen Sofia P. Abelardo
- Matthew Benedict U. Aquino
- Den Mar F. Balingit
- Joevanni Paulo T. Gumban

**Adviser:** Prof. Donata D. Acula

## Abstract

Temporomandibular joint (TMJ) regions in panoramic radiographs can be degraded by patient motion, noise, and metal objects, yet the closest published Normal-versus-Subluxation classifier was evaluated on images already accepted for interpretation. This study developed **AGML-DenseCBAM**, an attention-guided multi-task model. It applies a Convolutional Block Attention Module (CBAM) to DenseNet201 features on its primary path and adds an auxiliary head that recognizes the generated image condition. The model was compared with a reconstructed attention-based DenseNet201 benchmark on 3,002 audited images over five matched folds, under a clean scenario and a controlled synthetic artifact-mix of motion blur, Gaussian noise, and metal streaks.

Under the artifact-mix, mean accuracy was 90.27% for the proposed model and 88.94% for the benchmark, and mean F1-score was 91.15% and 89.89%. The paired differences were +1.33 points for accuracy (p = .011) and +1.26 points for F1-score (p = .014). None of the ten one-sided paired t-tests met the Bonferroni threshold of .005. The auxiliary head recognized blur and noise almost perfectly but often confused unaltered images with metal streaks.

> This is a research prototype. It has not been clinically validated and must not be used for diagnosis.

## Method at a glance

![System architecture](docs/figures/architecture.png)

| Case | Model | Training images |
|---|---|---|
| C1 | Benchmark (attention-based DenseNet201) | Clean |
| C2 | Benchmark (attention-based DenseNet201) | Artifact-mix |
| C3 | AGML-DenseCBAM | Clean |
| C4 | AGML-DenseCBAM | Artifact-mix |

- **Data:** 3,425 labeled TMJ images from the source study; a SHA-256 audit removed duplicates and conflicting labels, leaving 3,002 unique images (1,359 Normal, 1,643 Subluxation).
- **Evaluation:** five stratified folds, the same for every case; each image is tested exactly once.
- **Proposed model:** DenseNet201 → CBAM → Normal/Subluxation, plus an auxiliary head that predicts the generated condition (none, motion blur, Gaussian noise, metal streak). Loss = 1.0 × primary + 0.3 × auxiliary.
- **Statistics:** one-sided paired t-tests on fold differences, read against a Bonferroni threshold of .05/10 = .005.

## Results (Final V2)

Five-fold mean ± SD, in percent.

| Metric | C1 | C2 | C3 | C4 |
|---|---:|---:|---:|---:|
| Accuracy | 89.21 ± 2.20 | 88.94 ± 1.00 | 89.44 ± 1.57 | 90.27 ± 1.44 |
| Precision | 90.93 ± 3.42 | 89.95 ± 1.88 | 90.88 ± 1.67 | 90.85 ± 2.15 |
| Recall | 89.29 ± 1.84 | 89.90 ± 2.59 | 89.71 ± 1.44 | 91.48 ± 1.27 |
| Specificity | 89.11 ± 4.35 | 87.79 ± 2.66 | 89.11 ± 2.03 | 88.82 ± 2.83 |
| F1-score | 90.07 ± 1.96 | 89.89 ± 1.00 | 90.29 ± 1.44 | 91.15 ± 1.26 |

- No primary comparison reached the .005 threshold, so the results do not establish that the proposed model is better than the benchmark.
- The C4 auxiliary head identified the generated condition with 80.67% accuracy.
- In a supplementary test on the saved models, the cases trained with generated conditions (C2, C4) kept their accuracy far better under strong blur and noise.

A disclosed follow-up (V3) changed the training recipe for all four cases. It raised both models by a similar amount and does not replace Final V2; see the [technical notes](docs/TECHNICAL_NOTES.md#versions).

## Repository structure

```text
scripts/             Command-line tools: dataset folds, training, analysis, Grad-CAM, degradation test
scripts/pipeline/    Core modules: data, artifacts, models, training, evaluation
notebooks/           Walkthroughs of the system architecture and the Final V2 trainer
tests/               Unit tests
docs/                Guide, technical notes, code walkthrough and architecture figures
base/                The source study's released code, kept for reference
results/             SHA-256 checksums of the saved results (the results themselves are not in Git)
```

The images (`data/`, `data_5_fold/`), saved models and results, and the manuscript (`paper/`) are not included in this repository.

## Getting started

Requirements: Python 3.13 and an NVIDIA GPU are recommended. The experiments ran in WSL2 with TensorFlow 2.21.

```bash
pip install -r requirements.txt
python -m unittest discover -s tests
```

Build the folds, train one case, and analyze the four finished cases:

```bash
python scripts/make_5fold_dataset.py --help
python scripts/run_case_5fold_isolated.py --folds_root data_5_fold \
  --output_dir results/new_run/proposed_artifact_mix \
  --model_type proposed --scenario artifact_mix
python scripts/analyze_chapter4.py --results_root results/new_run
```

Use `--model_type benchmark` or `--scenario clean` for the other cases. The [guide](docs/GUIDE.md) lists every script and how to verify the saved results.

## Documentation

| Document | Contents |
|---|---|
| [Guide](docs/GUIDE.md) | How to run every script and check the saved results |
| [Technical notes](docs/TECHNICAL_NOTES.md) | Data, models, versions, results and limitations |
| [System architecture](docs/SYSTEM_ARCHITECTURE.md) | The six-module architecture figures from the manuscript |
| [Code walkthrough](docs/CODE_WALKTHROUGH.md) | The key code, explained module by module |

## Limitations

- Patient independence across folds is not established, because patient identifiers were unavailable.
- The generated artifacts are synthetic and may not match real clinical degradation.
- Grad-CAM maps are qualitative and were not checked against expert annotations.

## Citation

```bibtex
@thesis{abelardo2026agml,
  title  = {Attention-Guided Multi-task Learning for Temporomandibular Disorder Classification in Panoramic Radiographs under Simulated Clinical Artifacts},
  author = {Abelardo, Aasen Sofia P. and Aquino, Matthew Benedict U. and Balingit, Den Mar F. and Gumban, Joevanni Paulo T.},
  school = {University of Santo Tomas},
  type   = {Undergraduate thesis},
  address = {Manila, Philippines},
  year   = {2026}
}
```

## Data and source study

The TMJ images and the benchmark design come from Sancar et al. (2026), "An attention-based transfer learning model for diagnosing subluxation in temporomandibular joint panoramic radiographs," *Scientific Reports* 16, 1282. The data and the source study's code are not redistributed here, and their inclusion in a local copy does not grant permission to reuse or publish them.
