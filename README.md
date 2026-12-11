# Driver Drowsiness Detection Using Computer Vision

A collaborative **Computer Vision course project** exploring driver drowsiness classification using YOLOv5 and deep learning.

## Project overview

The project materials describe an approach for identifying two driver-state classes: `awake` and `drowsy`. The supplied Google Colab export contains dataset setup, a YOLOv5 training command, image-based inference, and code intended to visualize selected training metrics.

The project poster presents the broader motivation of visual driver-fatigue monitoring and a possible alert mechanism. However, the available code does **not** establish a complete real-time driver-monitoring system or a working alert mechanism.

## Repository structure

```text
Driver-Drowsiness-Detection/
├── README.md
├── .gitignore
├── notebooks/
│   └── cvproject_colab_export.py
└── docs/
    ├── Project-Poster.pdf
    ├── IMPLEMENTATION-NOTES.md
    └── Driver_Drowsiness_Detection.docx
```

## Technical workflow represented in the code

1. Upload and extract a dataset archive in Google Colab.
2. Configure YOLOv5 for the `awake` and `drowsy` classes.
3. Invoke training using the `yolov5s.pt` initial checkpoint, image size 640, batch size 4, and 10 epochs.
4. Load the expected `best.pt` checkpoint.
5. Run inference on uploaded still images and display predicted bounding boxes and confidence scores.
6. Read a YOLOv5 results CSV and generate selected plots.


## Important limitations and reproducibility

- The dataset, trained model weights, and training output files are not included.
- The script is a Google Colab notebook export, not a standalone Python program. It contains Colab upload calls, notebook shell commands, and `/content` paths.
- The code clones YOLOv5 twice and contains working-directory concerns.
- The confusion matrix is generated from manually entered example labels and predictions; it is not a measured evaluation result.


See [`docs/IMPLEMENTATION-NOTES.md`](docs/IMPLEMENTATION-NOTES.md) for further technical details.

## Team

- Filza Raja
- Malaika Minhas
- Menal Shahid

Collaborative Computer Vision coursework project. No individual contribution statements are made in this repository.


## Dataset and responsible use

The dataset is not included. Confirm its licence and redistribution permissions before sharing it. Do not upload private or personally identifiable driver imagery. This repository documents an academic coursework project and is not a certified driver-safety system; it should not be used for real-world driving or safety decisions.
