# Student Performance Prediction using Machine Learning

A machine learning project that predicts student academic performance (High, Medium, or Low) based on various educational and behavioral factors.

## Overview

This project analyzes student data to predict their performance class using multiple machine learning algorithms. It provides data visualization capabilities and allows testing with custom input data.

## Features

- **Data Visualization**: Interactive menu-driven graphs showing performance distribution by:
  - Overall class count
  - Semester
  - Gender
  - Nationality
  - Grade level
  - Section
  - Topic/Subject
  - Stage (Lower, Middle, High School)
  - Absence days

- **Correlation Analysis**: Heatmap visualization of feature correlations

- **Multiple ML Models**:
  - Decision Tree Classifier
  - Random Forest Classifier
  - Linear Model Perceptron
  - Logistic Regression
  - MLP (Multi-layer Perceptron) Neural Network

- **Custom Prediction**: Test predictions with your own input data

## Dataset

The dataset (`AI-Data.csv`) contains 480+ student records with the following features:

| Feature | Description |
|---------|-------------|
| gender | Student's gender (M/F) |
| NationalITy | Student's nationality |
| PlaceofBirth | Student's birthplace |
| StageID | Educational stage (lowerlevel, MiddleSchool, HighSchool) |
| GradeID | Grade level (G-02 to G-12) |
| SectionID | Classroom section (A, B, C) |
| Topic | Course subject |
| Semester | First (F) or Second (S) semester |
| Relation | Parent responsible (Father/Mum) |
| raisedhands | How often student raises hand (0-100) |
| VisITedResources | How often student visits course resources (0-100) |
| AnnouncementsView | How often student views announcements (0-100) |
| Discussion | How often student participates in discussions (0-100) |
| ParentAnsweringSurvey | Parent answered school survey (Yes/No) |
| ParentschoolSatisfaction | Parent satisfaction level (Good/Bad) |
| StudentAbsenceDays | Absence days (Under-7/Above-7) |
| Class | **Target variable** - Performance class (H=High, M=Medium, L=Low) |

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/StudentPerformancePrediction-ML.git
cd StudentPerformancePrediction-ML
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Requirements

- pandas
- seaborn
- matplotlib
- scikit-learn
- numpy

## Usage

Run the main script:
```bash
python Project.py
```

### Menu Options

1. View overall marks class count distribution
2. View semester-wise performance
3. View gender-wise performance
4. View nationality-wise performance
5. View grade-wise performance
6. View section-wise performance
7. View topic-wise performance
8. View stage-wise performance
9. View absence days impact on performance
10. Exit visualization menu and proceed to model training

After visualizations, the program:
1. Trains all five ML models
2. Displays accuracy metrics and classification reports for each model
3. Optionally allows custom input testing

### Custom Input Testing

When prompted, you can input student data to predict their performance class:
- Gender, Nationality, Grade ID
- Raised hands count, Visited resources count
- Discussion participation, Absence days

## Model Performance

The models are trained on a 70-30 train-test split and evaluated using:
- Accuracy score
- Classification report (precision, recall, F1-score)

## Project Structure

```
StudentPerformancePrediction-ML/
├── Project.py          # Main application script
├── AI-Data.csv         # Student performance dataset
├── requirements.txt    # Python dependencies
├── .gitignore          # Git ignore rules
└── README.md           # Project documentation
```

## Key Insights

The model uses behavioral features as primary predictors:
- **raisedhands**: Student engagement in class
- **VisITedResources**: Self-study habits
- **Discussion**: Peer interaction and participation
- **StudentAbsenceDays**: Attendance pattern

## License

This project is open source and available for educational purposes.

## Contributing

Contributions are welcome! Feel free to submit issues or pull requests.
