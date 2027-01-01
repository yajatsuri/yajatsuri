# farkbtao

Upload an image and farkbtao estimates whether it is AI-generated or real.

A full-stack app with a Next.js frontend, a Spring Boot API and a Python ML service. It currently runs locally. The earlier AWS deployment (EC2, RDS, S3, Nginx with Let’s Encrypt TLS) has been stopped.

## Results

Tested on 1,700 images that were not used for training or model selection.

| Test group | Images | Correct |
|---|---|---|
| Stable Diffusion 2.1 | 200 | 95.0% |
| SDXL | 200 | 99.5% |
| Stable Diffusion 3 | 200 | 97.0% |
| DALL-E 3 | 200 | 99.0% |
| Midjourney 6 | 200 | 97.0% |
| Real photos (MS COCO) | 200 | 92.0% |
| Real photos (Flickr30k) | 500 | 98.2% |

**Balanced accuracy: 96.3%** (AI images 97.5%, real photos 95.1%). The previous model, CLIP ViT-B/32 with logistic regression, scored 78.7% on the same images.

## How it works

```mermaid
flowchart LR
    UI[Next.js] --> API[Spring Boot API]
    API --> ML[FastAPI: CLIP ViT-L/14 + SVM]
    API --> DB[(PostgreSQL)]
    API --> S3[(AWS S3)]
```

1. You sign in with Google. The backend issues a JWT that the frontend sends with each request.
2. The backend stores the uploaded image in S3 and sends it to the ML service.
3. CLIP turns the image into an embedding, and an SVM classifies it as `AI` or `REAL`.
4. The result is saved to your analysis history in PostgreSQL.

**Training data:** images from [Defactify](https://huggingface.co/datasets/Rajarshi-Roy-research/Defactify_Image_Dataset) (COCO photos and five generators), plus food, pet, scene and face photos added to reduce false positives. See `ml-service/train_v3.py`.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4, Framer Motion |
| Backend | Java 21, Spring Boot 3.5, Spring Security (Google OAuth2, JWT), Spring Data JPA |
| ML service | Python, FastAPI, Hugging Face CLIP, scikit-learn |
| Data | PostgreSQL, AWS S3 |

## Features

- Google sign-in
- Image upload by file picker or drag and drop (PNG, JPG, WEBP, GIF, up to 10 MB)
- AI or real verdict with a model score
- Per-user analysis history

## Limitations

- Real photos can be flagged as AI, including some night-time phone photos. Accuracy on phone photos has not been measured.
- Only the five generators above were tested. Newer generators may be missed.
- The score shown as “confidence” is the model’s own estimate. Its calibration has not been checked.
- COCO and Flickr30k photos both come from Flickr, so the real-photo results do not cover all kinds of photography.

## Running locally

You need Java 21, Python, Node.js, Docker, an AWS S3 bucket and a Google OAuth2 client with this redirect URI: `http://localhost:8080/login/oauth2/code/google`.

Create a `.env` file in the project root. Do not commit it.

```bash
DB_HOST=localhost
DB_PORT=5433
DB_NAME=farkbtao
DB_USERNAME=farkbtao
DB_PASSWORD=localdev
JWT_SECRET=            # generate with: openssl rand -base64 48
GOOGLE_CLIENT_SECRET=
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_S3_BUCKET=
AWS_S3_REGION=
HF_TOKEN=
```

The Google client ID is set in `src/main/resources/application.properties`. Replace it with yours.

ML service (terminal 1):

```bash
cd ml-service
python -m venv .venv && source .venv/bin/activate
pip install fastapi "uvicorn[standard]" python-multipart torch transformers Pillow joblib scikit-learn==1.6.1
uvicorn app.main:app --port 8000
```

Database and backend (terminal 2):

```bash
docker run -d --name farkbtao-db -e POSTGRES_USER=farkbtao -e POSTGRES_PASSWORD=localdev \
  -e POSTGRES_DB=farkbtao -p 5433:5432 postgres:18
set -a; source .env; set +a
./mvnw spring-boot:run
```

Frontend (terminal 3):

```bash
cd frontend
npm install
NEXT_PUBLIC_API_BASE_URL=http://localhost:8080 npm run dev
```

Open `http://localhost:3000`.

## Author

**Yajat Suri**, B.Tech CSE (Big Data Analytics), NSUT East Campus ’28
[LinkedIn](https://www.linkedin.com/in/yajat-suri/) · [GitHub](https://github.com/yajatsuri) · yajatsuri2909@gmail.com
