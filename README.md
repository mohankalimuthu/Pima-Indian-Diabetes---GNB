![Author](https://img.shields.io/badge/Author-mohankalimuthu-563D7C?logo=github&logoColor=white) 

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1.x-013243?logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-1.x-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-005C8A?logo=plotly&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![Pickle](https://img.shields.io/badge/Pickle-.pkl%20Model-8A2BE2)
![Joblib](https://img.shields.io/badge/Joblib-Model%20Serialization-00A67E)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Project-102230?logo=tensorflow&logoColor=white)

![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Project-102230?logo=tensorflow&logoColor=white)
![GaussianNB](https://img.shields.io/badge/Model-Gaussian%20Naive%20Bayes-orange)
![Pickle](https://img.shields.io/badge/Model%20File-.pkl-8A2BE2)


![Dataset](https://img.shields.io/badge/Dataset-Pima%20Indians%20Diabetes-008080)

![GitHub Last Commit](https://img.shields.io/github/last-commit/mohankalimuthu/Pima-Indian-Diabetes---GNB)
![Repo Size](https://img.shields.io/github/repo-size/mohankalimuthu/Pima-Indian-Diabetes---GNB)
![Issues](https://img.shields.io/github/issues/mohankalimuthu/Pima-Indian-Diabetes---GNB)


# Pima-Indian-Diabetes
## Project Overview

Pima-Indian-Diabetes is a machine-learning project that predicts whether a person is likely to have diabetes based on medical features such as glucose level, BMI, pregnancies, age, etc.
This project uses the famous Pima Indians Diabetes Dataset, builds a ML model inside a Jupyter Notebook (.ipynb), and exports a trained model as a .pkl file for future predictions.

## Features
* End-to-end workflow inside Jupyter Notebook

* Data cleaning, preprocessing, feature analysis

* Model training using Gaussian Naive Bayes

* Pickle-based model saving for deployment

* Simple and lightweight ML pipeline

## Technologies Used

* Python

* Jupyter Notebook

* NumPy

* Pandas

* Scikit-learn

* Matplotlib / Seaborn

* Pickle

## Project Structure
```
Pima-Indian-Diabetes/
│
├── diabtes_GNB.ipynb        
├── dibbetes.pkl             
└── README.md      
```

## Dataset Description

The dataset contains medical values collected from Pima Indian women aged 21+.
Typical features include:

1. Pregnancies

2. Glucose Level

3. Blood Pressure

4. Skin Thickness

5. Insulin

6. BMI

7. Diabetes Pedigree Function

8. Age

9. Outcome (0 = No Diabetes, 1 = Diabetes) ->target

## Model Used

Gaussian Naive Bayes (GNB)
Selected because:

* Works well for small datasets

* Fast and simple

* Performs well when features are continuous

## How to Use the Model

1.  Install dependencies
   ```
     pip install numpy pandas scikit-learn
   ```
2. Load the model
```
  import pickle

  model = pickle.load(open("dibbetes.pkl", "rb"))

  sample = [[6, 148, 72, 35, 0, 33.6, 0.627, 50]]

  result = model.predict(sample)
  print("Diabetic" if result[0] == 1 else "Not Diabetic")
   ```

## Results

Your notebook shows the full training results including:

* Accuracy score

* Confusion matrix

* Model evaluation

## Goal of This Project

The main purpose is to understand basic ML workflow:

* data exploration

* model creation

* evaluation

-> saving a predictive model

This project can be extended into:

* a Flask/FastAPI deployment

* a Streamlit web app

* integrating with your own browser AI tool


## Contributing

Contributions are welcome!

If you want to improve the model or add visual dashboards, open a pull request.

## License

This project is open-source under the MIT License.

## Support

If you like this project, please star ⭐ the repository —> **it motivates further development!**
