# ❤️ Heart Disease Prediction Web Application

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/framework-Flask-red.svg)](https://flask.palletsprojects.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Render Deployment](https://img.shields.io/badge/Deployment-Render-brightgreen.svg)](https://heartdiseasedeployment-tkqe.onrender.com/)

An end-to-end Machine Learning web application that predicts the likelihood of heart disease in patients. The system utilizes a **Logistic Regression** model trained on clinical patient data, wrapped in a responsive **Flask** web interface.

🌐 **Live Demo:** [https://heartdiseasedeployment-tkqe.onrender.com/](https://heartdiseasedeployment-tkqe.onrender.com/)

---

## 📌 Features

- **Accurate Predictions:** Uses a standardized machine learning pipeline achieving **79.51% accuracy**.
- **Interactive UI:** Clean, intuitive HTML/CSS user interface for easy input and instant feedback.
- **Robust Pipeline:** Built-in standard scaling to ensure numerical features are properly normalized before classification.
- **Fully Deployed:** Live production build hosted on **Render**.

---

## 📊 Dataset & Features

The model is trained on the classic **Heart Disease Dataset** (1,025 records) containing 13 clinical physiological parameters:

| Feature Name | Description | Value Ranges / Types |
| :--- | :--- | :--- |
| `age` | Age of the patient | Numerical (years) |
| `sex` | Gender of the patient | `1` = Male, `0` = Female |
| `cp` | Chest pain type | `0` to `3` (Typical, Atypical, Non-anginal, Asymptomatic) |
| `trestbps` | Resting blood pressure | Numerical (in mm Hg) |
| `chol` | Serum cholesterol | Numerical (in mg/dl) |
| `fbs` | Fasting blood sugar > 120 mg/dl | `1` = True, `0` = False |
| `restecg` | Resting electrocardiographic results | `0`, `1`, `2` |
| `thalach` | Maximum heart rate achieved | Numerical |
| `exang` | Exercise induced angina | `1` = Yes, `0` = No |
| `oldpeak` | ST depression induced by exercise | Numerical (relative to rest) |
| `slope` | Slope of the peak exercise ST segment | `0`, `1`, `2` |
| `ca` | Number of major vessels colored by flourosopy | `0` to `4` |
| `thal` | Thalassemia type | `0` to `3` |

**Target Variable:**
* `0` = No Heart Disease
* `1` = Heart Disease Detected

---

## ⚙️ Project Structure

```text
HeartDiseaseDeployment/
├── app.py              # Flask Web Server
├── train_model.py      # ML Model Training Script
├── model.pkl           # Serialized Scikit-Learn Pipeline
├── heart.csv           # Raw Dataset
├── requirements.txt    # Project Dependencies
├── runtime.txt         # Target Python Runtime
├── README.md           # Documentation
└── templates/
    └── index.html      # Prediction Form Interface
```

---

## 🚀 Getting Started Locally

### 1. Prerequisites
Make sure you have **Python 3.8+** installed.

### 2. Clone & Install Dependencies
```bash
# Clone the repository
git clone https://github.com/dhanujvardhan/HeartDiseaseDeployment.git
cd HeartDiseaseDeployment

# Install required packages
pip install -r requirements.txt
```

### 3. (Optional) Re-train the Model
If you want to re-train and export the model:
```bash
python train_model.py
```

### 4. Run the Application
```bash
python app.py
```

### 5. Access the Web App
Open your browser and navigate to:
```
http://127.0.0.1:5000/
```

---

## ☁️ Deployment on Render

This project is configured for cloud deployment. To deploy this yourself:

1. Create an account on [Render](https://render.com/).
2. Click **New** > **Web Service**.
3. Link your GitHub repository.
4. Set the following configurations:
   * **Runtime:** `Python 3` (Render will automatically detect `runtime.txt`)
   * **Build Command:** `pip install -r requirements.txt`
   * **Start Command:** `gunicorn app:app` or `python app.py`

---

## 🔮 Future Enhancements

- [ ] Support ensemble methods (e.g. Random Forest, XGBoost) to push accuracy above 85%.
- [ ] Add field validation and helpful tooltips for medical term inputs.
- [ ] Implement Docker containerization for easier microservice deployment.
- [ ] Set up automated GitHub Actions workflow for continuous integration.

---

## 👨‍💻 Author

**Dhanuj Vardhan Goyal**
* B.Tech Computer Science and Engineering
* VIT Bhopal University
