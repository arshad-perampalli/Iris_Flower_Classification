# Iris Flower Classification

**Iris Flower Classification** is a simple machine learning demo that trains a Support Vector Machine (SVM) on the classic Iris dataset and exposes an interactive Streamlit app to make predictions from user-provided flower measurements.

🔗 Live Demo  **[ Iris Flower Classification – Live Application](https://irisflowerclassification-dutwi9cflydqkkht3vryty.streamlit.app/)**

---

## Project Overview

- **Goal:** Train an SVM classifier on the Iris dataset and provide a web-based UI to predict Iris species from sepal/petal measurements.
- **Main file:** `Iris.py` (loads data, trains the model, evaluates it, and serves a Streamlit UI)
- **Model:** scikit-learn `SVC` (RBF kernel)

---

## Features

- Trains and evaluates an SVM classifier (prints accuracy and classification report).
- Shows a confusion matrix heatmap (Matplotlib + Seaborn).
- Interactive Streamlit UI with sliders to input sepal/petal measurements and display predictions.

---

## Requirements

- Python 3.8+
- Packages:
  - streamlit
  - scikit-learn
  - pandas
  - numpy
  - seaborn
  - matplotlib

You can install them with:

```bash
pip install streamlit scikit-learn pandas numpy seaborn matplotlib
```

(Or add a `requirements.txt` and run `pip install -r requirements.txt`.)

---

## How to Run

1. Install dependencies (see above).
2. In the project directory, run:

```bash
streamlit run Iris.py
```

3. The Streamlit app will open in your browser. Use the sliders to provide measurements; the app shows the predicted species, model accuracy, and the confusion matrix.

---

## Results

![Input Form](https://github.com/arshad-perampalli/Iris_Flower_Classification/blob/4581e07c3d2797cdc99b890ef34192afeaa256a8/Output.png?raw=true)

---

