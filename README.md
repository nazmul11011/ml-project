# ML-Project: Object Detection for Autonomous Driving (Team 9)

Team: 2022831018 Mahfuzul Haque Siyem, 2022831042 Md. Nazmul Alam

## Reproduction
| Paper | Owner | Evidence |
|---|---|---|
| DETRs Beat YOLOs on Real-time Object Detection (RT-DETR, CVPR 2024) | Nazmul | results/rtdetr/ |
| [Siyem's paper] | Siyem | results/siyem/ |

## RT-DETR-L results
1. COCO val2017 evaluation of the released weights: 52.8 AP vs 53.0 AP reported (results/rtdetr/coco_val_results.txt).
2. KITTI fine-tune, 10 epochs from COCO-pretrained weights (imgsz 640, batch 8, seed 0): mAP50 0.895, mAP50-95 0.644 on the 1,496 validation images (results/rtdetr/results.csv, args.yaml).

Scope: we evaluated released weights and fine-tuned for 10 epochs on KITTI; we did not retrain from scratch on COCO. A longer 30-epoch run was attempted but Colab disconnected, so it is not reported.
Environment: Google Colab, Tesla T4, ultralytics 8.4.250, torch 2.14.1 (versions.txt).

## How to run
Open notebooks/rtdetr_reproduction.ipynb in Colab (GPU runtime) and run the cells in order.

## Contents
notebooks/, results/, papers/ (paper list and annotated PDFs)
