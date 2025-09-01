# 🤖 Gemini Pro - Streamlit Chatbot

This project is a **chatbot application** built using [Google's Gemini API](https://ai.google.dev/) and [Streamlit](https://streamlit.io/).  
It allows users to interact with Google's **Gemini 1.5 Pro / Flash** models in a simple and friendly web interface.

---

## 🚀 Features
- 💬 Interactive chatbot interface using **Streamlit**
- 🔑 API key management via `.env` file
- ⚡ Auto-fallback to `gemini-1.5-flash` if `gemini-1.5-pro` quota is exceeded
- 📜 Persistent chat history in the session
- 🛠️ Easy to deploy and customize

---

## 📂 Project Structure
```
gemini-pro-streamlit-chatbot/
│── main.py             # Main Streamlit chatbot app
│── requirements.txt    # Python dependencies
│── .env                # API key (DO NOT SHARE / COMMIT)
│── README.md           # Project documentation
```

---

## 🔑 Setup Instructions

### 1️⃣ Clone the repository
```bash
git clone https://github.com/Sach-in2024/Gemini-Chatbot.git
cd Gemini-Chatbot
```

### 2️⃣ Create and activate virtual environment (recommended)
```bash
python -m venv venv
venv\Scripts\activate      # On Windows
source venv/bin/activate   # On Mac/Linux
```

### 3️⃣ Install dependencies
```bash
pip install -r requirements.txt
```

### 4️⃣ Add your API key
Create a `.env` file in the project root:
```
GOOGLE_API_KEY=your_api_key_here
```

*(Get your API key from [Google AI Studio](https://makersuite.google.com/))*  

### 5️⃣ Run the app
```bash
streamlit run main.py
```

Now open your browser at `http://localhost:8501/`

---

## ⚠️ Important
- **Never share or upload your `.env` file** to GitHub.  
- Add `.env` to your `.gitignore` to keep your API key safe.

---

## 🛡️ License
This project is licensed under the **MIT License** – feel free to use and modify.

---

## 👨‍💻 Author
Developed by **Sachin Kumar** ✨  
