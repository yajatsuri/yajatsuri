# Yajat Suri

\<p align="center">   \<img src="./profile.svg" width="100%" alt="Developer profile" /> \</p>

**Backend Developer** working in Python/FastAPI and Java/Spring Boot, with a focus on retrieval and AI applications.

CSE (Big Data Analytics) at NSUT, Class of 2028 · New Delhi, India

[LinkedIn](https://linkedin.com/in/yajat-suri) · [Email](mailto\:yajat.suri.ug24@nsut.ac.in) · **Open to Software Engineering, AI and Data Internships**

---

## Experience

### Backend Developer Intern — EazyGrad

*August – October 2026*

- Shipped the Enquiries feature end to end in a production FastAPI codebase, from data model and migration to REST endpoint.
- Built a PostgreSQL-backed job queue so background tasks survive container restarts, without adding Redis.

## Selected Work

### [YouTube Learning Assistant](https://github.com/yajatsuri/youtube-learning-assistant) · [Live Demo](https://youtube-learning-assistant-frontend-c92b.onrender.com)

Turns YouTube videos into notes and answers questions with timestamp citations.

- **Retrieval:** Timestamp-aware chunking, local BGE embeddings, top-5 semantic search.
- **Evaluation:** Relevant passage in the top 3 for 16/16 answerable questions across two videos (MRR ≈ 0.86).
- **Robustness:** Typed API errors, retry on malformed LLM output, untrusted-transcript guardrails.
- **Integration:** MCP server exposing timestamped video search.

`FastAPI` `Next.js` `LangChain` `FastEmbed` `MCP` `Docker`

### [AI Content Analyser](https://github.com/yajatsuri/ai-content-analyser) · [Demo](https://drive.google.com/file/d/1jICfgzUN4sq1d44PRTwhtCh5AB4r17nS/view?usp=sharing)

Detects AI-generated images and returns a confidence score in under 2 seconds.

```mermaid
flowchart LR
    UI[Next.js] --> API[Spring Boot API]
    API --> ML["FastAPI ML Service<br/>CLIP + Logistic Regression"]
    API --> DB[(PostgreSQL)]
```

- Three independently deployed services, secured with Google OAuth2 and stateless JWT.
- Deployed on AWS (EC2, Nginx, TLS, S3, RDS) and Vercel.

`Java 21` `Spring Boot` `FastAPI` `PostgreSQL` `AWS` `Docker`

### More Projects

| Project                                                                               | What it shows                                                                     |
| :------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------- |
| [Student Score Predictor](https://github.com/yajatsuri/student-score-predictor)       | Deployed ML pipeline, R² = 0.845 on 1,000+ records                                |
| [HR Attrition Dashboard](https://github.com/yajatsuri/hr-attrition-tableau-dashboard) | Tableau analysis of 1,470 records: 30.5% attrition with overtime vs 10.4% without |

## Toolbox

| Area                     | Tools                                                 |
| :----------------------- | :---------------------------------------------------- |
| Languages                | Java, Python, SQL, TypeScript                         |
| Backend                  | Spring Boot, FastAPI, Hibernate/JPA, SQLAlchemy       |
| Data                     | PostgreSQL, MySQL, MongoDB                            |
| AI                       | RAG, Embeddings, MCP, LangChain, Retrieval Evaluation |
| Infrastructure & Quality | AWS, Docker, Linux, CI/CD, JUnit 5, pytest, mypy      |

## Achievements

- **250+ DSA problems** solved on LeetCode in Java.
- **Goldman Sachs India Hackathon 2026:** Ranked 3,457 out of 15,963 nationally and 2nd out of 568 participants at NSUT.

