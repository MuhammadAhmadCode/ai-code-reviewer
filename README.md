# 🤖 Code Reviewer Backend

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![Node.js](https://img.shields.io/badge/Node.js-18.0-green?logo=node.js&logoColor=white)](https://nodejs.org/) [![Express](https://img.shields.io/badge/Express-4.18-lightgrey?logo=express&logoColor=black)](https://expressjs.com/) [![Axios](https://img.shields.io/badge/Axios-0.27.2-orange?logo=axios&logoColor=white)](https://axios-http.com/)

The **backend server** for the Code Reviewer app. It receives code from the frontend, sends it to an AI code review engine (like Gemini), and returns **Markdown-formatted reviews** ready to render with syntax highlighting.

---

## ⚙️ Tech Stack

- **Node.js** – Server runtime environment  
- **Express.js** – REST API for code review requests  
- **Axios** – Communicates with AI backend (Gemini or similar)  
- **CORS** – Enable frontend requests from React app  
- **Cookie-parser** *(optional)* – Handle sessions or tokens  
- **JWT**  – Authentication for secure access  
- **Body-parser / Express JSON** – Parse incoming JSON requests  

---

## 🚀 Features

- 📝 Receive user code via POST requests  
- 🤖 Send code to AI review engine for analysis  
- 📄 Return fully formatted **Markdown reviews**  
- 🌐 Support multiple programming languages (JavaScript, Python, HTML, CSS, etc.)  
- 🔒 Optional authentication for secure usage  

---

## 🔗 API Endpoints

### `POST /api/review`

Submit code for AI review.

- **Request Body:**

```json id="api-request"
{
  "code": "console.log('HELLO');",
  "language": "javascript"
}
```