🌾 AI-Based Crop Yield Prediction System

An end-to-end Machine Learning application that predicts crop yield using agricultural, soil, and weather-related parameters. The project is designed to demonstrate how Artificial Intelligence can support data-driven agricultural planning and decision-making.

📌 Project Overview

Agricultural production depends on several factors such as rainfall, temperature, humidity, soil pH, nutrients, crop type, season, and cultivated area. This project uses historical agricultural data to train a machine learning model that predicts the expected crop yield based on user-provided conditions.

The application provides an easy-to-use Streamlit interface where users can enter agricultural information and receive an instant yield prediction.

🎯 Objectives
Predict crop yield using Machine Learning.
Analyze the relationship between soil, weather, and crop yield.
Provide simple farming recommendations.
Analyze soil health and weather suitability.
Present agricultural data through interactive visualizations.
Create an easy-to-use web application for prediction.
⚙️ How It Works
Agricultural Dataset
        ↓
Data Preprocessing
        ↓
Feature Preparation
        ↓
Model Training
        ↓
Random Forest Regression
        ↓
Trained Model (.pkl)
        ↓
User Enters Agricultural Data
        ↓
Input Validation & Preprocessing
        ↓
Yield Prediction
        ↓
Soil + Weather Analysis
        ↓
AI Recommendations
        ↓
Results & Dashboard
Working Steps
Dataset Loading
The system loads the agricultural dataset containing crop, weather, soil, and yield information.
Data Preprocessing
Numerical and categorical features are prepared in a format suitable for machine learning.
Model Training
A Random Forest Regression model is trained using the prepared dataset.
Model Saving
The trained model is saved using Joblib as crop_yield_model.pkl.
User Input
Users provide details such as state, district, crop, season, area, rainfall, temperature, humidity, soil pH, nitrogen, phosphorus, and potassium.
Prediction
The model processes the input and predicts crop yield in tons/hectare.
Analysis
The application provides soil health and weather suitability analysis.
Recommendation
Based on the results, the application displays simple farming recommendations.
Visualization
Interactive charts are provided for crop, state, rainfall, weather, and yield analysis.
🛠️ Technologies Used
Python
Pandas
NumPy
Scikit-learn
Random Forest Regression
Streamlit
Plotly
Joblib
GitHub
Microsoft Excel
📊 Dataset

The project uses an agricultural dataset containing 50,000 records with parameters related to:

State
District
Crop
Season
Area
Rainfall
Temperature
Humidity
Soil pH
Nitrogen
Phosphorus
Potassium
Yield
✨ Key Features
🌱 Crop Yield Prediction
🤖 Machine Learning-based prediction
🌦️ Weather Analysis
🧪 Soil Health Analysis
💡 AI-based Farming Recommendations
📊 Interactive Dashboard
📈 Agricultural Data Visualization
📝 Prediction History
📥 Report/Data Download
📈 Example Output

For a given set of agricultural conditions, the system generates a result such as:

Predicted Crop: Bajra
Season: Annual
Predicted Yield: 6.64 Ton/Hectare

The application also provides recommendations based on the predicted yield and input conditions.

📁 Suggested Project Structure
AI-Crop-Yield-Prediction/
│
├── app.py
├── train_model.py
├── requirements.txt
│
├── dataset/
│   └── crop_yield_dataset_50000.csv
│
├── models/
│   └── crop_yield_model.pkl
│
├── utils/
│   └── crop_recommendation.py
│
└── README.md
🚀 Installation & Usage
1. Clone the repository
git clone YOUR_GITHUB_REPOSITORY_URL
cd AI-Crop-Yield-Prediction
2. Install dependencies
pip install -r requirements.txt
3. Run the application
streamlit run app.py

The application will open in your web browser.

🔮 Future Scope

The project can be further improved by:

Integrating real-time weather APIs.
Using satellite and remote-sensing data.
Adding more regional agricultural datasets.
Testing advanced models such as XGBoost and neural networks.
Adding multilingual support for farmers.
Developing a mobile application.
Providing real-time crop disease detection.
Integrating live market-price information.
👩‍💻 Project Outcome

The project demonstrates the complete workflow of a Machine Learning application, from dataset preparation and model training to prediction and deployment through a web interface. It provides practical experience in Python, Machine Learning, data analysis, visualization, and application development while demonstrating a real-world application of AI in agriculture.

📄 License

This project is developed for educational and internship purposes.
