<!--
  GitHub Profile README — Pankaj Kumar
  Replace this file with the contents of your profile repository's README.md.
  Technology badges use Shields.io + Simple Icons (official brand marks where available).
  Keep certification names/statuses aligned with the credentials you can verify publicly.
--><div align="center"><h1><strong><span style="font-family: 'Times New Roman', Times, serif;">PANKAJ KUMAR</span></strong></h1><h3>AI / ML ENGINEER · GENERATIVE AI · AGENTIC AI · DATA SCIENCE</h3><p><strong>Building intelligent systems from data to deployment.</strong></p><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=22&duration=2600&pause=800&color=38BDF8&center=true&vCenter=true&width=950&lines=AI%2FML+ENGINEERING+%7C+DATA+SCIENCE;GENERATIVE+AI+%7C+LLMs+%7C+RAG;AGENTIC+AI+%7C+MULTI-AGENT+SYSTEMS;MACHINE+LEARNING+%7C+DEEP+LEARNING;PYTHON+%7C+FASTAPI+%7C+DOCKER+%7C+CLOUD;DESIGNING+RELIABLE%2C+DEPLOYABLE+AI+PRODUCTS" alt="AI engineering focus" /><p>
  <a href="https://pankaj955956.github.io/Pankaj_Kumar-AI_ENGINEER__PORTFOLIO/"><img src="https://img.shields.io/badge/PORTFOLIO-Explore-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/pankaj-kumar-ds/"><img src="https://img.shields.io/badge/LINKEDIN-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/PANKAJ955956"><img src="https://img.shields.io/badge/GITHUB-Repositories-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://leetcode.com/u/PankajKumar_DS/"><img src="https://img.shields.io/badge/LEETCODE-Practice-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
  <a href="mailto:pankaj955956@gmail.com"><img src="https://img.shields.io/badge/EMAIL-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p><p>
  <img src="https://komarev.com/ghpvc/?username=PANKAJ955956&style=flat-square&color=0EA5E9&label=PROFILE+VIEWS" alt="Profile views" />
  <img src="https://img.shields.io/github/followers/PANKAJ955956?style=flat-square&label=FOLLOWERS" alt="GitHub followers" />
  <img src="https://img.shields.io/github/stars/PANKAJ955956?style=flat-square&label=PROFILE+STARS" alt="GitHub stars" />
</p></div>👨‍💻 Professional Profile
I’m Pankaj Kumar, an AI / ML Engineer and B.Tech graduate in Computer Science & Engineering (Data Science & AI). I work across the applied AI lifecycle: understanding a problem, preparing data, developing models, integrating language models and retrieval, building application interfaces and APIs, and preparing solutions for deployment.

My experience spans AI/ML engineering, data science, analytics, full-stack application development and technical knowledge sharing through internships, training programmes and project-based work from 2024 onward. I focus on practical engineering: clear problem definitions, reproducible workflows, measurable evaluation, maintainable code and useful user-facing outcomes.

Core engineering areas
- Artificial Intelligence: Machine Learning, Deep Learning, NLP, Computer Vision and predictive modelling.
- Generative AI: LLM applications, prompt engineering, embeddings, RAG, semantic search and response evaluation.
- Agentic AI: LangChain, LangGraph, tool calling, workflow orchestration, memory patterns and MCP concepts.
- Data Science & Analytics: Python, SQL, data cleaning, EDA, feature engineering, visualisation and business-focused insights.
- AI Application Engineering: FastAPI, Flask, Django, Streamlit, React, REST APIs and database integration.
- Cloud & Delivery: AWS, Google Cloud, IBM Cloud / watsonx exposure, Microsoft Azure concepts, Docker and Git-based workflows.
Professional positioning: Applied AI/ML and data-focused project experience across internships and engineering projects (2024–present). This is a project-and-internship timeline, not a claim of two years in a single full-time industry role.

⚡ What I Build — End-to-End AI Product Architecture
I approach an AI product as a complete engineering system—not only a model or a prompt. The architecture below shows how data, retrieval, agents and multimodal capabilities connect to application, platform and deployment layers.
```mermaid
flowchart TB
    PRODUCT(["🚀 AI PRODUCT<br/>AI application · Website · Enterprise tool"])

    subgraph INTELLIGENCE["INTELLIGENCE & ORCHESTRATION LAYER"]
      direction LR
      RAG["🔎 RAG ENGINE<br/>Ingest · Parse · Chunk<br/>Embed · Index · Retrieve<br/>Grounded generation"]
      AGENT["🤖 AGENTIC SYSTEMS<br/>Plan · Reason · Route<br/>Tools / APIs / MCP<br/>Memory · Execute · Evaluate"]
      MULTI["👁️ MULTIMODAL AI<br/>Text · Image · Audio<br/>Video · Vision<br/>Model orchestration"]
    end

    subgraph ENGINEERING["AI APPLICATION & ENGINEERING LAYER"]
      direction LR
      MODEL["🧠 MODEL LAYER<br/>ML · DL · LLMs<br/>Inference · Evaluation"]
      API["⚙️ APPLICATION LAYER<br/>Python · FastAPI · Flask<br/>Django · REST APIs"]
      DATA["🗄️ DATA LAYER<br/>SQL · NoSQL · Vector DB<br/>Cache · Data pipelines"]
    end

    subgraph DELIVERY["PLATFORM, DELIVERY & INSIGHTS"]
      direction LR
      DEPLOY["☁️ CLOUD & DEPLOYMENT<br/>Docker · AWS · GCP<br/>IBM Cloud · Azure"]
      OBS["📈 QUALITY & OBSERVABILITY<br/>Testing · Evaluation<br/>Logging · Monitoring"]
      ANALYTICS["📊 DATA & BUSINESS INSIGHTS<br/>SQL · BI · EDA<br/>Metrics · Reporting"]
    end

    PRODUCT --> INTELLIGENCE
    RAG --> MODEL
    AGENT --> MODEL
    MULTI --> MODEL
    MODEL --> API
    API <--> DATA
    API --> DELIVERY
    DATA --> ANALYTICS
    DEPLOY <--> OBS

    classDef product fill:#102A43,stroke:#38BDF8,color:#F8FAFC,stroke-width:2px;
    classDef intelligence fill:#172554,stroke:#818CF8,color:#F8FAFC,stroke-width:1.5px;
    classDef engineering fill:#12352B,stroke:#34D399,color:#F8FAFC,stroke-width:1.5px;
    classDef delivery fill:#3B2A14,stroke:#FBBF24,color:#F8FAFC,stroke-width:1.5px;
    class PRODUCT product;
    class RAG,AGENT,MULTI intelligence;
    class MODEL,API,DATA engineering;
    class DEPLOY,OBS,ANALYTICS delivery;
```
Engineering principles
Layer	What matters in a production-minded implementation
Problem framing	User needs, business objective, scope, constraints and success metrics
Data foundation	Data quality, validation, preprocessing, lineage and reproducibility
Model intelligence	Baselines, model selection, evaluation, error analysis and responsible use
GenAI / RAG	Retrieval quality, grounded answers, context design, citations and evaluation
Agent workflows	Tool permissions, bounded actions, state, memory, tracing and failure handling
Application layer	API contracts, authentication, input validation, database design and UX
Delivery	Containerisation, configuration, secrets management, testing and monitoring


🧰 AI Engineering Stack — Technology Logos
The badges below use technology logos and brand colours where Simple Icons provides an official mark. Conceptual areas such as RAG, MCP and Agentic AI are shown as labelled badges because they are engineering patterns rather than single vendor products.
1. Programming, GenAI, LLMs & Agentic AI
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI" />
  <img src="https://img.shields.io/badge/Google_Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini" />
  <img src="https://img.shields.io/badge/Anthropic-191919?style=for-the-badge&logo=anthropic&logoColor=white" alt="Anthropic" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" />
  <img src="https://img.shields.io/badge/LangGraph-111827?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/Meta_Llama-0467DF?style=for-the-badge&logo=meta&logoColor=white" alt="Meta Llama" />
</p><p>
  <img src="https://img.shields.io/badge/GENERATIVE_AI-7C3AED?style=for-the-badge" alt="Generative AI" />
  <img src="https://img.shields.io/badge/LLM_APPLICATIONS-2563EB?style=for-the-badge" alt="LLM Applications" />
  <img src="https://img.shields.io/badge/RAG-0891B2?style=for-the-badge" alt="RAG" />
  <img src="https://img.shields.io/badge/AGENTIC_AI-DB2777?style=for-the-badge" alt="Agentic AI" />
  <img src="https://img.shields.io/badge/MULTI--AGENT_SYSTEMS-9333EA?style=for-the-badge" alt="Multi-agent systems" />
  <img src="https://img.shields.io/badge/MCP-475569?style=for-the-badge" alt="Model Context Protocol" />
  <img src="https://img.shields.io/badge/PROMPT_ENGINEERING-C026D3?style=for-the-badge" alt="Prompt engineering" />
</p>2. Retrieval, Embeddings & Vector Search
<p>
  <img src="https://img.shields.io/badge/FAISS-16A34A?style=for-the-badge" alt="FAISS" />
  <img src="https://img.shields.io/badge/ChromaDB-7C3AED?style=for-the-badge" alt="ChromaDB" />
  <img src="https://img.shields.io/badge/Sentence_Transformers-334155?style=for-the-badge" alt="Sentence Transformers" />
  <img src="https://img.shields.io/badge/EMBEDDINGS-0284C7?style=for-the-badge" alt="Embeddings" />
  <img src="https://img.shields.io/badge/SEMANTIC_SEARCH-EA580C?style=for-the-badge" alt="Semantic search" />
  <img src="https://img.shields.io/badge/VECTOR_SEARCH-0F766E?style=for-the-badge" alt="Vector search" />
</p>3. Machine Learning, Deep Learning, NLP & Computer Vision
<p>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn" />
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/YOLOv8-111827?style=for-the-badge" alt="YOLOv8" />
  <img src="https://img.shields.io/badge/NLP-0EA5E9?style=for-the-badge" alt="NLP" />
  <img src="https://img.shields.io/badge/COMPUTER_VISION-7C2D12?style=for-the-badge" alt="Computer Vision" />
</p>4. Backend, Full-Stack Development, APIs & Databases
<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
</p><p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/REST_APIs-0EA5E9?style=for-the-badge" alt="REST APIs" />
</p>5. Cloud Platforms, AI Services & DevOps
<p>
  <img src="https://img.shields.io/badge/Amazon_Web_Services-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" alt="Amazon Web Services" />
  <img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Google Cloud" />
  <img src="https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Microsoft Azure" />
  <img src="https://img.shields.io/badge/IBM_Cloud-052FAD?style=for-the-badge&logo=ibmcloud&logoColor=white" alt="IBM Cloud" />
  <img src="https://img.shields.io/badge/IBM_watsonx-1261FE?style=for-the-badge&logo=ibm&logoColor=white" alt="IBM watsonx" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
</p>6. Data Science, Big Data Fundamentals & Business Analytics
<p>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/SQL-336791?style=for-the-badge" alt="SQL" />
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=111111" alt="Power BI" />
  <img src="https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white" alt="Tableau" />
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge" alt="Matplotlib" />
  <img src="https://img.shields.io/badge/Seaborn-76B7B2?style=for-the-badge" alt="Seaborn" />
</p><p>
  <img src="https://img.shields.io/badge/DATA_CLEANING-0F766E?style=for-the-badge" alt="Data cleaning" />
  <img src="https://img.shields.io/badge/ETL_&_DATA_PREPARATION-0369A1?style=for-the-badge" alt="ETL and data preparation" />
  <img src="https://img.shields.io/badge/EDA-7C3AED?style=for-the-badge" alt="Exploratory data analysis" />
  <img src="https://img.shields.io/badge/BIG_DATA_FUNDAMENTALS-475569?style=for-the-badge" alt="Big Data fundamentals" />
  <img src="https://img.shields.io/badge/BUSINESS_ANALYTICS-B45309?style=for-the-badge" alt="Business analytics" />
</p>🏢 Professional Experience & Applied Project Work
AI/ML Engineer Intern — TheSmartBridge
May 2026 – Present · Noida, Uttar Pradesh, India · On-site
- Develop Python-based AI/ML solutions for practical use cases, from data preparation and feature engineering to model training, evaluation and application integration.
- Build Generative AI prototypes and applications using LLMs, prompt engineering, retrieval-augmented generation, LangChain and LangGraph patterns.
- Implement AI workflows involving embeddings, vector search, retrieval, REST APIs and database-backed application components.
- Contribute to full-stack AI proof of concepts using frameworks such as FastAPI, Flask, Django and Streamlit, with modern web technologies where required.
- Collaborate on technical problem-solving, project documentation, demonstrations, knowledge-transfer sessions and learner mentoring.
- Work across AI/ML, GenAI, agentic workflow concepts, cloud learning and deployment-oriented engineering tasks.
Focus areas: Python · Machine Learning · Generative AI · LLMs · RAG · LangChain · LangGraph · APIs · Databases · Technical mentoring
Data Analyst Intern — Labmentix Private Limited
August 2025 – December 2025 · Remote
- Prepared and analysed structured datasets using Python, SQL and Pandas, applying data cleaning and validation techniques.
- Performed exploratory data analysis, feature preparation and visualisation to identify trends, patterns and data-quality issues.
- Applied machine-learning and predictive-modelling approaches to project-based business problems.
- Developed analytical summaries and visual outputs to communicate findings and support data-informed decisions.
- Worked through analytical tasks spanning data preparation, model experimentation and interpretation of results.
Focus areas: Python · SQL · Pandas · EDA · Data Visualisation · Machine Learning · Analytical Reporting
Web Development Intern — IBM–NASSCOM Project-Based Experiential Learning (PBEL)
July 2025 – August 2025 · Remote, India
- Completed 60+ hours of industry-oriented experiential learning through the IBM–NASSCOM PBEL programme.
- Designed and developed an Advanced Weather Web Application using HTML, CSS, JavaScript, Node.js, MongoDB and REST APIs.
- Integrated live weather data and responsive interface components to deliver an interactive application experience.
- Applied collaborative project practices and gained exposure to deployment workflows and full-stack application development.
Focus areas: HTML · CSS · JavaScript · Node.js · MongoDB · REST APIs · Full-Stack Development
AI/ML Intern — Internshala
January 2025 – June 2025 · Noida, Uttar Pradesh, India · Remote
- Applied Python and machine-learning methods to practical, data-driven assignments and project work.
- Performed data preprocessing, exploratory analysis, feature engineering and model evaluation.
- Worked with supervised and unsupervised learning methods, including regression, classification and clustering concepts.
- Used SQL and visualisation tools, including Power BI, to analyse data and communicate results.
- Completed the Machine Learning with AI training track with a 92% assessment score (as provided in the programme details).
Focus areas: Python · Machine Learning · Data Analytics · SQL · Power BI · Model Evaluation
Data Science & AI/ML Intern — YBI Foundation
July 2024 – December 2024 · Lucknow, Uttar Pradesh, India · On-site
- Worked on data-science and machine-learning assignments involving real-world datasets and practical problem statements.
- Applied data preprocessing, exploratory data analysis, visualisation and feature-engineering workflows using Python.
- Developed and evaluated predictive models to explore data-driven solutions.
- Strengthened analytical thinking, model interpretation and structured problem-solving through project-based work.
Focus areas: Python · Data Science · Machine Learning · Data Visualisation · Predictive Modelling
Machine Learning Intern — IBM
September 2024 – October 2024 · Lucknow, Uttar Pradesh, India · Hybrid
- Developed and evaluated machine-learning models using Python and Scikit-learn for predictive tasks.
- Used Pandas, Matplotlib and Seaborn for data wrangling, exploratory analysis and visualisation.
- Applied feature preparation and model experimentation to understand and improve predictive performance.
- Explored machine-learning workflow automation and model-deployment concepts through guided practical work.
Focus areas: Python · Scikit-learn · Pandas · SQL · Data Wrangling · Machine Learning
📊 Data Science, Analytics & Big Data-Oriented Workflows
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
Experience areas: data cleaning · EDA · SQL analysis · feature engineering · predictive modelling · data visualisation · dashboard-oriented reporting · data-to-AI application workflows.

Big Data note: My profile includes Big Data fundamentals and exposure to data-processing concepts. I do not label distributed Spark/Hadoop production delivery as professional experience unless there is a specific project or credential to substantiate it.
🚀 Selected AI & Software Projects
These are selected projects and repositories from my engineering portfolio. The descriptions focus on the problem area and technical implementation rather than claiming unverified production scale.
Project	Engineering scope	Repository / Demo
ECHO — Smart Virtual Eco-Herbal Garden	AI-enabled herbal knowledge platform; plant recognition, digital herbal information and full-stack application development.	Repository · Live project
AI-Powered Customer Support Copilot	Enterprise-oriented support assistant using RAG, LLM integration, retrieval and conversation context.	Repository
ResearchMind AI	Research workflow using document analysis, retrieval and coordinated AI-assisted research tasks.	Repository
QuizGen AI	Converts learning documents into topic-aware quizzes with a retrieval-grounded generation workflow.	Repository
Multimodal Misinformation News Detector	Combines text analysis and image intelligence for misinformation-oriented classification experiments.	Repository
Intelligent Video Analytics System	Computer-vision project focused on video analysis and monitoring use cases.	Repository


🏆 Flagship Project — ECHO
ECHO — Smart Virtual Eco-Herbal Garden brings together AI-enabled plant recognition and a digital herbal knowledge experience. The project received the Best B.Tech Project – First Prize / Gold Medal recognition, as provided in my academic profile. Research related to the project was also presented at the IIT Roorkee Conference 2025.
- AI / Vision: YOLOv8-based plant-recognition component.
- Application: Full-stack web experience for exploring herbal knowledge.
- Engineering: React / Next.js ecosystem, backend services and database integration.
- Project links: Live application · GitHub repository
🧩 Reference AI System Workflows
Retrieval-Augmented Generation (RAG)
```mermaid
flowchart LR
    A["📄 Documents / Data"] --> B["Ingestion & Parsing"]
    B --> C["Chunking & Metadata"]
    C --> D["Embedding Model"]
    D --> E[("Vector Store")]
    Q["👤 User Query"] --> QE["Query Processing"]
    QE --> E
    E --> R["Relevant Context"]
    R --> L["LLM Generation"]
    L --> V["Grounding / Validation"]
    V --> O["✅ Answer + Sources"]
    classDef source fill:#0C4A6E,stroke:#38BDF8,color:#fff;
    classDef retrieval fill:#164E63,stroke:#22D3EE,color:#fff;
    classDef generation fill:#4C1D95,stroke:#C4B5FD,color:#fff;
    class A,Q source;
    class B,C,D,E,QE,R retrieval;
    class L,V,O generation;
```
Agentic AI & Tool-Orchestrated Workflows
```mermaid
flowchart TD
    U["🎯 User Goal"] --> P["Planner / Orchestrator"]
    P --> A["Agent Reasoning"]
    A --> D{"Tool required?"}
    D -->|Yes| T["Tool / API / MCP Server"]
    T --> G["Tool Result + State"]
    G --> A
    D -->|No| M["Context & Memory Check"]
    M --> E["Evaluation / Guardrails"]
    E --> F["✅ Final Output"]
    classDef input fill:#0C4A6E,stroke:#38BDF8,color:#fff;
    classDef agent fill:#4C1D95,stroke:#C4B5FD,color:#fff;
    classDef tool fill:#164E63,stroke:#22D3EE,color:#fff;
    classDef output fill:#365314,stroke:#A3E635,color:#fff;
    class U input;
    class P,A,D,M,E agent;
    class T,G tool;
    class F output;
```
Full-Stack AI Application Delivery
```mermaid
flowchart TB
    UI["🌐 User Interface<br/>React · Streamlit"] --> API["⚙️ Backend API<br/>FastAPI · Flask · Django"]
    API --> SVC["🧠 AI Services<br/>ML · LLM · RAG · Agents"]
    SVC <--> DB[("🗄️ Data Stores<br/>SQL · NoSQL · Vector DB")]
    API --> AUTH["🔐 Application Controls<br/>Validation · Auth · Permissions"]
    SVC --> EVAL["🧪 Evaluation & Testing"]
    AUTH --> DEP["☁️ Container / Cloud Delivery<br/>Docker · AWS · GCP · IBM · Azure"]
    EVAL --> DEP
    classDef frontend fill:#0C4A6E,stroke:#38BDF8,color:#fff;
    classDef backend fill:#164E63,stroke:#22D3EE,color:#fff;
    classDef intelligence fill:#4C1D95,stroke:#C4B5FD,color:#fff;
    classDef platform fill:#3F3F46,stroke:#A1A1AA,color:#fff;
    class UI frontend;
    class API,AUTH backend;
    class SVC,DB,EVAL intelligence;
    class DEP platform;
```
🏅 Certifications & Professional Learning
AWS & Cloud
Credential	Issuer	Date / Result
AWS Certified AI Practitioner — AIF-C01	Amazon Web Services	Completed, as stated in my certification record
AWS Certified Cloud Practitioner — CLF-C02	Amazon Web Services	Completed, as stated in my certification record
AWS Solutions Architect – FutureSkills Prime	FutureSkills Prime	Gold Category · 95/100 · Issued October 2026 · Credential ID: FSP/2026/10/10465223
AWS Academy Graduate — Generative AI Foundations	CT University AWS Academy	12-hour training · Issued 27 November 2026 · Verified Credly badge


The FutureSkills Prime AWS Solutions Architect credential and the AWS Academy Generative AI Foundations badge are listed separately from AWS certification exams. The AIF-C01 and CLF-C02 entries are included as completed, as you specified; add their individual verification links when available.

Google Cloud & Generative AI
Credential / Learning Badge	Issuer	Date / Credential ID
Orchestrate Multi-agent Workflows with Gemini Enterprise	Google Cloud Skills Boost	Issued September 2026
Introduction to AI Agents	Google	Issued September 2026 · ID: 27530407
Introduction to Generative AI	Google	Issued June 2026 · ID: 24754967
Introduction to Responsible AI	Google	Issued June 2026 · ID: 24756158
Introduction to Large Language Models	Google	Issued October 2024 · ID: 12354999


AI, Cybersecurity & Identity Security
Credential	Issuer	Date / Credential ID
AI and Cybersecurity Awareness — AI for All	TCS iON · MPIT–CoE / TCS Foundation	Issued September 2026 · ID: 277082-27310132-1016
Identity Security for the AI Age	Saviynt	Issued December 2025 · Expires December 2027 · ID: 171072252
Machine Learning with AI	Internshala Trainings	8-week programme · 92% score, as provided in programme details
Data Science / Machine Learning learning programmes	IBM · YBI Foundation	Internship-based practical learning, 2024


🎓 Education & Academic Highlights
Bachelor of Technology (B.Tech) — Computer Science & Engineering (Data Science & AI)
Shri Ramswaroop Memorial College of Engineering & Management (SRMCEM), Lucknow · Dr. A.P.J. Abdul Kalam Technical University (AKTU)
2022–2026 · First Division with Distinction
- Academic branch topper in two consecutive academic years, as provided in my academic profile.
- Best B.Tech Project – First Prize / Gold Medal for ECHO — Smart Virtual Eco-Herbal Garden.
- Research presentation at IIT Roorkee Conference 2025.
📈 My AI Engineering Journey
The journey below represents the development path I follow—from data foundations and predictive modelling to LLM-powered, agentic and production-oriented AI systems.
```mermaid
flowchart TB
    A(["📊 DATA ANALYTICS<br/>SQL · Python · EDA · BI"])
    B(["🧠 MACHINE LEARNING<br/>Features · Training · Evaluation"])
    C(["🔬 DEEP LEARNING<br/>Neural Networks · NLP · Vision"])
    D(["✨ GENERATIVE AI<br/>Foundation Models · Prompting"])
    E(["🔎 RAG SYSTEMS<br/>Embeddings · Retrieval · Grounding"])
    F(["🤖 AGENTIC AI<br/>Planning · Tools · Memory"])
    G(["🧩 MULTI-AGENT SYSTEMS<br/>Coordination · Orchestration"])
    H(["👁️ MULTIMODAL AI<br/>Text · Image · Audio · Video"])
    I(["🚀 PRODUCTION AI ENGINEERING<br/>APIs · Security · Evaluation · Deployment"])

    A --> B --> C --> D --> E --> F --> G --> H --> I

    classDef foundation fill:#0C4A6E,stroke:#38BDF8,color:#fff,stroke-width:2px;
    classDef intelligence fill:#312E81,stroke:#A5B4FC,color:#fff,stroke-width:2px;
    classDef advanced fill:#581C87,stroke:#D8B4FE,color:#fff,stroke-width:2px;
    classDef production fill:#14532D,stroke:#86EFAC,color:#fff,stroke-width:2px;
    class A,B foundation;
    class C,D,E intelligence;
    class F,G,H advanced;
    class I production;
```
Engineering goal: build AI systems that are useful, measurable, secure, deployable and maintainable—not just impressive demos.
🏆 Achievements & Community
- Best B.Tech Project – First Prize / Gold Medal for ECHO — Smart Virtual Eco-Herbal Garden.
- Academic Branch Topper for two consecutive academic years.
- IIT Roorkee Conference 2025 — research presentation.
- Open-source contribution: OpenPrinting (as listed in my existing profile).
- Technical community: knowledge-sharing sessions, technical presentations and open-source learning activities.
🔭 Currently Exploring
Advanced RAG and retrieval evaluation · Agentic AI design patterns · MCP and tool-connected systems · Multi-agent orchestration · LLM evaluation and observability · Multimodal AI · Secure AI APIs · Cloud-native deployment · AI system design · Responsible AI
💬 Ask Me About
Python · SQL · Data Science · Machine Learning · Deep Learning · NLP · Computer Vision · Generative AI · LLMs · RAG · LangChain · LangGraph · AI Agents · MCP · Vector Databases · FastAPI · Flask · Django · AWS · Google Cloud · IBM watsonx · Microsoft Azure · Docker · Power BI
📊 GitHub Analytics
<div align="center"><img height="180" src="https://github-readme-stats.vercel.app/api?username=PANKAJ955956&show_icons=true&theme=transparent&hide_border=true&rank_icon=github&include_all_commits=true&custom_title=Pankaj%20Kumar%27s%20GitHub%20Stats" alt="GitHub statistics" />
<img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=PANKAJ955956&layout=compact&theme=transparent&hide_border=true&langs_count=10&custom_title=Most%20Used%20Languages" alt="Most used languages" />
<img src="https://streak-stats.demolab.com?user=PANKAJ955956&theme=transparent&hide_border=true&mode=weekly" alt="GitHub contribution streak" /></div>🐍 Contribution Activity
<div align="center">
  <a href="https://github.com/PANKAJ955956">
    <img src="https://raw.githubusercontent.com/PANKAJ955956/PANKAJ955956/output/github-contribution-grid-snake.svg" width="100%" alt="GitHub contribution animation" />
  </a>
</div>🤝 Let’s Connect
<div align="center"><a href="https://pankaj955956.github.io/Pankaj_Kumar-AI_ENGINEER__PORTFOLIO/"><img src="https://img.shields.io/badge/Portfolio-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/pankaj-kumar-ds/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://github.com/PANKAJ955956"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
<a href="https://leetcode.com/u/PankajKumar_DS/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
<a href="mailto:pankaj955956@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>



🚀 From data foundations to intelligent products — engineering AI that solves real problems.
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0ea5e9,50:4f46e5,100:7c3aed&height=130&section=footer" alt="Profile footer" /></div>
