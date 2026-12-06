# Computer Vision — Exercises

Complete the [study notebook](../notebooks/computer_vision_starter_lab.ipynb) before attempting the project. Record code, observations and short explanations; do not submit screenshots alone.

## A. Concepts
1. An image has shape `(480, 640, 3)`. Explain each dimension and calculate the number of channel values.
2. Explain the difference between RGB and BGR. What visual symptom can indicate a channel-order mistake?
3. Compare global and adaptive thresholding. Give one scene where each may work better.
4. Explain why a mean filter can remove noise and blur object boundaries at the same time.
5. Compare erosion, dilation, opening and closing.
6. Distinguish classification, object detection, semantic segmentation and instance segmentation.
7. Define IoU, precision, recall, AP and mAP in your own words.

## B. Coding tasks
1. Change the synthetic image dimensions and explain how the array shape changes.
2. Compare mean-filter kernel sizes 3, 5 and 9. Record noise reduction and edge sharpness.
3. Sweep the threshold over at least five values. Plot foreground fraction against threshold.
4. Apply opening and closing in different orders. Explain the visual result.
5. Add a minimum-area filter to the connected-component function.
6. Write unit tests for IoU: identical boxes, no overlap, partial overlap and invalid zero-area boxes.
7. If OpenCV is installed, compare the educational Sobel output with `cv2.Sobel` and compare your blur with `cv2.GaussianBlur`.

## C. Evaluation and data integrity
1. A video contains 1,000 adjacent frames. Explain why a random frame split can inflate test performance.
2. Propose a group-based split using dive ID or recording ID.
3. Explain the effect of changing the IoU threshold on matching predictions.
4. Describe how class imbalance can make overall accuracy misleading.
5. List five underwater conditions that can cause detector errors.

## Submission checklist
- [ ] Answers include reasoning, not only definitions.
- [ ] Code runs from a clean kernel.
- [ ] At least three parameter comparisons are recorded.
- [ ] Figures have titles and labeled axes where appropriate.
- [ ] Dataset source and license are documented if external data is used.
- [ ] Limitations and failure cases are included.

See [reference solutions and discussion points](solutions.md).
