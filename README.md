#  Handwritten Digit Recognition using CNN and TensorFlow

A Convolutional Neural Network (CNN) implementation for recognizing handwritten digits (0–9) using the MNIST dataset. The model is built using TensorFlow/Keras and achieves high accuracy on the test dataset.

---

##  Overview

This project demonstrates how to build, train, and evaluate a Convolutional Neural Network (CNN) for image classification.

The model learns to recognize handwritten digits from the famous MNIST dataset, which contains 70,000 grayscale images of handwritten numbers.

---

##  Features

- Uses the MNIST handwritten digit dataset
- Built with TensorFlow and Keras
- Convolutional Neural Network (CNN) architecture
- Real-time prediction on test images
- Model evaluation and accuracy reporting
- Visualization of predictions using Matplotlib

---

##  Technologies Used

- Python 3.x
- TensorFlow / Keras
- NumPy
- Matplotlib

---

##  Project Structure

```text
MNIST-CNN/
│
├── digit_recognition.py
├── requirements.txt
├── README.md
└── screenshots/
    ├── training.png
    └── prediction.png
```

---

##  Dataset

This project uses the built-in MNIST dataset provided by TensorFlow.

### Dataset Details

| Dataset | Images |
|----------|---------:|
| Training | 60,000 |
| Testing | 10,000 |
| Image Size | 28 × 28 |
| Classes | 10 (Digits 0–9) |

Example digits:

```text
5 0 4 1 9 2 1 3 1 4
```

---

##  CNN Architecture

The model consists of:

```text
Input Layer (28x28x1)
        │
        ▼
Conv2D (32 filters, 3x3, ReLU)
        │
        ▼
MaxPooling2D (2x2)
        │
        ▼
Conv2D (64 filters, 3x3, ReLU)
        │
        ▼
MaxPooling2D (2x2)
        │
        ▼
Flatten
        │
        ▼
Dense (128, ReLU)
        │
        ▼
Dense (10, Softmax)
```

---

##  Installation

### Clone the Repository

```bash
git clone https://github.com/<your-username>/MNIST-CNN.git
cd MNIST-CNN
```

### Create Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate it:

#### Windows

```bash
venv\Scripts\activate
```

#### Linux / macOS

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

##  Running the Project

Execute:

```bash
python digit_recognition.py
```

The script will:

1. Load the MNIST dataset
2. Preprocess the images
3. Build the CNN model
4. Train the model
5. Evaluate performance
6. Predict handwritten digits
7. Display prediction results

---

##  Training

The model is trained using:

```python
optimizer='adam'
loss='sparse_categorical_crossentropy'
epochs=5
```

Validation Split:

```python
validation_split=0.1
```

---

##  Evaluation

After training, the model is evaluated on the test dataset.

Example output:

```text
Test Accuracy: 0.99
```

Expected accuracy:

```text
98% – 99%
```

depending on hardware and TensorFlow version.

---

##  Prediction Example

The model predicts the digit present in a test image.

Example:

```text
Predicted: 7
Actual: 7
```

The corresponding image is displayed using Matplotlib.

---

##  Screenshots

### Training Progress

Add your screenshot:

```markdown
![Training](screenshots/training.png)
```

### Prediction Result

Add your screenshot:

```markdown
![Prediction](screenshots/prediction.png)
```

---

##  Data Preprocessing

Images are normalized:

```python
x_train = x_train / 255.0
x_test = x_test / 255.0
```

Reshaped for CNN input:

```python
x_train = x_train.reshape(-1, 28, 28, 1)
x_test = x_test.reshape(-1, 28, 28, 1)
```

---

##  Results

| Metric | Value |
|----------|--------:|
| Training Accuracy | ~99% |
| Validation Accuracy | ~98% |
| Test Accuracy | ~98–99% |

---

##  Future Improvements

- Data augmentation
- Model checkpointing
- Hyperparameter tuning
- Deploy using Flask/FastAPI
- Build a web application
- Support custom handwritten images
- Convert model to TensorFlow Lite

---

##  Contributing

Contributions are welcome.

1. Fork the repository
2. Create a new branch

```bash
git checkout -b feature-name
```

3. Commit changes

```bash
git commit -m "Add new feature"
```

4. Push to GitHub

```bash
git push origin feature-name
```

5. Open a Pull Request

---

##  Author

**Harsh Patel**

---

##  License

This project is licensed under the MIT License.

Feel free to use, modify, and distribute it for educational and research purposes.
