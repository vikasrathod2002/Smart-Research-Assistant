# 📚 Smart Research Assistant






<img width="1910" height="860" alt="Screenshot 2025-08-17 132847" src="https://github.com/user-attachments/assets/543fb219-b9af-4a33-82f3-3c4a653fa3f6" />




Research Assistant is a **full-stack web application** that helps users analyze text using **Google Gemini API**.  
It provides two key features:
1. **Summarization** – Get a concise summary of any long text.
2. **Suggestions** – Get related topics and further reading ideas.

This project is divided into two parts:
- **Backend** (Spring Boot + Java) – Handles API requests and integrates with Gemini.
- **Frontend** (React + JavaScript) – User interface to send input text and display results.

---

## 📂 Project Structure

research-assistant-ext/
│── backend/ # Spring Boot (Java) backend
│ ├── src/ # Source code (controllers, services, models)
│ ├── pom.xml # Maven dependencies
│ └── ...
│
│── frontend/ # React frontend
│ ├── src/ # React components, pages, services
│ ├── package.json
│ └── ...
│
└── README.md



---

## ⚙️ Tech Stack

### 🔹 Backend (Spring Boot)
- **Java 17+** – Programming language  
- **Spring Boot** – REST API framework  
- **Spring WebFlux (WebClient)** – To call Gemini API  
- **Jackson** – JSON parsing  
- **Lombok** – Reduce boilerplate code  

### 🔹 Frontend (React)
- **React 18+** – UI library  
- **Axios** – API communication  
- **TailwindCSS / CSS** – Styling  

---

## 🚀 Features & Explanation
- ✅ **Summarization**  
  Input: Long text → Output: Short summary in a few sentences.  

- ✅ **Suggestions**  
  Input: Any topic/content → Output: Related research areas, articles, or keywords.  

- ✅ **Gemini API Integration**  
  The backend formats the request into the format required by Google Gemini (`role: user, parts: [ { text: ... } ]`).  

- ✅ **REST API Design**  
  - `POST /api/research/process` → Handles both summarization and suggestion operations.  

- ✅ **Full-Stack Ready**  
  Backend runs on **port 8080** and frontend runs on **port 3000**.  

---






