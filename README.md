# 🎓 EduMind AI

### Learn Smarter. Understand Deeper.

EduMind AI is a domain-specific educational chatbot powered by a locally running Large Language Model (LLM). It is designed to enhance students' learning experiences through personalized explanations, interactive conversations, and intelligent educational tools.

## ✨ Features

- Intelligent Educational Assistant
- Real-Time Streaming Responses
- Conversation Memory
- Personalized Learning Levels
- Smart Quiz Generation
- Automatic Quiz Grading
- Student Performance Analysis
- Smart Text Summarization
- Personalized Study Plans
- Arabic and English Support
- Custom Gradio User Interface
- Local AI Processing
- No API Key Required

## 🛠️ Technologies

| Technology | Purpose |
|---|---|
| Python 3.11 | Core Programming Language |
| Ollama | Local LLM Engine |
| Qwen 3.5 2B | Language Model |
| Gradio | Interactive User Interface |
| Jupyter Notebook | Development Environment |
| Anaconda | Environment Management |
| JSON | Structured Quiz Generation |
| CSS | Interface Customization |

## 🧠 Architecture

```mermaid
graph TD
    A[Student] --> B[Gradio Interface]
    B --> C[Chatbot Engine]
    C --> D[System Prompt]
    C --> E[Conversation Memory]
    C --> F[Learning Mode]
    D --> G[Ollama]
    E --> G
    F --> G
    G --> H[Qwen Language Model]
    H --> I[Educational Response]
    I --> B
```

## 🚀 Installation

### 1. Create the Python Environment

```bash
conda create -n chatbot python=3.11
conda activate chatbot
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Install Ollama

Download Ollama from:

https://ollama.com/download

### 4. Download the AI Model

```bash
ollama pull qwen3.5:2b-q4_K_M
```

### 5. Register the Jupyter Kernel

```bash
python -m ipykernel install --user --name chatbot --display-name "Python (Chatbot)"
```

### 6. Launch the Project

```bash
jupyter notebook
```

Open `Education_Chatbot.ipynb`, select the Python (Chatbot) kernel, and execute the required cells.

Ensure Ollama is running before launching the chatbot interface.

## 🎯 Learning Modes

| Mode | Description |
|---|---|
| AI Tutor | Interactive educational explanations |
| Quiz Generator | Customized multiple-choice questions |
| Smart Summarization | Structured educational summaries |
| Study Planner | Personalized study schedules |

## 📚 Learning Levels

- Beginner
- Intermediate
- Advanced

## 🔒 Privacy

EduMind AI runs locally through Ollama without requiring external AI APIs or API keys.

## ⚠️ Limitations

- AI-generated responses may contain factual inaccuracies.
- Performance depends on the available hardware.
- Automatic quiz grading and performance analysis are implemented within the notebook.
- The chatbot does not use Retrieval-Augmented Generation (RAG).
- Google Colab compatibility has not yet been verified.

## 🔮 Future Improvements

- Enhanced model accuracy
- Interactive assessment interface
- Persistent conversation history
- Additional educational tools
- Google Colab deployment

## 🎓 Project Purpose

This project demonstrates the practical application of Large Language Models, prompt engineering, conversational AI, and interactive Python-based user interfaces in the education domain.

---

**EduMind AI — Learn Smarter. Understand Deeper.**

## 📸 Application Screenshots

### Main Dashboard
![Dashboard](screenshots/dashboard.png)

### Interactive Chatbot
![Chatbot](screenshots/chatbot.png)

### Personalized Learning Settings
![Settings](screenshots/settings.png)

### Suggested Questions
![Examples](screenshots/examples.png)
