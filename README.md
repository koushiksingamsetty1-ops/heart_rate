# ❤️ Heart Disease Prediction System

A Machine Learning-based web application that predicts the risk of heart disease using patient health parameters. This project uses a trained Decision Tree model and provides an interactive interface with Gradio for easy predictions.

## 🚀 Live Demo
🔗 https://huggingface.co/spaces/koushik144/heart_disease

## 📂 GitHub Repository
🔗 https://github.com/koushiksingamsetty1-ops/heart_disease

## 📌 Features
- Predicts the likelihood of heart disease.
- User-friendly Gradio interface.
- Input values can be selected using descriptive labels instead of numeric codes.
- Instant prediction results.
- High-risk and low-risk classification.
- Easy to deploy on Hugging Face Spaces.

## 🛠️ Technologies Used
- Python
- Scikit-learn
- Decision Tree Classifier
- Pandas
- NumPy
- Joblib
- Gradio

## 📊 Dataset Features
The model uses the following medical parameters:

- Age
- Sex
- Chest Pain Type
- Resting Blood Pressure
- Cholesterol
- Fasting Blood Sugar
- Resting ECG
- Maximum Heart Rate Achieved
- Exercise-Induced Angina
- ST Depression (Oldpeak)
- Slope of ST Segment
- Number of Major Vessels
- Thalassemia

## 📁 Project Structure

```
heart_disease/
│
├── app.py                     # Gradio application
├── decision_tree_model.pkl    # Trained model
├── requirements.txt           # Dependencies
├── README.md                  # Project documentation
└── dataset.csv                # Dataset (optional)
```

## ⚙️ Installation

1. Clone the repository:

```bash
git clone https://github.com/koushiksingamsetty1-ops/heart_disease.git
```

2. Navigate to the project directory:

```bash
cd heart_disease
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Run the application:

```bash
python app.py
```

## 🧠 Model Used
- Decision Tree Classifier

## 📈 Output
The system predicts:

- ✅ Low Risk of Heart Disease
- ⚠️ High Risk of Heart Disease

## 🎯 Future Improvements
- Add multiple machine learning models for comparison.
- Improve accuracy using ensemble techniques.
- Deploy with Docker and Streamlit.
- Integrate with cloud databases.
- Add data visualization and patient reports.

## 👨‍💻 Author
**Koushik Singamsetty**  
Electronics and Communication Engineering (ECE)  
QIS College of Engineering and Technology

## 📜 License
This project is open-source and available under the MIT License.

---
⭐ If you found this project useful, please give it a star on GitHub!
