# CrackLS315

## Overview

CrackLS315 is a pavement crack segmentation subset released with the DeepCrack benchmark.

- Task: segmentation
- Images: 315
- Images with annotations: 310
- Annotations: 855
- Classes: 1 (crack)
- Annotation format: paired bitmap masks

The dataset contains 315 top-down line-array pavement images (`512x512`, 1 mm ground sampling distance) captured under laser illumination (310 images contain non-empty crack masks and 5 images, `0045-1.bmp`, `0057-1.bmp`, `0076-2.bmp`, `0085-3.bmp`, and `0116-2.bmp`, have empty background masks).

## Source Dataset

- Name: CrackLS315 (DeepCrack)
- Source URL: https://github.com/qinnzou/DeepCrack
- Paper URL: https://ieeexplore.ieee.org/document/8517148
- Paper DOI: 10.1109/TIP.2018.2878966

## Authors

- Qin Zou
- Zheng Zhang
- Qingquan Li
- Xianbiao Qi
- Qian Wang
- Song Wang

## License

Academic research use.

## Repository Links

- Package repo: https://github.com/large-road-damage-datalake/crackls315-segmentation
- Source dataset: https://github.com/qinnzou/DeepCrack

## Package Contents

- METADATA.json
- stats/
- visualizations/
- ABSTRACT.md
- SUMMARY.md
- CITATION.bib
- CITATION.md
- DOWNLOAD.md
- LICENSE.md
