# 💪 AI-Powered Fitness Assistant

A conversational web application built with **Python**, **Streamlit**, and the **Groq API** that provides general fitness guidance, customized workout routines, and exercise form tips.

## ✨ Features
- **Personalized Workout Routines:** Generates beginner-to-advanced plans based on available equipment and goals.
- **Exercise Form & Safety Tips:** Provides clear technique cues and safe workout recommendations.
- **Focused Role Enforcement:** Uses a dedicated system prompt to stay strictly on fitness and wellness topics.
- **Interactive Chat UI:** Built with Streamlit featuring chat history, quick sidebar prompts, and a one-click reset button.

## 🛠️ Tech Stack
- **Frontend:** Streamlit
- **LLM Integration:** Groq API (`openai/gpt-oss-120b`)
- **Environment Management:** `python-dotenv`

## 🚀 Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone <your-gitlab-repo-url>
   cd problem-4
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up your API key:**
   Create a `.env` file in the root directory and add your Groq API key:
   ```env
   GROQ_API_KEY=your_groq_api_key_here
   ```

5. **Run the application:**
   ```bash
   python -m streamlit run fitness.py
   ```

## ⚠️ Disclaimer
This chatbot provides general fitness information only and is not a substitute for professional medical advice, diagnosis, or treatment. Always consult a healthcare professional before starting a new exercise program.
