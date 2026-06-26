🤖📄 AI-Powered Resume Screening and Candidate Ranking System Using NLP
📌 Project Overview
This project focuses on building an AI-powered Resume Screening and Candidate Ranking System using Natural Language Processing (NLP) and Machine Learning techniques.

Recruiters often receive hundreds of resumes for a single job opening, making manual screening time-consuming and inefficient. This system automates the process by analyzing resumes, extracting relevant skills, comparing them with a job description, and ranking candidates based on their suitability for the role.

The project demonstrates how NLP can be applied in recruitment and HR analytics to support data-driven hiring decisions.

🎯 Objective
The objective of this project is to develop an intelligent resume screening system that can:

Analyze unstructured resume text
Extract relevant skills and keywords
Compare resumes with job requirements
Calculate resume-job similarity scores
Rank candidates based on role fit
Identify candidate strengths and skill gaps
Support efficient recruitment decision-making
📂 Dataset Information
Dataset Used: Resume Dataset

The dataset contains resumes from multiple professional domains including:

Information Technology
Engineering
Finance
Human Resources
Sales
Healthcare
Business Development
Public Relations
Banking
Consulting
And more
Dataset Columns
Column Name	Description
ID	Unique Resume Identifier
Resume_str	Resume Text Content
Resume_html	Resume in HTML Format
Category	Resume Job Category
🛠️ Technologies Used
Technology	Purpose
Python	Programming Language
Jupyter Notebook	Development Environment
Pandas	Data Manipulation
Scikit-learn	Machine Learning & NLP
TF-IDF Vectorizer	Text Feature Extraction
Cosine Similarity	Resume Matching
Matplotlib	Data Visualization
Regular Expressions (Regex)	Text Cleaning
⚙️ Project Workflow
1️⃣ Data Loading
Load resume dataset
Explore dataset structure
Check for missing values
2️⃣ Text Preprocessing
Convert text to lowercase
Remove special characters
Remove numbers
Remove unnecessary words
Create cleaned resume text
3️⃣ Job Description Creation
A sample Information Technology job description was created containing:

Required skills
Responsibilities
Technical keywords
4️⃣ Feature Extraction
TF-IDF Vectorization was applied to:

Job description
Resume texts
This converts textual information into numerical vectors.

5️⃣ Resume Matching
Cosine Similarity was used to calculate:

Resume-job similarity score
Candidate relevance percentage
6️⃣ Skill Extraction
Important technical and professional skills were extracted from resumes.

Examples:

Python
SQL
Java
Networking
Technical Support
Project Management
Customer Service
Leadership
7️⃣ Candidate Ranking
Candidates were ranked according to:

Similarity Score
Skill Relevance
Higher scores indicate better alignment with job requirements.

8️⃣ Skill Gap Analysis
The system identifies:

Present skills
Missing skills
Candidate strengths
9️⃣ Visualization
Candidate rankings were visualized using:

Horizontal Bar Charts
Match Score Comparisons
📊 Machine Learning Techniques Used
TF-IDF (Term Frequency–Inverse Document Frequency)
Used to convert text into meaningful numerical representations while emphasizing important words.

Cosine Similarity
Measures the similarity between:

Job Description
Candidate Resume
A higher similarity score indicates a stronger match.

📈 Results
The system successfully:

✅ Cleaned and processed resume text

✅ Extracted important skills

✅ Compared resumes with job requirements

✅ Calculated similarity scores

✅ Ranked candidates automatically

✅ Identified missing skills

✅ Generated recruiter-friendly outputs

✅ Visualized candidate rankings

🚀 Future Improvements
Resume PDF Parsing
Advanced Skill Extraction using spaCy
Named Entity Recognition (NER)
Job Recommendation System
Deep Learning-based Resume Matching
Interactive Web Application Deployment
🎓 Learning Outcomes
Through this project, I learned:

Natural Language Processing (NLP)
Text Preprocessing Techniques
TF-IDF Vectorization
Cosine Similarity
Skill Extraction
Resume Ranking Systems
Recruitment Analytics
Data Visualization
🏆 Conclusion
An AI-powered Resume Screening and Candidate Ranking System was successfully developed using NLP and Machine Learning techniques.

The system automates resume evaluation, identifies relevant skills, ranks candidates according to job requirements, and supports recruiters in making faster and more informed hiring decisions.

This project demonstrates the practical application of AI in recruitment and HR technology.
