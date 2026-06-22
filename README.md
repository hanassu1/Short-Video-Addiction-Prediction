# Short Video Addiction Prediction

A machine learning project that predicts a user's short-video addiction level based on behavioral and usage-related survey inputs.

## Live Demo

[Open the Streamlit App](https://short-video-addiction-app-h23k2xrlcqk4mlqmjbqenu.streamlit.app/)

## Project Files

```text
Short-Video-Addiction-Prediction/
├── Short_Video_Addiction_ML_Project.ipynb
├── Short-Videos Addiction.csv
├── model.pkl
├── app.py
├── requirements.txt
└── README.md
```

## Dataset

The dataset contains survey-based features related to short-video usage behavior.  
The model uses 10 input features:

```text
gender, age_group, daily_hours, open_freq, reduce_try,
time_loss, hard_stop, long_vid_bored, escape_use, sleep_impact
```

## Prediction Classes

- Not Addicted / Low Addiction
- At Risk / Moderate Addiction
- Addicted / High Addiction

## Workflow

- Data loading and exploration
- Data preprocessing and encoding
- Model training
- Model evaluation
- Hyperparameter tuning
- Model saving using `model.pkl`
- Streamlit deployment

## Models Used

- Logistic Regression
- Support Vector Machine (SVM)
- Random Forest

The deployed model is:

```text
SVC(C=100, gamma=0.01)
```

## Results

| Model | Accuracy |
|---|---:|
| Logistic Regression | 95.35% |
| SVM Default | 95.35% |
| Random Forest | 90.70% |
| Tuned SVM | 95.35% |

## How to Run Locally

Install requirements:

```bash
pip install -r requirements.txt
```

Run the Streamlit app:

```bash
streamlit run app.py
```

Or open the notebook:

```bash
jupyter notebook Short_Video_Addiction_ML_Project.ipynb
```

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Streamlit
- Pickle

## Future Work

- Increase the dataset size.
- Add cross-validation results.
- Improve feature engineering.
- Add model explainability.
- Test additional models such as XGBoost or Gradient Boosting.

## Author

This project was developed as a group machine learning project.
Team members:
• Hana Alsalman
• Danah Almansour
• Jinan Alanazi
• Lama Alanazi
• Lama Alrashidi
Data Science and Analytics Students  
Princess Nourah bint Abdulrahman University

