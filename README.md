# XFeat on RDK X5 Report

_Last updated: 2026-03-27_

This report keeps only the final holdout comparison for the current X5 landing candidates:

- `orb_baseline`
- `xfeat_default`
- `xfeat_sparse`

Current recommendation:

- use `xfeat_sparse` as the default XFeat mode on X5

Reason:

- it keeps the main matching-quality gain over ORB in corridor scenes
- it reduces the dominant XFeat CPU bottleneck, which is `postprocess_ms`
- it is a cleaner deployment point than continuing to discuss multiple intermediate tuning variants

## Setup

- hardware: `RDK X5`
- runtime: `tinynav` perception frontend on-board
- bag split: `corridor_holdout_1`
- model type: `XFeat backbone-only`
- matcher: classical descriptor matching
- pipeline outside extractor/matcher: unchanged

## Holdout Comparison

### Quantitative Table

| Config | Pose Success | Mean Inliers | Mean Used Matches | Extract | Infer | Postprocess | Match | Pose | Other Callback | Total |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `orb_baseline` | `0.9835` | `26.66` | `41.24` | `38.85 ms` | `0.00 ms` | `0.00 ms` | `0.51 ms` | `14.08 ms` | `60.95 ms` | `114.38 ms` |
| `xfeat_default` | `0.9917` | `71.07` | `75.27` | `40.32 ms` | `8.48 ms` | `31.69 ms` | `2.99 ms` | `2.93 ms` | `71.81 ms` | `118.05 ms` |
| `xfeat_sparse` | `0.9915` | `72.43` | `76.39` | `38.57 ms` | `11.58 ms` | `26.82 ms` | `3.01 ms` | `2.84 ms` | `71.97 ms` | `116.38 ms` |

### Readout

- `extract_ms` is now shown explicitly because ORB pays most of its frontend cost there.
- For XFeat, `infer_ms` and `postprocess_ms` are sub-stages inside `extract_ms`, so they are diagnostic breakdowns, not extra additive stages.
- More precisely, for XFeat, `extract_ms` is approximately `preprocess + infer_ms + postprocess_ms + small wrapper overhead`, so it is close to but not exactly `infer_ms + postprocess_ms`.
- `other_callback_ms = total - extract - match - pose`; it covers the rest of the callback, including shared work such as point cloud generation, optimization, odometry publish, and keyframe bookkeeping.
- `xfeat_default` and `xfeat_sparse` are both much stronger than ORB on correspondence quality.
- The biggest gap is in `inliers` and `used_matches`, not in BPU inference.
- ORB keeps a cheap matcher, but pays much more in `pose_ms`, which is consistent with weaker matches.
- That higher ORB `pose_ms` does not translate into a much larger `total_ms` because the callback also contains a large shared `other_callback_ms` bucket in all modes.
- `xfeat_sparse` keeps essentially the same holdout quality as `xfeat_default`, while cutting `postprocess_ms` by about `4.9 ms`.
- On this holdout split, `xfeat_sparse` is the better deployment point.

## Visual Results

### Holdout Trajectory Overlay

![](assets/20260326/holdout1_trajectory_overlay.png)

### Holdout Match Visualization: ORB

![](assets/20260326/holdout1_orb_matches_00.png)

### Holdout Match Visualization: XFeat Default

![](assets/20260326/holdout1_xfeat_default_matches_00.png)

### Holdout Match Visualization: XFeat Sparse

![](assets/20260326/holdout1_xfeat_sparse_matches_00.png)

## How To Read The Trajectory Figure

The trajectory figure is a **top-down `x-y` projection** of the estimated `/slam/odometry` path.

What it is:

- the `x` and `y` position in the internal world frame
- unit is meters
- all runs are plotted on the same holdout bag segment
- each curve starts from its own first valid pose and is shown in the same local coordinate convention

What it is **not**:

- not a floorplan
- not a map aligned to the real corridor walls
- not ground truth
- not a direct image-space overlay on the actual scene

So this figure should be read as a **relative stability plot**, not as an exact reconstruction of the hallway layout.

In this corridor case, the practical meaning is:

- if the robot is mostly moving forward through the same corridor segment, better frontends should produce trajectories that are more self-consistent and less erratic
- if one method drifts badly, over-rotates, or accumulates unstable pose estimates, its curve will often bend, stretch, or diverge more obviously

That is why the trajectory plot is useful here:

- it helps compare relative drift behavior across `ORB`, `XFeat Default`, and `XFeat Sparse`
- it does **not** tell us the exact geometric shape of the real hallway by itself

If you want a figure that corresponds more directly to the actual scene, the next step would be one of these:

- align the odometry to manually marked hallway landmarks
- overlay keyframe timestamps on representative bag frames
- build a floorplan-registered comparison instead of a pure local-frame trajectory overlay
