<p><small>Best View in <a href="https://github.com/settings/appearance">Light Mode</a> and Desktop Site (Recommended)</small></p><br/>

![AI-Resume-Analyzer](https://socialify.git.ci/amrita228/AI-Resume-Analyzer/image?description=1&font=Raleway&language=1&pattern=Plus&theme=Light)

<div align="center">
  <h1>🌴 AI RESUME ANALYZER 🌴</h1>
  <p>A Tool for Resume Analysis, Predictions and Recommendations</p>

  <!-- Badges -->
  <p>
    <img src="https://img.shields.io/github/last-commit/amrita228/AI-Resume-Analyzer" alt="last update" />
    <img src="https://badges.frapsoft.com/os/v2/open-source.svg?v=103" alt="open source" />
    <img src="https://img.shields.io/github/languages/top/amrita228/AI-Resume-Analyzer?color=red" alt="language" />
    <img src="https://img.shields.io/github/languages/code-size/amrita228/AI-Resume-Analyzer?color=informational" alt="code size" />
    <a href="https://github.com/amrita228/AI-Resume-Analyzer/blob/main/LICENSE">
      <img src="https://img.shields.io/github/license/amrita228/AI-Resume-Analyzer.svg?color=yellow" alt="license" />
    </a>
  </p>

  <!-- Links -->
  <h4>
    <a href="#preview-">View Demo</a>
    <span> · </span>
    <a href="#setup--installation-">Installation</a>
    <span> · </span>
    <a href="mailto:amritaaauji228@gmail.com?subject=Project%20Report%20Request%20AI-Resume-Analyzer">Project Report</a>
  </h4>

 <p>
  <small align="justify">
    Built with 🤍 by
    <a href="https://www.linkedin.com/in/amritaaauji"
       style="text-decoration: none; color: grey;"
       target="_blank">
      Amrita Aauji
    </a>
  </small>
</p>

  <small align="justify">
    🚀 This project is submitted by <b>Amrita Aauji</b> in partial fulfillment of the requirements for the Master of Computer Applications (MCA) program at 
    <a href="https://siescoms.edu.in/">SIES College of Management Studies</a>, academic batch 2024–2026.
  </small>
</div><br/><br/>

## About the Project 🥱
<div align="center">
  <br/>
  <img src="App/Logo/RESUM.png" alt="AI Resume Analyzer Logo" width="600"/>
  <br/><br/>
  <p align="justify">
    A tool that parses information from a resume using natural language processing, extracts skills, education, experience, and other details — then provides job-role prediction, skill recommendations, course suggestions, resume scoring, and analytics. Perfect for both job-seekers and recruiters.
  </p>
</div>

## Scope 😲
- Convert resume data into structured format and export to CSV  
- Provide actionable recommendations to improve resumes  
- Predict potential job roles based on resume content  
- Assist colleges or recruiters to pre-evaluate student/ applicant resumes  
- Offer analytics regarding skills, trends, demand, demographics  
- Collect user feedback for continuous improvement  

## Tech Stack 🍻

<details>
  <summary>Frontend</summary>
  <ul>
    <li><a href="https://streamlit.io/">Streamlit</a></li>
    <li>HTML, CSS, (basic JS)</li>
  </ul>
</details>

<details>
  <summary>Backend</summary>
  <ul>
    <li>Python</li>
    <li>MySQL</li>
  </ul>
</details>

<details>
  <summary>Modules & Libraries</summary>
  <ul>
    <li><a href="https://pandas.pydata.org/">pandas</a></li>
    <li><a href="https://github.com/OmkarPathak/pyresparser">pyresparser</a></li>
    <li><a href="https://pypi.org/project/pdfminer3/">pdfminer3</a></li>
    <li><a href="https://plotly.com/">Plotly</a></li>
    <li><a href="https://www.nltk.org/">NLTK</a></li>
  </ul>
</details>

---

## Features 🤖

### Client Side
- Resume parsing (skills, education, contact info, projects)  
- Resume score calculation & feedback  
- Role prediction (Web / Data / Android / iOS / UI-UX)  
- Skill & course recommendations  
- Resume & interview guidance (videos)  

### Admin Side
- View all uploaded user data in table  
- Export data to CSV  
- View uploaded PDF resumes  
- Analyze feedback and ratings  
- Visualize data: roles distribution, experience levels, resume scores, geolocation stats  

### Feedback Module
- User rating (1–5)  
- Comments  
- Feedback analytics chart  

---

## Requirements

1. Python 3.8+  
2. MySQL installed  
3. (Recommended) Visual Studio Code  
4. Build tools (for certain dependencies)  

---

## Setup & Installation 👀
Step1:Clone the repository
git clone https://github.com/amrita228/AI-Resume-Analyzer.git
cd AI-Resume-Analyzer/App

Step2:Create and activate virtual environment
python -m venv venvapp
cd venvapp\Scripts
activate
cd ..\..

✅ Verify Python version:
python --version
   Expected:
   Python 3.8.x

 Step3:Install required Python packages

Use python -m pip to avoid Streamlit launcher issues on Windows.

python -m pip install --upgrade pip
python -m pip install -r requirements.txt

 Step4:Download SpaCy English language model

Required for resume parsing.

python -m spacy download en_core_web_sm

Step5:Create MySQL database
CREATE DATABASE cv;

Update MySQL credentials inside App.py if required.


 Step6:Run the application ✅ (IMPORTANT)

⚠️ Do NOT use streamlit run App.py directly on Windows.

✅ Always run Streamlit using:
python -m streamlit run App.py


✅ Common Issue & Fix (Windows Users)

If you get:

Fatal error in launcher: Unable to create process...

✅ Use:

python -m streamlit run App.py

### Client Side
### Main Screen
<img width="1606" height="968" alt="image" src="https://github.com/user-attachments/assets/63e9b33e-8bf5-4dd3-9fc1-a5a42436619b" />

### Skills Analysis
<img width="930" height="553" alt="image" src="https://github.com/user-attachments/assets/80690c8f-f3c9-4081-b239-2d14eb686ecd" />

### Skills Recommendations
<img width="1125" height="701" alt="image" src="https://github.com/user-attachments/assets/e9095920-3819-4002-ac61-d1d1d209a4b9" />

### Resume Tips and Ideas
<img width="729" height="653" alt="image" src="https://github.com/user-attachments/assets/2247bbdc-5676-43f6-af0a-db07df6c0752" />

### Scores 
<img width="1008" height="337" alt="image" src="https://github.com/user-attachments/assets/c0e0d8a7-096a-4999-9f7f-a6f9914c1eac" />

### Bonus Videos Tips 
<img width="956" height="782" alt="image" src="https://github.com/user-attachments/assets/3cf68db2-cbe2-449b-94c4-2ec6255c8b11" />
<img width="983" height="784" alt="image" src="https://github.com/user-attachments/assets/7a91dbb4-445b-407a-a4fe-b5f5f6608aea" />

### FeedBack Form
<img width="1713" height="832" alt="image" src="https://github.com/user-attachments/assets/aaed3575-5f2a-4bad-aac8-4919c2c60ab7" />

### Overall Rating Analysis and Comment History
<img width="1147" height="696" alt="image" src="https://github.com/user-attachments/assets/2cd680e0-297f-447a-b64c-577ddcbf6acf" />
<img width="602" height="669" alt="image" src="https://github.com/user-attachments/assets/f1afe4dd-63ab-4c48-9ef8-ee24cb6877bb" />

### Admin
### Login
<img width="1083" height="846" alt="image" src="https://github.com/user-attachments/assets/36f3dd23-e020-4b79-8cbc-d7fc8b6591fd" />

### User Count and it's data
<img width="1073" height="600" alt="image" src="https://github.com/user-attachments/assets/6b212381-f7a2-41d5-9eb6-fc125331dfe9" />

### Exported csv file
<img width="1898" height="900" alt="image" src="https://github.com/user-attachments/assets/c10995ca-972b-4bb5-98a4-db9a57956f19" />

### Feedback Data
<img width="955" height="555" alt="image" src="https://github.com/user-attachments/assets/20800cd8-4a0b-46b9-b375-647568b086c8" />

### Pie Chart Analytical Representation of clusters
<img width="1688" height="641" alt="image" src="https://github.com/user-attachments/assets/cd2c2ea3-13a6-4aef-b482-006b5a79779e" />
<img width="1042" height="659" alt="image" src="https://github.com/user-attachments/assets/a920e5e5-5849-4d40-beaa-b4a787f68ee4" />
<img width="1015" height="684" alt="image" src="https://github.com/user-attachments/assets/798e870f-6e19-4820-988b-e58314145f98" />
<img width="1178" height="612" alt="image" src="https://github.com/user-attachments/assets/06989b06-4af2-481b-8434-d84b733163b8" />
<img width="992" height="624" alt="image" src="https://github.com/user-attachments/assets/b6c4dd1e-4642-47f6-a55d-0bb7c3e7fda4" />
<img width="1099" height="656" alt="image" src="https://github.com/user-attachments/assets/597ca9a6-361d-4119-af1c-ce476c8beada" />
<img width="1052" height="606" alt="image" src="https://github.com/user-attachments/assets/6584bc98-f3ef-4a61-81c1-7d810ae19f64" />
<img width="1154" height="782" alt="image" src="https://github.com/user-attachments/assets/f1b6e59d-cb18-491d-8b80-ae76064425d9" />

### Built with 🤍 AI RESUME ANALYZER by Amrita Aauji
