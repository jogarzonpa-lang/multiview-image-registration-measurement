# Registro de imágenes multivista y medición de objetos reales mediante homografías

Pipeline de visión por computador que alinea varias fotografías de una misma escena, tomadas desde distintos ángulos, en un único plano de referencia, y que a partir de él mide objetos reales en centímetros.

---

## Pregunta de investigación

¿Se pueden medir con precisión objetos del mundo real a partir de varias fotografías no calibradas de una escena, usando correspondencias de características y una sola referencia de tamaño conocido?

## Metodología

1. **Detección de características**: SIFT, con ORB como alternativa, y filtrado de keypoints por respuesta y estabilidad.
2. **Emparejamiento**: FLANN / BFMatcher con *ratio test* de Lowe (0.75) y filtrado geométrico robusto con **RANSAC**.
3. **Estimación de transformaciones**: homografías proyectivas entre vistas y su composición para fusionar N imágenes.
4. **Fusión (blending)**: remapeo de todas las vistas a un lienzo común, conservando la resolución necesaria para medir.
5. **Calibración métrica**: factor píxel → centímetro obtenido de un objeto de referencia (un cuadro de 117 cm de ancho) y medición de otros objetos de la escena.
6. **Validación con datos sintéticos**: imágenes con transformaciones conocidas (*ground truth*) para cuantificar el error angular, de traslación y de escala del pipeline.

## Resultados

- Panorama registrado de tres vistas reales de un comedor (`results/figures/panorama_registered_complete.png`).
- Medidas de los objetos de la escena superpuestas a la imagen (`results/figures/measurements_overlay.png`) y exportadas a `results/measurements/measurements.json`.
- Validación cuantitativa frente al *ground truth* sintético en `data/synthetic/`.

El reporte visual completo está en [`index.html`](index.html).

## Estructura

```
├── notebooks/
│   ├── 01_exploratory_analysis_enhanced.ipynb   # exploración y selección de puntos
│   ├── 02_synthetic_validation.ipynb            # validación con ground truth
│   └── 03_main_pipeline.ipynb                   # detección → matching → registro → medición
├── src/
│   ├── feature_detection.py
│   ├── matching.py
│   ├── registration.py
│   ├── measurement.py
│   └── utils.py
├── data/          # imágenes originales y dataset sintético
├── results/       # figuras y mediciones (JSON/CSV)
├── index.html     # reporte web
└── requirements.txt
```

## Uso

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

## Limitaciones y trabajo futuro

- Las medidas son fiables solo cerca del plano de referencia. Fuera de él haría falta una reconstrucción 3D.
- Con cambios fuertes de iluminación conviene preprocesar las imágenes (CLAHE o *histogram matching*) antes del emparejamiento.
- Queda pendiente agregar pruebas unitarias automáticas (número mínimo de keypoints y matches, y umbrales de error sobre los datos sintéticos).

**Tecnologías:** Python · OpenCV · NumPy · Matplotlib · Jupyter

---

### Autoría

Proyecto desarrollado en equipo en la Universidad Nacional de Colombia, Sede Medellín, por **Jose Sebastián Garzón Parra**, Santiago Betancur Montoya, Reinaldo David López Narváez y Mónica Paola Vargas Tirado.
**Mi aporte principal:** el registro de las imágenes reales, el *blending* y la calibración métrica.
