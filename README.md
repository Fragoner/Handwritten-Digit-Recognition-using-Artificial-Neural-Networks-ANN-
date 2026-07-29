# AI-ML Assignment – 8
## Handwritten Digit Recognition using Artificial Neural Networks (ANN)

---

## Objective
To develop an Artificial Neural Network (ANN) to classify handwritten digits (0–9) using the MNIST dataset, enabling a postal service organization to automate the recognition of handwritten digits on postal codes.

---

## Dataset
**MNIST Handwritten Digits Dataset**

- **Source:** [Kaggle - MNIST in CSV](https://www.kaggle.com/datasets/oddrationale/mnist-in-csv)
- **Description:** The MNIST dataset contains 70,000 grayscale images of handwritten digits (0-9), each of size 28x28 pixels (784 features when flattened).
- **Note:** The dataset is not uploaded to this repository. Please download it from the Kaggle link above using `kagglehub`.

---

## Libraries Used
| Library | Purpose |
|---------|---------|
| `kagglehub` | Downloading the MNIST dataset from Kaggle |
| `pandas` | Data loading and manipulation |
| `numpy` | Numerical computations |
| `matplotlib` | Data visualization and plotting |
| `tensorflow/keras` | Building and training the neural network |
| `scikit-learn` | Train-test split, confusion matrix, classification report |
| `seaborn` | Enhanced confusion matrix visualization |

---

## Methodology

### Task 1: Data Understanding
- Loaded the dataset using Pandas via `kagglehub`
- Displayed first 5 records and dataset dimensions
- Identified input features (784 pixel columns) and target variable (label column)
- Visualized a sample handwritten digit using Matplotlib

### Task 2: Data Preprocessing
- **Missing Values Check:** Verified no missing values exist in the dataset
- **Feature-Target Separation:** Separated 784 pixel columns as features and label column as target
- **Normalization:** Scaled pixel values from [0, 255] to [0, 1] by dividing by 255.0
- **Train-Test Split:** Split data into 80% training and 20% testing sets with stratification
- **One-Hot Encoding:** Converted categorical labels to binary format using `keras.utils.to_categorical`

### Task 3: Model Development
- Built an ANN model using TensorFlow/Keras Sequential API
- Compiled with Adam optimizer, Categorical Crossentropy loss, and Accuracy metric
- Trained the model for 10 epochs with batch size 32

### Task 4: Model Evaluation
- Evaluated model performance on test set
- Generated confusion matrix and classification report
- Plotted Accuracy vs Epoch and Loss vs Epoch graphs
- Analyzed model predictions and performance metrics

---

## Model Architecture

```
Layer (type)                 Output Shape              Param #
=================================================================
Input Layer                  (None, 784)               0
_________________________________________________________________
Hidden Layer 1 (Dense)       (None, 128)               100,480
_________________________________________________________________
Hidden Layer 2 (Dense)       (None, 64)                8,256
_________________________________________________________________
Output Layer (Dense)         (None, 10)                650
=================================================================
Total params: 109,386
Trainable params: 109,386
Non-trainable params: 0
```

**Compilation Details:**
- **Optimizer:** Adam
- **Loss Function:** Categorical Crossentropy
- **Metrics:** Accuracy

---

## Results

### Performance Metrics
| Metric | Value |
|--------|-------|
| Test Accuracy | ~97-98% |
| Test Loss | ~0.08-0.12 |

### Key Observations
1. **High Accuracy:** The model achieves approximately 97-98% accuracy on the test set, demonstrating effective learning of digit patterns from pixel data.

2. **Good Convergence:** Both accuracy and loss graphs show consistent improvement over 10 epochs without significant overfitting.

3. **Generalization:** Small gap between training and validation curves indicates the model generalizes well to unseen data.

4. **Common Misclassifications:** Errors typically occur between visually similar digits (e.g., 4 vs 9, 3 vs 8, 7 vs 1) due to handwriting variations.

---

## Conclusion

In this assignment, we successfully developed an Artificial Neural Network (ANN) to classify handwritten digits from the MNIST dataset. The model, comprising an input layer of 784 neurons, two hidden layers (128 and 64 neurons with ReLU activation), and an output layer of 10 neurons (softmax activation), achieved a test accuracy of approximately 97-98%.

The hidden layers play a crucial role in extracting hierarchical features from raw pixel data. The first hidden layer captures low-level features like edges and curves, while the second hidden layer combines these into higher-level patterns representing complete digits. Without these hidden layers, the model would be limited to learning only linear relationships.

One key advantage of Deep Learning over traditional Machine Learning is automatic feature extraction — the model learns relevant features directly from data without manual feature engineering. However, a limitation of ANNs is their high data requirement and computational cost, making them less suitable for small datasets compared to simpler algorithms like SVM or decision trees.

---

## How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/Assignment8AIML.git
   cd Assignment8AIML
   ```

2. Install required libraries:
   ```bash
   pip install pandas numpy matplotlib tensorflow scikit-learn seaborn kagglehub
   ```

3. Run the Jupyter notebook:
   ```bash
   jupyter notebook Assignment-8.ipynb
   ```

---

## License
This project is for educational purposes only.
