# 🚆 Train Route Analysis and Journey Time Prediction

## Project Overview

This project focuses on analyzing railway route data and predicting train journey duration using Machine Learning. A Multiple Linear Regression model estimates journey duration based on total distance and the number of intermediate stops.

The project covers the complete Data Science lifecycle, from data preprocessing to predictive model development and implementation.

## Project Objectives

- Analyze railway routes and station traffic.
- Perform data cleaning and feature engineering.
- Identify patterns in train journey duration.
- Visualize relationships between distance, stops and journey duration.
- Develop and evaluate a Machine Learning model.
- Build a user input-based journey time prediction system.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook
- Visual Studio Code

## Project Workflow

### Level 1 – Data Overview

- Dataset understanding
- Train-wise source and destination identification
- Statistical analysis
- Data quality assessment

### Level 2 – Data Cleaning and Feature Engineering

- Missing value and duplicate verification
- Time format standardization
- Journey duration calculation
- Feature extraction

### Level 3 – Exploratory Data Analysis

- Route-wise journey duration analysis
- Station traffic analysis
- Correlation analysis
- Statistical insights

### Level 4 – Visualization and Pattern Analysis

- Route duration comparison
- Station traffic visualization
- Distance versus journey duration analysis
- Correlation heatmap
- Outlier identification

### Level 5 – Machine Learning Model Development

- Feature selection
- Train-test split
- Multiple Linear Regression
- Model evaluation
- Cross-validation
- Model optimization
- Model serialization

### Level 6 – Final Prediction System

- Loading the trained model
- User input validation
- Journey duration prediction
- Actual versus predicted visualization

## Machine Learning Model

**Algorithm:** Multiple Linear Regression

**Input Features:**

- Total Distance (km)
- Number of Intermediate Stops

**Target Variable:**

- Journey Duration (minutes)

**Training Configuration:**

- Training Data: 80%
- Testing Data: 20%
- Random State: 42
- Cross-Validation: 5-Fold
- Final Model: LinearRegression(fit_intercept=False)

## Model Optimization

The initial Linear Regression model produced 95 negative journey duration predictions for short-distance routes due to its negative intercept.

To address this issue, an alternative Linear Regression model was trained without an intercept.

Both models were evaluated and compared using test dataset metrics and 5-fold cross-validation on the training dataset.

## Model Performance Comparison

| Evaluation Metric | Original Model | Optimized Model |
|---|---:|---:|
| Intercept | -18.1912 | 0 |
| MAE (minutes) | 58.5568 | 57.4441 |
| RMSE (minutes) | 157.4458 | 157.5384 |
| R² Score | 0.945387 | 0.945322 |
| Cross-Validation MAE | 57.0155 | 56.0960 |
| Invalid Test Predictions | 95 | 0 |

The optimized model eliminated all observed negative or zero test predictions while maintaining comparable overall predictive performance.

## Final Model Performance

- **MAE:** 57.44 minutes
- **RMSE:** 157.54 minutes
- **R² Score:** 0.9453
- **Cross-Validation MAE:** 56.10 minutes
- **Negative or Zero Test Predictions:** 0

The final model explains approximately 94.53% of the variation in journey duration within the test dataset.

## Key Achievements

- Completed all six levels of the Data Science project.
- Developed an end-to-end Machine Learning workflow.
- Reduced test MAE by approximately 1.90%.
- Improved cross-validation MAE by approximately 1.61%.
- Eliminated all 95 invalid predictions observed in the test dataset.
- Saved the trained model for future predictions.
- Developed an interactive, user input-based prediction system.

## Project Structure

- **Dataset/** – Original railway dataset
- **Notebook/** – Jupyter notebooks for all project levels
- **Models/** – Trained Machine Learning model
- **Outputs/** – Analysis results, evaluation metrics and visualizations
- **Screenshots/** – Project execution screenshots
- **README.md** – Project documentation
- **requirements.txt** – Required Python libraries
- **.gitignore** – Files excluded from version control

## How to Run the Project

1. Download or extract the project folder.
2. Open the project in Visual Studio Code.
3. Install the required dependencies using:

   `pip install -r requirements.txt`

4. Select the appropriate Python environment.
5. Execute the Jupyter notebooks in level-wise order.
6. Open Final_Project.ipynb.
7. Enter the total distance and number of intermediate stops.
8. View the estimated train journey duration.

## Limitations

- Predictions are based on timetable-derived journey durations.
- Real-time delays, weather conditions and railway congestion are not explicitly considered.
- Train type and route-specific operating conditions are not included.
- Unusual timetable records may affect prediction performance.
- Predictions outside the training data range may be unreliable.
- The same test dataset was used to compare both candidate models; therefore, the reported test performance is not a completely independent final evaluation.

## Future Enhancements

- Develop a Streamlit-based web application.
- Integrate real-time railway information.
- Include additional route-specific features.
- Compare advanced Machine Learning algorithms.
- Deploy the prediction system to the cloud.

## Conclusion

The Train Route Analysis and Journey Time Prediction project demonstrates the practical application of Data Science and Machine Learning techniques to railway transportation data.

The optimized Multiple Linear Regression model provides physically meaningful predictions on the evaluated test dataset while maintaining a strong overall model fit.

## Author

**Abdul Hameed S**

Data Science Intern

**Organization:** Sysslan IT Solutions
