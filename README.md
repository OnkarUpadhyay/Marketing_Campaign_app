# 📢 AI Marketing Content Generator (Streamlit + Groq LLM)

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-App-red.svg)
![LangChain](https://img.shields.io/badge/LangChain-Few--Shot-green)
![Groq](https://img.shields.io/badge/Groq-LLaMA--3.3--70B-purple)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

An interactive **Streamlit web application** that generates **age‑specific marketing content**—such as sales copies, tweets, and product descriptions—using **Groq-hosted LLaMA 3.3 (70B)** with **LangChain Few‑Shot prompting**.

---

## 🧾 Project Description

**AI-powered Streamlit app that generates age-specific marketing content using Groq’s LLaMA 70B model and LangChain Few‑Shot prompting. Supports sales copy, tweets, and product descriptions with controlled tone and word count.**

---

## 🚀 Features

- ✅ **Multiple Content Types**
  - Sales Copy
  - Tweets
  - Product Descriptions

- ✅ **Age-Adaptive Responses**
  - 👶 Kid – playful, imaginative, fun
  - 👨 Adult – professional, clear, informative
  - 👴 Senior Citizen – wise, emotional, reflective

- ✅ **Few‑Shot Prompting with LangChain**
  - Uses curated example-based learning
  - Length-based example selection for relevance

- ✅ **Word Control**
  - Adjustable response length (1–200 words)

- ✅ **High-Performance LLM**
  - Powered by **Groq’s ultra-fast LLaMA-3.3-70B**

---

## 🧠 How It Works

1. User enters a prompt (product idea or topic)
2. Selects:
   - Content type
   - Target age group
   - Desired word count
3. The app:
   - Selects age-specific few-shot examples
   - Builds a structured prompt
   - Sends it to Groq’s LLM
4. AI returns a response matching:
   - Tone
   - Audience age
   - Task type
   - Word limit

---

## 🛠️ Tech Stack

- **Frontend:** Streamlit  
- **LLM:** Groq (LLaMA 3.3 – 70B)  
- **Prompt Engineering:** LangChain  
- **Few‑Shot Selector:** LengthBasedExampleSelector  
- **Secrets Management:** python-dotenv  

---

## 📦 Installation

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/yourusername/ai-marketing-tool.git
cd ai-marketing-tool

### 2️⃣ Create Virtual Environment
```bash
python -m venv .venv
source .venv/bin/activate  # macOS/Linux
.venv\Scripts\activate  # Windows

### 3️⃣ Install Dependencies
```bash
pip install -r requirements.txt

### 4️⃣ Set Up Environment Variables
Create a `.env` file in the project root with:
```env
GROQ_API_KEY=your_groq_api_key_here

### 5️⃣ Run the App
```bash
streamlit run app.py
```
---

## 🧪 Example Use Cases

- 📣 Write playful ads for children’s products
- 🧾 Generate professional product descriptions
- 🐦 Create engaging social media tweets
- 🎯 Personalize marketing content across age groups
---

## ⚙️ Model Configuration

- Model: llama-3.3-70b-versatile
- Temperature: 1 (creative output)
- Max Tokens: 1000
- Prompt Strategy: Few‑Shot + System Instructions
---

## 📌 Notes

- Includes basic input validation (no empty prompts)
- Uses structured LangChain prompt templates
- Easily extensible:
  - Add more age groups
  - Add more content types
  - Swap LLM providers


## 🤝 Contributing

Contributions are welcome! Please fork the repository and submit a pull request with your improvements.