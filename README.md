# Face Mask Detection | Custom YOLOv4-Tiny

**Engineering portfolio | Custom object detection, dataset preparation and lightweight inference.**

## Project demonstration

[![Watch Face Mask Detection project demonstration](https://img.youtube.com/vi/HGOaL1mClro/hqdefault.jpg)](https://www.youtube.com/watch?v=HGOaL1mClro)

**[Watch the project demonstration on YouTube](https://www.youtube.com/watch?v=HGOaL1mClro)**


## Project at a glance

```mermaid
flowchart LR
    A["Image or video frame"] --> B["YOLOv4-tiny detector"] --> C["Mask class and bounding box"]
```

*High-level workflow derived from the project documentation, not a runtime trace.*

## Scope and validation

Documented two-class computer vision project. The external dataset and compatible model weights are required; benchmark accuracy and speed are not verified. Existing implementation and setup notes are retained below. No new performance measurements are claimed.

---

This project demonstrates a custom-trained **YOLOv4-tiny** object detector that identifies whether individuals are wearing face masks in real time. It's optimized for lightweight performance and suitable for real-time applications on low-resource systems.

<p>
  <img src="./demo.gif" alt="Mask Detection Demo" width="600"/>
</p>


---

## 📁 Repository Contents

The `yolov4-tiny` folder contains:
- `yolov4-tiny-custom.cfg` – Custom configuration file (for 2 classes)
- `obj.data` – Dataset metadata
- `obj.names` – Class labels (`with_mask`, `without_mask`)
- `process.py` – Script to generate `train.txt` and `test.txt` for training

> ⚠️ **Note**: The dataset (`obj.zip`) is not included here. Download it using the link below.

---

## 📦 Dataset Download

**Kaggle:**  
🔗 [Labeled Mask Dataset (YOLO Format)](https://www.kaggle.com/techzizou/labeled-mask-dataset-yolo-darknet)

- **Total Images:** 1510  
  - ~1350 manually labeled  
  - ~150 from Roboflow
- **Image Type:** Mostly close-up (~1300), with a few long-shot (~200)

You can also expand this dataset by adding your own images and labels. More sources are listed in the Medium article below.

---

## ⚙️ Model Overview

- **Framework:** Darknet  
- **Architecture:** YOLOv4-tiny  
- **Classes:**  
  - `with_mask`  
  - `without_mask`  
- Designed for **speed** and **real-time inference**

---

## 🚀 Try It Yourself

- 📔 [Google Colab Notebook](https://drive.google.com/file/d/1mhg7imcCQNVfmQsyU3H060uN9CWXJ-OH/view?usp=sharing)  

<p align="center">
  <img src="./demo2.gif" alt="Mask Detection Demo" width="250" />
</p>

---

## 🙌 Credits

**Dataset Sources:**
- Prajnasb (GitHub)  
- Roboflow (by Joseph Nelson)  
- x-zhangyang (GitHub)

---
