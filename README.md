# 🤖 AI Smart Chatbot

### An Intelligent AI-Powered Chat Application with Gemini Integration

AI Smart Chatbot is a full-stack conversational AI application designed to provide intelligent, interactive, and user-friendly conversations. It allows users to communicate with AI, manage multiple conversations, access previous chat history, and upload documents to interact with their content.

Built using React, Flask, FastAPI, PostgreSQL, and Google Gemini AI, the application combines a modern frontend with separate backend services for authentication, chat management, and AI-powered responses.

🌐 **Live Application:** https://ai-smart-chatbot-frontend.onrender.com/

---

## ✨ Key Features

- 🔐 **User Authentication** – Secure user registration and login using JWT authentication.
- 💬 **AI-Powered Conversations** – Generate intelligent responses using Google Gemini AI.
- 🗂️ **Chat Management** – Create, view, update, and manage multiple conversations.
- 🕘 **Chat History** – Access previously saved conversations.
- 📄 **Document Upload** – Upload PDF, DOCX, and TXT documents.
- 🧠 **Document-Based Interaction** – Ask questions and interact with uploaded document content.
- ⚡ **Real-Time API Communication** – Connect frontend and backend services through REST APIs.
- 📱 **Responsive Interface** – User-friendly interface for a smooth chat experience.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite, JavaScript, CSS |
| Backend – Authentication & Chat | Python, Flask |
| Backend – AI Services | Python, FastAPI |
| AI Integration | Google Gemini API |
| Database | PostgreSQL |
| Authentication | JWT |
| API Communication | REST APIs, Axios |
| Document Processing | PyPDF, python-docx |
| Deployment | Render |
| Version Control | Git, GitHub |

---

## 🏗️ Project Architecture

The application follows a separate frontend and backend services architecture.

**Frontend – React + Vite**
- Provides the user interface.
- Handles user interactions and chat display.
- Communicates with Flask and FastAPI through Axios.

**Flask Backend**
- Manages user registration and login.
- Handles JWT-based authentication.
- Manages chat creation, retrieval, updates, and deletion.

**FastAPI Backend**
- Handles AI-powered conversations.
- Integrates Google Gemini AI.
- Processes uploaded documents.
- Manages AI message storage and chat history.

**PostgreSQL Database**
- Stores user information.
- Maintains chat records and conversation data.
- Supports persistent application data.

---

## 🔄 Application Workflow

1. Users register or log in to the application.
2. Flask validates authentication and generates a JWT token.
3. Users create and manage conversations.
4. Chat messages are sent to the FastAPI backend.
5. FastAPI processes the request and communicates with Google Gemini AI.
6. AI-generated responses are returned to the frontend.
7. Conversation messages and chat information are stored in PostgreSQL.
8. Users can revisit previous conversations and upload supported documents.

---

## 🧩 Challenges Faced & Solutions

During development and deployment, several technical challenges were encountered and resolved.

**1. Integrating Two Backend Services**

- Managed separate Flask and FastAPI services for authentication, chat management, and AI functionality.
- Configured frontend API communication with both backend services.

**2. Database Migration**

- Initially worked with MySQL and SQLite during development.
- Migrated database operations to PostgreSQL for cloud deployment.
- Updated SQL queries, database connections, and table creation logic to support PostgreSQL.

**3. Authentication Across Services**

- Implemented JWT authentication.
- Configured a shared JWT secret between Flask and FastAPI to validate authentication tokens consistently.

**4. Cross-Origin Resource Sharing (CORS)**

- Faced cross-origin request issues while connecting the deployed frontend with backend services.
- Updated CORS configuration to allow the required frontend API requests.

**5. Cloud Deployment and Environment Configuration**

- Deployed frontend, Flask, and FastAPI as separate services on Render.
- Configured environment variables and database connectivity.
- Resolved deployment-related API and database connection issues.

**6. Chat History and Document Processing**

- Integrated persistent chat storage and retrieval.
- Implemented document processing for PDF, DOCX, and TXT files to support document-based interactions.

---

## ☁️ Deployment

The application is deployed on **Render** using three independent services:

| Service | Deployment |
|---|---|
| React Frontend | Render Static Site |
| Flask Backend | Render Web Service |
| FastAPI Backend | Render Web Service |
| Database | Render PostgreSQL |

🌐 **Live Demo:** https://ai-smart-chatbot-frontend.onrender.com

---

## 🎯 Project Objectives

- Build a practical AI-powered conversational application.
- Understand integration between multiple backend services.
- Implement secure authentication and persistent chat management.
- Explore Generative AI integration using Google Gemini.
- Gain hands-on experience with database migration and cloud deployment.

---

## 🚀 Future Enhancements

- 🎙️ Voice-based conversations.
- 🌍 Multilingual AI interactions.
- 💡 Improved document understanding and summarization.
- 📚 Advanced conversation search.
- 🎨 Additional UI customization options.

---

## 👨‍💻 Developer

**Divvela Hemanth Kumar**

B.Tech – Information Technology | 2025

- GitHub: https://github.com/Heus143
- Project Repository: https://github.com/Heus143/AI-Smart-Chatbot

---

⭐ If you find this project interesting, feel free to explore the repository and share your feedback.

**Built with Python, React, and Generative AI.**
