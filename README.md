# AI Resume Analyser

An AI-powered web application that analyses resumes and provides feedback to help users improve their resumes and identify suitable career opportunities.

## Features

- **ATS Score Analysis:** Evaluates resume structure and ATS compatibility.
- **Grammar Check:** Identifies grammar and phrasing issues and suggests improvements.
- **Skill Analysis:** Reviews technical skills and identifies areas for improvement.
- **Job Role Matching:** Suggests suitable job roles based on resume content.
- **Resume X-Ray:** Shows how resume content can be interpreted by an ATS.
- **Detailed Analysis Report:** Provides scores, feedback, and improvement suggestions.
- **Resume History:** Allows users to access previously analysed resumes.
- **User Authentication:** Supports login and registration, including Google authentication.

## Technology Stack

### Frontend
- React.js
- HTML
- CSS
- JavaScript

### Backend
- Node.js
- Express.js
- REST APIs

### Database
- MongoDB Atlas

### AI Integration
- Ollama
- Qwen 3.8

### Resume Processing
- pdf.js-extract
- Mammoth
- Tesseract OCR (for image-based text extraction where applicable)

## How It Works

1. User registers or logs in.
2. User uploads a resume in PDF or DOCX format.
3. The application extracts text from the resume.
4. The extracted content is processed using the AI model.
5. The system analyses ATS compatibility, grammar, skills, and job-role suitability.
6. An analysis report is generated with scores and suggestions.
7. Results are displayed on the dashboard.
8. Analysis history is saved in MongoDB.

## Project Structure

```text
AI-Resume-Analyser/
│
├── resume-analyser/       # React frontend
│
├── server/                # Node.js backend
│
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Install frontend dependencies

```bash
cd resume-analyser
npm install
```

### 3. Install backend dependencies

Open another terminal:

```bash
cd server
npm install
```

### 4. Configure environment variables

Create the required `.env` files for the frontend and backend. Add your own MongoDB connection string, authentication credentials, and API configuration.

Do not upload secret keys, passwords, or database credentials to GitHub.

### 5. Start Ollama

Install Ollama and download the Qwen 2.5 model:

```bash
ollama pull qwen3.8:7b
```

Start the Ollama service.

### 6. Run the application

Start the backend:

```bash
cd server
npm start
```

Start the frontend in another terminal:

```bash
cd resume-analyser
npm start
```

## Future Enhancements

- Improve AI-based resume recommendations.
- Add more job-role and skill recommendations.
- Enhance resume editing and downloading features.
- Improve analysis speed and overall user experience.
- Add support for additional resume formats.

## Project Objective

The main objective of this project is to help job seekers evaluate and improve their resumes using AI-based analysis, making it easier to understand resume quality, identify skill gaps, and explore suitable career opportunities.

---

**Developed as a B.Tech Computer Science and Engineering project.**
