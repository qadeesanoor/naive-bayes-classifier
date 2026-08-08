# Naive Bayes Classifier

A machine learning project that demonstrates the **Naive Bayes classification algorithm** through an animal-petting prediction system. The model uses an animal's size and color to calculate probabilities and predict whether the animal can be petted.

The project includes a **Flask backend**, an **HTML/CSS/JavaScript frontend**, and a CSV dataset.

## Project Overview

Naive Bayes is a probabilistic classification algorithm based on **Bayes' Theorem**. It assumes that the input features are conditionally independent given the target class.

In this project, the classifier predicts one of two outcomes:

* Can be petted
* Cannot be petted

The prediction is calculated using the animal's:

* Size
* Color

The animal name is collected by the frontend but is not currently used in the prediction calculation.

## How It Works

The system calculates:

1. Prior probability of an animal being pettable.
2. Prior probability of an animal not being pettable.
3. Conditional probabilities based on size.
4. Conditional probabilities based on color.
5. The final probability for both possible classes.
6. The class with the higher probability is selected as the prediction.

The core calculation follows:

```text
P(Yes | Features) ∝ P(Size | Yes) × P(Color | Yes) × P(Yes)

P(No | Features) ∝ P(Size | No) × P(Color | No) × P(No)
```

The larger probability determines the final prediction.

## Project Structure

```text
Naive-bayes-classifier/
│
├── AnimalInformation.csv
├── backend.py
├── frontend.html
├── image.jpg
└── README.md
```

## Dataset

The `AnimalInformation.csv` file contains information about animals and their characteristics.

The dataset is loaded using Pandas and its columns are renamed as:

```text
Index
Animal
Size
Color
Pettable
```

The classifier uses:

* `Size`
* `Color`

as prediction features and `Pettable` as the target variable.

## Backend

The backend is developed using **Flask**.

The Flask application:

* Loads the dataset.
* Calculates prior probabilities.
* Calculates conditional probabilities.
* Receives prediction requests from the frontend.
* Performs the Naive Bayes calculation.
* Returns the prediction as JSON.

The prediction endpoint is:

```text
POST /predict
```

The backend runs locally on:

```text
http://127.0.0.1:5000
```

## Frontend

The frontend is created using:

* HTML
* CSS
* JavaScript

Users can select:

* Animal color
* Animal size
* Animal name

After clicking the **Predict** button, the frontend sends the selected values to the Flask backend.

The backend processes the input and returns the prediction.

## Technologies Used

* Python
* Pandas
* Flask
* Flask-CORS
* HTML
* CSS
* JavaScript
* Naive Bayes

## Installation

Clone the repository:

```bash
git clone https://github.com/qadeesanoor/Naive-bayes-classifier.git
```

Move into the project directory:

```bash
cd Naive-bayes-classifier
```

Install the required Python libraries:

```bash
pip install flask pandas flask-cors
```

## Running the Project

### Step 1: Start the Backend

Run:

```bash
python backend.py
```

The Flask server will start on:

```text
http://127.0.0.1:5000
```

### Step 2: Open the Frontend

Open:

```text
frontend.html
```

in a web browser.

Select the required animal characteristics and click **Predict**.

The frontend will communicate with the Flask backend and display the prediction.

## Example

Input:

```text
Color: Brown
Size: Medium
Animal: Dog
```

The system calculates the corresponding probabilities and returns either:

```text
Prediction: Can be petted
```

or:

```text
Prediction: Cannot be petted
```

## Key Features

* Simple implementation of Naive Bayes.
* Probability-based classification.
* CSV-based dataset.
* Flask REST API.
* Interactive HTML frontend.
* Real-time prediction through frontend-backend communication.
* CORS support for frontend requests.

## Future Improvements

Possible improvements include:

* Using the animal name as an additional prediction feature.
* Adding more animal characteristics.
* Implementing Laplace smoothing for zero probabilities.
* Adding model accuracy and evaluation metrics.
* Improving the frontend interface.
* Deploying the application online.
* Adding a larger and more diverse dataset.
