\# PRODIGY\_ML\_03

Cats vs Dogs Image Classification using Support Vector Machine



\## Project Overview

This project focuses on building an image classification system to distinguish between cats and dogs using a Support Vector Machine (SVM). The model is trained on preprocessed image data where each image is resized, flattened, and normalized before being used for classification. This project is developed as part of the Prodigy Infotech Machine Learning Internship.



\## Objective

To implement a machine learning pipeline that:

\- Preprocesses image data

\- Trains a Support Vector Machine classifier

\- Evaluates model performance using standard metrics

\- Saves trained models and evaluation outputs



\## Dataset

The dataset consists of labeled images of cats and dogs, organized into training and testing directories. Each image is resized to a fixed dimension before feature extraction.



\## Project Structure

PRODIGY\_ML\_03/

├── data/

│ ├── train/

│ │ ├── cat/

│ │ └── dog/

├── outputs/

│ ├── svm\_model.pkl

│ ├── confusion\_matrix.png

│ └── metrics.txt

├── cats\_dogs\_svm.ipynb

└── README.md



\## Methodology

1\. Image data is loaded from the dataset directories.

2\. Images are resized to 64×64 pixels.

3\. Pixel values are normalized to improve model performance.

4\. Images are flattened into feature vectors.

5\. Data is split into training and testing sets.

6\. A linear Support Vector Machine is trained on the training data.

7\. Model performance is evaluated using accuracy, classification report, and confusion matrix.

8\. Trained model and evaluation results are saved for future use.



\## Tools and Technologies

\- Python

\- NumPy

\- OpenCV

\- Scikit-learn

\- Matplotlib

\- Seaborn

\- Jupyter Notebook



\## Evaluation Metrics

\- Accuracy Score

\- Precision

\- Recall

\- F1-Score

\- Confusion Matrix



\## Results

The trained SVM model demonstrates effective classification performance on the test dataset. Evaluation results and visualizations are saved in the `outputs` directory.



\## How to Run

1\. Ensure all required libraries are installed.

2\. Place the dataset in the `data` directory following the specified structure.

3\. Open the Jupyter Notebook file `cats\\\_dogs\\\_svm.ipynb`.

4\. Execute all cells sequentially.

5\. Review saved outputs in the `outputs` directory.



\## Conclusion

This project illustrates the application of Support Vector Machines for image classification tasks using traditional machine learning techniques. It provides a foundational understanding of image preprocessing and supervised classification.



\## Author

Parnika Guntoju

Machine Learning Intern

Prodigy Infotech

