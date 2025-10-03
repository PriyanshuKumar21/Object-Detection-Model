## Tensorflow Object Detection

This project is a simple object detection system built using TensorFlow 2 and the TensorFlow Object Detection (TFOD) API. It uses a pre-trained model from the official TF2 Model Zoo, optimized to balance speed and accuracy. The workflow is organized into two Jupyter notebooks that make training and testing easy to follow, even for beginners.

### 🚀 What We Used

- Python 3.9 → chosen for compatibility with pre-trained models
- TensorFlow 2 (GPU optional)
- TensorFlow Object Detection API
- Libraries: OpenCV, NumPy, Matplotlib, Pillow, lxml, Pandas
- Annotation Tool: LabelImg (included in `Tensorflow/labelimg`)
- Protobuf Compiler: (included in `Tensorflow/protoc`)

### 📦 Pretrained Model

- SSD MobileNet V2 FPNLite 320x320 (COCO, TF2)
  - Lightweight, fast, and suitable for real-time detection
  - Chosen for its balance between accuracy and performance
  - Download from the TensorFlow 2 Model Zoo and place under: `Tensorflow/workspace/pre-trained-models/`

### 🔎 How It Works

1. Collect and label images of your custom classes using bounding boxes (saved as PASCAL VOC XML).
2. Split images into:
   - `Tensorflow/workspace/images/train`
   - `Tensorflow/workspace/images/test`
3. Convert images + annotations into TFRecords using the provided script.
4. Configure the pipeline file with your dataset and class details.
5. Train the model and monitor progress using TensorBoard.
6. Export the trained model for inference on images, videos, or webcam input.

### ⚡ Quick Setup

#### Clone Repository

```bash
git clone https://github.com/PriyanshuKumar21/Object-Detection-Model
cd TFODCourse
```

#### Create Virtual Environment

```bash
python -m venv tfod
# Windows
.\n+tfod
\
Scripts
\
activate
# Linux/Mac
source tfod/bin/activate
```

#### Install Dependencies

```bash
python -m pip install --upgrade pip
pip install tensorflow opencv-python matplotlib pillow lxml jupyter ipykernel protobuf pandas
python -m ipykernel install --user --name=tfodj
```

#### Download Pretrained Model

- Get `ssd_mobilenet_v2_fpnlite_320x320` (TF2) and extract into:
  - `Tensorflow/workspace/pre-trained-models/`

#### Protobuf Compiler

- Already included under: `Tensorflow/protoc/bin/protoc.exe`
- Used to compile TFOD API protos during setup.

### 📝 Using the Notebooks

1. `1. Image Collection.ipynb` → organize or capture images
2. `2. Training and Detection.ipynb` →
   - Install TFOD API
   - Generate TFRecords
   - Configure + start training
   - Visualize metrics with TensorBoard
   - Export trained model
   - Run detections (images/webcam)

TensorBoard (recommended):

```bash
tensorboard --logdir Tensorflow/workspace/models/<your_model_name>
```

### 📂 Folder Structure

- `Tensorflow/workspace/images/train` → training images + annotations
- `Tensorflow/workspace/images/test` → testing images + annotations
- `Tensorflow/workspace/pre-trained-models/` → pretrained models
- `Tensorflow/scripts/generate_tfrecord.py` → TFRecord generation script
- `Tensorflow/models` → TFOD API source
- `Tensorflow/protoc` → Protobuf binaries

### 🙌 Credits

- Developed with TensorFlow 2 and the TFOD API
- Pretrained SSD MobileNet V2 FPNLite 320x320 model (COCO dataset)
