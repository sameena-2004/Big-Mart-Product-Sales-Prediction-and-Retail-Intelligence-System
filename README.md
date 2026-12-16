# RetailAI – AI-Powered Retail Analytics and Sales Prediction System

## 📌 Project Overview

RetailAI is an AI-powered retail analytics and inventory management system developed using Flask and Machine Learning.

The system helps retailers manage inventory, monitor stock levels, analyze product performance, and predict future sales trends efficiently.

The application also integrates an AI chatbot using the Groq API to provide intelligent assistance and business insights.

## 🎯 Objective

The main objective of this project is to build a system that can:

- Predict future product sales.
- Help store managers analyze product performance.
- Provide insights using data analytics and forecasting.
- Support inventory management and decision-making.

## 🛠 Technologies Used

- Python
- Flask (Web Framework)
- Machine Learning (Scikit-learn)
- HTML, CSS and JavaScript
- SQLite Database
- Pandas and NumPy
- Joblib
- Chart.js
- Groq API (AI Chatbot)
- Git and GitHub

## 🚀 Features

- **User Authentication:** User registration and login.
- **Product Management:** Add, update, and manage product details.
- **Machine Learning Sales Prediction:** Predict expected product sales.
- **Sales Forecasting:** Estimate future sales trends.
- **Analytics Dashboard:** Visualize product and sales-related information.
- **AI Chatbot:** Get assistance through an AI-powered chatbot integrated with the Groq API.
- **Inventory Management:** Monitor stock levels and product information.

## 📂 Project Structure

```text
Big-Mart-Product-Sales-Prediction-and-Retail-Intelligence-System/
│
├── app.py
├── train_model.py
├── createdb.py
├── insert_products.py
├── productsdb.py
├── usersdb.py
├── updates_productsdb.py
├── new.py
├── requirements.txt
├── .gitignore
├── README.md
│
├── dataset/
│   └── Train.csv
│
├── model/
│   └── sales_model.pkl
│
├── database/
│   ├── products.db
│   └── users.db
│
└── templates/
    ├── login.html
    ├── register.html
    ├── dashboard.html
    ├── products.html
    ├── add_product.html
    ├── edit_product.html
    ├── prediction.html
    ├── forecast.html
    ├── analytics.html
    └── chatbot.html
```

## ⚙️ How the Project Works

1. The dataset is used to train a machine learning model.
2. The trained model is saved using Joblib.
3. The Flask application loads the trained model.
4. Users interact with the system through the web interface.
5. Product details are used to generate sales predictions.
6. The analytics dashboard presents relevant information through visualizations.
7. The AI chatbot uses the Groq API to generate responses to user queries.

## ▶️ How to Run the Project Locally

### 1. Clone the repository

```bash
git clone https://github.com/sameena-2004/Big-Mart-Product-Sales-Prediction-and-Retail-Intelligence-System.git
```

### 2. Navigate to the project folder

```bash
cd Big-Mart-Product-Sales-Prediction-and-Retail-Intelligence-System
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the Groq API key

Create a file named `.env` in the root directory (the same folder as `app.py`).

Add your Groq API key:

```env
GROQ_API_KEY=your_actual_groq_api_key
```

Replace `your_actual_groq_api_key` with your own API key.

**Important:** Never upload your `.env` file or expose your actual API key on GitHub.

### 5. Run the application

```bash
python app.py
```

### 6. Open the application

Open your browser and visit:

```text
http://127.0.0.1:5000
```

## 📊 Dataset

The project uses the Big Mart sales dataset, which contains product and outlet-related information, including:

- Product type
- Product weight
- Product visibility
- Outlet details
- Outlet type
- Item sales

The dataset is used for machine learning-based sales prediction.

## 📸 Project Screenshots

### 1. Login Page

![Login Page](https://github.com/user-attachments/assets/3f1e4053-6eca-4e22-9e18-3e7824bb5bd1)

### 2. Registration Page

![Registration Page](https://github.com/user-attachments/assets/cdcd34a3-dd2b-4bb2-a4d8-4d4ac963f75b)

### 3. Dashboard

![Dashboard](https://github.com/user-attachments/assets/75cea3d7-e0ea-4ef0-ba12-ff2b75864f58)

![Dashboard Overview](https://github.com/user-attachments/assets/c08d471b-0f9b-4794-aaef-03a5d6334f07)

### 4. Products Catalog

![Products Catalog](https://github.com/user-attachments/assets/de349309-3070-4164-8e05-0410eb2838e8)

![Product Management](https://github.com/user-attachments/assets/bc743db4-0678-4a14-b24e-eab6fd5166c3)

### 5. Sales Analytics

![Sales Analytics](https://github.com/user-attachments/assets/f8952931-cef1-47d3-8251-2199030dd604)

![Analytics Dashboard](https://github.com/user-attachments/assets/20e26380-fdb7-4037-83c7-0a9faaaea7c3)

### 6. AI Assistant

![AI Assistant](https://github.com/user-attachments/assets/9d3c1eaa-37c8-4a50-a6bc-164d250a22de)

### 7. Demand Forecasting

![Demand Forecasting](https://github.com/user-attachments/assets/3339b0af-87bf-42a6-ae1f-ed682828ef1d)

### 8. Sales Recommendation

![Sales Recommendation](https://github.com/user-attachments/assets/725726c1-b5fb-4301-a68a-93063bc2630c)

## 🔮 Future Improvements

- Improve machine learning prediction accuracy.
- Deploy the application online.
- Introduce more advanced analytics.
- Enhance forecasting capabilities.
- Add additional AI-powered features.

## 👩‍💻 Author

**Pathan Sameena**

B.Tech – Computer Science and Engineering (Data Science)

GitHub: [sameena-2004](https://github.com/sameena-2004)

LinkedIn: [Pathan Sameena](https://linkedin.com/in/pathan-sameena-664971272)
