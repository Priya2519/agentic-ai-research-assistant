# 🤖 Agentic AI Research Assistant

A Multi-Agent RAG System that automatically searches, filters, and summarizes research papers using **NVIDIA NIM, LangChain and Large Language Models**.

Built as part of the NVIDIA Course: **Building Agentic AI Applications with Large Language Models**

---

## 📌 Problem Statement

Researchers spend hours searching through hundreds of papers, filtering irrelevant results, and writing summaries manually.

This project automates the entire research workflow using multiple AI agents working together.

---

## ⚙️ How It Works

This system uses 3 specialized AI agents:

### 1. 🔍 Searcher Agent
- Takes user query / research topic as input
- Searches for relevant research papers and articles
- Retrieves top results using retrieval (RAG) logic

### 2. 🧹 Filter Agent
- Removes duplicate papers
- Removes irrelevant / low-quality results
- Keeps only the most relevant papers for the topic

### 3. ✍️ Final Answer Agent
- Reads the filtered papers
- Understands key findings, methods and conclusions
- Generates a clean, structured final research report

**Workflow:**
User Query → Searcher Agent → Filter Agent → Final Answer Agent → Final Report

---

## 🛠️ Tech Stack

- **Language:** Python
- **Framework:** LangChain
- **LLM:** NVIDIA NIM (Large Language Models)
- **Concept:** Multi-Agent System, RAG (Retrieval-Augmented Generation)
- **Tools:** Jupyter Notebook / Google Colab

---

## ✨ Key Features

- Multi-agent orchestration with LangChain
- RAG-based retrieval for accurate answers
- Automatic duplicate removal and filtering
- Generates structured research summaries
- Reduces research time from hours to minutes
- Modular agents - easy to add new agents

---

## 📂 Project Structure

agentic-ai-research-assistant/
│
├── main.py / notebook.ipynb   # Main code
├── requirements.txt           # Dependencies
├── README.md                  # Project documentation
└── .env.example               # Example env file

---

## 🚀 How To Run

### 1. Clone the repo
git clone https://github.com/Priya2519/agentic-ai-research-assistant.git

### 2. Install dependencies
pip install -r requirements.txt

### 3. Add your NVIDIA API Key
Create a `.env` file:
NVIDIA_API_KEY=your_api_key_here

### 4. Run the project
python main.py

Then enter your research topic, for example:
"Recent advancements in Generative AI"

---

## 📊 Example Output

**Input:** Recent advancements in Generative AI

**Output:**
- Summary of top 5 relevant papers
- Key findings and methods
- Conclusion and future scope

---

## 🎯 What I Learned

- How to build Multi-Agent AI systems
- How RAG works in real applications
- How to use LangChain for agent orchestration
- How to integrate NVIDIA NIM LLMs
- Prompt engineering for different agents

---

## 🔮 Future Improvements

- Add PDF upload and summarization
- Add memory to remember past research
- Add Streamlit UI for better user experience
- Add citation / source links in final report

---

## 👩‍💻 Author

Priya Dharshini V G
- LinkedIn: https://www.linkedin.com/in/priya-dharshini-v-g/
- GitHub: https://github.com/Priya2519

---

## 📜 Certificate

This project was built as part of NVIDIA Certified Course:
Building Agentic AI Applications with Large Language Models
