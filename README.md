📊 Project Insights
Dataset Size: The analysis is based on a robust dataset containing 252,000 customer records.

Objective: The project aims to build a predictive model using features like Income, Age, Profession, and ownership status (House_Ownership, Car_Ownership) to determine the Risk_Flag for a loan applicant.

Key Features: The dataset includes a variety of numerical and categorical data points, making it suitable for a classification task.

📝 Dataset Overview
The dataset contains the following key columns:

Id: Unique identifier for each applicant.

Income: Applicant's annual income.

Age: Applicant's age.

Experience: Years of professional experience.

Married/Single: Marital status of the applicant.

House_Ownership: Status of home ownership (e.g., rented, owned, norent_noown).

Car_Ownership: Indicates if the applicant owns a car (yes or no).

Profession: The applicant's profession.

CITY: The city of residence.

STATE: The state of residence.

CURRENT_JOB_YRS: Years in the current job.

CURRENT_HOUSE_YRS: Years at the current residence.

Risk_Flag: The target variable (1 for a high-risk applicant, 0 for a low-risk applicant).

⚙️ Machine Learning Model
The Jupyter Notebook Load_prediction.ipynb likely contains the code for:

Data Preprocessing: Handling categorical variables and preparing the data for modeling.

Model Training: Building a classification model (e.g., Logistic Regression, Decision Tree, Random Forest) to predict the Risk_Flag.

Model Evaluation: Assessing the model's performance using metrics like accuracy, precision, recall, and F1-score to ensure it can reliably identify high-risk applicants.
