# Student Performance Prediction — EduMetric

A responsive learning-analytics dashboard to explore sample student outcomes and demonstrate an early-support estimator.

## Features
- Class-level performance KPIs and score distribution
- Searchable student performance register
- Interactive score estimator with input validation
- Python Random Forest training/evaluation workflow

## Run the dashboard
Open `index.html` in a browser or use VS Code Live Server.

## Train the machine-learning model
```bash
cd python
pip install -r requirements.txt
python train_model.py
```
The script trains a Random Forest classifier to identify students below the sample score threshold and saves a model artifact.

## Data & limitations
The CSV file contains synthetic sample records. The in-browser estimator is a transparent illustrative formula and is not connected to the trained Python model. It is not a validated educational assessment tool; real deployment requires consent, representative data, validation, privacy controls and educator oversight.

## Stack
HTML, CSS, JavaScript, Python, pandas, scikit-learn.
