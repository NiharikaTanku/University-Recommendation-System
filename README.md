
AI-Powered University Recommendation & Admission Planning System
📌 Project Overview
The AI-Powered University Recommendation and Admission Planning System is an AI-based study-abroad recommendation platform designed to help students discover universities that match their academic profile and career preferences.

The system analyzes information provided by the student and recommends universities using TF-IDF and cosine similarity.

It also uses the Groq API to provide AI-powered guidance and information extraction.

The application was developed using Python and Streamlit. 


🎯 Problem Statement
Students planning to study abroad often have to manually research:

Universities

Courses

Eligibility requirements

Academic requirements

Career preferences

University suitability

With hundreds of universities available, finding institutions that match a student's profile can be difficult.

💡 Proposed Solution
The system creates personalized university recommendations based on information such as:

Academic background

Preferred field of study

Career interests

University preferences

Other user-provided requirements

Instead of simply displaying a list of universities, the system calculates similarity between the student's requirements and university information.

🔄 System Workflow
Student Input
     ↓
Input Preprocessing
     ↓
Feature Extraction
     ↓
TF-IDF Vectorization
     ↓
Cosine Similarity
     ↓
University Ranking
     ↓
Personalized Recommendations
     ↓
AI Guidance using Groq API
🧠 Recommendation Engine
Step 1 — User Input
The student provides relevant information such as:

Academic Profile
      +
Preferred Course
      +
Career Interest
      +
University Preferences
Step 2 — Text Processing
The system processes the user's input and university information using NLP techniques.

For example:

User:
"Computer Science, Artificial Intelligence,
Data Science, strong research universities"
This information is converted into a form that can be compared against university descriptions.

Step 3 — TF-IDF
TF-IDF converts university descriptions and user requirements into numerical vectors.

For example:

User Profile → [0.2, 0.8, 0.4, ...]
University A → [0.3, 0.7, 0.5, ...]
University B → [0.8, 0.1, 0.2, ...]
Step 4 — Cosine Similarity
Cosine similarity measures how similar the student's profile is to each university profile.

Conceptually:

Student Profile
       ↓
Compare with University A → Similarity Score
Compare with University B → Similarity Score
Compare with University C → Similarity Score
       ↓
Rank Universities
Universities with higher similarity scores are recommended first.

🤖 Groq API Integration
The project integrates the Groq API to provide AI-powered assistance.

The AI component can be used for:

Answering student queries

Extracting information

Providing guidance

Explaining recommendations

Improving interaction with the application

This makes the system more conversational than a traditional recommendation engine.

🖥️ Streamlit Interface
Streamlit provides the frontend interface.

The student can interact with the system through forms and receive recommendations without needing technical knowledge.

A typical interaction looks like:

Enter Academic Profile
        ↓
Select Desired Course
        ↓
Enter Career Preference
        ↓
Generate Recommendations
        ↓
View Recommended Universities
        ↓
Ask AI for Guidance
📊 Why TF-IDF + Cosine Similarity?
This combination works well for a text-based recommendation system because university descriptions and student preferences are largely textual.

TF-IDF determines important terms.

Cosine similarity determines how closely two text representations match.

Together:

Text
 ↓
TF-IDF
 ↓
Numerical vectors
 ↓
Cosine Similarity
 ↓
Similarity Score
 ↓
University Ranking
🛠️ Technologies Used
Python

Pandas

NumPy

Scikit-learn

NLP

TF-IDF

Cosine Similarity

Streamlit

Groq API

🚀 Future Improvements
The system could be extended with:

University fee comparison

Scholarship recommendations

Visa information

Admission deadline tracking

IELTS/GRE requirement matching

Cost-of-living comparison

University ranking integration

Application timeline generation

Profile gap analysis

Real-time university data

Personalized admission probability
