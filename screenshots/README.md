# Student Performance Prediction System

## Project description
This project uses machine learning to predict a student's academic performance category from academic and background information. The current trained model predicts **Excellent**, **High**, or **Medium**.

> **Important project note:** The assignment gives Pass/Fail as an example target and asks students to discuss the Fail class. The current dataset/model in this repository uses three performance categories, not Pass/Fail. The report therefore describes the implemented model honestly and does not claim Fail-class metrics.

## Main features
- Data inspection and cleaning with Pandas
- Numerical preprocessing with median imputation and StandardScaler
- Categorical preprocessing with most-frequent imputation and One-Hot Encoding
- Class-imbalance handling with SMOTE
- Logistic Regression classification
- Evaluation using accuracy, precision, recall and F1-score
- Gradio interface for entering student information and viewing a prediction

## Technologies
- Python
- Pandas and NumPy
- Matplotlib
- Scikit-learn
- Imbalanced-learn (SMOTE)
- Joblib
- Gradio
- Google Colab

## Project structure
```text
Student-Performance-Prediction/
├── data/
│   └── student_performance.csv
├── screenshots/
├── student_performance.ipynb
├── student_performance_model.pkl
├── technical_report.pdf
├── requirements.txt
└── README.md
```

Adjust filenames/folders to match the files actually included in the repository.

## How to run
1. Install Python 3.10 or later.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open `student_performance.ipynb` in Jupyter or Google Colab and run the notebook cells in order.
4. The Gradio interface is launched from the notebook. In Colab, the notebook uses `demo.launch(share=True)` to provide a temporary sharing link.

The saved model file must be kept in the location expected by the notebook.

## Model and evaluation
The final pipeline is Logistic Regression with SMOTE. The 80/20 stratified split contained 392 training rows and 98 testing rows.

| Metric | Result |
|---|---:|
| Accuracy | 88.78% |
| Macro precision | 0.45 |
| Macro recall | 0.50 |
| Macro F1-score | 0.47 |
| Weighted F1-score | 0.90 |

Per-class results:

| Class | Precision | Recall | F1-score | Test support |
|---|---:|---:|---:|---:|
| Excellent | 0.00 | 0.00 | 0.00 | 1 |
| High | 0.97 | 0.91 | 0.94 | 92 |
| Medium | 0.38 | 0.60 | 0.46 | 5 |

The Excellent test result is based on only one example and is not a reliable estimate of performance for that class. The dataset is strongly imbalanced, and the model should not be used as the sole basis for important decisions about students.

## Data and privacy
Do not upload real student names, identification numbers, or other private student information. `Student_ID` is excluded from model input. The model also excludes `Exam_Score` to avoid target leakage.

Add the dataset source and its licence here if the dataset is public. If you created or modified the dataset, describe that accurately.

## Author
- Name: [Add your name]
- Class: [Add class]
- GitHub username: [Add GitHub username]
- Repository: [Paste repository URL]

## References
- Pandas documentation: https://pandas.pydata.org/docs/
- Scikit-learn documentation: https://scikit-learn.org/stable/
- Imbalanced-learn documentation: https://imbalanced-learn.org/stable/
- Gradio documentation: https://www.gradio.app/docs/

## AI use note
AI tools were used for learning support, explaining concepts and troubleshooting. The student should review the notebook and report, rewrite explanations in their own words, and be ready to explain every part of the work, following the teacher's academic-integrity rules.

## Git history
Add the actual six scheduled push dates and commit summaries here as they occur. Do not invent dates or commits.
