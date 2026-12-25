# OD_Image_Continual_LwF

**Phase 2 item `LearningWithoutForgetting` - S-verification (works + converges on simple data) on FashionLetters36**

Part of the Physical AI Spider Grid (PAI-SG) Phase 2 series of the Statera Working Group. This repository is at the **S level**: one setting, no tuning, seed 777 (other seeds where listed). It shows that the method runs and converges on the controlled data named above; it is not a benchmark, and differences smaller than the seed spread below are not evidence. The detailed verification (D) is added later.

## Status

| item | function (Taxonomy v0.8) | learning paradigm | evidence_level | S verdict (seed 777) | value |
|---|---|---|---|---|---|
| LearningWithoutForgetting | M01 perception.detection | supervised (continual) + old-model outputs | from_scratch | pass | 0.442 mean over 10 seeds (range 0.402 - 0.491) |

## Method

Stage B (letters) with distillation of the old-class heat maps (and size / offset at old peaks) from the frozen stage-A model.

Paper: Li & Hoiem, Learning without Forgetting, ECCV 2016 (arXiv:1606.09282)

## Results (FL36 test, 1,024 images)

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| cl_b_lwf | 777 | pass | mAP50_FL36_36cls | 0.466 | 3.603 -> 1.930 | 0.69 | map50_old=0.362, map50_new=0.505, forgetting=0.073, sec_per_epoch=122.300, peak_vram_gb=0.900 |
| cl_b_lwf_s778 | 778 | pass | mAP50_FL36_36cls | 0.452 | 3.559 -> 1.848 | 0.67 | map50_old=0.322, map50_new=0.502, forgetting=0.070, sec_per_epoch=118.900, peak_vram_gb=0.900 |
| cl_b_lwf_s779 | 779 | pass | mAP50_FL36_36cls | 0.428 | 3.578 -> 1.984 | 0.71 | map50_old=0.313, map50_new=0.472, forgetting=0.053, sec_per_epoch=126.000, peak_vram_gb=0.900 |
| cl_b_lwf_s780 | 780 | pass | mAP50_FL36_36cls | 0.416 | 3.501 -> 1.950 | 0.71 | map50_old=0.337, map50_new=0.446, forgetting=0.097, sec_per_epoch=126.600, peak_vram_gb=0.900 |
| cl_b_lwf_s781 | 781 | pass | mAP50_FL36_36cls | 0.464 | 3.579 -> 1.909 | 0.70 | map50_old=0.362, map50_new=0.503, forgetting=0.072, sec_per_epoch=124.700, peak_vram_gb=0.900 |
| cl_b_lwf_s782 | 782 | pass | mAP50_FL36_36cls | 0.491 | 3.649 -> 1.858 | 0.70 | map50_old=0.408, map50_new=0.523, forgetting=0.075, sec_per_epoch=125.000, peak_vram_gb=0.900 |
| cl_b_lwf_s783 | 783 | pass | mAP50_FL36_36cls | 0.435 | 3.614 -> 1.864 | 0.70 | map50_old=0.294, map50_new=0.490, forgetting=0.064, sec_per_epoch=124.400, peak_vram_gb=0.900 |
| cl_b_lwf_s784 | 784 | pass | mAP50_FL36_36cls | 0.426 | 3.527 -> 1.873 | 0.70 | map50_old=0.303, map50_new=0.473, forgetting=0.110, sec_per_epoch=124.300, peak_vram_gb=0.900 |
| cl_b_lwf_s785 | 785 | pass | mAP50_FL36_36cls | 0.402 | 3.509 -> 1.927 | 0.71 | map50_old=0.352, map50_new=0.421, forgetting=0.035, sec_per_epoch=126.500, peak_vram_gb=0.900 |
| cl_b_lwf_s786 | 786 | pass | mAP50_FL36_36cls | 0.444 | 3.570 -> 1.883 | 0.70 | map50_old=0.373, map50_new=0.471, forgetting=0.067, sec_per_epoch=125.500, peak_vram_gb=0.900 |

Reference - stage A (Fashion 0-9):

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| cl_a_fashion | 777 | pass | mAP50_old10 | 0.435 | 36.068 -> 1.084 | 0.55 | map50_old=0.435, sec_per_epoch=97.400, peak_vram_gb=0.840 |
| cl_a_fashion_s778 | 778 | pass | mAP50_old10 | 0.392 | 37.831 -> 1.067 | 0.54 | map50_old=0.392, sec_per_epoch=97.000, peak_vram_gb=0.840 |
| cl_a_fashion_s779 | 779 | pass | mAP50_old10 | 0.366 | 35.419 -> 1.127 | 0.54 | map50_old=0.366, sec_per_epoch=95.900, peak_vram_gb=0.840 |
| cl_a_fashion_s780 | 780 | pass | mAP50_old10 | 0.434 | 35.049 -> 1.124 | 0.57 | map50_old=0.434, sec_per_epoch=102.000, peak_vram_gb=0.840 |
| cl_a_fashion_s781 | 781 | pass | mAP50_old10 | 0.434 | 36.920 -> 1.065 | 0.56 | map50_old=0.434, sec_per_epoch=100.800, peak_vram_gb=0.840 |
| cl_a_fashion_s782 | 782 | pass | mAP50_old10 | 0.483 | 35.902 -> 1.088 | 0.56 | map50_old=0.483, sec_per_epoch=100.700, peak_vram_gb=0.840 |
| cl_a_fashion_s783 | 783 | pass | mAP50_old10 | 0.358 | 35.815 -> 1.126 | 0.56 | map50_old=0.358, sec_per_epoch=100.700, peak_vram_gb=0.840 |
| cl_a_fashion_s784 | 784 | pass | mAP50_old10 | 0.413 | 43.076 -> 1.077 | 0.56 | map50_old=0.413, sec_per_epoch=100.200, peak_vram_gb=0.840 |
| cl_a_fashion_s785 | 785 | pass | mAP50_old10 | 0.387 | 37.894 -> 1.078 | 0.57 | map50_old=0.387, sec_per_epoch=102.100, peak_vram_gb=0.840 |
| cl_a_fashion_s786 | 786 | pass | mAP50_old10 | 0.440 | 38.362 -> 1.075 | 0.57 | map50_old=0.440, sec_per_epoch=101.800, peak_vram_gb=0.840 |
| cl_a_fashion_s787 | 787 | pass | mAP50_old10 | 0.355 | 35.035 -> 1.128 | 0.57 | map50_old=0.355, sec_per_epoch=101.900, peak_vram_gb=0.840 |

Reference - plain fine-tuning:

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| cl_b_ft | 777 | pass | mAP50_FL36_36cls | 0.444 | 2.451 -> 0.912 | 0.56 | map50_old=0.000, map50_new=0.615, forgetting=0.435, sec_per_epoch=99.100, peak_vram_gb=0.840 |
| cl_b_ft_s778 | 778 | pass | mAP50_FL36_36cls | 0.464 | 2.405 -> 0.888 | 0.55 | map50_old=0.000, map50_new=0.643, forgetting=0.392, sec_per_epoch=97.100, peak_vram_gb=0.840 |
| cl_b_ft_s779 | 779 | pass | mAP50_FL36_36cls | 0.444 | 2.369 -> 0.941 | 0.55 | map50_old=0.000, map50_new=0.615, forgetting=0.366, sec_per_epoch=97.100, peak_vram_gb=0.840 |
| cl_b_ft_s780 | 780 | pass | mAP50_FL36_36cls | 0.470 | 2.276 -> 0.918 | 0.58 | map50_old=0.000, map50_new=0.651, forgetting=0.434, sec_per_epoch=102.400, peak_vram_gb=0.840 |
| cl_b_ft_s781 | 781 | pass | mAP50_FL36_36cls | 0.438 | 2.378 -> 0.933 | 0.57 | map50_old=0.000, map50_new=0.607, forgetting=0.434, sec_per_epoch=101.000, peak_vram_gb=0.840 |
| cl_b_ft_s782 | 782 | pass | mAP50_FL36_36cls | 0.460 | 2.446 -> 0.866 | 0.57 | map50_old=0.000, map50_new=0.637, forgetting=0.483, sec_per_epoch=101.200, peak_vram_gb=0.840 |
| cl_b_ft_s783 | 783 | pass | mAP50_FL36_36cls | 0.445 | 2.374 -> 0.919 | 0.57 | map50_old=0.000, map50_new=0.616, forgetting=0.358, sec_per_epoch=100.700, peak_vram_gb=0.840 |
| cl_b_ft_s784 | 784 | pass | mAP50_FL36_36cls | 0.464 | 2.356 -> 0.897 | 0.57 | map50_old=0.000, map50_new=0.642, forgetting=0.413, sec_per_epoch=100.700, peak_vram_gb=0.840 |
| cl_b_ft_s785 | 785 | pass | mAP50_FL36_36cls | 0.446 | 2.300 -> 0.907 | 0.58 | map50_old=0.000, map50_new=0.617, forgetting=0.387, sec_per_epoch=102.400, peak_vram_gb=0.840 |
| cl_b_ft_s786 | 786 | pass | mAP50_FL36_36cls | 0.415 | 2.352 -> 0.904 | 0.57 | map50_old=0.000, map50_new=0.575, forgetting=0.440, sec_per_epoch=101.900, peak_vram_gb=0.840 |

S verdict rule: completed; training loss of the last 10 % of the steps <= 0.8 x the first 10 % (1.05 for a fine-tune that starts from a converged model, 0.95-1.0 for adaptation); value >= the job's minimum (stored in `results/<run>/result.json`). `loss.jsonl` holds every step.

## Weights (Release v1.0)

| file | run | SHA-256 |
|---|---|---|
| cl_b_lwf_model.pth | cl_b_lwf | `622de276faf5ba1e770e1c16066cbe3115352683280e5c20fc95ab78e9928571` |

## Reproduce

```bash
git clone https://github.com/Statera-Workshop/OD_Image_1-Stage_CenterNet od_repo && git -C od_repo checkout f323948   # FL36 generator + detector code
export P2_ROOT=$PWD/p2 P2_OD_REPO=$PWD/od_repo   # FL36: generate with od_repo/data_processing_fl36.py into $P2_ROOT/datasets
cd code && python data_prep.py fl36c && python data_prep.py semseg   # derived FL36-C / FL36_SemSeg
python det_train.py --method cl_lwf --name cl_b_lwf --epochs 20 --lr 0.0001 --init $P2_ROOT/results/cl_a_fashion/model.pth
```

Environment of the results: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4, torchvision 0.20.1. Detector, data, loss, post-processing and mAP50 come unchanged from Statera-Workshop/OD_Image_1-Stage_CenterNet (commit f323948); `code/` adds only the method and the per-step loss log.

## Limitations

- S level: one seed per row, no hyper-parameter search, short schedules (CenterNet 30 epochs; official 140).
- The data are small and controlled; nothing here is a robot, Jetson or driving-stack result.
- Laptop GPU numbers (time, memory) are for reference only.
