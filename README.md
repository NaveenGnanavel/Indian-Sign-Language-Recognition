# Indian Sign Language Recognition Using Deep Learning

## Project Overview

This project focuses on developing an Indian Sign Language (ISL) alphabet recognition system using Deep Learning and Computer Vision. The system identifies hand gestures from input images and predicts the corresponding alphabet with a confidence score.

The project uses Transfer Learning with MobileNetV2 to classify different Indian Sign Language alphabet gestures.

## Project Objectives

- Develop an image classification model for Indian Sign Language alphabet recognition.
- Perform image preprocessing and data augmentation.
- Implement a deep learning model using Transfer Learning.
- Evaluate model performance using classification metrics.
- Predict alphabet gestures from new input images.

## Dataset Description

The project uses the Indian Sign Language Alphabet Image Dataset provided for the DataMites PRAICP-1000 project.

**Dataset Details:**
- Dataset Type: Image Classification
- Input: Hand gesture images
- Classes: Alphabet gesture categories available in the dataset
- Image Formats: JPG, JPEG, and PNG

**Dataset Download:** [Indian Sign Language Dataset](https://d3ilbtxij3aepc.cloudfront.net/projects/AI-Capstone-Projects/PRAICP-1000-IndiSignLang.zip)

**Note:** The dataset is not included in this repository. Download and extract it separately before running the notebook.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Model Architecture

**MobileNetV2** is used as the primary deep learning model through Transfer Learning. Its pretrained ImageNet weights help extract important image features while maintaining computational efficiency.

The model is trained to classify Indian Sign Language alphabet gestures into their corresponding categories.

## Project Workflow

1. Dataset collection and exploration
2. Image preprocessing and resizing
3. Exploratory Data Analysis
4. Training, validation, and testing split
5. Data augmentation
6. MobileNetV2 model development
7. Model training and validation
8. Model evaluation
9. Prediction using new images

## Model Evaluation

The model performance is evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Project Structure

```text
Indian-Sign-Language-Recognition/
│
├── README.md
├── ISL_Recognition.ipynb
├── requirements.txt
├── .gitignore
│
└── models/
    ├── best_isl_model.keras
    ├── isl_mobilenetv2_model.keras
    └── class_names.json
```

## Trained Model Files

The `models/` directory contains the trained model files and class-label mapping.

| File | Description |
|---|---|
| best_isl_model.keras | Best model checkpoint saved during training |
| isl_mobilenetv2_model.keras | Saved MobileNetV2 model |
| class_names.json | Mapping of class indices to alphabet labels |

## Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Indian-Sign-Language-Recognition.git
```

### 2. Navigate to the Project Directory

```bash
cd Indian-Sign-Language-Recognition
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Download the Dataset

Download the dataset using the source link provided above and extract it into the project directory.

### 5. Run the Jupyter Notebook

```bash
jupyter notebook
```

Open `ISL_Recognition.ipynb` and execute the notebook cells in sequence.

## Prediction

The trained MobileNetV2 model accepts a sign-language image as input and predicts the corresponding alphabet along with its confidence score.

## Conclusion

This project demonstrates the application of deep learning and transfer learning for Indian Sign Language alphabet recognition. By applying image preprocessing, data augmentation, and MobileNetV2, the system can identify alphabet gestures from input images. The project provides a foundation for developing more advanced sign-language recognition applications.

## Future Enhancements

- Implement real-time sign recognition using a webcam.
- Extend recognition to words and sentences.
- Improve model performance using larger and more diverse datasets.
- Develop a user-friendly web application.

## Author

**Naveen Gnanavel**

- GitHub: [NaveenGnanavel](https://github.com/NaveenGnanavel)
- LinkedIn: [Naveen Gnanavel](https://www.linkedin.com/in/naveen-gnanavel-a570a1301/)

---

**Project Category:** Artificial Intelligence | Deep Learning | Computer Vision | Image Classification
