# Education-Recommendation-System
An ML-powered web application that recommends suitable study/career paths based on a student's academic performance, study habits, attendance, and extracurricular profile.
# 🎓 Education Recommendation System

> **An ML-powered web application that recommends suitable study/career paths based on a student's academic performance, study habits, attendance, and extracurricular profile.**

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Flask](https://img.shields.io/badge/Flask-Web%20App-black?logo=flask)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?logo=scikit-learn)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-013243?logo=numpy)
![Bootstrap](https://img.shields.io/badge/Bootstrap-4.5-purple?logo=bootstrap)
![Machine Learning](https://img.shields.io/badge/Domain-Machine%20Learning-green)

---

## 📌 Overview

Choosing the right field of study or career direction can be challenging for students.

The **Education Recommendation System** uses machine learning to analyze a student's academic and behavioral information and generate personalized recommendations.

The system provides the **top 3 predicted career/study options together with their prediction probabilities**, helping students understand which paths are most strongly associated with their submitted profile.

The project combines:

* 🤖 Machine Learning
* 🐍 Python
* 🌐 Flask
* 📊 Scikit-learn
* 🔢 NumPy
* 🎨 HTML/CSS
* 🅱️ Bootstrap
* 📚 Student academic-performance data

---

## ✨ Key Features

### 🎯 Personalized Recommendations

The application accepts a student's individual profile and uses a trained ML model to generate recommendations.

### 📊 Academic Performance Analysis

The system considers scores from:

* Mathematics
* History
* Physics
* Chemistry
* Biology
* English
* Geography

The frontend automatically calculates the student's:

* **Total Score**
* **Average Score**

before submitting the recommendation request.

### 🧠 Behavioral & Academic Factors

In addition to subject scores, the system considers:

* Gender
* Part-time job status
* Number of absence days
* Extracurricular activities
* Weekly self-study hours

These fields are converted into model-compatible features before prediction.

### 🔮 Probability-Based Predictions

Instead of returning only one class, the application uses the model's probability predictions and selects the **three highest-probability recommendations**.

### 🌐 Interactive Web Interface

The project includes:

* Landing page
* Recommendation form
* Automatic score calculation
* Prediction endpoint
* Results page
* Responsive Bootstrap styling
* Rotating educational background images

---

## 🏗️ System Architecture

```text
                 ┌──────────────────────┐
                 │      Student         │
                 │       Profile        │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │   Flask Web Form     │
                 │   recommend.html     │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Feature Preparation  │
                 │ & Encoding           │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Feature Scaling      │
                 │     scaler.pkl       │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Trained ML Model     │
                 │     model.pkl        │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │   predict_proba()    │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Top 3 Recommendations│
                 │ + Probabilities      │
                 └──────────────────────┘
```

---

## 📥 Input Features

The recommendation model receives **14 features**:

| Category     | Feature                    |
| ------------ | -------------------------- |
| Demographic  | Gender                     |
| Employment   | Part-time job              |
| Attendance   | Absence days               |
| Activities   | Extracurricular activities |
| Study Habits | Weekly self-study hours    |
| Academic     | Mathematics score          |
| Academic     | History score              |
| Academic     | Physics score              |
| Academic     | Chemistry score            |
| Academic     | Biology score              |
| Academic     | English score              |
| Academic     | Geography score            |
| Calculated   | Total score                |
| Calculated   | Average score              |

The Flask backend converts the categorical fields into numerical representations and creates a NumPy feature array before applying the saved scaler.

---

## 🎯 Recommendation Classes

The current application supports the following prediction classes:

* Lawyer
* Doctor
* Government Officer
* Artist
* Unknown
* Software Engineer
* Teacher
* Business Owner
* Scientist
* Banker
* Writer
* Accountant
* Designer
* Construction Engineer
* Game Developer
* Stock Investor
* Real Estate Developer

These classes are defined in the Flask application and mapped to the model's prediction indices.

---

## 🔄 How It Works

### 1. Enter Student Information

The user fills in their personal, behavioral, and academic information.

### 2. Calculate Academic Statistics

The frontend calculates:

```text
Total Score = Sum of all 7 subject scores

Average Score = Total Score / 7
```

The calculation is performed directly in the recommendation form using JavaScript.

### 3. Submit the Profile

The form sends the data to the Flask `/pred` endpoint.

### 4. Prepare Features

The backend converts categorical values into numerical values and constructs the model input array.

### 5. Scale the Features

The saved scaler is applied to the feature vector before prediction.

### 6. Generate Predictions

The trained model uses:

```python
model.predict_proba(scaled_features)
```

to calculate probabilities for the available recommendation classes.

### 7. Select Top Recommendations

The application sorts the probabilities and returns the **three highest-probability classes**.

### 8. Display Results

The results page displays each recommendation together with its probability.

---

## 🖥️ Application Pages

### 🏠 Home Page

Introduces the Education Recommendation System and provides a button to begin the recommendation process.

The landing page is designed around the concept of helping students select suitable studies and courses.

### 📝 Recommendation Page

Collects the student's profile and academic scores through an interactive form.

### 📊 Results Page

Displays the top recommended study/career options with their corresponding prediction probabilities.

---

## 📂 Project Structure

A recommended GitHub structure is:

```text
Education-Recommendation-System/
│
├── app.py
│
├── Models/
│   ├── model.pkl
│   ├── scaler.pkl
│   └── label_encoder.pkl
│
├── templates/
│   ├── home.html
│   ├── recommend.html
│   └── results.html
│
├── static/
│   ├── img.png
│   ├── img_1.png
│   └── img_2.png
│
├── data/
│   └── student-scores.csv
│
├── notebooks/
│   └── Studies Recommendations.ipynb
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/education-recommendation-system.git

cd education-recommendation-system
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

The current application uses Flask, NumPy, and a scikit-learn 1.3.2 environment according to the project code.

A suitable `requirements.txt` is:

```text
Flask
numpy
scikit-learn==1.3.2
```

---

## ▶️ Running the Application

Start the Flask server:

```bash
python app.py
```

Then open:

```text
http://127.0.0.1:5000/
```

The Flask application exposes:

```text
/
```

for the home page,

```text
/recommend
```

for the recommendation form, and

```text
/pred
```

for processing prediction requests.

---

## 🧪 Example Workflow

A typical user journey looks like this:

```text
Student enters profile
        ↓
Academic scores entered
        ↓
Total & average automatically calculated
        ↓
Form submitted
        ↓
Features encoded
        ↓
Features scaled
        ↓
ML model generates probabilities
        ↓
Top 3 recommendations selected
        ↓
Results displayed
```

---

## 🧠 Machine Learning Pipeline

The deployed prediction pipeline follows this structure:

```text
Raw Student Data
       │
       ▼
Categorical Encoding
       │
       ▼
Feature Array
       │
       ▼
Saved Scaler
       │
       ▼
Scaled Features
       │
       ▼
Trained Classification Model
       │
       ▼
Prediction Probabilities
       │
       ▼
Top 3 Classes
```

The application loads the trained model and scaler from serialized files using Python's `pickle` module.

---

## 📈 Output

The system returns results in the following conceptual format:

```text
1. Software Engineer — 0.XX
2. Scientist — 0.XX
3. Doctor — 0.XX
```

The actual values depend on the student's submitted profile and the trained model.

---

## 🛠️ Technologies Used

| Technology    | Purpose                           |
| ------------- | --------------------------------- |
| Python        | Core programming language         |
| Flask         | Backend web framework             |
| NumPy         | Numerical feature processing      |
| Scikit-learn  | Machine learning pipeline         |
| Pickle        | Model/scaler serialization        |
| HTML5         | Web structure                     |
| CSS3          | Styling                           |
| JavaScript    | Score calculation and UI behavior |
| Bootstrap 4.5 | Responsive interface              |

---

## 🚀 Future Improvements

The project can be extended with:

* [ ] Add model-performance metrics to the application
* [ ] Add confusion matrix and classification reports
* [ ] Improve input validation
* [ ] Add detailed explanations for each recommendation
* [ ] Add course/university information for each career path
* [ ] Add student profile history
* [ ] Add authentication and user accounts
* [ ] Improve mobile responsiveness
* [ ] Add interactive recommendation charts
* [ ] Deploy using Docker
* [ ] Deploy to a cloud platform
* [ ] Add automated model retraining
* [ ] Add explainable AI using feature importance/SHAP
* [ ] Add unit and integration tests
* [ ] Add CI/CD with GitHub Actions

---

## ⚠️ Important Note

This project is intended as an **educational recommendation tool**.

Predictions should not be treated as definitive career advice. A student's career decision should also consider personal interests, skills, financial circumstances, opportunities, long-term goals, and guidance from qualified academic or career professionals.

The model's probabilities represent model predictions, not guaranteed outcomes.

---

## 👨‍💻 Project Purpose

This project demonstrates how machine learning can be integrated into a real-world web application to transform student information into personalized recommendations.

It combines the complete workflow:

```text
Data
 ↓
Machine Learning
 ↓
Model Serialization
 ↓
Flask API
 ↓
Web Interface
 ↓
Prediction
 ↓
Recommendation
```

---

## ⭐ Why This Project?

The project showcases practical skills in:

**Machine Learning • Python • Flask • Data Processing • Model Deployment • Frontend Development • Recommendation Systems**

It is particularly suitable as a portfolio project demonstrating the transition from a trained ML model to a functional user-facing application.

---
## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub.
