# Project — Underwater Fish Detection

**Level:** Intermediate  
**Goal:** Build and evaluate a reproducible fish-detection baseline, then analyze its limitations in underwater imagery.

## Problem statement
Given an underwater image or video frame, predict the location and class of each fish instance. This is an object-detection task, not merely image classification or threshold-based segmentation.

## Phase 1 — Dataset audit
Document dataset name, official source, version, access date, license and permitted use; annotation format and class definitions; image and instance counts; class distribution; image dimensions; recording/dive/location identifiers; and missing, corrupt, duplicate or ambiguous annotations. Do not redistribute data unless its license permits it.

## Phase 2 — Split and baseline
- Split by recording, dive, location or another meaningful group when frames are correlated.
- Keep validation data for model selection and test data for final reporting.
- Establish a simple baseline before tuning.
- Record model, pretrained weights, package versions, image size, augmentation, optimizer, epochs, seed and hardware.

## Phase 3 — Evaluation
Report precision and recall at a stated confidence threshold, AP per class and mAP with the IoU convention stated, false positives, missed fish, localization errors, class confusion, inference latency and throughput on intended hardware.

## Phase 4 — Underwater error analysis
Investigate turbidity, color attenuation, backscatter, low contrast, occlusion, motion blur, reflections, small objects and camera-domain shift. Show representative examples and explain what the model misses.

## Deliverables
1. Reproducible notebook or training script.
2. Dataset card containing provenance, license and split strategy.
3. Evaluation table and precision-recall or qualitative visualizations.
4. Error analysis with at least 10 reviewed predictions.
5. Conclusion describing limitations and next experiments.

## Suggested report
Problem → Dataset → Split → Baseline → Training setup → Metrics → Error analysis → Deployment constraints → Limitations → Next steps.

## Rubric (100 points)
| Criterion | Points |
|---|---:|
| Problem framing and dataset provenance/license | 15 |
| Annotation audit and leakage-safe split | 15 |
| Reproducible baseline implementation | 20 |
| Correct metrics and evaluation protocol | 20 |
| Error analysis and underwater-specific reasoning | 15 |
| Latency, limitations and communication | 15 |

**Important:** the learning notebook in this module is a classical image-processing lab. It does not itself train a fish detector. The project requires a separately selected detector and a properly licensed dataset.
