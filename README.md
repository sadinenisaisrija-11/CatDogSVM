# CatDogSVM
# Cat vs Dog Image Classification using SVM

## Project Overview
This project classifies images of cats and dogs using a Support Vector Machine (SVM) model. The images are preprocessed using OpenCV, resized to a fixed size, and converted into feature vectors before training.

## Objective
To build a machine learning model that can identify whether an input image belongs to a cat or a dog.

## Technologies Used
- Python
- Jupyter Notebook
- OpenCV
- NumPy
- Scikit-Learn

## Dataset
The project uses the Microsoft Cats and Dogs dataset containing images of cats and dogs.

Dataset Structure:

PetImages/
├── Cat/
├── Dog/

## Project Workflow
1. Import required libraries.
2. Load cat and dog images.
3. Resize images to 64×64 pixels.
4. Convert images into feature vectors.
5. Split data into training and testing sets.
6. Train the SVM classifier.
7. Evaluate model performance.
8. Save the trained model.

## Model
Algorithm Used:
- Support Vector Machine (SVM)
- Kernel: Linear

## Results
- Accuracy Achieved: 54%
- Classification report generated using Scikit-Learn metrics.

## How to Run
1. Open Jupyter Notebook.
2. Run all cells sequentially.
3. Train the SVM model.
4. Check accuracy and classification report.
5. Save the trained model as `cat_dog_svm.pkl`.

## Output
The model predicts whether an image belongs to:
- Cat
- Dog

## Conclusion
A Cat vs Dog image classification system was successfully developed using SVM. The project demonstrates image preprocessing, feature extraction, model training, and evaluation using machine learning techniques.
