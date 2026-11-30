# Multi-view Image Registration and Real-World Object Measurement with Homographies

A computer-vision pipeline that aligns several photos of the same scene, taken from different viewpoints, into a single reference plane and uses it to measure real objects in centimeters.

---

## Research question

Can real-world objects be measured accurately from several uncalibrated photos of a scene, using feature correspondences and a single reference of known size?

## Methodology

1. **Feature detection**: SIFT, with ORB as a fallback, and keypoint filtering by response and stability.
2. **Matching**: FLANN / BFMatcher with Lowe's ratio test (0.75) and robust geometric filtering with **RANSAC**.
3. **Transformation estimation**: projective homographies between views, composed to fuse N images.
4. **Blending**: all views are warped onto a common canvas, keeping enough resolution for measurement.
5. **Metric calibration**: a pixel → centimeter factor derived from a reference object (a 117 cm-wide painting), then used to measure other objects in the scene.
6. **Synthetic validation**: images with known transformations (ground truth) to quantify the pipeline's rotation, translation and scale errors.

## Results

- Registered panorama of three real views of a dining room (`results/figures/panorama_registered_complete.png`).
- Object measurements overlaid on the image (`results/figures/measurements_overlay.png`) and exported to `results/measurements/measurements.json`.
- Quantitative validation against the synthetic ground truth in `data/synthetic/`.

See the full visual report (in Spanish) at [`index.html`](https://jogarzonpa-lang.github.io/multiview-image-registration-measurement/).

## Project structure

```
├── notebooks/
│   ├── 01_exploratory_analysis_enhanced.ipynb   # exploration and point selection
│   ├── 02_synthetic_validation.ipynb            # validation against ground truth
│   └── 03_main_pipeline.ipynb                   # detection → matching → registration → measurement
├── src/
│   ├── feature_detection.py
│   ├── matching.py
│   ├── registration.py
│   ├── measurement.py
│   └── utils.py
├── data/          # original images and synthetic dataset
├── results/       # figures and measurements (JSON/CSV)
├── index.html     # web report
└── requirements.txt
```

## Usage

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

```python
from src.feature_detection import detect_keypoints
from src.matching import match_descriptors
from src.registration import estimate_transform, warp_image
from src.measurement import calibrate_scale, measure_objects

kp1, des1 = detect_keypoints(img1)
kp2, des2 = detect_keypoints(img2)
matches = match_descriptors(des1, des2)
H, mask = estimate_transform(kp1, kp2, matches)
merged = warp_image(img2, H, reference=img1)

scale = calibrate_scale(merged, ref_points, real_length_cm=117.0)
measures = measure_objects(merged, object_points, px_to_cm=scale)
```

## Limitations and future work

- Measurements are only reliable close to the reference plane. Beyond it, a 3D reconstruction would be needed.
- Under strong lighting changes, images should be preprocessed (CLAHE or histogram matching) before matching.
- Automated unit tests are still to be added (minimum keypoints and matches, and error thresholds on the synthetic data).

**Tech stack:** Python · OpenCV · NumPy · Matplotlib · Jupyter

---

### Authorship

Team project developed at Universidad Nacional de Colombia (Medellín) by **José Sebastián Garzón Parra**, Santiago Betancur Montoya, Reinaldo David López Narváez and Mónica Paola Vargas Tirado.
**My main contribution:** registration of the real images, blending and metric calibration.
