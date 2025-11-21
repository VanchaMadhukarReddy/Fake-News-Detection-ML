Fake News Detection using Machine Learning (NLP + TF-IDF + Logistic Regression)

This project focuses on detecting fake news articles using Natural Language Processing (NLP) and Machine Learning.  
We use text preprocessing, TF-IDF vectorization, and a Logistic Regression classifier to classify news as Real or Fake with high accuracy.

A confusion matrix and complete analysis pipeline are included.


->Project Features

Real & Fake news dataset (cleaned and combined)  
Text preprocessing (cleaning, tokenizing, normalizing)  
TF-IDF vectorization for feature extraction  
Machine learning model training (Logistic Regression)  
Train-test split evaluation  
Confusion matrix heatmap visualization  
Exported notebook & model files  


->Project Structure
Fake_News_Detection/
│
├── Fake_News_Detection.ipynb # Jupyter notebook (main code)
├── requirements.txt # Python package dependencies
│
├── Data/
│ ├── Fake.csv # Fake news dataset
│ ├── True.csv # Real news dataset
│
├── Images/
│ └── confusion_matrix.png # Final confusion matrix plot
│
└── README.md # Project documentation



---

## 🧠 Dataset Details

The project uses two datasets:

- **True.csv** → Real news articles  
- **Fake.csv** → Fake news articles  

Each dataset contains:
- `title`  
- `text`  
- `subject`  
- `date`  

Datasets were cleaned and combined into a binary classification dataset.

---

## 🔧 Technologies Used

- Python 3.x  
- Pandas  
- NumPy  
- Scikit-Learn  
- Matplotlib / Seaborn  
- NLP preprocessing  
- Jupyter Notebook  


->Model Performance

The model achieved **excellent performance:

Confusion Matrix  
![Confusion Matrix](Images/confusion_matrix.png)

Interpretation:
True Fake predicted correctly: 4689
True Real predicted correctly: 4275
Very few misclassifications → High accuracy model


Preprocessing Steps

Removed missing values  
Lowercasing  
Removing punctuation, URLs, numbers  
Removing stopwords  
Tokenization & joining cleaned tokens  



Machine Learning Pipeline

1. TF-IDF Vectorizer → transforms text into numerical features  
2. Logistic Regression classifier  
3. Train/test split  
4. Evaluation using:
   - Accuracy  
   - Confusion matrix  
   - Classification metrics  


Installation

Install required libraries:

How to Run the Project

1. Clone the repository  
2. Open the notebook:


3. Run all cells  
4. View model performance & confusion matrix  

Future Improvements

Try deep learning models (LSTM, BERT, DistilBERT)  
Deploy model using Flask or FastAPI  
Build a real-time fake news detection web app  
Add more metadata analysis (publisher, source, etc.)  

Contact

Madhukar Reddy  
GitHub: https://github.com/VanchaMadhukarReddy  
