# Computer Vision — Reference Solutions

These are discussion points, not the only acceptable answers. For coding tasks, compare behavior and explain trade-offs.

## A. Concepts
1. The shape is height 480, width 640, and 3 color channels: 921,600 channel values per image.
2. RGB stores red, green, blue; BGR stores blue, green, red. Swapping without conversion commonly produces unnatural color casts.
3. Global thresholding works best when foreground/background intensities are separated consistently. Adaptive thresholding can help when illumination varies across the image.
4. Averaging suppresses local intensity variation, including noise, but also averages across object boundaries and softens edges.
5. Erosion shrinks foreground; dilation expands it. Opening (erosion then dilation) tends to remove small foreground specks. Closing (dilation then erosion) tends to fill small holes/gaps.
6. Classification predicts labels; detection predicts labels and boxes; semantic segmentation labels pixels by class; instance segmentation separates individual object masks.
7. IoU is overlap divided by union. Precision measures how many predictions are correct; recall measures how many ground-truth objects were found. AP summarizes precision-recall behavior; mAP averages AP under a declared convention.

## B. Coding guidance
- Increasing the mean-filter kernel generally increases smoothing and blur. Compare both noise and edge sharpness rather than choosing only by appearance.
- As a global threshold rises, the foreground fraction should generally not increase. Plot the measured fraction to observe the response.
- Opening and closing are not interchangeable; the order determines which structures are removed or filled.
- Filter connected components by keeping entries whose `area` is at least the chosen minimum.
- IoU tests should include identical boxes (1), disjoint boxes (0), partial overlap (strictly between 0 and 1), and zero-area boxes (implementation-defined safe result; this notebook returns 0 when union is zero).

## C. Evaluation and data integrity
1. Adjacent video frames often contain nearly identical objects/backgrounds. If similar frames appear in train and test, the test set is not independent and performance can be optimistic.
2. Group by dive or recording ID, then assign entire groups to train/validation/test. Check class coverage after splitting.
3. A stricter IoU threshold requires more accurate localization for a prediction to match a ground-truth box, often reducing measured recall/AP.
4. A majority class can dominate accuracy while minority classes perform poorly. Inspect per-class precision, recall, F1 and confusion matrices.
5. Examples: turbidity, color attenuation, backscatter, low contrast, occlusion, motion blur, reflections and small distant fish.

## Important interpretation
The notebook demonstrates image-processing building blocks on a synthetic scene. It does not train or evaluate a learned fish detector. The project requires a separately selected detector, licensed dataset, annotation audit, leakage-aware split and a documented evaluation protocol.
