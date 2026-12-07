Data-Driven Workforce Analytics
A Python-based machine learning project that explores workforce and
employment data and builds regression models to analyse salary patterns
and estimate salary values using factors such as age, gender, education
level, job title, and years of experience.
Project Overview
This project uses exploratory data analysis and supervised machine
learning to investigate how workforce characteristics relate to salary.
It includes data cleaning, category consolidation, visual analysis,
model training, and model evaluation.
Dataset
The notebook reads a CSV file named Salary_Data.csv.

The dataset contains the following columns:
- Age
- Gender
- Education Level
- Job Title
- Years of Experience
- Salary (target variable)
The notebook initially reports 6,704 records. Missing values are removed
before the analysis.
Place Salary_Data.csv in the project directory, or update the file
path in the notebook to match your local setup.

Technologies and Libraries
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook
Workflow
1. Load the data -- Read the workforce dataset into a Pandas
   DataFrame.
2. Clean the data -- Inspect missing values and remove rows
   containing null values.
3. Prepare categorical data -- Group job titles with 25 or fewer
   records into an Others category and standardize education-level
   labels.
4. Explore the data -- Examine distributions and relationships
   involving age, gender, education, experience, job titles, and
   salary.
5. Investigate outliers -- Calculate the interquartile range (IQR)
   bounds for the salary column.
6. Prepare model features -- Apply one-hot encoding to the
   job-title feature and separate the input features from the salary
   target.
7. Train and test models -- Split the data into training and test
   sets using a 75:25 ratio.
8. Evaluate models -- Compare regression model scores on the test
   set.
Machine Learning Models
The notebook imports and/or explores these regression algorithms:
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
The notebook's reported test-set scores are:

  Model                       Test score (R²)
  Random Forest Regressor              0.9692
Decision Tree Regressor              0.9399

The Random Forest result is the highest reported score in the notebook.
These values are specific to the notebook's current data split and
implementation; they are not a guarantee of performance on new or
external data.
Visual Analysis
The notebook creates visualizations to explore:
- Gender and education-level distributions
- Highest-paying job titles by average salary
- Age, experience, and salary distributions
- Salary relationships with gender and education
- Relationships between age, experience, and salary
- Random Forest feature importance
