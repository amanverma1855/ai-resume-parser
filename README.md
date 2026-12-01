\# AI-Powered Resume Parser \& Job Matching System



\## Project Overview

An AI-powered application that extracts structured information from resumes, analyzes job descriptions, identifies skill gaps, and generates resume-to-job compatibility scores using Large Language Models (LLMs).



\## Features

\- Automated PDF and DOCX resume parsing.

\- AI-powered job description analysis.

\- Extraction of skills, education, experience, and projects.

\- Structured JSON output using Pydantic.

\- Identification of matching and missing skills.

\- Resume-to-job compatibility scoring.

\- Candidate ranking for demonstration purposes.

\- Prompt engineering for improved requirement interpretation.



\## Tech Stack

\- Python

\- Groq API

\- GPT-OSS 120B

\- Pydantic

\- PyPDF

\- Python-docx

\- Python-dotenv

\- UV Package Manager



\## Project Workflow



Job Description + Resumes → Text Extraction → LLM Analysis → Pydantic Validation → Skill Matching → Compatibility Score → Candidate Ranking



\## Installation



Install project dependencies:



```

uv sync

```



Create a `.env` file and add your Groq API key:



```

GROQ\_API\_KEY=your\_api\_key\_here

```



Create a `resumes` folder and add authorized sample PDF or DOCX resumes.



\## Run the Project



```

uv run resume\_parser.py

```



\## Future Enhancements

\- Streamlit-based web interface.

\- Improved scoring algorithm.

\- Resume improvement recommendations.

\- Multiple job description support.

\- Interactive dashboard.



\## Disclaimer

This project is developed for educational purposes. AI-generated scores are estimates and should not be used as the sole basis for hiring decisions.



\## Author

\*\*Aman Verma\*\*



B.Tech Student | C++ | DSA | Generative AI

