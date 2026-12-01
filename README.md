# Indian Sign Language Recognition Using Deep Learning

## Project Overview

Indian Sign Language (ISL) Recognition is a deep learning project designed to recognize Indian Sign Language alphabet gestures from images. The project uses Convolutional Neural Networks (CNN) and MobileNetV2 transfer learning to classify hand gestures into their corresponding alphabet labels.

The primary objective is to develop an image classification model that can identify ISL alphabet signs and display the predicted alphabet along with its confidence score.

## Project Objectives

- Recognize Indian Sign Language alphabet gestures from images.
- Perform image preprocessing and data augmentation.
- Build an image classification model using MobileNetV2 transfer learning.
- Evaluate model performance using classification metrics.
- Predict alphabet signs from new input images.

## Dataset

The project uses the Indian Sign Language dataset provided for the DataMites AI Capstone Project (PRAICP-1000).

**Dataset Download:** [Indian Sign Language Dataset](https://d3ilbtxij3aepc.cloudfront.net/projects/AI-Capstone-Projects/PRAICP-1000-IndiSignLang.zip)

The dataset contains images of hand gestures representing different Indian Sign Language alphabet classes.

The dataset is not included in this repository because of its size. Download it from the source link and extract it into the project directory before running the notebook.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- MobileNetV2

## Model Architecture

**MobileNetV2 with Transfer Learning**

MobileNetV2 is used as the primary model because it is a lightweight and efficient convolutional neural network architecture.

The pretrained ImageNet weights are used as the feature extractor, with additional classification layers to recognize Indian Sign Language alphabet gestures.

## Project Workflow

1. **Data Collection:** Download and load the Indian Sign Language dataset.
2. **Data Exploration:** Explore the image classes and dataset distribution.
3. **Image Preprocessing:** Resize images to 224 × 224 pixels and apply MobileNetV2 preprocessing.
4. **Data Splitting:** Divide the dataset into training, validation, and testing sets.
5. **Data Augmentation:** Apply suitable transformations such as rotation, zoom, and translation to improve model generalization.
6. **Model Building:** Develop the classification model using MobileNetV2 transfer learning.
7. **Model Training:** Train the model using the training dataset and monitor validation performance.
8. **Model Evaluation:** Evaluate performance using accuracy, precision, recall, F1-score, and a confusion matrix.
9. **Prediction:** Predict the alphabet from a new sign language image and display the confidence score.

## Model Evaluation

The trained model is evaluated using the following metrics:

- **Accuracy:** Measures the overall percentage of correctly classified images.
- **Precision:** Measures how many predicted class labels are correct.
- **Recall:** Measures how many actual class samples are correctly identified.
- **F1-Score:** Represents the balance between precision and recall.
- **Confusion Matrix:** Shows the classification performance across different alphabet classes.

The detailed classification results are saved in the `outputs/classification_report.csv` file.

## Project Structure

```text
Indian-Sign-Language-Recognition/
│
├── ISL_Recognition.ipynb
├── README.md
├── requirements.txt
│
├── models/
│   ├── best_isl_model.keras
│   ├── isl_mobilenetv2_model.keras
│   └── class_names.json
│
└── outputs/
    ├── prediction_result.png
    └── classification_report.csv
```

## Output Files

The `outputs/` folder contains the prediction visualization and model evaluation results.

| File Name | Description |
|---|---|
| `prediction_result.png` | Displays the input sign image, predicted alphabet, and confidence score. |
| `classification_report.csv` | Contains precision, recall, F1-score, and support for each alphabet class. |

### Sample Prediction Output

The prediction image is saved as:

`outputs/prediction_result.png`

It displays the input hand gesture, predicted alphabet, and confidence score.

### Classification Report

The classification report is saved as:

`outputs/classification_report.csv`

It provides class-wise performance metrics to help analyze the model's classification results.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/NaveenGnanavel/Indian-Sign-Language-Recognition.git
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

Open `ISL_Recognition.ipynb` and execute the notebook cells in the correct order.

## Model Files

The trained model files are stored in the `models/` directory.

- `best_isl_model.keras` – Best saved model checkpoint.
- `isl_mobilenetv2_model.keras` – Trained MobileNetV2 model.
- `class_names.json` – Stores the alphabet class names used for prediction.

## Results

The project demonstrates the application of deep learning and transfer learning for Indian Sign Language alphabet recognition.

The trained model can classify input gesture images and return the predicted alphabet with its corresponding confidence score.

Refer to the generated classification report and prediction image in the `outputs/` directory for the actual evaluation results.

## Future Enhancements

- Extend recognition to complete sign language words and sentences.
- Develop real-time sign recognition using a webcam.
- Integrate speech and text conversion.
- Improve model performance with larger and more diverse datasets.
- Develop a user-friendly web application for sign language recognition.

## Conclusion

This project demonstrates how deep learning and MobileNetV2 transfer learning can be applied to Indian Sign Language alphabet recognition. By combining image preprocessing, data augmentation, model training, and performance evaluation, the system provides a foundation for recognizing hand gestures from images. This project also highlights the potential of AI-based applications in improving communication accessibility.

## Author

**Naveen Gnanavel**

- GitHub: [NaveenGnanavel](https://github.com/NaveenGnanavel)
- LinkedIn: [Naveen Gnanavel](https://www.linkedin.com/in/naveen-gnanavel-a570a1301/)

---

*Developed as part of the DataMites AI Capstone Project (PRAICP-1000).* 
