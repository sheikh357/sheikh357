# Muhammad Younas Sohail

**AI engineering · Data science · Cloud infrastructure**

I build retrieval systems, train machine learning models and test how applications handle sensitive data. My current interests include agentic AI, retrieval-augmented generation and MLOps.

[LinkedIn](https://www.linkedin.com/in/muhammad-younas-sohail-b5a753225/) · [Project portfolio](#projects)

## Featured work

### [Faisal Textiles — Azure industrial IoT machine health monitoring](https://github.com/sheikh357/faisal-textiles-azure-iot)

In a simulated manufacturing lab during my PSEB cloud infrastructure training, I connected two independently authenticated looms to Azure IoT Hub and processed their telemetry with Stream Analytics. I verified 20 readings, 15 one-minute Cosmos DB aggregation records, six above-threshold readings across five affected windows, and automated Gmail alerts through Logic Apps. Repeated blob notifications highlighted the importance of event-level deduplication in production streaming systems.

[Architecture](https://github.com/sheikh357/faisal-textiles-azure-iot/blob/main/architecture/architecture.png) · [Implementation](https://github.com/sheikh357/faisal-textiles-azure-iot/blob/main/docs/reproduction.md) · [Test evidence](https://github.com/sheikh357/faisal-textiles-azure-iot/tree/main/evidence) · [Stream Analytics SQL](https://github.com/sheikh357/faisal-textiles-azure-iot/blob/main/queries/stream-analytics.sql) · [LinkedIn showcase](https://www.linkedin.com/feed/update/urn:li:activity:7544805793175617537/)

### [ShopBazaar — Azure autoscaling web tier](https://github.com/sheikh357/shopbazaar-azure-autoscaling)

In a simulated e-commerce lab during my PSEB cloud infrastructure training, I built a zone-distributed web tier with Application Gateway WAF v2 and private VM Scale Sets. A 166,135-request HTTP load test returned zero failures; a separate controlled CPU workload verified reactive scaling from 2 to 4 and back to 2 instances within a four-vCPU quota. The lab was decommissioned after evidence capture.

[Architecture](https://github.com/sheikh357/shopbazaar-azure-autoscaling/blob/main/architecture/shopbazaar-architecture.png) · [Implementation](https://github.com/sheikh357/shopbazaar-azure-autoscaling/blob/main/docs/implementation.md) · [Test evidence](https://github.com/sheikh357/shopbazaar-azure-autoscaling/blob/main/docs/validation.md) · [LinkedIn showcase](https://www.linkedin.com/feed/update/urn:li:activity:7544296174330073089/)

### [CareWell — Azure medical records vault](https://github.com/sheikh357/azure-healthcare-secure-medical-records-vault)

In a simulated hospital lab, I tested whether a finalized report could be deleted and whether a working report could be recovered. Azure blocked the deletion, and I restored an earlier version of the working file.

[Architecture](https://github.com/sheikh357/azure-healthcare-secure-medical-records-vault/blob/main/architecture/design.md) · [Test evidence](https://github.com/sheikh357/azure-healthcare-secure-medical-records-vault/tree/main/screenshots) · [Case study](https://github.com/sheikh357/azure-healthcare-secure-medical-records-vault/blob/main/docs/Case-study.pdf)

### [NovaBank — Azure multi-region secure network](https://github.com/sheikh357/novabank-azure-hub-spoke)

In a simulated banking lab during my PSEB cloud infrastructure training, I deployed a West US hub and private workloads in Germany West Central and Japan East. I validated firewall-controlled HTTPS, blocked inter-spoke SSH, and analyzed 250 structured firewall log records. The lab was decommissioned after evidence capture.

[Architecture](https://github.com/sheikh357/novabank-azure-hub-spoke/blob/main/architecture/novabank-architecture.png) · [Implementation](https://github.com/sheikh357/novabank-azure-hub-spoke/blob/main/docs/implementation.md) · [Test evidence](https://github.com/sheikh357/novabank-azure-hub-spoke/blob/main/docs/validation.md) · [LinkedIn showcase](https://www.linkedin.com/feed/update/urn:li:activity:7543673083476283393/)

## Projects

| Project | Description | Tech |
|---------|-------------|------|
| [🛡️ Secure Multi-Tenant RAG System](https://github.com/sheikh357/secure-multi-tenant-rag-system) | Production-ready RAG with ACL enforcement & PII protection | Python, LLMs, RAG |
| [✈️ Real-Time Airspace Copilot](https://github.com/sheikh357/real-time-airspace-copilot-) | Agentic AI for live airspace monitoring using LangGraph & Groq | LangGraph, Groq, OpenSky |
| [😊 Facial Expression CNN](https://github.com/sheikh357/-facial-expression-valence-arousal-cnn) | 8-class emotion + valence/arousal with ResNet50 & EfficientNetB0 | TensorFlow, Transfer Learning |
| [⚖️ Legal Clause Similarity](https://github.com/sheikh357/CS452-A2-Legal-Clause-Similarity) | BiLSTM + Attention for legal clause similarity detection | PyTorch, NLP, BiLSTM |
| [🎵 Music Recommendation System](https://github.com/sheikh357/Music_Recommendation_System) | LSH-based recommendation over 3,415 audio files | Python, LSH, Jupyter |
| [⚙️ ML CI/CD Pipeline](https://github.com/sheikh357/ml-cicd-pipeline-v7) | End-to-end CI/CD pipeline for ML projects | Python, CI/CD, MLOps |
| [🧠 Mental Health AI Tracker](https://github.com/sheikh357/mental-health-tracker) | AI-powered mental health tracking web app | AI, Python |
| [☸️ Microservices on Kubernetes](https://github.com/sheikh357/microservices-auth-k8s) | Full-stack auth with React, Node.js, Docker & K8s | JS, Docker, K8s |

## 🛠️ Tech Stack

**AI / ML / Deep Learning**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)

**LLMs & Agents**

![LangGraph](https://img.shields.io/badge/LangGraph-7c3aed?style=flat-square&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)

**Data & Visualization**

![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

**Cloud Infrastructure & Security**

Microsoft Azure · Azure Firewall · VNet Peering · Azure Bastion · NSGs · Log Analytics · KQL · VM Scale Sets · Application Gateway WAF · Azure Monitor · Azure Load Testing

**Streaming & IoT Data Engineering**

Azure IoT Hub · Azure Stream Analytics · Azure Cosmos DB for NoSQL · Azure Blob Storage · Azure Logic Apps · Streaming SQL

**Backend & DevOps**

![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=sheikh357&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=7c3aed&icon_color=06b6d4&text_color=e2e8f0" height="165" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=sheikh357&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=7c3aed&text_color=e2e8f0&langs_count=8" height="165" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=sheikh357&theme=tokyonight&hide_border=true&background=0d1117&ring=7c3aed&fire=06b6d4&currStreakLabel=e2e8f0" />
</p>

---

## 💼 Experience

- 🎓 **Data Science Intern** @ CodSoft (Remote)
- 🔬 **Research Intern** @ KDD

---

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=sheikh357&color=7c3aed&style=flat-square&label=Profile+Views" />
</p>

<p align="center"><i>⭐ Star my repos if you find them useful!</i></p>
