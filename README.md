[![arXiv](https://img.shields.io/badge/arXiv-2610.35682-b31b1b)](https://arxiv.org/abs/2610.35682)
[![Dataset License](https://img.shields.io/badge/Dataset%20License-CC%20BY--NC--SA%204.0-lightgrey)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
[![Dataset](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-MAD22--PS-yellow)](https://huggingface.co/datasets/DiogoJPaulo/MAD22-PS)

# MAD22-PS: A Print-Scan Benchmark for Single-Image Morphing Attack Detection

This is the official repository of the paper ["Printed and Scanned: Exposing the Fragility of Single-Image Morphing Attack Detectors under Print-Scan Degradation"](https://arxiv.org/abs/2610.35682), accepted at **IEEE FG 2027**.

**The dataset is hosted on Hugging Face: [MAD22-PS](https://huggingface.co/datasets/DiogoJPaulo/MAD22-PS).**

---

## Overview

Single-image morphing attack detectors (S-MAD) are mostly benchmarked on digital images. In some passport application workflows, however, the applicant's photograph is printed and re-scanned before any detector sees it.

**MAD22-PS** is a paired print-scan counterpart of the SYN-MAD 2022 benchmark (MAD22), extended with MorDIFF morphs. Every bona fide and morphed image was physically printed, then scanned with **two scanners** at **300 and 600 DPI**. We use it to evaluate eight S-MAD detectors trained only on digital data, and four face recognition (FR) systems.

![Print-scan acquisition and evaluation pipeline](images/PS.jpg)

<p align="center"><em>Print-scan acquisition and evaluation pipeline.</em></p>

### Main findings

* **Detection collapses after print-scanning.** Average EER rises from 11.00% to 41.85% (600 DPI) and 41.72% (300 DPI).
* **Good digital results do not predict robustness.** FD-MAD, second best on digital images, goes from 5.10% to 77.51% EER.
* **Resolution barely matters; the morphing algorithm does.** The 300 and 600 DPI averages differ by 0.13 percentage points, while MorDIFF morphs go from 5.78% to 60.73% EER.
* **The attacks still work.** Print-scanned morphs remain highly effective against all four FR systems.

---

## Dataset

| Subset | Acquisition conditions | Bona fide | Morphs | Images |
|---|:---:|:---:|:---:|:---:|
| Digital (reference, not redistributed here) | 1 | 204 | 5,483 | 5,687 |
| **Print-scan (MAD22-PS release)** | 4 | 204 | 5,483 | **22,748** |

Bona fide and morph counts are per acquisition condition. The four print-scan conditions are:

| Scanner | 300 DPI | 600 DPI |
|---|:---:|:---:|
| Konica Minolta bizhub C250i (primary) | ✓ | ✓ |
| Konica Minolta bizhub C450i (cross-scanner check) | ✓ | ✓ |

**Morphing algorithms**

* **Image level:** OpenCV, FaceMorpher, WebMorph
* **Representation level:** MIPGAN-I, MIPGAN-II, MorDIFF

### Acquisition

* **Printer:** Xerox PrimeLink C9065, 180 g/m² glossy photo paper, default color management profile
* **Print size:** 70 × 100 mm, four photographs per A4 sheet
* **Scans:** 24-bit RGB, stored without lossy compression
* **Post-processing:** automatic detection, cropping and residual rotation correction. No denoising, sharpening or contrast enhancement was applied.

Each print-scanned image keeps the **filename and extension of its digital source**, so the pairs can be matched directly.

<p align="center"><img src="images/visual_comparison.jpg" width="480" alt="Digital and print-scanned versions of the same image, with absolute difference maps"></p>

<p align="center"><em>The same image in digital form and after print-scanning (PS300, PS600), with absolute difference maps.</em></p>

### Access and download

Access is **gated**. Log in to Hugging Face, open the [dataset page](https://huggingface.co/datasets/DiogoJPaulo/MAD22-PS), and submit the access form with your name, affiliation, institutional email and intended research purpose. The form also asks you to confirm the original MAD22 and MorDIFF terms and to cite the paper.

Once you have access:

```bash
pip install -U huggingface_hub
hf auth login
hf download DiogoJPaulo/MAD22-PS --repo-type dataset --local-dir data/MAD22-PS
```

```
MAD22-PS/
├── C250i/
│   ├── 300dpi/
│   │   ├── BonaFide/
│   │   ├── FaceMorpher/
│   │   ├── MIPGAN_I/
│   │   ├── MIPGAN_II/
│   │   ├── Mordiff/
│   │   ├── OpenCV/
│   │   └── Webmorph/
│   └── 600dpi/
│       └── ...
├── C300i/
│   └── 300dpi/
│       └── ...
└── C450i/
    ├── 300dpi/
    │   └── ...
    └── 600dpi/
        └── ...
```

The digital images are **not** included. To reproduce the digital reference results, obtain them from the original sources:

* **MAD22** (bona fide, OpenCV, FaceMorpher, WebMorph, MIPGAN-I/II): request by email, following the instructions at [marcohuber/SYN-MAD-2022](https://github.com/marcohuber/SYN-MAD-2022)
* **MorDIFF**: request through the link at [naserdamer/MorDIFF](https://github.com/naserdamer/MorDIFF)

---

## Results

### S-MAD detection

EER (%, lower is better), averaged over the six morphing algorithms, on the C250i scanner. All detectors were trained only on digital data (SMDD).

| Detector | Digital | PS600 | PS300 |
|---|:---:|:---:|:---:|
| MixFaceNet-MAD | 12.83 | 36.83 | 31.21 |
| Inception-MAD | 9.66 | 31.25 | 33.99 |
| OrthoMAD | 8.70 | 32.78 | 30.38 |
| PCA-MAD | 26.82 | 60.03 | 63.60 |
| MADation (ViT-B) | 11.89 | 53.56 | 56.16 |
| MADation (ViT-L) | 11.95 | 35.59 | 34.45 |
| FD-MAD | 5.10 | 77.51 | 75.58 |
| **SelfMAD++** | **1.06** | **7.27** | **8.41** |
| *Average* | *11.00* | *41.85* | *41.72* |

An EER above 50% means that the detector tends to rank morphs as more bona fide than the real bona fide images.

### By morphing algorithm

EER (%), averaged over the eight detectors, on the C250i scanner.

| Acquisition | OpenCV | FaceMorpher | WebMorph | MIPGAN-I | MIPGAN-II | MorDIFF |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Digital | 9.26 | 0.70 | 15.33 | 18.11 | 16.83 | 5.78 |
| PS600 | 22.52 | 25.90 | 37.06 | 53.33 | 51.56 | 60.73 |
| PS300 | 22.85 | 24.12 | 39.06 | 52.40 | 50.61 | 61.29 |

### Across scanners

Average EER (%) over all detectors and morphing algorithms. The digital reference is 11.00%.

| Scanner | PS300 | PS600 |
|---|:---:|:---:|
| C250i | 41.72 | 41.85 |
| C450i | 39.78 | 38.96 |

The full per-detector results and the FR vulnerability analysis (CurricularFace, ElasticFace, MagFace, ArcFace) are in the [paper](https://arxiv.org/abs/2610.35682).

---

## License and Terms of Use

* **MAD22-PS.** The print-scanned images are released under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): non-commercial use only, with attribution, and adaptations must be shared under the same license. Access is through the form on the [Hugging Face dataset page](https://huggingface.co/datasets/DiogoJPaulo/MAD22-PS).
* **Source data.** The bona fide images come from the [Face Research Lab London (FRLL) set](https://figshare.com/articles/dataset/Face_Research_Lab_London_Set/5047666), released under CC BY 4.0. The morphs come from [MAD22](https://github.com/marcohuber/SYN-MAD-2022) and [MorDIFF](https://github.com/naserdamer/MorDIFF), both released under CC BY-NC-SA 4.0. We printed, re-scanned, cropped and rotation-corrected these images.
* **Source terms still apply.** In particular, MorDIFF is restricted to research purposes and may not be used for product development or product competitions (including NIST FRVT MORPH).

The images are derived from photographs of real people who consented to research use. MAD22-PS is intended for research on morphing attack detection. Do not use it to identify the participants or to create or improve attacks on identity documents.

---

## Citation

If you use MAD22-PS, please cite:

```bibtex
@misc{paulo2026printed,
  title={Printed and Scanned: Exposing the Fragility of Single-Image Morphing Attack Detectors under Print-Scan Degradation},
  author={Paulo, Diogo J. and Proen{\c{c}}a, Hugo and Neves, Jo{\~a}o C.},
  year={2026},
  eprint={2610.35682},
  archivePrefix={arXiv},
  primaryClass={cs.CV},
  url={https://arxiv.org/abs/2610.35682},
  note={Accepted at IEEE FG 2027}
}
```

Please also cite the source datasets:

```bibtex
@inproceedings{huber2022synmad,
  title={{SYN-MAD} 2022: Competition on Face Morphing Attack Detection Based on Privacy-aware Synthetic Training Data},
  author={Huber, Marco and Boutros, Fadi and Luu, Anh Thi and Raja, Kiran and Ramachandra, Raghavendra and Damer, Naser and others},
  booktitle={IEEE International Joint Conference on Biometrics (IJCB)},
  pages={1--10},
  year={2022}
}

@article{damer2023mordiff,
  title={{MorDIFF}: Recognition Vulnerability and Attack Detectability of Face Morphing Attacks Created by Diffusion Autoencoders},
  author={Damer, Naser and Fang, Meiling and Siebke, Patrick and Kolf, Jan Niklas and Huber, Marco and Boutros, Fadi},
  journal={arXiv preprint arXiv:2302.01843},
  year={2023}
}
```
