
# -AI-Debugging-Assistant

An AI-powered developer tool that helps you understand and fix errors instantly by analyzing error messages, stack traces, and code snippets.

🚀 Featurer
🔍 Paste error messages, stack traces, or code
🧠 AI-generated explanation in simple terms
🛠️ Suggested fixes and solutions
📜 History of past debugging sessions
📊 Dashboard showing common errors
📋 Copy-to-clipboard for solutions
🌙 Modern UI (dark mode)

🏗️ Tech Stack
Backend
•	Java
•	Spring Boot
•	REST APIs
•	MySQL
•	Maven
Frontend
•	React JS
•	Axios
•	Tailwind CSS
•	AI Integration
OpenAI API (via API key)


⚙️ How It Works
1.	User inputs error / code
2.	Frontend sends request to backend
3.	Backend calls AI API
4.	AI returns:
•	Explanation
•	Suggested fix
5.	Data is stored and displayed in UI

📂 Project Structure
ai-debug-assistant/
├── backend/   (Spring Boot)
└── frontend/  (React)

▶️ Run Locally
1. Clone Repo
git clone <your-repo-link>
2. Backend Setup
cd backend
./mvnw spring-boot:run
3. Frontend Setup
cd frontend
npm install
npm start


🔑 Environment Variables
Create environment variable:
OPENAI_API_KEY=your_api_key

📸 Screenshots (Add later)
Home Page
Result Display
Dashboard

💡 Future Enhancements
•	🔐 User authentication (JWT)
•	🏷️ Error classification (AI-based)
•	📈 Advanced analytics
•	🧩 Browser extension

💼 Use Case
This tool helps developers:
•	Debug faster
•	Understand errors clearly
•	Improve productivity
⭐ Contribute
Feel free to fork and improve!
👨‍💻 Author
Built with ❤️ using Java, Spring Boot, and React
