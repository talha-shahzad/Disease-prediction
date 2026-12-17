
# 🧠 Simple Disease Prediction Web App

This is a beginner-level disease prediction web application created using **HTML and CSS** for the frontend and a **pretrained machine learning model** in the backend. The application is designed to be **easily accessible via a `.bat` file**, which automatically installs dependencies and opens the app in the browser.

---

## ⚙️ Key Features

* 🌐 Simple user interface made with HTML and CSS
* 🤖 Uses a pretrained model for predicting diseases based on user input
* 🖱️ No manual setup needed – just run the `.bat` file
* 📦 Automatically downloads required dependencies
* 🌍 Opens the app in your default web browser

---

## 📁 Project Structure

```
Disease-prediction/
├── static/                 # CSS files
├── templates/              # HTML templates
├── model/                  # Pretrained model file
├── app.py                  # Flask or backend server
├── requirements.txt        # Python dependencies
├── run_app.bat             # Batch file to launch the app
└── README.md               # Project documentation
```

---

## 🚀 How to Run

### 🔹 Step 1: Download or Clone the Project

```bash
git clone https://github.com/talha-shahzad/Disease-prediction.git
cd Disease-prediction
```

### 🔹 Step 2: Run the App

Just double-click the `run_app.bat` file.

This will:

* Create a virtual environment (if not already present)
* Install required dependencies (`Flask`, `scikit-learn`, etc.)
* Start the server
* Automatically open the app in your browser

---

## 🧪 Example Use Case

1. Enter symptoms or relevant input in the form.
2. Click submit.
3. The app uses the pretrained model to predict the disease and display the result.

---

## 🚧 Work in Progress

⚠️ **Note:** This project is in its early stages. Planned future improvements include:

* Enhanced UI and styling
* Integration of more complex models
* Expanded dataset and more prediction features
* Responsive design for mobile devices
* Health tips and recommendation section

---

## 🧠 Tech Stack

* **Frontend**: HTML, CSS
* **Backend**: Python (Flask or similar)
* **Model**: Pretrained machine learning model (e.g., Logistic Regression, Random Forest)
* **Deployment Tool**: Windows Batch Script

---

## 📄 License

This project is licensed under the MIT License.

---

