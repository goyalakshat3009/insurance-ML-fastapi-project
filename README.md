# 🚀 Insurance ML FastAPI Project

A Machine Learning-powered **Insurance Prediction API** built using **FastAPI**, **Pydantic**, and **Docker**. This project demonstrates how to deploy a trained ML model as a scalable REST API with proper data validation, API documentation, and containerization.

---

# 📌 Features

* ⚡ High-performance REST API built with FastAPI
* 🛡️ Request and response validation using Pydantic
* 🤖 Machine Learning model integration for insurance prediction
* 📖 Interactive API documentation (Swagger UI & ReDoc)
* 🐳 Docker support for containerized deployment
* 🧹 Clean and modular project structure
* 📊 JSON-based request and response handling
* 🔍 Easy testing and deployment

---

# 🛠️ Tech Stack

* 🐍 Python
* ⚡ FastAPI
* 📋 Pydantic
* 🤖 Scikit-learn
* 📦 NumPy
* 📊 Pandas
* 🐳 Docker
* 🌐 Uvicorn

---

# 📂 Project Structure

```text
insurance-ML-fastapi-project/
│── app/
│   ├── main.py
│   ├── model.py
│   ├── schema.py
│   ├── utils.py
│── model/
│── requirements.txt
│── Dockerfile
│── README.md
```

---

# ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/goyalakshat3009/insurance-ML-fastapi-project.git

cd insurance-ML-fastapi-project
```

### 2️⃣ Create Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

---

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

# ▶️ Run the Application

```bash
uvicorn app.main:app --reload
```

Application runs at:

```
http://127.0.0.1:8000
```

---

# 📖 API Documentation

FastAPI automatically generates interactive documentation.

Swagger UI

```
http://127.0.0.1:8000/docs
```

ReDoc

```
http://127.0.0.1:8000/redoc
```

---

# 🐳 Run with Docker

Build Docker Image

```bash
docker build -t insurance-ml-api .
```

Run Docker Container

```bash
docker run -p 8000:8000 insurance-ml-api
```

---

# 📥 Example Request

```json
{
  "age": 25,
  "bmi": 24.5,
  "children": 2,
  "smoker": "no",
  "region": "northwest"
}
```

---

# 📤 Example Response

```json
{
  "predicted_insurance_cost": 13452.78
}
```

---

# 🎯 Learning Outcomes

Through this project, I gained hands-on experience with:

* ✅ FastAPI REST API Development
* ✅ Pydantic Data Validation
* ✅ Machine Learning Model Deployment
* ✅ Docker Containerization
* ✅ API Documentation
* ✅ Backend Development Best Practices
* ✅ JSON Request & Response Handling
* ✅ Modular Project Architecture

---

# 🚀 Future Improvements

* 🔐 Authentication & Authorization (JWT)
* 🗄️ Database Integration (PostgreSQL/MongoDB)
* ☁️ Cloud Deployment (AWS, Azure, GCP)
* 📈 CI/CD Pipeline
* 🧪 Automated Testing
* 📊 Monitoring & Logging

---

# 👨‍💻 Author

**Akshat Goyal**

Passionate about AI/ML and Backend Development, focused on building scalable Machine Learning APIs and production-ready backend systems.

⭐ If you found this project helpful, consider giving it a **Star** on GitHub!
