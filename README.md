# 🏦 Bank Marketing – Term Deposit Subscription Prediction

Predicting whether a client of a Portuguese bank will subscribe to a **term deposit** after a telemarketing phone call, using Python and data science techniques.

> **Status:** Data understanding, exploratory data analysis (EDA), preprocessing, encoding and feature scaling are done. Model training and evaluation are in progress.

---

## 📌 Problem Statement
Banks run direct-marketing phone campaigns to sell term deposits, but calling every client is costly and most calls do not succeed. This project studies which client, campaign and economic factors influence a "yes" and prepares the data for a **binary classification model** that predicts the outcome (`y` = yes / no).

## 📂 Dataset
- **Name:** Bank Marketing (with social and economic context)
- **File used:** `bank-additional-full.csv` (semicolon-separated)
- **Size:** 41,188 rows, 20 input features + 1 target (`y`)
- **Period:** May 2008 – November 2010, data from a Portuguese bank
- **Source:** [UCI Machine Learning Repository – Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing)
- **Citation:** Moro, S., Rita, P., & Cortez, P. (2014). *Bank Marketing* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306

**Target variable:** `y` – has the client subscribed to a term deposit? (yes / no)

| Feature group | Columns |
|---|---|
| Client details | age, job, marital, education, default, housing, loan |
| Last contact | contact, month, day_of_week, duration |
| Campaign history | campaign, pdays, previous, poutcome |
| Economic context | emp.var.rate, cons.price.idx, cons.conf.idx, euribor3m, nr.employed |

**Class balance:** about 36,548 "no" vs 4,640 "yes" – the data is **imbalanced** (roughly 11% "yes").

## 🛠️ Tech Stack
- Python 3
- Pandas, NumPy, SciPy
- Matplotlib, Seaborn
- Scikit-learn
- Jupyter Notebook

## 🔄 Project Workflow

### 1. Data Understanding
- Loaded the data with the `;` delimiter and inspected shape, data types and summary statistics
- Checked for missing values (none as `NaN`; some categories are labelled `unknown`) and duplicate rows (12 found)
- Separated numerical and categorical columns

### 2. Exploratory Data Analysis
- **Univariate:** distributions of age, duration, campaign, pdays, previous and economic indicators; counts for every categorical column
- **Bivariate:** each categorical feature compared with the target `y`; subscriptions by month
- **Outliers:** box plots and distribution plots for the numerical columns

### 3. Preprocessing & Feature Engineering
- **One-hot encoding:** `job`, `marital`, `contact`
- **Ordinal encoding:** `education`, `month`
- **Binary mapping (yes/no → 1/0):** `default`, `housing`, `loan`, and the target `y`
- **Feature scaling (StandardScaler):** `age`, `duration`, `campaign`

## 📊 Key Insights
> Fill these in after reviewing your plots, for example:
- Which months have the most "yes" responses?
- Which job groups subscribe more often?
- Does a previous successful campaign (`poutcome`) increase the chance of a "yes"?
- How do economic indicators such as `euribor3m` relate to subscriptions?

## 🚀 Next Steps
- [ ] Handle `unknown` values (they become `NaN` in `default`, `housing`, `loan` after mapping)
- [ ] Remove the 12 duplicate rows
- [ ] Treat `pdays` correctly (value `999` means "not previously contacted")
- [ ] Encode remaining categorical columns (`day_of_week`, `poutcome`)
- [ ] Train/test split, and fit the scaler on the training set only
- [ ] Handle class imbalance (class weights, SMOTE or threshold tuning)
- [ ] Train models: Logistic Regression, Random Forest, XGBoost
- [ ] Evaluate with precision, recall, F1-score, ROC-AUC (not accuracy alone)
- [ ] Consider excluding `duration` for a realistic model, since call length is only known after the call

## ▶️ How to Run
```bash
# 1. Clone the repository
git clone https://github.com/pranavpujari20/bank-marketing-prediction.git
cd bank-marketing-prediction

# 2. Install dependencies
pip install -r requirements.txt

# 3. Download the dataset (see the Dataset section) and place
#    bank-additional-full.csv in the project folder

# 4. Open the notebook
jupyter notebook Portugese_Bank.ipynb
```

## 📁 Project Structure
```
bank-marketing-prediction/
├── Portugese_Bank.ipynb
├── bank-additional-full.csv
├── requirements.txt
├── .gitignore
└── README.md
```

## 👤 Author
**Pranav Pujari**
- GitHub: [@pranavpujari20](https://github.com/pranavpujari20)
- LinkedIn: [your-profile](https://linkedin.com/in/your-profile)
