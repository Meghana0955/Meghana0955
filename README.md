<div align="center">

<img src="assets/header-v2.svg" alt="Meghana N — Solution design, RAG, API integration, computer vision" width="100%"/>

<br/>

<a href="https://meghana-s-portfolio-seven.vercel.app"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-131110?style=for-the-badge&logo=vercel&logoColor=white"/></a>
<a href="https://www.linkedin.com/in/meghanan17/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="mailto:meghanaaa.n@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://meghana-s-portfolio-seven.vercel.app/Meghana_N.pdf"><img alt="Resume" src="https://img.shields.io/badge/Resume-6B665E?style=for-the-badge&logo=readthedocs&logoColor=white"/></a>

<img src="https://komarev.com/ghpvc/?username=Meghana0955&label=Profile%20views&color=6B665E&style=flat-square" alt="Profile views"/>

</div>

<img src="assets/divider.svg" alt="" width="100%"/>

## 👩‍💻 About me

I'm a **final-year Computer Science Engineering (Data Science)** student at **Dayananda Sagar University, Bengaluru** (CGPA **9.17 / 10**, 2023 – 2027).

I focus on **technical solution design**: translating requirements into working systems, integrating third-party APIs and deploying to production with Python and FastAPI. I've gathered requirements directly from customers in the field and presented proof-of-concept solutions at national and international hackathons.

> 🎯 **Seeking a Junior Solutions Architect Intern role.**

<img src="assets/divider.svg" alt="" width="100%"/>

## 🌱 Currently

| | |
|---|---|
| 🔭 **Looking for** | A Junior Solutions Architect internship — designing solutions, integrating APIs and shipping to production |
| 🛠️ **Building** | Retrieval-augmented and data-agent systems — hybrid search with pgvector, and reliability scoring for LLM-generated analysis |
| 🎨 **Polishing** | My [portfolio website](https://meghana-s-portfolio-seven.vercel.app) — Next.js 15, Tailwind CSS and GSAP |
| 🤝 **Open to** | Collaborating on RAG, API-integration and computer-vision projects |

<img src="assets/divider.svg" alt="" width="100%"/>

## 🚀 Featured projects

<table>
<tr>
<td width="50%" valign="top">

### 🌍 [Climate Almanac](https://github.com/Meghana0955/climate-environmental-intelligence)
**Production RAG app with third-party API integration** · [**Live demo ↗**](https://climate-environmental-intelligence.vercel.app)

Answers climate and air-quality questions from curated sources, with **every response traced to a cited source**.

- Integrates **Google Gemini** (generation), **Open-Meteo** (live weather & air quality) and **Google OAuth** (sign-in), with per-user rate limiting
- **Hybrid retrieval** — pgvector cosine similarity + PostgreSQL full-text search fused with Reciprocal Rank Fusion
- Three-tier architecture: Next.js client → FastAPI service → PostgreSQL/pgvector
- Similarity-based filtering rejects out-of-scope queries before they reach the LLM
- Deployed on **Vercel** and **Render**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

</td>
<td width="50%" valign="top">

### 🍊 [Orange Defect Classification](https://github.com/Meghana0955/Orange-Defect-Classification)
**Computer vision & image quality inspection**

A pipeline that classifies defects from product images and estimates visible spoilage for automated quality inspection.

- **HSV colour-space thresholding** to estimate the spoiled area
- Benchmarked **Random Forest on RGB features** against **MobileNetV2 transfer learning** on one held-out test set
- Analysed how **class imbalance** affects accuracy

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧪 [RADA — Reliability-Aware Data Agent](https://github.com/Meghana0955/Realibility-Aware-Data-Agent)
**AI data analysis you can audit**

Turns CSV/XLSX uploads into analysis results that carry a **reliability assessment**.

- An LLM proposes analysis specs; the backend **validates and runs alternative model configurations**
- Reports stability through **reliability scores and sensitivity analysis**
- Independent **query-verification and auditing layer** that re-checks results and supports reproducibility runs
- CI with GitHub Actions, containerised with Docker

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

</td>
<td width="50%" valign="top">

### 🎥 [AI Interview Monitoring System](https://github.com/Meghana0955/AI-interview-monitoring-system)
**Real-time behavioural insights for online interviews**

Computer-vision platform with gaze and face analysis, audio monitoring and risk scoring, plus post-session analytics.

- Face presence / absence / multiple-face detection
- Landmark-based gaze tracking with **MediaPipe** and **OpenCV**
- Flask API backend with a Next.js dashboard

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

</td>
</tr>
</table>

<details>
<summary><b>📂 More projects (click to expand)</b></summary>

<br/>

| Project | Description | Stack |
|---|---|---|
| [**Medical Image Generation (DCGAN)**](https://github.com/Meghana0955/medical-image-generation-gan) | DCGAN that generates synthetic chest X-ray images, plus real-vs-fake image detection | PyTorch, Python |
| [**SkillSpark**](https://github.com/Meghana0955/SkillSpark) · [demo](https://skill-spark-seven.vercel.app) | AI-powered interview and exam-prep platform: smart quizzes, adaptive flashcards, gamification and progress analytics | Web, AI |
| [**GalaxyGeeks**](https://github.com/Meghana0955/GalaxyGeeks) · [demo](https://galaxy-geeks.vercel.app) | "SpaceTrash Hack: Revolutionizing Recycling on Mars" — NASA Space Apps 2025 | Web |
| [**AgriNova**](https://github.com/Meghana0955/AgriNova) | AI agriculture platform helping farmers make crop and soil decisions from soil data, weather and historical trends | ML |
| [**Orrery**](https://github.com/Adhi1755/Orrery-web-app) · [demo](https://adhi1755.github.io/Orrery-web-app/) | Interactive Orrery web model — NASA Space Apps 2024 | HTML, JS |
| [**AI Proctor FaceMonitor**](https://github.com/Meghana0955/AI-Proctor-FaceMonitor) | Real-time face monitoring for secure online interviews | Python, CV |
| [**FocusSense**](https://github.com/Meghana0955/Focus-Sense) | Iris-based attention monitoring that alerts on excessive distraction | Python, CV |
| [**Crop Price Prediction**](https://github.com/Meghana0955/Crop-Price-Prediction-) | Predicts prices of 5–6 major Indian crops from AGMARKNET market data | ML |
| [**Recipe Management System**](https://github.com/Meghana0955/Recipe-management-system) | Recipe recommendations and ingredient substitutions | FastAPI, MongoDB |

</details>

<img src="assets/divider.svg" alt="" width="100%"/>

## 🏆 Hackathons & awards

| Year | Achievement | Project | Details |
|:---:|---|---|---|
| **2025** | 🌍 **NASA Space Apps Challenge — Global Nominee** | [GalaxyGeeks](https://galaxy-geeks.vercel.app) | Presented the project to the judging panel |
| **2025** | 🥉 **Hackverse Hackathon — Third Prize** | [SkillSpark](https://skill-spark-seven.vercel.app) | Dayananda Sagar University |
| **2025** | 🇮🇳 **Smart India Hackathon — University-Level Selection** | AgriNova | Initiated the idea and interviewed farmers on-site in nearby villages, turning their day-to-day problems into the solution scope |
| **2024** | 🥇 **NASA Space Apps Challenge — Local Winner** | [Orrery](https://github.com/Adhi1755/Orrery-web-app) | Art & Technology Award |

## 📜 Certifications

| Certification | Issuer |
|---|---|
| **Microsoft Certified: Azure Data Fundamentals (DP-900)** | Microsoft |
| **Python (Basic & Intermediate) · SQL** | HackerRank |
| **Data Analytics Job Simulation** | Forage |

<img src="assets/divider.svg" alt="" width="100%"/>

## 🛠️ Tech stack

<table>
<tr><td><b>Languages</b></td><td>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

</td></tr>
<tr><td><b>APIs & integration</b></td><td>

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI%2FSwagger-85EA2D?style=flat-square&logo=swagger&logoColor=black)
![OAuth](https://img.shields.io/badge/OAuth_(Google_Sign--In)-4285F4?style=flat-square&logo=google&logoColor=white)
![REST](https://img.shields.io/badge/REST_APIs-131110?style=flat-square)

</td></tr>
<tr><td><b>AI & ML</b></td><td>

![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-6B665E?style=flat-square)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow%2FKeras-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=google&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Prompt engineering](https://img.shields.io/badge/Prompt_Engineering-6B665E?style=flat-square)

</td></tr>
<tr><td><b>Data & databases</b></td><td>

![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

</td></tr>
<tr><td><b>Cloud & DevOps</b></td><td>

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</td></tr>
</table>

<img src="assets/divider.svg" alt="" width="100%"/>

## 📊 GitHub activity

<div align="center">

<img height="170" alt="GitHub streak" src="https://streak-stats.demolab.com/?user=Meghana0955&theme=default&hide_border=true&border_radius=16&background=F2EFE9&ring=6B665E&fire=6B665E&currStreakLabel=131110&sideLabels=6B665E&currStreakNum=131110&sideNums=131110&dates=8B857A"/>
<img height="170" alt="GitHub stats" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Meghana0955&theme=default"/>

<img height="170" alt="Top languages by repos" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Meghana0955&theme=default"/>
<img height="170" alt="Top languages by commits" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Meghana0955&theme=default"/>

<br/><br/>

<img alt="Contribution calendar" width="100%" src="https://ghchart.rshah.org/6B665E/Meghana0955"/>

</div>

<img src="assets/footer-v2.svg" alt="" width="100%"/>
