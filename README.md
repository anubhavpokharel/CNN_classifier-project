# FC Barcelona Footballer CNN Classifier (TensorFlow & FastAPI)

A modern Convolutional Neural Network (CNN) web application built using **TensorFlow, FastAPI, and Vanilla HTML/CSS/JS**. The project is themed in FC Barcelona (Blaugrana) colors with a dark glassmorphic dashboard, real-time training graphs, and an interactive prediction sandbox to import/upload images to see classifier predictions and layer activation maps.

The model is trained to identify three iconic Barcelona players:

* **Lionel Messi**
* **Lamine Yamal**
* **Robert Lewandowski**

---

## Features

* **Dataset Downloader**: Pulls high-quality player images directly from the internet using Wikimedia Commons URLs and DuckDuckGo queries.
* **Interactive Trainer**: Train the custom 3-layer CNN model directly from the UI, customize epochs, learning rate, and batch size, and observe accuracy/loss charts update in real-time.
* **Custom Uploads**: Directly upload player images from the UI to expand and customize the training set.
* **Inference Playground**: Drag and drop or browse test images to classify them using the trained CNN.
* **Activation Maps Visualizer**: Displays 16 feature maps from the first convolutional layer (using a scientific Viridis colormap) to show what edges, shapes, and textures the network detects in the imported image.

---

## Project Structure

```text
├── backend/
│   ├── main.py            # FastAPI Web Server
│   ├── model_utils.py     # TensorFlow custom CNN and inference logic
│   ├── dataset_prep.py    # Image downloader and folder setup script
│   └── requirements.txt   # Python dependencies
├── frontend/
│   ├── index.html         # Premium Blaugrana glassmorphism dashboard UI
│   ├── style.css          # Visual layout, dark theme, and micro-animations
│   └── app.js             # API integrations, chart updates, and event logic
└── dataset/               # Auto-created directory for training images
    ├── messi/
    ├── yamal/
    └── lewandowski/
```

---

## Setup & Running Instructions

### 1. Install Dependencies

Ensure you are in the project root directory, then activate the virtual environment and install the required Python packages:

```powershell
# Activate virtual environment (Windows PowerShell)
.venv\Scripts\Activate.ps1

# Install requirements
pip install -r backend/requirements.txt
```

### 2. Run the Application

Start the FastAPI server:

```bash
python backend/main.py
```

By default, the server runs on `http://127.0.0.1:8000`. Open this URL in your web browser.

---

## Usage Guide

1. **Pull Player Images**: Click **Pull Player Images** in the top-left of the Dashboard. The backend will automatically create folders and download 15 images per player from the internet. You will see the counts increase from `0` to `15`.
2. **Add Custom Images (Optional)**: Click **Add training photo** on any player's card to upload your own custom training images.
3. **Train the CNN**: Choose your hyperparameters (e.g., 10 epochs) and click **Train Convolutional Neural Network**. Watch the loss and accuracy metrics stream in real time and see the chart plot the curves.
4. **Import & Predict**: Once trained (the badge will show **Model Trained** in green), drag and drop or browse a footballer's image in the **Inference Sandbox** to get prediction scores and view the feature map activations of the first Conv layer!
