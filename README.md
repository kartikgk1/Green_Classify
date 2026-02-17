## Greenclassify
A Deep Learning–Based Vegetable Classification System

Author: Kartik Bhuwad
🎓 B.Tech CSE Student — Dr. D. Y. Patil Agri. & Technical University, Talsande, Kolhapur

## 📌 Project Overview

Greenclassify is a deep learning–powered image classification system that identifies different types of vegetables from images.
The model is trained using Transfer Learning (MobileNetV2) and achieves ~99.6% test accuracy on a dataset containing 15 vegetable classes.
The trained model (.h5) is deployed using a Flask web application for real-time predictions.

## 🧠 Model Architecture

Base Model: MobileNetV2 (Pretrained on ImageNet)

Transfer Learning

Custom Classification Head

GlobalAveragePooling2D

Dropout (0.3)

Dense (128 units, ReLU)

Output Layer (15 classes, Softmax)

## 📂 Dataset Structure
<details> <summary>Click to expand</summary>
vegetable_dataset/
│
├── train/
│   ├── Bean/
│   ├── Bitter_Gourd/
│   ├── Bottle_Gourd/
│   ├── Brinjal/
│   ├── Broccoli/
│   ├── Cabbage/
│   ├── Capsicum/
│   ├── Carrot/
│   ├── Cauliflower/
│   ├── Cucumber/
│   ├── Papaya/
│   ├── Potato/
│   ├── Pumpkin/
│   ├── Radish/
│   └── Tomato/
│
├── validation/
│   └── (same structure as train)
│
└── test/
    └── (same structure as train)

</details>

Total Classes: 15
Images per class: ~1000
Total Images: ~45,000

## 🌐 Backend Flow

User uploads an image

Image is resized to 224×224

Normalization (1/255)

Model predicts the vegetable class

Result displayed on UI

## 🚀 Training Details

Image Size: 224 × 224

Batch Size: 32

Optimizer: Adam

Loss Function: Categorical Crossentropy

Data Augmentation

Rotation

Zoom

Horizontal Flip

Early Stopping & Model Checkpoint used

Final Test Accuracy: ~99.6%

## 🖥️ Frontend Flow

index.html

Landing page

“Predict the Vegetable” button

prediction.html

Upload image

Submit to Flask backend

result.html

Displays predicted vegetable

Confidence percentage

Buttons:

Predict Another

Back Home

## 🛠️ Installation & Setup
### 1️⃣ Clone the Repository
git clone https://github.com/wahid-jamadar/vegetable-classification.git
cd vegetable-classification

### 2️⃣ Install Dependencies
pip install tensorflow flask numpy pillow

### 3️⃣ Train the Model (Optional)
python train-model.py

### 4️⃣ Run the Flask App
python app.py


Open in browser:

http://127.0.0.1:5000/

🎯 Learning Outcomes

Strong understanding of CNNs

Practical experience with Transfer Learning (MobileNetV2)

Built and deployed a real-time ML web application using Flask

Integrated trained .h5 model with frontend UI

Hands-on experience with image preprocessing & prediction pipelines

### 📌 Future Improvements

Add user authentication

Store prediction history

Deploy on cloud (AWS / Render / Railway)

Convert model to TensorFlow Lite for mobile apps

Add more vegetable classes

## ⭐ Support

If you like this project, please ⭐ star the repo and feel free to fork it!

## 👨‍💻 About Me

Kartik Bhuwad <br>
B.Tech CSE Student <br>
Dr. D. Y. Patil Agri. & Technical University, Kolhapur <br>
📫 Connect on LinkedIn / GitHub <br>
