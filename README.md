Comparative Study of Object Detection Models
Overview

This project provides a comparative analysis of popular object detection models such as YOLO, Faster R-CNN, and SSD.
It evaluates these models on custom and standard datasets, comparing metrics like accuracy, precision, recall, mAP, and inference speed.
The goal is to understand the strengths, weaknesses, and practical applications of each model in real-world scenarios.

Features

Implementation of multiple state-of-the-art object detection models.

Evaluate models on images and videos.

Visualize detection results with bounding boxes and labels.

Compare performance metrics across models.

Installation

Clone the repository:

git clone <repository-url>


Navigate to the project folder:

cd Comparative-Study-Object-Detection


Install required dependencies:

pip install -r requirements.txt

Usage

Place your images or videos in the data/ folder.

Run the desired model script:

python yolo_detection.py
python faster_rcnn_detection.py
python ssd_detection.py


Results will be saved in the results/ folder.

Evaluation

The models are compared based on:

Precision & Recall

Mean Average Precision (mAP)

Inference Time / FPS

Detection Accuracy

Contributing

Contributions are welcome! You can:

Add new object detection models.

Test on different datasets.

Improve evaluation metrics or visualizations.

License

This project is licensed under the MIT License.
