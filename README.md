# Hydraulic Oil Leakage Dataset

A high-resolution instance segmentation dataset for hydraulic flange minor oil leakage detection and temporal monitoring, constructed for the paper:

> **YOLO26-PA-IMBE: Two-stage segmentation and mask evolution for distinguishing active minor oil leakage from residual stains**  
> Jing Yao, Zhenyu Yang, Kedi Tong, Yanan Li, Shaomeng Gu\*, Pei Wang, Shuai Yang, Yupeng Wang  
> *School of Mechanical Engineering, Yanshan University, Qinhuangdao 066004, China*  
> (\*Corresponding author: `shaomenggu@ysu.edu.cn`)

## 1. Dataset Overview

The dataset comprises **2,430 native $4024 \times 3036$ RGB frames** containing **2,652 manually annotated polygon oil instances** captured at an SAE split flange joint (B32-3 / FL20) in a hydraulic press pump-station test rig using a HIKROBOT MV-CS120-10UC industrial camera, 12 mm FA lens, lens-mounted polarizing filter, and diffused LED ring light.

- **Horizontal mounting (`001`–`005`)**: 2,188 frames from three viewing angles (1 oil region per frame, 2,188 instances).
- **Vertical mounting (`006`–`007`)**: 242 frames from one viewing angle (frequently exhibiting 2 simultaneous oil regions along the vertical seam, 464 instances).
- **Chronological split (`7 : 1.5 : 1.5`)**: Preserves temporal ordering within every scene for inter-frame boundary evolution (IMBE) evaluation.
- **Annotation quality control**: Dense polygons annotated in Labelme under a two-annotator protocol (primary delineation + full-frame independent review and consensus adjudication), exported in YOLO instance segmentation format (`0: oil_region`).

| Split | Horizontal Frames | Vertical Frames | Total Frames | Horizontal Instances | Vertical Instances | Total Instances |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Training** | 1,531 | 170 | **1,701** | 1,531 | 330 | **1,861** |
| **Validation** | 329 | 36 | **365** | 329 | 71 | **400** |
| **Test** | 328 | 36 | **364** | 328 | 63 | **391** |
| **Total** | **2,188** | **242** | **2,430** | **2,188** | **464** | **2,652** |

## 2. Directory Structure

```text
Hydraulic-Oil-Leakage-Dataset/
├── images/
│   ├── train/            # 1,701 native 4024x3036 images (~1.83 GB)
│   ├── val/              #   365 native 4024x3036 images (~0.39 GB)
│   └── test/             #   364 native 4024x3036 images (~0.39 GB)
├── labels/
│   ├── train/            # 1,701 YOLO-seg polygon .txt labels
│   ├── val/              #   365 YOLO-seg polygon .txt labels
│   └── test/             #   364 YOLO-seg polygon .txt labels
├── metadata/
│   ├── 001_frames.csv    # Frame sampling indices and timestamps (scenes 001–007)
│   ├── 002_frames.csv
│   └── ...
├── examples/
│   ├── sample_01.jpg     # Horizontal flange preview
│   └── sample_02.jpg     # Vertical flange preview
├── data.yaml
├── README.md
└── LICENSE
```

## 3. Sample Previews

| Horizontal Flange (`sample_01.jpg`) | Vertical Flange (`sample_02.jpg`) |
| :---: | :---: |
| ![Horizontal flange](examples/sample_01.jpg) | ![Vertical flange](examples/sample_02.jpg) |

## 4. Download & Usage

Download [Hydraulic-Oil-Leakage-Dataset-v1.0.zip from Zenodo](https://doi.org/10.5281/zenodo.25702778) and extract it. The archive includes the images, polygon labels, sampling metadata, examples, and `data.yaml`. Set `path` in `data.yaml` to the extracted dataset directory when needed.

MD5 checksum for the ZIP archive: `12902745e7033bf2ec81ed2644bcf8fe`.

## 5. License & Citation

This dataset is released under **CC BY 4.0** (see [LICENSE](LICENSE)). If you use this dataset in your research, please cite:

```bibtex
@article{yao2026yolo26paimbe,
  title   = {{YOLO26-PA-IMBE}: Two-stage segmentation and mask evolution for distinguishing active minor oil leakage from residual stains},
  author  = {Yao, Jing and Yang, Zhenyu and Tong, Kedi and Li, Yanan and Gu, Shaomeng and Wang, Pei and Yang, Shuai and Wang, Yupeng},
  year    = {2026},
  note    = {Manuscript submitted for publication}
}
```
