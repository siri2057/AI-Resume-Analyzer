# AI Resume Analyzer 🤖

## 📌 Project Description

AI Resume Analyzer is an AI-powered web application that analyzes resumes based on a user's selected job role. It evaluates resume quality, identifies strengths and weaknesses, suggests improvements, and generates interview preparation questions.

The application uses Artificial Intelligence to provide personalized feedback and help candidates improve their resumes for better job opportunities.

## 🚀 Features

- Resume Analysis Evaluates the quality of the submitted resume.
- Job Role Matching Checks how well the resume matches the selected job role.
- Strength Identification Highlights the candidate's key strengths.
- Weakness Detection Identifies areas that need improvement.
- Project Suggestions Recommends relevant projects to add to the resume.
- Resume Improvement Generates an improved professional resume while preserving truthful information.
- Interview Preparation Generates 10 important interview questions based on the selected job role.

## 🛠️ Technologies Used

Frontend
- HTML
- CSS
- JavaScript

Backend
- Python
- Flask
- Flask-CORS

AI Integration
- OpenRouter API
- OpenAI Python Library

Environment Management
- Python Virtual Environment
- Python dotenv

## 📂 Project Structure

```text
AI-Resume-Analyzer
│
├── index.html
├── resume_api.py
├── requirements.txt
├── .gitignore
├── README.md
└── .env  (Not uploaded to GitHub)
```

## ⚙️ Installation and Execution

### Step 1 Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2 Open the Project Folder

```bash
cd AI-Resume-Analyzer
```

### Step 3 Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4 Activate the Virtual Environment

For Windows PowerShell

```powershell
.venvScriptsActivate.ps1
```

### Step 5 Install Required Packages

```bash
pip install -r requirements.txt
```

### Step 6 Configure API Key

Create a `.env` file in the project folder and add

```text
OPENROUTER_API_KEY=your_api_key_here
```

Replace `your_api_key_here` with your actual OpenRouter API key.

Important Never upload your `.env` file to GitHub.

### Step 7 Run the Backend

```bash
python resume_api.py
```

### Step 8 Open the Frontend

Open `index.html` using the VS Code Live Server extension.

## 🎯 Expected Output

The application generates

1. Resume Summary Quality Score
2. Job Role Match Score
3. Key Strengths
4. Weak Areas and Improvements
5. Suggested Projects
6. Improved Resume
7. Top 10 Interview Questions

## 🔮 Future Enhancements

- Resume PDF upload functionality.
- Automatic skill extraction.
- Resume comparison with job descriptions.
- Resume download option.
- User authentication and resume history.

## 👩‍💻 Project Purpose

This project demonstrates the practical application of Artificial Intelligence in recruitment and career development. It helps job seekers understand their resume quality and prepare better for employment opportunities.