# Object Detection with YOLO

A Jupyter notebook demonstrating object detection on images with the Ultralytics YOLO library.

## Objective and Inputs

The notebook loads images from a Google Drive path configured in the notebook and visualizes detected objects with bounding boxes and labels. Sample images are also present in the repository. No labeled training dataset or custom model-training workflow is documented.

## Technologies

Python, Jupyter, Ultralytics YOLO, and OpenCV/image utilities used by the notebook.

## Method

Load a YOLO model, run inference on image files, and display the resulting detections and labels.

## Results and Evaluation

The notebook demonstrates qualitative detections on example images. It does not report quantitative metrics such as precision, recall, or mAP.

## Run

Open `Code OD Yolo.ipynb` in Google Colab or Jupyter. Install Ultralytics (`python -m pip install ultralytics`), configure the image path used by the notebook, and run cells in order. In Colab, mount Google Drive if keeping the notebook's existing path.