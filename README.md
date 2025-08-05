# 🎓 College Admission AI Agent (RAG-based)

This project is an AI-powered virtual assistant built using **IBM Watsonx Agent Lab**. It is designed to automate and simplify college admission queries using **Retrieval-Augmented Generation (RAG)** architecture.

Students can interact with the assistant to get real-time, accurate responses about:
- Eligibility criteria
- Course fees
- Admission deadlines
- Scholarship availability
- General FAQs

---

## 🧠 Problem Statement

Many colleges receive a high volume of repetitive inquiries regarding admission. Responding manually is time-consuming and inefficient.  
There is a need for an intelligent, autonomous agent to handle these queries 24x7 with consistency and accuracy.

---

## 💡 Proposed Solution

This project uses IBM Watsonx's Agent Lab to build a **custom AI agent** that retrieves data from a local `.txt` file uploaded as a **vector index**, enabling accurate, RAG-based responses.

The assistant does **not rely on web search** and only responds using institution-approved content.

---

## 🛠️ Tools & Technologies

| Tool / Tech               | Usage                                |
|--------------------------|--------------------------------------|
| IBM Watsonx Agent Lab    | Platform to build the AI agent       |
| IBM Cloud Lite Plan      | Free-tier deployment                 |
| LangGraph                | Framework for prompt orchestration   |
| ReAct Architecture       | Reasoning + Acting response flow     |
| RAG (Retrieval-Augmented Generation) | Document-based answers        |
| IBM Granite / Mistral    | Foundation Model used by the agent   |

---

## 🧾 Input Dataset

A structured plain text file named `admission_faq.txt` containing:
- Course eligibility details
- Fee structure
- Important dates
- FAQs and support contact

Example content:

Eligibility for Eligibility for B.Tech: Passed 10+2 with Physics, Chemistry, and Mathematics and a minimum of 60% marks.
Fee for BBA: ₹45,000 per year.
Application Deadline: August 20, 2025.B.Tech: Passed 10+2 with Physics, Chemistry, and Mathematics and a minimum of 60% marks.
Fee for BBA: ₹45,000 per year.
Application Deadline: August 20, 2025.

---

## 🚀 How It Works

1. User types a query (e.g., "What is the eligibility for B.Tech?")
2. Agent parses query using a foundation model
3. It searches the vector index for relevant answer fragments
4. Agent responds using RAG-based natural language output

---

## 📷 Sample Response

**Input:**  
`What is the eligibility for B.Tech?`

**Output:**  
`Students must have passed 10+2 with Physics, Chemistry, and Mathematics with minimum 60% marks.`

---

## 📈 Future Scope

- Support for regional languages
- Voice input and OCR support
- Live application tracking integration
- Admin dashboard for content updates

---

## 📚 References

- [IBM Watsonx Agent Lab Documentation](https://dataplatform.cloud.ibm.com/docs/content/wsj/agentic-ai/agent-lab-overview.html)
- Edunet SB4Academia 2025 Problem Statements
- [Retrieval-Augmented Generation (RAG) – Explained](https://huggingface.co/blog/rag)

---

## 🏅 Certifications

- [✔️] IBM Journey to Cloud – Credential Pending  
- [✔️] IBM RAG Lab Completion – Credential Pending

---

## 👤 Developed By

**Shibu Kumar G K**  
Panimalar Engineering College – CSE Department  
GitHub: [shibu-creator](https://github.com/shibu-creator)

---

## 📌 License

This project is for academic and educational purposes under the SB4Academia IBM Edunet Internship 2025.

