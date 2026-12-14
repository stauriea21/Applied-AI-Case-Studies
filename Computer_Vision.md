# Computer Vision | Image classification and object detection

I completed guided computer vision labs at Houston City College using PyTorch, TorchVision, TensorFlow, TensorFlow Hub, TensorFlow Datasets, OpenCV, NumPy and Matplotlib. The projects demonstrate two workflows: predicting a label for an image and localizing objects with bounding boxes.

## Image classification | Chihuahua versus muffin

I ran the two-class PyTorch CNN workshop, applied image transforms, trained the classifier, and inspected validation results. The notebook uses the workshop's labeled Chihuahua and muffin image folders. Its saved validation accuracy is **93.33%** on the course split. Visually similar images and split size limit what this result establishes about performance on new images.



## Object detection | SSD MobileNet V2

I loaded a pretrained SSD MobileNet V2 detector, ran inference, drew bounding boxes, and reviewed an IoU evaluation on a small Pascal VOC 2007 subset. Pascal VOC contains 20 labeled object categories. The saved evaluation printed **0.00 precision and 0.00 recall at IoU 0.50** for the lab check. Treat that as a debugging result. Verify label mapping between model and dataset, coordinate conventions, score thresholds and matching before interpreting it as a detector benchmark.



[Existing computer vision coursework](https://github.com/stauriea21/ITAI1378_Computer_Vision_Portfolio)
