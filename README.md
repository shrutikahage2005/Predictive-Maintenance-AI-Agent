# 🔧 Predictive Maintenance AI Agent for Manufacturing

An AI-powered system that analyzes equipment maintenance logs, detects potential failures, and generates prioritized maintenance schedules with clear explanations.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)

---

## 🚀 Project Overview

Manufacturing plants often face unexpected downtime due to unstructured maintenance logs and lack of real-time insights.

This project solves that problem by using **AI (LLMs)** to:

- Understand textual maintenance logs
- Identify failure patterns
- Predict risks
- Generate actionable maintenance schedules

It also provides a **chat-based interface** for querying insights and supports **role-based portals** for Admins and Employees.

---

## 🧠 Key Features

### 👨‍💼 Admin Portal

- Upload and manage maintenance logs
- Run AI-based log analysis
- View prioritized maintenance schedules
- Monitor employee-reported issues
- Mark issues as resolved

### 👷 User (Employee) Portal

- View machine risk status
- Access maintenance schedules
- Interact with AI chatbot
- Report machine issues in real-time

### 🤖 AI Capabilities

- Detect issues like:
  - Overheating
  - Vibration
  - Leakage
  - Pressure drops
- Assign risk levels:
  - 🔴 High
  - 🟡 Medium
  - 🟢 Low
- Generate maintenance recommendations
- Provide explainable insights

---

## 🔄 System Workflow

1. Admin uploads maintenance logs
2. Logs are sent to AI service for analysis
3. AI detects risk patterns and assigns priority
4. System generates maintenance schedule
5. Employees view schedule and interact with chatbot
6. Employees can report new issues
7. Admin reviews and manages reported issues

---

## 🏗️ Architecture

```
Frontend (User & Admin Portals)
        ↓
Node.js Backend (API Layer)
        ↓
Python AI Service (Analysis Engine)
        ↓
Database (Logs, Schedules, Reports)
```

---

## 🛠️ Technologies Used

### 🔹 Frontend
- Streamlit / React (depending on implementation)

### 🔹 Backend
- Node.js (Express.js)

### 🔹 AI Service
- Python (FastAPI)

### 🔹 AI / LLM
- OpenAI GPT (or mock logic for demo)

### 🔹 Database
- MongoDB / Local Storage (for hackathon)

---

## 📁 Project Structure

```
project/
│
├── node-backend/        # Node.js API server
├── ai-service/          # Python AI microservice
├── frontend/            # UI (Streamlit/React)
├── data/                # Sample logs
└── README.md
```

---

## ▶️ How to Run the Project

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/shrutikahage2005/Predictive-Maintenance-AI-Agent.git
cd Predictive-Maintenance-AI-Agent
```

### 2️⃣ Start AI Service (Python)

```bash
cd ai-service
pip install -r requirements.txt
uvicorn app:app --reload
```

### 3️⃣ Start Backend (Node.js)

```bash
cd node-backend
npm install
node server.js
```

### 4️⃣ Start Frontend

```bash
cd frontend
streamlit run app.py
```

---

## 🔐 Demo Credentials

| Role     | Email                  | Password  |
|----------|------------------------|-----------|
| Admin    | admin@factory.com      | admin123  |
| Employee | user@factory.com       | user123   |

---

## 📊 Sample Use Cases

- Predict machine failures before breakdown
- Optimize maintenance scheduling
- Reduce operational downtime
- Improve decision-making with AI insights

---

## 📸 Screenshots

### 🖥️ Admin Dashboard — Overview
> The main admin dashboard showing overall system health, machine statuses, and quick-access panels for managing logs and schedules.

<img width="1920" alt="Admin Dashboard" src="https://github.com/user-attachments/assets/2905c893-55e2-4c5a-87c3-843d7f2ddefa" />

---

### 📋 Maintenance Log Upload
> Admins can upload raw maintenance log files for AI-powered analysis and risk assessment.

<img width="1920" alt="Log Upload" src="https://github.com/user-attachments/assets/f9181a3b-c8d7-44e6-8efd-7214803eee28" />

---

### 🤖 AI Log Analysis — Risk Detection
> The AI service processes uploaded logs, identifies failure patterns, and assigns risk levels (High / Medium / Low) to each machine entry.

<img width="1920" alt="AI Analysis" src="https://github.com/user-attachments/assets/d1a9a369-28e6-4db5-b8d3-231251b48bda" />

---

### 📅 Prioritized Maintenance Schedule
> AI-generated maintenance schedule ranked by urgency, helping admins allocate resources effectively and prevent breakdowns.

<img width="1920" alt="Maintenance Schedule" src="https://github.com/user-attachments/assets/03374931-4126-41b1-8739-f030ba83a9cb" />

---

### 🔴 Machine Risk Status View
> Visual overview of all machines with color-coded risk indicators — red for high risk, yellow for medium, green for low.

<img width="1920" alt="Machine Risk Status" src="https://github.com/user-attachments/assets/5408f031-29ce-4019-b6e1-b88e745238b4" />

---

### 💬 AI Chatbot — Query Interface
> Employees and admins can ask natural language questions about machine health, maintenance history, or failure predictions and receive AI-powered answers.

<img width="1920" alt="AI Chatbot" src="https://github.com/user-attachments/assets/10a02e9e-12c1-4f41-81fc-ac181c7f9123" />

---

### 🔍 Explainable AI Insights
> Detailed AI-generated explanations for each risk prediction, providing transparency on why a machine was flagged and what action is recommended.

<img width="1920" alt="AI Insights" src="https://github.com/user-attachments/assets/2069cc9e-cc14-4c48-8d49-545ed69e4717" />

---

### 🚨 Employee Issue Reporting
> Employees can report real-time machine issues through the portal, which are immediately escalated to the admin dashboard for review.

<img width="1920" alt="Issue Reporting" src="https://github.com/user-attachments/assets/2a0cca08-ae3d-4318-8b1c-8ab65b69f0dc" />

---

### 📊 Admin — Reported Issues Panel
> Admin view of all employee-reported issues with status tracking (Open / Resolved), timestamps, and machine details.

<img width="1920" alt="Reported Issues" src="https://github.com/user-attachments/assets/bd03d674-3df0-4439-b1f9-687652400c97" />

---

### 👷 Employee Portal — Schedule View
> Employees can view their assigned maintenance tasks, due dates, and machine-specific instructions directly from their portal.

<img width="1920" alt="Employee Schedule" src="https://github.com/user-attachments/assets/7f32b20a-8740-4c7c-b589-45eec9aa44ec" />

---

### 📈 Analytics & Trend Dashboard
> Visual analytics showing historical maintenance trends, failure frequency by machine type, and risk distribution over time.

<img width="1920" alt="Analytics Dashboard" src="https://github.com/user-attachments/assets/dd122d37-145e-4d45-96aa-2288be14a267" />

---

### ⚙️ System Configuration Panel
> Admin settings for configuring AI thresholds, notification preferences, and system integrations.

<img width="1920" alt="System Configuration" src="https://github.com/user-attachments/assets/1caebd55-4834-4659-823a-776859103c0e" />

---

### 🔐 Login & Role Selection
> Secure login screen with role-based access control for Admin and Employee portals.

<img width="1920" alt="Login Screen" src="https://github.com/user-attachments/assets/e7b8b16b-4f78-4917-bf99-37d93a8f5d33" />

---

## 💡 Future Improvements

- [ ] Real-time IoT sensor integration
- [ ] Advanced ML-based prediction models
- [ ] Email/SMS alerts for critical issues
- [ ] Interactive dashboards with analytics
- [ ] Cloud deployment (AWS/GCP)

---

## 🏆 Hackathon Value

This project demonstrates:

- Real-world industrial problem solving
- AI + full-stack integration
- Role-based system design
- Explainable AI outputs

---

## 🤝 Contributing

Feel free to fork this repository and improve the project.

---

## 📜 License

This project is for educational and hackathon purposes.

---

## 🙌 Acknowledgements

- Inspired by real-world manufacturing challenges
- Built using modern AI and full-stack technologies

---

## 👩‍💻 Author

**Shrutika Hage**
- GitHub: [@shrutikahage2005](https://github.com/shrutikahage2005)
- LinkedIn: [shrutikahage2005](https://linkedin.com/in/shrutikahage2005)

---

> ⭐ If you like this project, give it a star on GitHub!
