# Yajat Suri

<p align="center">
  <img src="./profile.svg?v=2" width="100%" alt="Yajat Suri — Developer Profile" />
</p>

**Backend Developer** working in Python/FastAPI and Java/Spring Boot, with a focus on retrieval and AI applications.

CSE (Big Data Analytics) at NSUT, Class of 2028 · New Delhi, India

[LinkedIn](https://linkedin.com/in/yajat-suri) · [Email](mailto:yajat.suri.ug24@nsut.ac.in) · **Open to Software Engineering, AI and Data Internships**

---

## Experience

### Backend Developer Intern — EazyGrad
*August – October 2026*

- Shipped the Enquiries feature end to end in a production FastAPI codebase, from data model and migration to REST endpoint.
- Built a PostgreSQL-backed job queue so background tasks survive container restarts, without adding Redis.

## Selected Work

### [LearnTube: YouTube Learning Assistant](https://github.com/yajatsuri/youtube-learning-assistant) · [Live Link](https://youtube-learning-assistant-frontend-c92b.onrender.com)

Turns YouTube videos into summaries, notes and takeaways, and answers questions with timestamp citations. Supports multi-question sessions and PDF export.

- **Retrieval:** Timestamp-aware chunking, local BGE embeddings, top-5 semantic search.
- **Evaluation:** On 56 questions across 7 videos, embedding retrieval beat BM25: Recall@3 96% vs 84%, MRR 0.80 vs 0.74.
- **Robustness:** URL validation, typed API errors, request timeouts, retry on malformed LLM output, in-memory caching, untrusted-transcript guardrails.
- **Integration:** MCP server exposing timestamped video search, tested with Claude Desktop.
- **Agentic workflow:** Optional LangGraph tool routing between semantic search and timestamp lookup (tested locally).

`FastAPI` `Next.js` `LangChain` `LangGraph` `FastEmbed` `MCP` `Docker`

### [farkbtao: AI Image Detector](https://github.com/yajatsuri/ai-content-analyser) · [Demo](https://drive.google.com/file/d/1jICfgzUN4sq1d44PRTwhtCh5AB4r17nS/view?usp=sharing)

Classifies images as AI-generated or real, with a model score.

- **Model:** CLIP ViT-L/14 embeddings with an SVM, 96.3% balanced accuracy on 1,700 held-out images (five AI generators and real photos), up from 78.7%.
- **Improvement:** DALL-E 3 detection rose from 24% to 99% on 200 test images.
- **Limitation:** Some real photos, including night-time phone shots, can be flagged as AI.

```mermaid
flowchart LR
    UI[Next.js] --> API[Spring Boot API]
    API --> ML["FastAPI ML Service<br/>CLIP ViT-L/14 + SVM"]
    API --> DB[(PostgreSQL)]
    API --> S3[(AWS S3)]
```

- Three services, secured with Google OAuth2 and stateless JWT.
- Earlier deployed on AWS (EC2, Nginx, TLS, S3, RDS) and Vercel; currently runs locally. The demo video shows the earlier model.

`Java 21` `Spring Boot` `FastAPI` `CLIP` `Scikit-learn` `PostgreSQL` `AWS` `Docker`

### More Projects

| Project | What it shows |
| :--- | :--- |
| [Student Score Predictor](https://github.com/yajatsuri/student-score-predictor) | Deployed ML pipeline, R² = 0.845 on 1,000+ records |
| [HR Attrition Dashboard](https://github.com/yajatsuri/hr-attrition-tableau-dashboard) | Tableau analysis of 1,470 records: 30.5% attrition with overtime vs 10.4% without |

## Toolbox

| Area | Tools |
| :--- | :--- |
| Languages | Java, Python, SQL, TypeScript |
| Backend | Spring Boot, FastAPI, Hibernate/JPA, SQLAlchemy |
| Data | PostgreSQL, MySQL, MongoDB |
| AI | RAG, Embeddings, MCP, LangChain, LangGraph, Retrieval and Model Evaluation |
| Infrastructure & Quality | AWS, Docker, Linux, CI/CD, JUnit 5, pytest, mypy |

## Achievements

- **250+ DSA problems** solved on LeetCode in Java.
- **Goldman Sachs India Hackathon 2026:** Ranked 3,457 out of 15,963 nationally and 2nd out of 568 participants at NSUT.
