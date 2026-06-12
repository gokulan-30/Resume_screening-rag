**Project Description**
This project is an AI-based Resume Screening System. It helps to match resumes with job descriptions automatically.
It uses:
Vector search (FAISS),
Embeddings,
Large Language Model (LLM),
The system finds the best matching resumes and gives ranking with explanation.

**Features**
Upload and read resumes.
Match resumes with job description.
Find similar resumes using AI.
Show best matching candidates.
Give simple explanation for results.

**How It Works**
Job Description → Convert to Embedding → Search Similar Resumes → Get Top Results → LLM gives ranking and explanation.

**Technologies Used**
Python,
Streamlit,
FAISS,
LangChain,
OpenAI / HuggingFace Embeddings,
LLM (GPT or similar).

**Project Structure**
Resume_screening-rag/
│
├── app.py
├── data/
├── embeddings/
├── utils/
├── requirements.txt
└── README.md

**How to Run**
**Step 1: Clone the project**
git clone https://github.com/gokulan-30/Resume_screening-rag
cd Resume_screening-rag

**Step 2: Install packages**
pip install -r requirements.txt

**Step 3: Run the app**
streamlit run app.py

**Future Improvements**
Add resume score system,
Improve accuracy of matching,
Add resume upload feature,
Deploy online.

**Author**
Gokulan Saravanan
B.E Electronics and Communication Engineering.
