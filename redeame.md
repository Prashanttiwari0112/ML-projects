# SMS Spam Detection

This project is a Machine Learning based SMS Spam Detection system that classifies messages as Spam or Not Spam.

## Project Overview

The goal of this project is to detect spam messages using Natural Language Processing (NLP) and Machine Learning techniques.

The model analyzes SMS text and predicts whether the message is spam or legitimate.

## Technologies Used

- Python
- Scikit-learn
- Pandas
- NumPy
- Natural Language Processing (NLP)

## Project Workflow

1. Data Collection  
   SMS dataset was collected for training the model.

2. Data Cleaning  
   Unnecessary characters, punctuation, and stopwords were removed.

3. Data Preprocessing  
   Text data was processed using NLP techniques.

4. Feature Extraction  
   Text was converted into numerical form using vectorization.

5. Model Training  
   Machine Learning model was trained to classify spam and non-spam messages.

6. Application Development  
   The trained model was integrated into an application using **app.py**.

## Project Structure
sms-spam-detector
│
├── data_cleaning.ipynb
├── app.py
├── vectorizer.pkl
├── model.pkl
└── README.md

## How to Run the Project

1. Install required libraries
pip install pandas numpy scikit-learn

2. Run the application

 streamlit run app.py

## Author

Prashant Tiwari