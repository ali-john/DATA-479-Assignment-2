

# MNIST Handwritten Digit Recognition API

This repository contains a FastAPI application that serves a Scikit-learn Random Forest classifier trained on the MNIST dataset. The API accepts image uploads and returns the predicted digit (0-9).

## Features

*   **FastAPI Web Service:** High-performance asynchronous API for model inference.
*   **Image Processing:** Automatic conversion to grayscale, resizing to 28x28 pixels, and flattening.
*   **Model Training:** Script to download MNIST data and train a Random Forest Classifier.
*   **Docker Support:** Containerized deployment instructions.

## Prerequisites

*   Python 3.8+
*   Pip
*   Docker (Optional, for containerized deployment)

## Installation

Install the required dependencies using pip:

```bash
pip install fastapi uvicorn scikit-learn numpy Pillow
```

## Usage

### 1. Training the Model

You can train the model locally using the provided script. This will download the MNIST dataset, train the classifier, and save the model as `model.pkl`.

```bash
python generate-model.py
```

*Note: A pre-trained `model.pkl` may be available. If you skip training, ensure `model.pkl` is present in the project directory before running the app.*

### 2. Running the API

Start the FastAPI development server:

```bash
uvicorn app:app --reload
```

The API will be available at `http://localhost:8000`.

### 3. Making Predictions

Send a POST request to `/predict/` with an image file.

**Using cURL:**
```bash
curl -X POST http://localhost:8000/predict/ \
     -F "file=@path/to/digit_image.png"
```

**Response:**
```json
{
  "prediction": 5
}
```

*Image Requirements:* The model expects images of handwritten digits. The API automatically preprocesses the input by converting it to grayscale and resizing it to 28x28 pixels.

## Docker Deployment

You can build and run the application using Docker.

**Build the image:**
```bash
docker build -t ml-app .
```

**Run the container:**
```bash
docker run --name test -p 5500:5500 ml-app
```

The API will be accessible at `http://localhost:5500`.

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Returns application info. |
| `POST` | `/predict/` | Accepts an image file and returns the predicted digit. |

## Project Structure

```text
.
├── app.py              # FastAPI application and prediction endpoint
├── generate-model.py   # Script to train and save the model
├── model.pkl           # Serialized trained model (generated or downloaded)
├── requirements.txt    # Python dependencies
└── README.md           # This file
```
