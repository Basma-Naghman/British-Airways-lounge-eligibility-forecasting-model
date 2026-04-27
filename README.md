# ✈️ British Airways — Customer Booking Prediction Model

A machine learning project built as part of the **British Airways Data Science Virtual Experience Programme**. The goal is to predict whether a customer will complete a flight booking using historical booking data.

---

## 📌 Project Overview

Airlines can no longer wait for customers to walk into the airport and buy tickets. To stay competitive, British Airways needs to **proactively identify customers likely to book** before they do — using data.

This project builds a predictive model that:
- Cleans and prepares customer booking data
- Trains a machine learning model to predict booking completion
- Evaluates model performance using cross-validation and key metrics
- Identifies which features most influence booking behaviour

---

## 📁 Project Structure

```
British_Airways/
│
├── data/
│   └── customer_booking.csv        # Raw booking dataset
│
├── notebooks/
│   └── BA_Booking_Prediction.ipynb # Main Jupyter Notebook (analysis + model)
│
├── outputs/
│   └── BA_Prediction_Model_Summary.pptx  # Final summary slide
│
├── README.md
└── requirements.txt
```

---

## 🔧 Technologies Used

| Tool | Purpose |
|------|---------|
| Python | Main programming language |
| Pandas | Data cleaning and manipulation |
| Scikit-learn | Machine learning models and evaluation |
| Imbalanced-learn | SMOTE for handling class imbalance |
| Matplotlib / Seaborn | Data visualisation |
| Jupyter Notebook | Analysis environment |

---

## 🚀 How To Run

**1. Clone the repository**
```bash
git clone https://github.com/yourusername/british-airways-booking-prediction.git
cd british-airways-booking-prediction
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Open the Jupyter Notebook**
```bash
jupyter notebook notebooks/BA_Booking_Prediction.ipynb
```

**4. Run all cells in order**

---

## 🧹 Data Preparation

The raw dataset required several preparation steps:

- **Outlier capping** using Winsorization (1st–99th percentile) to preserve all rows
- **Label encoding** to convert text columns to numbers
- **Feature engineering** — created new grouped columns to improve model signal
- **Class imbalance fix** using SMOTE applied only on training data (85% incomplete bookings vs 15% complete)

---

## 🤖 Models Trained

Three models were trained and compared:

| Model | Train Accuracy | Test Accuracy | Overfitting? |
|-------|---------------|---------------|--------------|
| Logistic Regression | 65.9% | 78.9% | Yes (underfitting) |
| Random Forest | 99.9% | 78.9% | Yes |
| **Gradient Boosting** | **78.8%** | **78.9%** | **No ✅** |

**Gradient Boosting** was selected as the final model — the only one with consistent train and test scores, indicating no overfitting.

---

## 📊 Model Performance

| Metric | Score |
|--------|-------|
| Accuracy | 78.9% |
| Precision | 76.8% |
| Recall | 82.8% |
| F1 Score | 79.7% |
| ROC-AUC | 78.9% |
| Cross-Val Average (5-fold) | 78.9% |
| Cross-Val Std Dev | 0.003 |

The low standard deviation across 5 folds confirms the model is **stable and reliable**.

---

## 🔍 Key Findings — Feature Importance

| Rank | Feature | Importance |
|------|---------|-----------|
| 1 | booking_origin | 44% |
| 2 | flight_duration | 20% |
| 3 | flight_day | 6% |
| 4 | wants_in_flight_meals | 5% |
| 5 | length_of_stay | 4% |
| 6 | route | 4% |
| 7 | total_add_ons | 4% |
| 8 | wants_preferred_seat | 2% |
| 9 | num_passengers | 2% |
| 10 | length_of_stay_bin | 2% |

**booking_origin** is by far the strongest predictor — where a customer books from is the biggest signal of whether they will complete a booking.

---

## 💡 Key Insights

- **Where customers book from** matters more than any other factor
- **Flight duration** is the second strongest predictor — longer flights attract more committed buyers
- Customers who select **add-ons** (meals, preferred seats) are more likely to complete bookings
- The model correctly identifies **82.8% of all actual bookers** (high recall)

---

## 📄 Requirements

```
pandas
numpy
scikit-learn
imbalanced-learn
matplotlib
seaborn
jupyter
```

Install all with:
```bash
pip install -r requirements.txt
```

---

## 🏢 About This Project

This project was completed as part of the **British Airways Data Science Virtual Experience** on Forage. It is intended for educational and portfolio purposes.

---

## 👤 Author

**Your Name**
- GitHub: [Basma Naghman](https://github.com/Basma-Naghman)
- LinkedIn: [Basma Naghman](https://linkedin.com/in/basma Naghman)
