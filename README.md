# Professional YOLOv8 License Plate Detection (ANPR)

Production-ready license-plate detection and recognition using YOLOv8 and EasyOCR.

Features

- Multi-object detection support (customizable classes)
- OCR for alphanumeric plate extraction using EasyOCR
- Optional tracking and per-plate ID persistence across frames
- Video I/O with OpenCV and optional ffmpeg re-encoding for compatibility
- Config-driven, modular, and easy to extend

Project structure

```
License-Plate-Detection-With-yoloV8/
├── Automatic_Number_Plate_Recognition_System.ipynb  # Primary notebook
├── best.pt                                         # Trained YOLOv8 weights (place here)
├── requirements.txt                                # Python dependencies
├── README.md                                       # This file
├── input/                                          # Put input videos here
│   └── demo1.mp4                                   # Example input (not included)
├── Output/                                         # Processed videos and artifacts
└── run_anpr.py (optional)                          # CLI runner (recommended)
```

ion_System.ipynb` for an interactive workflow, or use a CLI runner (recommended for production):

Configuration

- Update model path, confidence threshold, codec, and frame-skip in a small `config.yaml` or via CLI flags.
- Notebook contains Colab-specific `/content` paths — replace with local paths when running locally.

Output

- Video: `Output/output_YYYYMMDD_HHMMSS.mp4` (H.264)
- Screenshots: `Output/screenshots/capture_YYYYMMDD_HHMMSS.jpg`
- Logs: `detection.log` (optional)

Performance

- Near real-time on modern GPUs (depends on model size and hardware)
- Use YOLOv8n/YOLOv8s for speed, YOLOv8l/x for higher accuracy
- Consider converting model to ONNX/TensorRT for inference speedups

Advanced usage

Batch processing example:

```python
from pathlib import Path
from run_anpr import ANPR

anpr = ANPR(model_path="best.pt")
for video in Path('input').glob('*.mp4'):
	anpr.infer_video(source=str(video), output_path=f'Output/{video.stem}_out.mp4')
```

Troubleshooting

- Video not found: confirm `--source` path and file permissions
- Model load errors: ensure `best.pt` exists and is compatible with `ultralytics` version
- Low FPS: resize frames, use smaller YOLO model, or enable GPU


License & Credits

- YOLOv8: Ultralytics
- EasyOCR: Jaided AI
- OpenCV

Version: 1.0.0

---
