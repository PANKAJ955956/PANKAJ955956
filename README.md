<!--
  GitHub Profile README — Pankaj Kumar
  Replace this file with the contents of your profile repository's README.md.
  Technology badges use Shields.io + Simple Icons (official brand marks where available).
  Keep certification names/statuses aligned with the credentials you can verify publicly.
-->

<div align="center">

<h1><strong><span style="font-family: 'Times New Roman', Times, serif;">PANKAJ KUMAR</span></strong></h1>

<h3>AI / ML ENGINEER · GENERATIVE AI · AGENTIC AI · DATA SCIENCE</h3>

<p><strong>Building intelligent systems from data to deployment.</strong></p>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=22&duration=2600&pause=800&color=38BDF8&center=true&vCenter=true&width=950&lines=AI%2FML+ENGINEERING+%7C+DATA+SCIENCE;GENERATIVE+AI+%7C+LLMs+%7C+RAG;AGENTIC+AI+%7C+MULTI-AGENT+SYSTEMS;MACHINE+LEARNING+%7C+DEEP+LEARNING;PYTHON+%7C+FASTAPI+%7C+DOCKER+%7C+CLOUD;DESIGNING+RELIABLE%2C+DEPLOYABLE+AI+PRODUCTS" alt="AI engineering focus" />

<p>
  <a href="https://pankaj955956.github.io/Pankaj_Kumar-AI_ENGINEER__PORTFOLIO/"><img src="https://img.shields.io/badge/PORTFOLIO-Explore-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/pankaj-kumar-ds/"><img src="https://img.shields.io/badge/LINKEDIN-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/PANKAJ955956"><img src="https://img.shields.io/badge/GITHUB-Repositories-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://leetcode.com/u/PankajKumar_DS/"><img src="https://img.shields.io/badge/LEETCODE-Practice-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
  <a href="mailto:pankaj955956@gmail.com"><img src="https://img.shields.io/badge/EMAIL-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<p>
  <img src="https://komarev.com/ghpvc/?username=PANKAJ955956&style=flat-square&color=0EA5E9&label=PROFILE+VIEWS" alt="Profile views" />
  <img src="https://img.shields.io/github/followers/PANKAJ955956?style=flat-square&label=FOLLOWERS" alt="GitHub followers" />
  <img src="https://img.shields.io/github/stars/PANKAJ955956?style=flat-square&label=PROFILE+STARS" alt="GitHub stars" />
</p>

</div>

---

## 👨‍💻 Professional Profile

I’m **Pankaj Kumar**, an **AI / ML Engineer** and **B.Tech graduate in Computer Science & Engineering (Data Science & AI)**. I work across the applied AI lifecycle: understanding a problem, preparing data, developing models, integrating language models and retrieval, building application interfaces and APIs, and preparing solutions for deployment.

My experience spans **AI/ML engineering, data science, analytics, full-stack application development and technical knowledge sharing** through internships, training programmes and project-based work from 2024 onward. I focus on practical engineering: clear problem definitions, reproducible workflows, measurable evaluation, maintainable code and useful user-facing outcomes.

**Core engineering areas**

- **Artificial Intelligence:** Machine Learning, Deep Learning, NLP, Computer Vision and predictive modelling.
- **Generative AI:** LLM applications, prompt engineering, embeddings, RAG, semantic search and response evaluation.
- **Agentic AI:** LangChain, LangGraph, tool calling, workflow orchestration, memory patterns and MCP concepts.
- **Data Science & Analytics:** Python, SQL, data cleaning, EDA, feature engineering, visualisation and business-focused insights.
- **AI Application Engineering:** FastAPI, Flask, Django, Streamlit, React, REST APIs and database integration.
- **Cloud & Delivery:** AWS, Google Cloud, IBM Cloud / watsonx exposure, Microsoft Azure concepts, Docker and Git-based workflows.

> **Professional positioning:** Applied AI/ML and data-focused project experience across internships and engineering projects (2024–present). This is a project-and-internship timeline, not a claim of two years in a single full-time industry role.

---

## ⚡ What I Build — End-to-End AI Product Architecture

I design AI products as complete, connected systems. This architecture shows the application layer, AI services, security controls, persistent data, evaluation, and tool-connected agent workflows.

```mermaid
flowchart TB
    UI["🌐 USER INTERFACE<br/>React · Streamlit · Next.js"]
    API["⚙️ BACKEND API<br/>FastAPI · Flask · Django · REST"]

    AI["🧠 AI SERVICES<br/>Machine Learning · Deep Learning<br/>LLMs · RAG · AI Agents"]
    CTRL["🔐 APPLICATION CONTROLS<br/>Input Validation · Authentication<br/>Authorization · Permissions"]

    DB[("🗄️ DATA STORES<br/>SQL · NoSQL · Vector Database<br/>Cache · Conversation State")]
    EVAL["🧪 EVALUATION & TESTING<br/>Quality · Accuracy · Safety<br/>Regression · Observability"]

    GATE{"🧭 TOOL REQUIRED?"}
    MEMORY["🧠 CONTEXT & MEMORY CHECK<br/>Conversation History · State<br/>Retrieved Knowledge"]
    GUARD["🛡️ EVALUATION & GUARDRAILS<br/>Grounding · Policy Checks<br/>Output Validation"]
    TOOL["🔌 TOOL / API / MCP SERVER<br/>External APIs · Search · Integrations"]
    TOOL_RESULT["📦 TOOL RESULT + STATE<br/>Validate · Normalize · Store"]
    RESPONSE["✅ AI RESPONSE<br/>Context-Aware · Traceable · User-Ready"]
    DEPLOY["☁️ PRODUCTION DELIVERY<br/>Docker · AWS · Google Cloud<br/>IBM Cloud · Microsoft Azure"]

    UI --> API
    API --> AI
    API --> CTRL
    AI <--> DB
    AI --> EVAL
    AI --> GATE

    GATE -- "No" --> MEMORY
    MEMORY --> GUARD
    GUARD --> RESPONSE

    GATE -- "Yes" --> TOOL
    TOOL --> TOOL_RESULT
    TOOL_RESULT --> AI

    CTRL -. "secures and authorizes" .-> TOOL
    CTRL -. "protects application routes" .-> RESPONSE
    EVAL --> DEPLOY
    RESPONSE --> DEPLOY

    classDef frontend fill:#0B4A6E,stroke:#38BDF8,color:#F8FAFC,stroke-width:2px,font-size:15px,font-weight:bold;
    classDef backend fill:#164E63,stroke:#22D3EE,color:#F8FAFC,stroke-width:2px,font-size:15px,font-weight:bold;
    classDef intelligence fill:#4C1D95,stroke:#C4B5FD,color:#FFFFFF,stroke-width:2px,font-size:15px,font-weight:bold;
    classDef controls fill:#155E63,stroke:#5EEAD4,color:#FFFFFF,stroke-width:2px,font-size:15px,font-weight:bold;
    classDef data fill:#4C1D95,stroke:#C4B5FD,color:#FFFFFF,stroke-width:2px,font-size:15px,font-weight:bold;
    classDef decision fill:#5B21B6,stroke:#E9D5FF,color:#FFFFFF,stroke-width:2px,font-size:15px,font-weight:bold;
    classDef tools fill:#155E75,stroke:#67E8F9,color:#FFFFFF,stroke-width:2px,font-size:15px,font-weight:bold;
    classDef quality fill:#56318A,stroke:#C4B5FD,color:#FFFFFF,stroke-width:2px,font-size:15px,font-weight:bold;
    classDef output fill:#14532D,stroke:#86EFAC,color:#FFFFFF,stroke-width:2px,font-size:15px,font-weight:bold;
    classDef platform fill:#334155,stroke:#CBD5E1,color:#FFFFFF,stroke-width:2px,font-size:15px,font-weight:bold;

    class UI frontend;
    class API backend;
    class AI intelligence;
    class CTRL controls;
    class DB data;
    class GATE decision;
    class TOOL,TOOL_RESULT tools;
    class EVAL,MEMORY,GUARD quality;
    class RESPONSE output;
    class DEPLOY platform;

    linkStyle default stroke:#AAB6C5,stroke-width:1.7px;
```

### Engineering principles

| Layer | What matters in a production-minded implementation |
|---|---|
| Problem framing | User needs, business objective, scope, constraints and success metrics |
| Data foundation | Data quality, validation, preprocessing, lineage and reproducibility |
| Model intelligence | Baselines, model selection, evaluation, error analysis and responsible use |
| GenAI / RAG | Retrieval quality, grounded answers, context design, citations and evaluation |
| Agent workflows | Tool permissions, bounded actions, state, memory, tracing and failure handling |
| Application layer | API contracts, authentication, input validation, database design and UX |
| Delivery | Containerisation, configuration, secrets management, testing and monitoring |

---

## 🧰 AI Engineering Stack — Technology Logos

The badges below use **technology logos and brand colours** where Simple Icons provides an official mark. Conceptual areas such as RAG, MCP and Agentic AI are shown as labelled badges because they are engineering patterns rather than single vendor products.

### 1. Programming, GenAI, LLMs & Agentic AI

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI" />
  <img src="https://img.shields.io/badge/Google_Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini" />
  <img src="https://img.shields.io/badge/Anthropic-191919?style=for-the-badge&logo=anthropic&logoColor=white" alt="Anthropic" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" />
  <img src="https://img.shields.io/badge/LangGraph-111827?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/Meta_Llama-0467DF?style=for-the-badge&logo=meta&logoColor=white" alt="Meta Llama" />
</p>

<p>
  <img src="https://img.shields.io/badge/GENERATIVE_AI-7C3AED?style=for-the-badge" alt="Generative AI" />
  <img src="https://img.shields.io/badge/LLM_APPLICATIONS-2563EB?style=for-the-badge" alt="LLM Applications" />
  <img src="https://img.shields.io/badge/RAG-0891B2?style=for-the-badge" alt="RAG" />
  <img src="https://img.shields.io/badge/AGENTIC_AI-DB2777?style=for-the-badge" alt="Agentic AI" />
  <img src="https://img.shields.io/badge/MULTI--AGENT_SYSTEMS-9333EA?style=for-the-badge" alt="Multi-agent systems" />
  <img src="https://img.shields.io/badge/MCP-475569?style=for-the-badge" alt="Model Context Protocol" />
  <img src="https://img.shields.io/badge/PROMPT_ENGINEERING-C026D3?style=for-the-badge" alt="Prompt engineering" />
</p>

### 2. Retrieval, Embeddings & Vector Search

<p>
  <img src="https://img.shields.io/badge/FAISS-16A34A?style=for-the-badge" alt="FAISS" />
  <img src="https://img.shields.io/badge/ChromaDB-7C3AED?style=for-the-badge" alt="ChromaDB" />
  <img src="https://img.shields.io/badge/Sentence_Transformers-334155?style=for-the-badge" alt="Sentence Transformers" />
  <img src="https://img.shields.io/badge/EMBEDDINGS-0284C7?style=for-the-badge" alt="Embeddings" />
  <img src="https://img.shields.io/badge/SEMANTIC_SEARCH-EA580C?style=for-the-badge" alt="Semantic search" />
  <img src="https://img.shields.io/badge/VECTOR_SEARCH-0F766E?style=for-the-badge" alt="Vector search" />
</p>

### 3. Machine Learning, Deep Learning, NLP & Computer Vision

<p>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn" />
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/YOLOv8-111827?style=for-the-badge" alt="YOLOv8" />
  <img src="https://img.shields.io/badge/NLP-0EA5E9?style=for-the-badge" alt="NLP" />
  <img src="https://img.shields.io/badge/COMPUTER_VISION-7C2D12?style=for-the-badge" alt="Computer Vision" />
</p>

### 4. Backend, Full-Stack Development, APIs & Databases

<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
</p>

<p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/REST_APIs-0EA5E9?style=for-the-badge" alt="REST APIs" />
</p>

### 5. Cloud Platforms, AI Services & DevOps

<p>
  <img src="https://img.shields.io/badge/Amazon_Web_Services-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" alt="Amazon Web Services" />
  <img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Google Cloud" />
  <img src="https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Microsoft Azure" />
  <img src="https://img.shields.io/badge/IBM_Cloud-052FAD?style=for-the-badge&logo=ibmcloud&logoColor=white" alt="IBM Cloud" />
  <img src="https://img.shields.io/badge/IBM_watsonx-1261FE?style=for-the-badge&logo=ibm&logoColor=white" alt="IBM watsonx" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
</p>

### 6. Data Science, Big Data Fundamentals & Business Analytics

<p>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/SQL-336791?style=for-the-badge" alt="SQL" />
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=111111" alt="Power BI" />
  <img src="https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white" alt="Tableau" />
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge" alt="Matplotlib" />
  <img src="https://img.shields.io/badge/Seaborn-76B7B2?style=for-the-badge" alt="Seaborn" />
</p>

<p>
  <img src="https://img.shields.io/badge/DATA_CLEANING-0F766E?style=for-the-badge" alt="Data cleaning" />
  <img src="https://img.shields.io/badge/ETL_&_DATA_PREPARATION-0369A1?style=for-the-badge" alt="ETL and data preparation" />
  <img src="https://img.shields.io/badge/EDA-7C3AED?style=for-the-badge" alt="Exploratory data analysis" />
  <img src="https://img.shields.io/badge/BIG_DATA_FUNDAMENTALS-475569?style=for-the-badge" alt="Big Data fundamentals" />
  <img src="https://img.shields.io/badge/BUSINESS_ANALYTICS-B45309?style=for-the-badge" alt="Business analytics" />
</p>

---

## 🏢 Professional Experience & Applied Project Work

### AI/ML Engineer Intern — TheSmartBridge
**May 2026 – Present · Noida, Uttar Pradesh, India · On-site**

- Develop Python-based AI/ML solutions for practical use cases, from data preparation and feature engineering to model training, evaluation and application integration.
- Build Generative AI prototypes and applications using LLMs, prompt engineering, retrieval-augmented generation, LangChain and LangGraph patterns.
- Implement AI workflows involving embeddings, vector search, retrieval, REST APIs and database-backed application components.
- Contribute to full-stack AI proof of concepts using frameworks such as FastAPI, Flask, Django and Streamlit, with modern web technologies where required.
- Collaborate on technical problem-solving, project documentation, demonstrations, knowledge-transfer sessions and learner mentoring.
- Work across AI/ML, GenAI, agentic workflow concepts, cloud learning and deployment-oriented engineering tasks.

**Focus areas:** Python · Machine Learning · Generative AI · LLMs · RAG · LangChain · LangGraph · APIs · Databases · Technical mentoring

### Data Analyst Intern — Labmentix Private Limited
**August 2025 – December 2025 · Remote**

- Prepared and analysed structured datasets using Python, SQL and Pandas, applying data cleaning and validation techniques.
- Performed exploratory data analysis, feature preparation and visualisation to identify trends, patterns and data-quality issues.
- Applied machine-learning and predictive-modelling approaches to project-based business problems.
- Developed analytical summaries and visual outputs to communicate findings and support data-informed decisions.
- Worked through analytical tasks spanning data preparation, model experimentation and interpretation of results.

**Focus areas:** Python · SQL · Pandas · EDA · Data Visualisation · Machine Learning · Analytical Reporting

### Web Development Intern — IBM–NASSCOM Project-Based Experiential Learning (PBEL)
**July 2025 – August 2025 · Remote, India**

- Completed **60+ hours** of industry-oriented experiential learning through the IBM–NASSCOM PBEL programme.
- Designed and developed an Advanced Weather Web Application using HTML, CSS, JavaScript, Node.js, MongoDB and REST APIs.
- Integrated live weather data and responsive interface components to deliver an interactive application experience.
- Applied collaborative project practices and gained exposure to deployment workflows and full-stack application development.

**Focus areas:** HTML · CSS · JavaScript · Node.js · MongoDB · REST APIs · Full-Stack Development

### AI/ML Intern — Internshala
**January 2025 – June 2025 · Noida, Uttar Pradesh, India · Remote**

- Applied Python and machine-learning methods to practical, data-driven assignments and project work.
- Performed data preprocessing, exploratory analysis, feature engineering and model evaluation.
- Worked with supervised and unsupervised learning methods, including regression, classification and clustering concepts.
- Used SQL and visualisation tools, including Power BI, to analyse data and communicate results.
- Completed the Machine Learning with AI training track with a **92% assessment score** (as provided in the programme details).

**Focus areas:** Python · Machine Learning · Data Analytics · SQL · Power BI · Model Evaluation

### Data Science & AI/ML Intern — YBI Foundation
**July 2024 – December 2024 · Lucknow, Uttar Pradesh, India · On-site**

- Worked on data-science and machine-learning assignments involving real-world datasets and practical problem statements.
- Applied data preprocessing, exploratory data analysis, visualisation and feature-engineering workflows using Python.
- Developed and evaluated predictive models to explore data-driven solutions.
- Strengthened analytical thinking, model interpretation and structured problem-solving through project-based work.

**Focus areas:** Python · Data Science · Machine Learning · Data Visualisation · Predictive Modelling

### Machine Learning Intern — IBM
**September 2024 – October 2024 · Lucknow, Uttar Pradesh, India · Hybrid**

- Developed and evaluated machine-learning models using Python and Scikit-learn for predictive tasks.
- Used Pandas, Matplotlib and Seaborn for data wrangling, exploratory analysis and visualisation.
- Applied feature preparation and model experimentation to understand and improve predictive performance.
- Explored machine-learning workflow automation and model-deployment concepts through guided practical work.

**Focus areas:** Python · Scikit-learn · Pandas · SQL · Data Wrangling · Machine Learning

---

## 📊 Data Science, Analytics & Big Data-Oriented Workflows

My earlier internship and project work established a foundation in data analysis and predictive modelling. I bring that foundation into AI engineering so that model and LLM applications are connected to well-prepared data and clear evaluation criteria.

```mermaid
flowchart LR
    A["📥 Data Sources<br/>Files · Tables · APIs"] --> B["🧹 Data Preparation<br/>Cleaning · Validation · ETL"]
    B --> C["🔍 Exploration<br/>EDA · Statistics · Visualisation"]
    C --> D["🧠 Feature Engineering<br/>Encoding · Scaling · Selection"]
    D --> E["📈 Analytics & ML<br/>Insights · Prediction · Evaluation"]
    E --> F["📊 Reporting<br/>Dashboards · KPIs · Findings"]
    E --> G["🤖 AI Applications<br/>Model APIs · RAG · Decision support"]
    classDef data fill:#0C4A6E,stroke:#38BDF8,color:#fff;
    classDef process fill:#164E63,stroke:#22D3EE,color:#fff;
    classDef insight fill:#365314,stroke:#A3E635,color:#fff;
    classDef ai fill:#4C1D95,stroke:#C4B5FD,color:#fff;
    class A data;
    class B,C,D process;
    class E,F insight;
    class G ai;
```

**Experience areas:** data cleaning · EDA · SQL analysis · feature engineering · predictive modelling · data visualisation · dashboard-oriented reporting · data-to-AI application workflows.

**Big Data note:** My profile includes Big Data fundamentals and exposure to data-processing concepts. I do not label distributed Spark/Hadoop production delivery as professional experience unless there is a specific project or credential to substantiate it.

---

## 🚀 Selected AI & Software Projects

These are selected projects and repositories from my engineering portfolio. The descriptions focus on the problem area and technical implementation rather than claiming unverified production scale.

| Project | Engineering scope | Repository / Demo |
|---|---|---|
| **ECHO — Smart Virtual Eco-Herbal Garden** | AI-enabled herbal knowledge platform; plant recognition, digital herbal information and full-stack application development. | [Repository](https://github.com/PANKAJ955956/ECHO-HERBAL-GARDEN-WEBSITE) · [Live project](https://virtualecogarden.vercel.app/) |
| **AI-Powered Customer Support Copilot** | Enterprise-oriented support assistant using RAG, LLM integration, retrieval and conversation context. | [Repository](https://github.com/PANKAJ955956/AI-Powered-Customer-Support-Copilot) |
| **ResearchMind AI** | Research workflow using document analysis, retrieval and coordinated AI-assisted research tasks. | [Repository](https://github.com/PANKAJ955956/ResearchMind-AI) |
| **QuizGen AI** | Converts learning documents into topic-aware quizzes with a retrieval-grounded generation workflow. | [Repository](https://github.com/PANKAJ955956/QuizGen-AI-Intelligent-Study-Notes-Quiz-Generator) |
| **Multimodal Misinformation News Detector** | Combines text analysis and image intelligence for misinformation-oriented classification experiments. | [Repository](https://github.com/PANKAJ955956/multimodal-misinformation-news-detector) |
| **Intelligent Video Analytics System** | Computer-vision project focused on video analysis and monitoring use cases. | [Repository](https://github.com/PANKAJ955956/Intelligent-Video-Analytics-System) |

### 🏆 Flagship Project — ECHO

**ECHO — Smart Virtual Eco-Herbal Garden** brings together AI-enabled plant recognition and a digital herbal knowledge experience. The project received the **Best B.Tech Project – First Prize / Gold Medal** recognition, as provided in my academic profile. Research related to the project was also presented at the **IIT Roorkee Conference 2025**.

- **AI / Vision:** YOLOv8-based plant-recognition component.
- **Application:** Full-stack web experience for exploring herbal knowledge.
- **Engineering:** React / Next.js ecosystem, backend services and database integration.
- **Project links:** [Live application](https://virtualecogarden.vercel.app/) · [GitHub repository](https://github.com/PANKAJ955956/ECHO-HERBAL-GARDEN-WEBSITE)

---

## 🧩 Reference AI System Workflows

### Retrieval-Augmented Generation (RAG)

```mermaid
flowchart TB
    DOCS["📄 KNOWLEDGE SOURCES<br/>PDF · DOCX · TXT · Web Data"]
    INGEST["📥 INGESTION & PARSING<br/>Load · Extract · Clean"]
    CHUNK["✂️ CHUNKING & METADATA<br/>Split · Enrich · Identify"]
    EMBED["🧠 EMBEDDING MODEL<br/>Vector Representations"]
    VECTOR[("🗄️ VECTOR DATABASE<br/>FAISS · ChromaDB · Index")]

    QUERY["👤 USER QUESTION"]
    QPROC["🔎 QUERY PROCESSING<br/>Normalize · Embed · Filter"]
    RETRIEVE["📚 RETRIEVAL & RERANKING<br/>Similarity · Relevance"]
    CONTEXT["🧩 CONTEXT ASSEMBLY<br/>Relevant Chunks · Metadata"]
    LLM["🤖 LLM GENERATION<br/>Prompt · Context · Response"]
    CHECK["🛡️ GROUNDING & VALIDATION<br/>Faithfulness · Safety · Quality"]
    ANSWER["✅ ANSWER WITH SOURCES<br/>Grounded · Traceable"]

    DOCS --> INGEST --> CHUNK --> EMBED --> VECTOR
    QUERY --> QPROC --> RETRIEVE
    VECTOR --> RETRIEVE
    RETRIEVE --> CONTEXT --> LLM --> CHECK --> ANSWER

    classDef source fill:#0B4A6E,stroke:#38BDF8,color:#FFFFFF,stroke-width:2px,font-size:14px,font-weight:bold;
    classDef pipeline fill:#164E63,stroke:#22D3EE,color:#FFFFFF,stroke-width:2px,font-size:14px,font-weight:bold;
    classDef store fill:#4C1D95,stroke:#C4B5FD,color:#FFFFFF,stroke-width:2px,font-size:14px,font-weight:bold;
    classDef generation fill:#5B21B6,stroke:#DDD6FE,color:#FFFFFF,stroke-width:2px,font-size:14px,font-weight:bold;
    classDef result fill:#14532D,stroke:#86EFAC,color:#FFFFFF,stroke-width:2px,font-size:14px,font-weight:bold;

    class DOCS,QUERY source;
    class INGEST,CHUNK,EMBED,QPROC,RETRIEVE,CONTEXT pipeline;
    class VECTOR store;
    class LLM,CHECK generation;
    class ANSWER result;
    linkStyle default stroke:#AAB6C5,stroke-width:1.7px;
```

### Agentic AI & Tool-Orchestrated Workflows

```mermaid
flowchart TB
    GOAL["🎯 USER GOAL<br/>Task · Constraints · Expected Result"]
    PLAN["🧭 PLANNER / ORCHESTRATOR<br/>Decompose · Prioritize · Route"]
    AGENT["🤖 AI AGENT<br/>Reason · Decide · Maintain State"]
    GATE{"🔀 TOOL REQUIRED?"}

    MEMORY["🧠 CONTEXT & MEMORY CHECK<br/>History · Knowledge · State"]
    GUARD["🛡️ EVALUATION & GUARDRAILS<br/>Policy · Validation · Approval"]
    FINAL["✅ FINAL RESPONSE<br/>Structured · Verified · Actionable"]

    TOOL["🔌 TOOL / API / MCP SERVER<br/>Functions · Search · Enterprise Systems"]
    RESULT["📦 TOOL RESULT + STATE<br/>Parse · Validate · Update Memory"]

    GOAL --> PLAN --> AGENT --> GATE
    GATE -- "No" --> MEMORY --> GUARD --> FINAL
    GATE -- "Yes" --> TOOL --> RESULT --> AGENT

    classDef input fill:#0B4A6E,stroke:#38BDF8,color:#FFFFFF,stroke-width:2px,font-size:15px,font-weight:bold;
    classDef agent fill:#4C1D95,stroke:#C4B5FD,color:#FFFFFF,stroke-width:2px,font-size:15px,font-weight:bold;
    classDef decision fill:#5B21B6,stroke:#E9D5FF,color:#FFFFFF,stroke-width:2px,font-size:15px,font-weight:bold;
    classDef memory fill:#56318A,stroke:#C4B5FD,color:#FFFFFF,stroke-width:2px,font-size:15px,font-weight:bold;
    classDef tool fill:#155E75,stroke:#67E8F9,color:#FFFFFF,stroke-width:2px,font-size:15px,font-weight:bold;
    classDef output fill:#14532D,stroke:#86EFAC,color:#FFFFFF,stroke-width:2px,font-size:15px,font-weight:bold;

    class GOAL input;
    class PLAN,AGENT agent;
    class GATE decision;
    class MEMORY,GUARD memory;
    class TOOL,RESULT tool;
    class FINAL output;
    linkStyle default stroke:#AAB6C5,stroke-width:1.7px;
```

### Full-Stack AI Application Delivery

```mermaid
flowchart TB
    UI["🌐 USER INTERFACE<br/>React · Streamlit · Web App"]
    API["⚙️ BACKEND API<br/>FastAPI · Flask · Django"]
    SVC["🧠 AI SERVICES<br/>ML · LLM · RAG · Agents"]
    CTRL["🔐 APPLICATION CONTROLS<br/>Validation · Authentication<br/>Authorization · Permissions"]
    DB[("🗄️ DATA STORES<br/>SQL · NoSQL · Vector DB")]
    EVAL["🧪 EVALUATION & TESTING<br/>Test Suites · Model Quality<br/>Tracing · Monitoring"]
    GATE{"🧭 TOOL REQUIRED?"}
    MEMORY["🧠 CONTEXT & MEMORY<br/>Session · State · Retrieval"]
    TOOL["🔌 TOOL / API / MCP SERVER<br/>External Services · Integrations"]
    TOOL_RESULT["📦 TOOL RESULT + STATE<br/>Validated Tool Output"]
    GUARD["🛡️ GUARDRAILS<br/>Grounding · Security · Output Checks"]
    DEPLOY["☁️ DEPLOYMENT & OPERATIONS<br/>Docker · AWS · GCP · IBM Cloud · Azure"]

    UI --> API
    API --> SVC
    API --> CTRL
    SVC <--> DB
    SVC --> EVAL
    SVC --> GATE
    GATE -- "No" --> MEMORY --> GUARD
    GATE -- "Yes" --> TOOL --> TOOL_RESULT --> SVC
    CTRL -. "authorizes" .-> TOOL
    CTRL -. "protects" .-> GUARD
    EVAL --> DEPLOY
    GUARD --> DEPLOY

    classDef frontend fill:#0B4A6E,stroke:#38BDF8,color:#FFFFFF,stroke-width:2px,font-size:14px,font-weight:bold;
    classDef backend fill:#164E63,stroke:#22D3EE,color:#FFFFFF,stroke-width:2px,font-size:14px,font-weight:bold;
    classDef intelligence fill:#4C1D95,stroke:#C4B5FD,color:#FFFFFF,stroke-width:2px,font-size:14px,font-weight:bold;
    classDef controls fill:#155E63,stroke:#5EEAD4,color:#FFFFFF,stroke-width:2px,font-size:14px,font-weight:bold;
    classDef decision fill:#5B21B6,stroke:#E9D5FF,color:#FFFFFF,stroke-width:2px,font-size:14px,font-weight:bold;
    classDef tools fill:#155E75,stroke:#67E8F9,color:#FFFFFF,stroke-width:2px,font-size:14px,font-weight:bold;
    classDef quality fill:#56318A,stroke:#C4B5FD,color:#FFFFFF,stroke-width:2px,font-size:14px,font-weight:bold;
    classDef platform fill:#334155,stroke:#CBD5E1,color:#FFFFFF,stroke-width:2px,font-size:14px,font-weight:bold;

    class UI frontend;
    class API backend;
    class SVC,DB intelligence;
    class CTRL controls;
    class GATE decision;
    class TOOL,TOOL_RESULT tools;
    class EVAL,MEMORY,GUARD quality;
    class DEPLOY platform;
    linkStyle default stroke:#AAB6C5,stroke-width:1.7px;
```


---

## 🏅 Certifications & Professional Learning

### AWS & Cloud

| Credential | Issuer | Date / Result |
|---|---|---|
| **AWS Certified AI Practitioner — AIF-C01** | Amazon Web Services | **Completed**, as stated in my certification record |
| **AWS Certified Cloud Practitioner — CLF-C02** | Amazon Web Services | **Completed**, as stated in my certification record |
| **AWS Solutions Architect – FutureSkills Prime** | FutureSkills Prime | **Gold Category · 95/100 · Issued October 2026** · Credential ID: `FSP/2026/10/10465223` |
| **AWS Academy Graduate — Generative AI Foundations** | CT University AWS Academy | **12-hour training · Issued 27 November 2026** · [Verified Credly badge](https://www.credly.com/badges/669b1878-83a8-45e2-a6a8-7a7ab3ff6a00/public_url) |

> The FutureSkills Prime AWS Solutions Architect credential and the AWS Academy Generative AI Foundations badge are listed separately from AWS certification exams. The AIF-C01 and CLF-C02 entries are included as completed, as you specified; add their individual verification links when available.

### Google Cloud & Generative AI

| Credential / Learning Badge | Issuer | Date / Credential ID |
|---|---|---|
| **Orchestrate Multi-agent Workflows with Gemini Enterprise** | Google Cloud Skills Boost | Issued September 2026 |
| **Introduction to AI Agents** | Google | Issued September 2026 · ID: `27530407` |
| **Introduction to Generative AI** | Google | Issued June 2026 · ID: `24754967` |
| **Introduction to Responsible AI** | Google | Issued June 2026 · ID: `24756158` |
| **Introduction to Large Language Models** | Google | Issued October 2024 · ID: `12354999` |

### AI, Cybersecurity & Identity Security

| Credential | Issuer | Date / Credential ID |
|---|---|---|
| **AI and Cybersecurity Awareness — AI for All** | TCS iON · MPIT–CoE / TCS Foundation | Issued September 2026 · ID: `277082-27310132-1016` |
| **Identity Security for the AI Age** | Saviynt | Issued December 2025 · Expires December 2027 · ID: `171072252` |
| **Machine Learning with AI** | Internshala Trainings | 8-week programme · **92% score**, as provided in programme details |
| **Data Science / Machine Learning learning programmes** | IBM · YBI Foundation | Internship-based practical learning, 2024 |

---

## 🎓 Education & Academic Highlights

**Bachelor of Technology (B.Tech) — Computer Science & Engineering (Data Science & AI)**  
Shri Ramswaroop Memorial College of Engineering & Management (SRMCEM), Lucknow · Dr. A.P.J. Abdul Kalam Technical University (AKTU)  
**2022–2026 · First Division with Distinction**

- Academic branch topper in two consecutive academic years, as provided in my academic profile.
- **Best B.Tech Project – First Prize / Gold Medal** for ECHO — Smart Virtual Eco-Herbal Garden.
- Research presentation at **IIT Roorkee Conference 2025**.

---

## 📈 My AI Engineering Journey

The journey below represents the progression I follow—from analytical foundations and predictive modelling to intelligent, tool-connected and production-oriented AI systems.

```mermaid
flowchart TB
    A["01 · 📊 DATA ANALYTICS<br/>Python · SQL · EDA · BI"]
    B["02 · 🧠 MACHINE LEARNING<br/>Feature Engineering · Training · Evaluation"]
    C["03 · 🔬 DEEP LEARNING<br/>Neural Networks · NLP · Computer Vision"]
    D["04 · ✨ GENERATIVE AI<br/>LLMs · Foundation Models · Prompt Engineering"]
    E["05 · 🔎 RAG SYSTEMS<br/>Embeddings · Vector Search · Grounded Generation"]
    F["06 · 🤖 AGENTIC AI<br/>Planning · Tool Calling · Memory · MCP"]
    G["07 · 🧩 MULTI-AGENT SYSTEMS<br/>Coordination · Routing · Orchestration"]
    H["08 · 👁️ MULTIMODAL AI<br/>Text · Image · Audio · Video"]
    I["09 · 🚀 PRODUCTION AI ENGINEERING<br/>APIs · Security · Evaluation · Deployment"]

    A --> B --> C --> D --> E --> F --> G --> H --> I

    classDef foundation fill:#0B4A6E,stroke:#38BDF8,color:#FFFFFF,stroke-width:2px,font-size:15px,font-weight:bold;
    classDef ml fill:#164E63,stroke:#22D3EE,color:#FFFFFF,stroke-width:2px,font-size:15px,font-weight:bold;
    classDef generative fill:#312E81,stroke:#A5B4FC,color:#FFFFFF,stroke-width:2px,font-size:15px,font-weight:bold;
    classDef retrieval fill:#4C1D95,stroke:#C4B5FD,color:#FFFFFF,stroke-width:2px,font-size:15px,font-weight:bold;
    classDef agentic fill:#5B21B6,stroke:#DDD6FE,color:#FFFFFF,stroke-width:2px,font-size:15px,font-weight:bold;
    classDef production fill:#14532D,stroke:#86EFAC,color:#FFFFFF,stroke-width:2px,font-size:15px,font-weight:bold;

    class A foundation;
    class B,C ml;
    class D generative;
    class E retrieval;
    class F,G,H agentic;
    class I production;
    linkStyle default stroke:#AAB6C5,stroke-width:1.8px;
```

**Engineering goal:** build AI systems that are **useful, measurable, secure, deployable and maintainable**—not just impressive demos.

---

## 🏆 Achievements & Community

- **Best B.Tech Project – First Prize / Gold Medal** for ECHO — Smart Virtual Eco-Herbal Garden.
- **Academic Branch Topper** for two consecutive academic years.
- **IIT Roorkee Conference 2025** — research presentation.
- **Open-source contribution:** OpenPrinting (as listed in my existing profile).
- **Technical community:** knowledge-sharing sessions, technical presentations and open-source learning activities.

---

## 🔭 Currently Exploring

**Advanced RAG and retrieval evaluation · Agentic AI design patterns · MCP and tool-connected systems · Multi-agent orchestration · LLM evaluation and observability · Multimodal AI · Secure AI APIs · Cloud-native deployment · AI system design · Responsible AI**

---

## 💬 Ask Me About

**Python · SQL · Data Science · Machine Learning · Deep Learning · NLP · Computer Vision · Generative AI · LLMs · RAG · LangChain · LangGraph · AI Agents · MCP · Vector Databases · FastAPI · Flask · Django · AWS · Google Cloud · IBM watsonx · Microsoft Azure · Docker · Power BI**

---

## 📊 GitHub Analytics

<div align="center">

<img height="180" src="https://github-readme-stats.vercel.app/api?username=PANKAJ955956&show_icons=true&theme=transparent&hide_border=true&rank_icon=github&include_all_commits=true&custom_title=Pankaj%20Kumar%27s%20GitHub%20Stats" alt="GitHub statistics" />
<img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=PANKAJ955956&layout=compact&theme=transparent&hide_border=true&langs_count=10&custom_title=Most%20Used%20Languages" alt="Most used languages" />

<br />

<img src="https://streak-stats.demolab.com?user=PANKAJ955956&theme=transparent&hide_border=true&mode=weekly" alt="GitHub contribution streak" />

</div>

---

## 🐍 Contribution Activity

<div align="center">
  <a href="https://github.com/PANKAJ955956">
    <img src="https://raw.githubusercontent.com/PANKAJ955956/PANKAJ955956/output/github-contribution-grid-snake.svg" width="100%" alt="GitHub contribution animation" />
  </a>
</div>

---

## 🤝 Let’s Connect

<div align="center">

<a href="https://pankaj955956.github.io/Pankaj_Kumar-AI_ENGINEER__PORTFOLIO/"><img src="https://img.shields.io/badge/Portfolio-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/pankaj-kumar-ds/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://github.com/PANKAJ955956"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
<a href="https://leetcode.com/u/PankajKumar_DS/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
<a href="mailto:pankaj955956@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

<br /><br />

### 🚀 From data foundations to intelligent products — engineering AI that solves real problems.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0ea5e9,50:4f46e5,100:7c3aed&height=130&section=footer" alt="Profile footer" />

</div>
