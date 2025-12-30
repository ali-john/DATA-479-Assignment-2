# ML Model + Docker + FastAPI

## General description

This code shows an example using FastAPI and Docker to run a simple machine learning model (Random Forest Classifier) ​​trained with the scikit-learn library.

## Quick start

There are two important scripts in this repository:

- generate-model.py: This file downloads the dataset mnist_784, trains the model (Random Forest Classifier) ​​and generates a new file with the already trained model.
- You can skip running generate-model.py file. Download the existing weights from [here](https://drive.google.com/file/d/10S3THIxrvsUwQzLJkJlPfw87zr7OeXA2/view?usp=sharing) and put it in the same directory where you put the other files. 
- app.py: This file creates an endpoint to process HTTP requests to get a prediction using the pre-trained model

### Install dependencies

> **Note:** It is mandatory to have Python and Pip installed in your environment

To install the dependencies run the following command:

```
pip install -r requirements.txt
```

### (optional )Train the model

To train the model run the following command:

```
python generate-model.py
```

### Run the FastAPI application

To run the FastAPI application run the following command:

```
uvicorn app:app --reload
```

### Build and run the docker container

To build the docker container run the following command:

```
docker build -t ml-app .
```

To run the docker container use the following command:

```
docker run --name test -p 5500:5500 ml-app
```

