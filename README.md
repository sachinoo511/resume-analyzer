# Smart Resume Analyzer
A Resume Analysis Tool built with Streamlit and NLP to extract and analyze candidate information from resumes.  
It helps job seekers and recruiters by extracting essential details, predicting candidate levels, and recommending relevant skills and courses.

---

## Features
- Upload resumes in `.docx` format
- Extracts:
  - Name
  - Email
  - Mobile Number
  - LinkedIn Profile
  - Skills
  - Projects
- Analyzes number of pages to categorize candidate level (Fresher/Experienced)
- Skills recommendation using a predefined skill mapping
- Courses and certifications recommendations
- YouTube video integration for learning resources
- Admin mode for managing data
- Stores candidate information in a MySQL database
- Interactive, user-friendly Streamlit UI

---

## Tech Stack
- Python 3
- Streamlit for web UI
- NLTK and SpaCy for NLP
- pymysql for database
- docx2txt for resume text extraction
- Pandas for data manipulation
- PIL (Pillow) for image handling
- pytube for YouTube integration

---

## Project Structure

Smart-Resume-Analyzer
│
├── App.py # Main skill mapping file
├── Courses.py # Course and video data
├── main.py # Entry point to run the app
├── requirements.txt # Python dependencies
├── Logo/ # Project logo
├── Uploaded_resume/ # Uploaded resumes storage
└── README.md # Project documentation


