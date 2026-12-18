# Student Performance Prediction System – EduMetric

## Project Description

EduMetric is a Student Performance Prediction System designed to analyze student academic performance and identify students who may need additional academic support.

This project provides an interactive dashboard to explore student performance, attendance, study hours, assignment scores, and other learning indicators.

It also includes a Python-based Machine Learning model using Random Forest Classification.

## Main Features

- **Dashboard:** Displays student performance statistics and key information.
- **Performance Analysis:** Shows student score distributions and learning indicators.
- **Student Records:** Allows users to search and view student performance records.
- **Performance Prediction:** Estimates student performance using learning indicators.
- **At-Risk Detection:** Identifies students who may need additional academic support.
- **Machine Learning:** Uses a Random Forest model for student risk classification.

## Technologies Used

- HTML
- CSS
- JavaScript
- Python
- Pandas
- Scikit-learn
- Random Forest Algorithm

## Project Structure

```text
Student-Performance-Prediction/
│
├── index.html
├── style.css
├── app.js
├── project-cover.svg
│
├── data/
│   └── student_performance.csv
│
├── python/
│   ├── train_model.py
│   └── requirements.txt
│
└── README.md
```

## Dataset

The project uses a sample student performance dataset containing:

- Study Hours
- Attendance
- Previous Score
- Assignment Score
- Sleep Hours
- Final Score
- At-Risk Status

## How to Run the Project

### Run the Web Application

1. Download or clone this repository.
2. Open the project folder.
3. Open `index.html` in a web browser.
4. Explore the dashboard and prediction features.

You can also use Visual Studio Code with Live Server.

### Run the Machine Learning Model

1. Install Python.
2. Open the terminal inside the project folder.
3. Navigate to the Python folder.

```bash
cd python
```

4. Install the required libraries.

```bash
pip install -r requirements.txt
```

5. Run the training script.

```bash
python train_model.py
```

The Random Forest model will be trained and saved as a `.joblib` file.

## Project Objectives

- Analyze student academic performance.
- Identify students who may be at academic risk.
- Understand the relationship between learning habits and academic results.
- Support early academic intervention.
- Demonstrate the use of Machine Learning in education.

## Important Note

This project is an educational demonstration using synthetic sample data. The web-based performance estimator uses a rule-based formula and is not directly connected to the trained Python Machine Learning model.

The predictions are not a validated educational assessment.

## Project Type

University Academic Project

## License

This project is developed for educational purposes.
