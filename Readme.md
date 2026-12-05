LIVE PREVIEW - https://wine-quality-predictor-smoky.vercel.app/

# 🍷 Wine Quality Prediction using Machine Learning

<div align="center">

# 🚀 AI-Powered Wine Quality Analysis Platform

Predict wine quality instantly using Machine Learning and chemical property analysis.

</div>

---

## 📌 Overview

This project uses Machine Learning to predict wine quality based on its physicochemical properties.

The model analyzes various wine characteristics such as acidity, alcohol content, pH, sulphates, sugar levels, and sulfur dioxide concentrations to estimate the wine quality score.

---

## ✨ Features

### 🤖 Machine Learning Prediction
- Random Forest Classifier
- Real-time prediction
- Quality score estimation

### 🎨 Modern UI
- Glassmorphism Design
- Dark Theme
- Responsive Layout
- Smooth Animations

### 📊 Analytics
- Quality Comparison Chart
- Prediction Dashboard
- Interactive Result Page

### ⚡ User Friendly
- Instant Results
- Downloadable Report
- Mobile Responsive

---

## 🛠 Tech Stack

### Frontend
- HTML5
- CSS3
- JavaScript
- Chart.js

### Backend
- Flask

### Machine Learning
- Scikit-Learn
- Pandas
- NumPy

---

## 📂 Project Structure

```bash
Wine-Quality-Predictor/
│
├── app.py
├── train_model.py
├── wine_quality_model.pkl
├── WineQT.csv
├── requirements.txt
│
├── static/
│   ├── style.css
│   └── script.js
│
├── templates/
│   ├── index.html
│   └── result.html
│
└── README.md
```

## ⚙ Installation

### Clone Repository

```bash
git clone https://github.com/mayanksinha-dev/wine-quality-predictor.git

cd wine-quality-predictor
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Train Model

```bash
python train_model.py
```

### Run Application

```bash
python app.py
```

Open in browser:

```text
http://127.0.0.1:5000
```

---

## 🍷 Input Features

- Fixed Acidity
- Volatile Acidity
- Citric Acid
- Residual Sugar
- Chlorides
- Free Sulfur Dioxide
- Total Sulfur Dioxide
- Density
- pH
- Sulphates
- Alcohol

---

## 📊 Model Information

| Metric | Value |
|----------|----------|
| Algorithm | Random Forest |
| Dataset | WineQT |
| Records | 1143 |
| Features | 11 |
| Accuracy | ~72% |

---

## 🎯 Sample Prediction

### Input

```text
Fixed Acidity: 7.4
Volatile Acidity: 0.70
Citric Acid: 0.00
Residual Sugar: 1.9
Chlorides: 0.076
Free Sulfur Dioxide: 11
Total Sulfur Dioxide: 34
Density: 0.9978
pH: 3.51
Sulphates: 0.56
Alcohol: 9.4
```

### Output

```text
Predicted Wine Quality: 5
```

---

## 🚀 Future Improvements

- Deep Learning Models
- User Authentication
- Prediction History
- Cloud Deployment
- Advanced Analytics Dashboard
- AI Wine Recommendation System

---

## 👨‍💻 Author

### Mayank Sinha

B.Tech CSE (AI & ML)

GitHub:
https://github.com/mayanksinha-dev

Email:
mayanksinha6009@gmail.com

---

## ⭐ Support

If you like this project:

- ⭐ Star the repository
- 🍴 Fork the repository
- 📢 Share with others

---

<div align="center">

### 🍷 Predict • Analyze • Improve

Built with ❤️ by Mayank Sinha

</div>
