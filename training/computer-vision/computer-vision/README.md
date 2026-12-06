# Computer Vision

**Author:** Hazem Elshafey | HBE_2206  
**Track:** AI Engineering — Computer Vision  
**Status:** Learning module content added; clean-runtime notebook verification pending.

## Purpose
Build understanding from image representation and classical processing to the evaluation of modern vision systems. The practical direction is underwater fish detection, with attention to dataset provenance, annotation quality and deployment constraints.

## Learning outcomes
By the end, you should be able to:
- Explain image dimensions, channels, color spaces, coordinate systems and normalization.
- Use OpenCV for loading, resizing, filtering, thresholding and morphology.
- Explain gradients, edges, contours and connected components.
- Distinguish classification, object detection, semantic segmentation and instance segmentation.
- Read bounding-box annotations and calculate IoU.
- Evaluate a detector with precision, recall and AP/mAP.
- Design a dataset split that avoids near-duplicate video-frame leakage.
- Discuss underwater challenges: turbidity, color attenuation, backscatter, low contrast, occlusion and motion blur.

## Recommended sequence
1. [Practical study notebook](notebooks/computer_vision_starter_lab.ipynb)
2. [Exercises and knowledge checks](exercises/README.md)
3. [Fish detection project brief](project/README.md)

## Environment
Python 3.10+ recommended.

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install numpy matplotlib opencv-python jupyter
jupyter notebook
```

The notebook uses a generated image and NumPy/Matplotlib for its core demonstrations. OpenCV is optional for the comparison section. No external dataset is downloaded automatically.

## Evaluation concepts
- **IoU:** intersection area / union area for predicted and ground-truth boxes.
- **Precision:** TP / (TP + FP).
- **Recall:** TP / (TP + FN).
- **AP:** area under a precision-recall curve under a stated interpolation protocol.
- **mAP:** mean AP across classes and/or IoU thresholds; always state the convention used.

## Completion checklist
- [ ] Run notebook top-to-bottom in a fresh environment.
- [ ] Answer the conceptual and practical exercises.
- [ ] Complete the fish detection project with dataset provenance and license.
- [ ] Report metrics and inspect false positives/false negatives.
- [ ] Record hardware, inference latency and known limitations.

**Quality note:** file presence is not proof of execution. Do not mark this module run-verified until a clean run succeeds.
