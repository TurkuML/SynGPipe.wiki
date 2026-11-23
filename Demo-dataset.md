## Purpose

The repository includes a demo dataset so users can test the SynGPipe workflow, confirm that the notebook runs, and see the expected input format for tabular clinical data.

The demo dataset contains clinical and imaging-related information from patients who underwent MRI-guided targeted and systematic prostate biopsies. It is intended for demonstration only.

## Variables

| Variable | Description |
|----------|-------------|
| `Age` | Patient age in years. |
| `PSA` | Prostate-specific antigen level measured before MRI (ng/ml). |
| `Volume` | Prostate volume from MRI using the ellipsoid formula (cc). |
| `PIRADS` | Five-point radiologist score (PI-RADS v2.1). |
| `Sig_cancer` | Biopsy result; Gleason score ≥ 7 is treated as clinically significant prostate cancer. |

## Source publications and data licences

The README identifies the following publications as sources for the demo dataset:

1. **Radtke, Jan Philipp et al.** “Prediction of significant prostate cancer in biopsy-naïve men: Validation of a novel risk model combining MRI and clinical parameters and comparison to an ERSPC risk calculator and PI-RADS.” _PLOS ONE_, 14(8), e0221350 (2019). [Article](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0221350). The README identifies the licence as [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
2. **Lee, Seung Soo et al.** “Usefulness of Bi-Parametric Magnetic Resonance Imaging with B=1800 s/Mm² Diffusion-Weighted Imaging for Diagnosing Clinically Significant Prostate Cancer.” _The World Journal of Men's Health_, 38(3), 370–376 (2020). [Article](https://wjmh.org/DOIx.php?id=10.5534/wjmh.190079). The README identifies the data licence as [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
3. **Zhang, Kai et al.** “Distribution of Prostate Imaging Reporting and Data System score and diagnostic accuracy of magnetic resonance imaging-targeted biopsy: comparison of an Asian and European cohort.” _Prostate International_, 7(3), 96–101 (2019). [Article](https://www.sciencedirect.com/science/article/pii/S2287888218300588?via%3Dihub). The README identifies the data licence as [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

Consult the original publications and data repositories for the applicable source-data terms.

## Important limitations

> **The demo dataset is not intended for clinical research or diagnostic use within this repository.** Users interested in detailed analyses should refer to the original publications.

The demo dataset is **not covered by the SynGPipe Apache 2.0 software licence**. It remains subject to the licences and terms of its original sources.