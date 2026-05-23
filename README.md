<img width="2879" height="1522" alt="Screenshot 2026-05-23 120509" src="https://github.com/user-attachments/assets/d5beba87-121b-4dd8-89c6-89c26db297bb" />
<img width="2862" height="1468" alt="Screenshot 2026-05-23 120536" src="https://github.com/user-attachments/assets/f1af5456-fb40-4f05-b541-114f62d88a6d" />
RetailAI – AI-Powered Retail Analytics and Sales Prediction System

 Project Overview

RetailAI is an AI-powered retail analytics and inventory management system developed using Flask and Machine Learning. The system helps retailers manage inventory, monitor stock levels, analyze product performance, and predict future sales trends efficiently.

The application also integrates an AI chatbot using the Groq API to provide intelligent assistance and business insights.

🎯 Objective

The main objective of this project is to build a system that can:

Predict future product sales

Help store managers analyze product performance

Provide insights using data analytics and forecasting

🛠 Technologies Used

Python

Machine Learning (Scikit-learn)

Flask (Web Framework)

HTML / CSS

SQLite Database

Pandas & NumPy

📂 Project Structure
RetailAI – AI-Powered Retail Analytics and Sales Prediction System
│
├── app.py                  # Main Flask application
├── train_model.py          # Machine learning model training
├── createdb.py             # Database creation
├── productsdb.py           # Product database operations
├── usersdb.py              # User database operations
│
├── dataset/
│   └── train.csv           # Dataset used for training
│
├── model/
│   └── sales_model.pkl     # Trained machine learning model
│
├── database/
│   ├── products.db
│   └── users.db
│
├── templates/              # Frontend HTML pages
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   ├── products.html
│   ├── add_product.html
│   ├── edit_product.html
│   ├── prediction.html
│   ├── forecast.html
│   ├── analytics.html
│   └── chatbot.html
│
└── insert_products.py
⚙️ How the Project Works

The dataset is used to train a machine learning model.

The trained model is saved as sales_model.pkl.

The Flask application loads this model.

Users interact with the system through the web interface.

When product details are entered, the system predicts the expected sales.

🚀 Features

User Login and Registration

Product Management System

Machine Learning Sales Prediction

Sales Forecasting

Analytics Dashboard

AI Chatbot Support

▶️ How to Run the Project

Clone the repository

git clone https://github.com/sameena-2004/Big-Mart-Product-Sales-Prediction-Using-Machine-Learning

Install required libraries

pip install flask pandas numpy scikit-learn

Run the application

python app.py

Open browser and go to

http://localhost:5000
📊 Dataset

The dataset used in this project contains product and store information such as:

Product type

Store details

Product weight

Visibility

Outlet type

Sales

This data is used to train the machine learning model.

📌 Future Improvements

Improve prediction accuracy

Deploy the application online

Add more advanced analytics

Use deep learning models

👩‍💻 Author
Pathan Sameena
RetailAI – AI-Powered Retail Analytics and Sales Prediction System

Project Images:
Login Page:
<img width="2863" height="1593" alt="Screenshot 2026-05-23 120251" src="https://github.com/user-attachments/assets/3f1e4053-6eca-4e22-9e18-3e7824bb5bd1" />
Registration Page:
<img width="2871" height="1592" alt="Screenshot 2026-05-23 120305" src="https://github.com/user-attachments/assets/cdcd34a3-dd2b-4bb2-a4d8-4d4ac963f75b" />
Dashboard:
<img width="2872" height="1516" alt="Screenshot 2026-05-23 120821" src="https://github.com/user-attachments/assets/75cea3d7-e0ea-4ef0-ba12-ff2b75864f58" />
<img width="2879" height="1537" alt="Screenshot 2026-05-23 120349" src="https://github.com/user-attachments/assets/c08d471b-0f9b-4794-aaef-03a5d6334f07" />
Products Catalog:
<img width="616" height="1296" alt="Screenshot 2026-05-23 120738" src="https://github.com/user-attachments/assets/f8952931-cef1-47d3-8251-2199030dd604" />
<img width="2833" height="1526" alt="Screenshot 2026-05-23 120724" src="https://github.com/user-attachments/assets/20e26380-fdb7-4037-83c0-7a9faaaea7c3" />
Sales Recommendation:
<img width="2875" height="1518" alt="Screenshot 2026-05-23 120603" src="https://github.com/user-attachments/assets/9d3c1eaa-37c8-4a50-a6bc-164d250a22de" />
Demand Forecasting:
<img width="2873" height="1533" alt="Screenshot 2026-05-23 120407" src="https://github.com/user-attachments/assets/de349309-3070-4164-8e05-0410eb2838e8" />
<img width="2869" height="1514" alt="Screenshot 2026-05-23 120431" src="https://github.com/user-attachments/assets/bc743db4-0678-4a14-b24e-eab6fd5166c3" />
<img width="2862" height="1468" alt="Screenshot 2026-05-23 120536" src="https://github.com/user-attachments/assets/3339b0af-87bf-42a6-ae1f-ed682828ef1d" />
<img width="2879" height="1522" alt="Screenshot 2026-05-23 120509" src="https://github.com/user-attachments/assets/725726c1-b5fb-4301-a68a-93063bc2630c" />
<img width="2869" height="1514" alt="Screenshot 2026-05-23 120431" src="https://github.com/user-attachments/assets/c5fe05ca-ef1d-4055-abc3-9f946af91edd" />
<img width="2873" height="1533" alt="Screenshot 2026-05-23 120407" src="https://github.com/user-attachments/assets/af4ae3bc-011b-4da3-af62-8b0364a70358" />




