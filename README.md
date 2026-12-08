# HAVDet: Adaptive UAV Object Detection Guided by Flight Height and Viewing Angle

## Overview

HAVDet is an adaptive UAV object detection method guided by flight height and viewing angle. By incorporating flight-state information into the detection framework, HAVDet enables adaptive feature representation, object scale perception, and localization regression under varying aerial observation conditions, thereby improving object detection performance across diverse flight states.

This repository currently provides the dataset resources used in the experiments of HAVDet to enhance research transparency and reproducibility. Following the formal publication of the paper, we will further update this repository and make additional research resources available.

## Datasets

Two publicly available UAV object detection datasets, **SeaDronesSee V2** and **PeopleOnGrass (POG)**, are employed to evaluate the proposed method under different flight states and scene conditions.

### SeaDronesSee V2

SeaDronesSee is a maritime UAV vision benchmark designed for search and rescue applications. It provides aerial images, object detection annotations, and associated flight-state metadata captured under varying flight heights and viewing angles.

In this study, RGB images with complete flight height and viewing angle information are selected for experimental evaluation. Five object categories are considered: Swimmer, Boat, Jetski, Life-Saving Appliances, and Buoy.

- [Official dataset website](https://seadronessee.cs.uni-tuebingen.de/dataset)
- [Official GitHub repository](https://github.com/Ben93kie/SeaDronesSee)
- [Original publication](https://doi.org/10.1109/WACV51458.2022.00374)

### PeopleOnGrass (POG)

PeopleOnGrass is an aerial person detection dataset that provides RGB images, bounding-box annotations, and detailed UAV metadata, including flight height and camera viewing angle.

POG is employed as an additional benchmark to evaluate the applicability of HAVDet in terrestrial scenes under varying aerial observation conditions.

- [Official dataset website](https://uni-tuebingen.de/fakultaeten/mathematisch-naturwissenschaftliche-fakultaet/fachbereiche/informatik/lehrstuehle/kognitive-systeme/projects/avalon/)
- [Original publication](https://doi.org/10.1109/ICAR53236.2021.9659357)

## Dataset Statistics

The experimental dataset subsets are summarized below.

| Dataset | Modality | Classes | Train | Val | Test | Purpose |
|:---|:---:|:---:|---:|---:|---:|:---|
| SeaDronesSee V2 | RGB | 5 | 5800 | 1030 | 2111 | Main benchmark |
| PeopleOnGrass (POG) | RGB | 1 | 2496 | 396 | — | Cross-scene evaluation |

| Dataset | Training Height (m) | Validation Height (m) | Absolute Viewing Angle (°) |
|:---|:---:|:---:|:---:|
| SeaDronesSee V2 | 5.60–120.49 | 4.90–131.99 | 0–90 |
| PeopleOnGrass (POG) | 4.70–103.10 | 5.10–101.20 | 0–90 |

## Dataset Organization

The `Datasets` directory provides the object detection annotations and corresponding flight-state metadata for the experimental subsets.

- **labels/**: Object detection annotations in YOLO format.
- **metadata/**: Split-specific image identifiers and associated flight height and viewing angle information.

The metadata files specify the exact image membership of the experimental subsets, allowing researchers to reconstruct the dataset splits using the original images.

## Data Availability and Evaluation Protocol

The original RGB images are not redistributed in this repository and should be downloaded directly from the respective official dataset websites.

The ground-truth object detection annotations of the official SeaDronesSee test set are withheld by the dataset providers. The POG dataset version used in this study does not contain a separate test split.

Accordingly, the detection performance reported in the current study is based on the corresponding validation sets. The SeaDronesSee test subset is documented for dataset transparency and reproducibility, rather than as an independently evaluated benchmark in this study.

All original dataset resources remain subject to their respective licenses and terms of use.

## References

Please cite the following original publications when using these datasets.

**[1] SeaDronesSee**

L. A. Varga, B. Kiefer, M. Messmer, and A. Zell, “SeaDronesSee: A Maritime Benchmark for Detecting Humans in Open Water,” in *Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision (WACV)*, 2022, pp. 2260–2270.

DOI: [10.1109/WACV51458.2022.00374](https://doi.org/10.1109/WACV51458.2022.00374)

**[2] PeopleOnGrass (POG)**

B. Kiefer, M. Messmer, and A. Zell, “Diminishing Domain Bias by Leveraging Domain Labels in Object Detection on UAVs,” in *2021 20th International Conference on Advanced Robotics (ICAR)*, 2021, pp. 523–530.

DOI: [10.1109/ICAR53236.2021.9659357](https://doi.org/10.1109/ICAR53236.2021.9659357)

## Acknowledgments

We sincerely thank the original dataset authors and the Cognitive Systems Group at the University of Tübingen for collecting, annotating, and publicly releasing these valuable UAV vision datasets.
