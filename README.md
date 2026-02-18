# ipl-analysis-and-prediction
A Machine Learning-based IPL Win Predictor built with Python. This project utilizes historical match data and ball-by-ball delivery datasets to estimate the winning probability of the chasing team in real-time. Features include data cleaning, feature engineering (CRR, RRR, wickets left), and a predictive pipeline using Logistic Regression.

IPL Win Predictor 🏏
This project is a Machine Learning-based Win Probability Predictor for IPL (Indian Premier League) matches. It calculates the likelihood of the chasing team winning at any point during the second innings based on real-time match parameters.

📊 Project Overview
Predicting the outcome of a T20 match is complex due to its fast-paced nature. This project uses a Logistic Regression model to provide a probability-based output (e.g., Team A: 60%, Team B: 40%) rather than a simple binary win/loss prediction.

📁 Dataset Description
The model is trained on a comprehensive IPL dataset (2008–2019):

matches.csv: Contains match-level data like city, winner, venue, and toss decisions.

deliveries.csv: Ball-by-ball data used to calculate current score, wickets fallen, and run rates.

teamwise_home_and_away.csv: Statistical data on team performances at various venues.

🛠️ Tech Stack
Language: Python

Libraries: * pandas & numpy for data manipulation

scikit-learn for the ML pipeline and Logistic Regression

matplotlib for match progression visualization

pickle for model serialization

🚀 Key Features & Preprocessing
Data Cleaning: Handled team name changes (e.g., renamed Delhi Daredevils to Delhi Capitals and Deccan Chargers to Sunrisers Hyderabad).

Feature Engineering: Created vital real-time metrics:

Current Run Rate (CRR)

Required Run Rate (RRR)

Wickets Left

Runs Remaining & Balls Remaining

Predictive Pipeline: A Scikit-Learn pipeline that handles OneHotEncoding for categorical data (City, Teams) and the Logistic Regression model.

📈 Model Performance
Algorithm: Logistic Regression (chosen over Random Forest to ensure smooth probability transitions rather than extreme 0 or 1 predictions).

Accuracy: ~79.7% on the test dataset.
