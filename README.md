[readme.md](https://github.com/user-attachments/files/36595144/readme.md)
# 🎫 AI-Powered Ticket Automation System

An intelligent, full-stack support ticket management platform built with **Java 17**, **Spring Boot**, **Spring AI (Groq)**, and **PostgreSQL (Neon)**. It automates ticket categorization, priority prediction, and conversation summarization using LLMs, while providing role-based dashboards for **Users**, **Support Agents**, and **Admins**.

## 🌐 Live Demo

* **Application URL:** <https://ai-powered-ticket-automation-system.onrender.com/dashboard/user.html>

## ✨ Features

* **Role-Based Access Control (JWT & Spring Security):**

  * **User Dashboard:** Create tickets, search by Ticket ID, filter by status/category/priority, view AI analysis, and chat with support agents.

  * **Support Agent Dashboard:** View assigned tickets, inspect AI-generated summaries, predicted category/priority, and respond to customer conversations.

  * **Admin Dashboard:** Manage system users and assign open, unassigned tickets to support agents.

* **Automated AI Ticket Analysis (Spring AI + Groq):**

  * Powered by **Groq** (`openai/gpt-oss-20b`) using Spring AI's OpenAI-compatible starter.

  * Automatically analyzes new tickets (`@Async`) to generate a **Category** (`BILLING`, `TECHNICAL`, `ACCOUNT`, `SECURITY`, `OTHER`), **Priority** (`LOW`, `MEDIUM`, `HIGH`, `CRITICAL`), and an **80–130 word summary**.

  * **Deep Conversation Analysis:** Dynamically re-analyzes tickets and updates the summary as meaningful conversation messages are exchanged between users and agents (filtering out small talk).

* **Email Notifications:** Asynchronous email alerts via Spring Mail (`smtp.gmail.com` with App Passwords).

* **Same-Origin Static Frontend:** HTML/CSS/JS frontend served directly from Spring Boot's `src/main/resources/static/` folder—eliminating CORS complexity.

* **Containerized Deployment:** Multi-stage Docker build deployed on **Render** with **Neon PostgreSQL**.

## 🛠️ Tech Stack

* **Backend:** Java 21, Spring Boot, Spring Security (JWT), Spring Data JPA / Hibernate, Spring Mail

* **AI Integration:** Spring AI (`spring-ai-starter-model-openai`) connected to **Groq** (`openai/gpt-oss-20b`)

* **Database:** PostgreSQL (hosted on **Neon**)

* **Frontend:** HTML5, CSS3, Vanilla JavaScript, Bootstrap 5

* **DevOps & Deployment:** Docker (multi-stage build), Render, Git/GitHub

## 📁 Project Structure

```
TicketAutomation-backend/
├── Dockerfile
├── .dockerignore
├── pom.xml
└── src/
    └── main/
        ├── java/com/example/TicketAutomation/
        │   ├── config/          # Security & async configurations
        │   ├── controller/      # REST API controllers (Auth, Ticket, Message, Ai, Admin)
        │   ├── dto/             # Request/Response DTOs
        │   ├── exception/       # Custom exceptions
        │   ├── model/           # JPA entities (User, Ticket, TicketMessage, AiMetaData)
        │   ├── prompt/          # AI prompt templates
        │   ├── Repository/      # Spring Data JPA repositories
        │   ├── service/         # Business logic (AiServices, MessageService, EmailService, etc.)
        │   └── specification/   # JPA Specifications for dynamic filtering
        └── resources/
            ├── application.properties
            └── static/
                ├── index.html
                ├── register.html
                ├── dashboard/
                │   ├── admin.html
                │   ├── agent.html
                │   └── user.html
                └── js/
                    ├── admin.js
                    ├── agent.js
                    ├── auth.js
                    ├── dashboard.js
                    ├── login.js
                    ├── message.js
                    ├── register.js
                    └── ticket.js

```

## ⚙️ Environment Variables

Before running locally or deploying to Render, configure the following environment variables:

| Variable | Description | Example / Default | 
| ----- | ----- | ----- | 
| `PORT` | Server port | `8080` | 
| `DB_URL` | Neon PostgreSQL JDBC URL | `jdbc:postgresql://<host>:5432/<db>?sslmode=require` | 
| `DB_USER` | Database username | `neondb_owner` | 
| `DB_PWD` | Database password | `your_neon_password` | 
| `JWT_SEC` | Secret key for signing JWTs | `your_secure_jwt_secret` | 
| `GROQ_API_KEY` | Groq API key | `gsk_...` | 
| `GROQ_MODEL` | Groq model identifier | `openai/gpt-oss-20b` | 
| `GROQ_MAX_TOKENS` | Max tokens for AI reasoning & JSON | `1000` | 
| `MAIL_USER` | Gmail address for SMTP | `your_email@gmail.com` | 
| `MAIL_PWD` | 16-character Gmail **App Password** | `abcdefghijklmnop` | 

## 🚀 Running Locally

### Option 1: Using Maven / IntelliJ

1. Clone the repository:

   ```
   git clone https://github.com/Shashank-Chamol-i/AI-Powered-Ticket-Automation-System.git
   cd AI-Powered-Ticket-Automation-System
   
   ```

2. Set the required environment variables in your IDE's Run Configuration (or export them in your terminal).

3. Run the application:

   ```
   mvn spring-boot:run
   
   ```

4. Open `http://localhost:8080` in your browser.

### Option 2: Using Docker

1. Build the Docker image:

   ```
   docker build -t ticket-automation:latest .
   
   ```

2. Run the container (with a `.env` file containing the variables above):

   ```
   docker run -p 8080:8080 --env-file .env --name ticket-app ticket-automation:latest
   
   ```

3. Visit `http://localhost:8080`.

## 🔗 Key API Endpoints

* **Auth:** `/api/auth/**` *(Public — login & registration)*

* **AI Analysis:** `GET /api/analysis/summary?TID={ticketId}` *(Roles: `USER`, `SUPPORT_AGENT`)*

* **Messages:**

  * `POST /api/message/agent/send?TID={ticketId}` *(Role: `SUPPORT_AGENT`)*

  * `POST /api/message/user/send` *(Header: `TID`, Role: `USER`)*

  * `GET /api/message/conversation?TID={ticketId}` *(Roles: `USER`, `SUPPORT_AGENT`)*

## 👤 Author

**Shashank Chamoli**

GitHub: [@Shashank-Chamol-i](https://github.com/Shashank-Chamol-i)
