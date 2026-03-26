# XFeat on RDK X5 Report

_Last updated: 2026-03-26_

This repository is a report-style summary of the current `XFeat backbone-only + classical matcher` work for `RDK X5`.

It focuses on:

- what was deployed
- how it was validated
- quantitative ORB vs XFeat comparison
- latency breakdown on X5
- the effect of `sparse postprocess` and `fast mode`
- representative corridor-scene visualizations

## Executive Summary

Current recommendation:

- use `xfeat_sparse` as the default XFeat mode on X5
- keep `xfeat_fast` only as an optional experiment mode

Reason:

- `xfeat_sparse` preserves XFeat's corridor-scene matching advantage over ORB
- it reduces the main XFeat CPU bottleneck, which is `postprocess_ms`
- `xfeat_fast` lowers matcher cost, but the quality drop is too visible and total latency is not consistently better

## Goal

The original ORB frontend in `tinynav/perception_node` shows clear instability in corridor-like indoor scenes.

The goal of this work was to find a learned extractor that:

- runs on `RDK X5`
- integrates into the current `tinynav` perception pipeline with minimal deployment changes
- improves matching quality over ORB
- stays within practical frontend latency for runtime use

The selected direction was:

- `XFeat backbone-only extractor`
- `classical descriptor matcher`
- current pose-estimation and rest of perception pipeline unchanged

## Validation Setup

### Platform

- hardware: `RDK X5`
- runtime: `tinynav` perception frontend on-board
- validation method: board-local bag replay

### Model

- model type: `XFeat backbone-only`
- input: grayscale `1x1x352x640`
- outputs:
  - descriptor map `1x64x44x80`
  - keypoint logits `1x65x44x80`
  - reliability map `1x1x44x80`

### Data

- source bag: indoor ROS2 bag captured on `2026-03-13`
- main focus: corridor scenes
- validation splits:
  - `corridor_dev_1`
  - `corridor_holdout_1`
- calibration set:
  - `240` grayscale indoor frames

## Experiment Phases

### Phase 1

Baseline comparison to answer whether `XFeat backbone-only + classical matcher` is already better than ORB.

Evaluated configs:

- `orb_baseline`
- `xfeat_default`
- `xfeat_top320_thr004`
- `xfeat_dense`

### Phase 2

Runtime optimization focused on the X5 CPU postprocess bottleneck.

Evaluated configs:

- `orb_baseline`
- `xfeat_default`
- `xfeat_sparse`
- `xfeat_fast`

Where:

- `xfeat_sparse`
  - `postprocess_mode=sparse`
  - `top_k=256`
  - `max_matches=200`
- `xfeat_fast`
  - `postprocess_mode=sparse`
  - `top_k=192`
  - `max_matches=128`

## Quantitative Results

### Phase 1: ORB vs initial XFeat tuning

#### Corridor Dev 1

| Config | Pose Success | Mean Inliers | Mean Used Matches | Mean Total |
|---|---:|---:|---:|---:|
| `orb_baseline` | `0.963` | `15.6` | `33.0` | `110.87 ms` |
| `xfeat_default` | `0.967` | `47.6` | `62.5` | `108.57 ms` |
| `xfeat_top320_thr004` | `0.966` | `58.2` | `74.8` | `109.07 ms` |
| `xfeat_dense` | `0.965` | `63.5` | `81.2` | `117.02 ms` |

#### Corridor Holdout 1

| Config | Pose Success | Mean Inliers | Mean Used Matches | Mean Total |
|---|---:|---:|---:|---:|
| `orb_baseline` | `0.984` | `26.6` | `40.9` | `107.05 ms` |
| `xfeat_default` | `0.992` | `72.7` | `77.1` | `114.80 ms` |
| `xfeat_top320_thr004` | `0.983` | `83.3` | `88.8` | `122.77 ms` |
| `xfeat_dense` | `0.992` | `101.1` | `106.7` | `120.85 ms` |

#### Phase 1 takeaway

- XFeat was already much better than ORB on corridor geometry consistency
- the main gain came from much stronger correspondences:
  - higher `used_matches`
  - much higher `inliers`
- higher-density XFeat improved matching further, but also increased cost
- the main remaining runtime issue was CPU postprocess

## Phase 2: Sparse/Fast Optimization

### Corridor Dev 1

| Config | Pose Success | Mean Inliers | Mean Used Matches | Extract | Infer | Postprocess | Match | Pose | Total |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `orb_baseline` | `0.9630` | `15.70` | `32.61` | `38.32 ms` | `0.00 ms` | `0.00 ms` | `0.45 ms` | `18.15 ms` | `126.84 ms` |
| `xfeat_default` | `0.9600` | `46.00` | `61.18` | `35.73 ms` | `8.30 ms` | `27.29 ms` | `3.21 ms` | `2.82 ms` | `119.50 ms` |
| `xfeat_sparse` | `0.9636` | `47.56` | `62.15` | `37.52 ms` | `10.59 ms` | `26.78 ms` | `3.04 ms` | `3.14 ms` | `108.77 ms` |
| `xfeat_fast` | `0.9231` | `37.25` | `50.65` | `33.72 ms` | `7.21 ms` | `26.33 ms` | `1.92 ms` | `3.08 ms` | `119.76 ms` |

### Corridor Holdout 1

| Config | Pose Success | Mean Inliers | Mean Used Matches | Extract | Infer | Postprocess | Match | Pose | Total |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `orb_baseline` | `0.9835` | `26.66` | `41.24` | `38.85 ms` | `0.00 ms` | `0.00 ms` | `0.51 ms` | `14.08 ms` | `114.38 ms` |
| `xfeat_default` | `0.9917` | `71.07` | `75.27` | `40.32 ms` | `8.48 ms` | `31.69 ms` | `2.99 ms` | `2.93 ms` | `118.05 ms` |
| `xfeat_sparse` | `0.9915` | `72.43` | `76.39` | `38.57 ms` | `11.58 ms` | `26.82 ms` | `3.01 ms` | `2.84 ms` | `116.38 ms` |
| `xfeat_fast` | `0.9919` | `57.11` | `60.80` | `39.99 ms` | `13.04 ms` | `26.79 ms` | `1.96 ms` | `2.91 ms` | `117.60 ms` |

### Phase 2 takeaway

- `xfeat_sparse` is the best current landing point
  - `dev1`: `total_ms` improved from `119.50` to `108.77`
  - `holdout1`: `postprocess_ms` improved from `31.69` to `26.82`
  - XFeat's corridor matching quality was preserved
- `xfeat_fast` is not yet a good default mode
  - matcher cost is lower
  - but `used_matches` and `inliers` drop clearly
  - `dev1` pose success also dropped

## Latency Interpretation

`total_ms` is the entire frontend callback time. It is not only model inference.

For XFeat, the key runtime parts are:

- `infer_ms`: BPU backbone inference
- `postprocess_ms`: CPU postprocess
- `match_ms`: descriptor matching
- `pose_ms`: pose estimation

The key bottleneck on X5 is still:

- `postprocess_ms`

Not:

- BPU inference itself

## Main Findings

- XFeat is worth deploying on X5 for corridor-like indoor scenes
- the learned extractor brings a large correspondence-quality gain over ORB
- ORB keeps a low matcher cost, but pays much more in `pose_ms` because the matches are weak
- `xfeat_sparse` is the first version that improves XFeat runtime without losing its main corridor advantage

## Visual Results

### Dev 1 timing

![](assets/20260326/dev1_timing_breakdown.png)

### Dev 1 trajectory

![](assets/20260326/dev1_trajectory_overlay.png)

### Dev 1: ORB matches

![](assets/20260326/dev1_orb_matches_00.png)

### Dev 1: XFeat Sparse matches

![](assets/20260326/dev1_xfeat_sparse_matches_00.png)

### Dev 1: XFeat Sparse keypoints

![](assets/20260326/dev1_xfeat_sparse_keypoints_00.png)

### Holdout 1 timing

![](assets/20260326/holdout1_timing_breakdown.png)

### Holdout 1 trajectory

![](assets/20260326/holdout1_trajectory_overlay.png)

### Holdout 1: ORB matches

![](assets/20260326/holdout1_orb_matches_00.png)

### Holdout 1: XFeat Sparse matches

![](assets/20260326/holdout1_xfeat_sparse_matches_00.png)

### Holdout 1: XFeat Sparse keypoints

![](assets/20260326/holdout1_xfeat_sparse_keypoints_00.png)

## Repository Contents

- `README.md`
  - report summary
- `assets/20260326/`
  - selected figures used in the report
- `tables/dev1_phase1_summary_table.csv`
  - phase-1 dev split full metrics
- `tables/holdout1_phase1_summary_table.csv`
  - phase-1 holdout split full metrics
- `tables/dev1_sparse_fast_summary_table.csv`
  - phase-2 dev split full metrics
- `tables/holdout1_sparse_fast_summary_table.csv`
  - phase-2 holdout split full metrics

## Recommendation

If this work is continued in `tinynav`, the recommended order is:

1. land `xfeat_sparse` as the default XFeat runtime mode
2. keep `ORB / XFeat` dual-mode switching
3. keep `xfeat_fast` behind config only
4. continue reducing CPU postprocess cost before trying more aggressive quality cuts
