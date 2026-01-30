# Gym Members Exercise Tracking Data Analysis

A comprehensive machine learning project analyzing gym member workout patterns and predicting workout types based on member characteristics and fitness metrics.

## Dataset Overview

The dataset contains 973 gym member records with the following features:

### Member Demographics
- **Age**: Member age
- **Gender**: Male/Female
- **Weight (kg)**: Body weight in kilograms
- **Height (m)**: Height in meters
- **BMI**: Body Mass Index

### Fitness Metrics
- **Max_BPM**: Maximum heart rate during exercise
- **Avg_BPM**: Average heart rate during exercise
- **Resting_BPM**: Resting heart rate
- **Fat_Percentage**: Body fat percentage
- **Experience_Level**: Fitness experience level (1-3 scale)

### Workout Information
- **Session_Duration (hours)**: Length of workout session
- **Calories_Burned**: Calories burned during session
- **Workout_Type**: Type of workout (Cardio, HIIT, Strength, Yoga)
- **Workout_Frequency (days/week)**: How often member works out
- **Water_Intake (liters)**: Water consumption during workout

## Project Structure

The Jupyter notebook contains the following analyses:

### 1. Data Exploration
- Dataset loading and initial exploration
- Statistical summary of features
- Data visualization

### 2. Exploratory Data Analysis (EDA)
- Distribution analysis of continuous variables
- Correlation analysis between features
- Visualization of workout patterns across different categories

### 3. Machine Learning Models

The project implements multiple classification models to predict workout type:

#### Random Forest Classifier
- **Accuracy**: ~29.45%
- Uses ensemble learning with 100 estimators
- Includes feature encoding and preprocessing

#### K-Nearest Neighbors (KNN)
- **Accuracy**: ~29.45%
- Uses 5 nearest neighbors
- Includes feature standardization

#### Support Vector Machine (SVM)
- **Accuracy**: ~28.77%
- Linear kernel implementation
- Standardized features

#### Neural Network (MLP)
- **Accuracy**: ~22.95%
- Architecture: Two hidden layers (10, 10)
- 2000 maximum iterations
- Excludes Gender feature

## Key Findings

- Workout type prediction proved challenging with relatively low accuracy across all models
- Random Forest and KNN performed best with ~29% accuracy
- Neural Network showed lower performance at ~23% accuracy
- The classification difficulty suggests workout type selection may be more influenced by personal preference than measurable physical characteristics

## Technologies Used

- **Python 3.12.4**
- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computing
- **matplotlib**: Data visualization
- **scikit-learn**: Machine learning models and preprocessing
  - Linear Regression
  - Random Forest Classifier
  - K-Nearest Neighbors
  - Support Vector Machine
  - Neural Network (MLP)
  - StandardScaler, LabelEncoder
  - Model evaluation metrics

## Setup and Installation

1. Clone the repository or download the notebook
2. Install required dependencies:
```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```
3. Ensure the dataset file `gym_members_exercise_tracking.csv` is in the same directory
4. Launch Jupyter Notebook:
```bash
jupyter notebook gym_members_exercise_tracking_data.ipynb
```

## Usage

Run the notebook cells sequentially to:
1. Load and explore the dataset
2. Perform exploratory data analysis
3. Train and evaluate different machine learning models
4. Compare model performance

## Model Performance Summary

| Model | Accuracy | Notes |
|-------|----------|-------|
| Random Forest | 29.45% | Best overall performance |
| K-Nearest Neighbors | 29.45% | Tied for best performance |
| Support Vector Machine | 28.77% | Similar to top performers |
| Neural Network (MLP) | 22.95% | Lowest accuracy |

## Future Improvements

- Feature engineering to create more predictive variables
- Hyperparameter tuning for better model performance
- Additional data collection for better prediction accuracy
- Exploration of deep learning approaches
- Time-series analysis of workout patterns over time
- Clustering analysis to identify gym member segments

## Dataset Requirements

The notebook expects a CSV file named `gym_members_exercise_tracking.csv` with the columns listed in the Dataset Overview section.

## License

This project is for educational and analytical purposes.

## Contributing

Feel free to fork this project and submit pull requests for improvements or additional analyses.
