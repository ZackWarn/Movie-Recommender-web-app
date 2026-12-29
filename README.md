# KnowMovies

KnowMovies is a semantic movie recommendation web application built with Next.js, Flask, Sentence Transformers, and MovieLens data. Enter a movie title or describe the kind of film you want to watch, and the system encodes the query and ranks catalog movies by cosine similarity.

**Live application:** https://movie-recommender-using-bert.vercel.app

**Repository:** https://github.com/ZackWarn/Movie-Recommender-web-app

## App Preview

### Search state

![KnowMovies search page](docs/images/knowmovies-home.png)

### Loading state

![KnowMovies loading recommendations](docs/images/knowmovies-loading.png)

The interface includes an accessible search form, eight-card recommendation grid, loading skeletons, and an error state. The loading state remains visible for at least two seconds so the result-transition experience is stable.

## Features

- Natural-language and movie-title search
- Semantic movie matching with MiniLM embeddings
- PCA-reduced 32-dimensional movie vectors
- Cosine-similarity ranking
- Up to eight recommendations per search
- Lazy loading of the recommendation engine and embeddings
- Similar-movie lookup by MovieLens `movieId`
- Movie title search endpoint
- Next.js API proxy for the Flask backend
- CORS-enabled Flask API
- Render deployment configuration for the backend
- Vercel deployment support for the frontend

## System Overview

```mermaid
flowchart LR
    A[User] --> B[Next.js UI]
    B --> C[/api/recommendations/query]
    C --> D[Flask API]
    D --> E{Engine initialized?}
    E -->|No| F[Create recommendation engine]
    F --> G[Load embeddings metadata and PCA]
    E -->|Yes| G
    G --> H[Hugging Face embedding Space]
    H --> I[PCA transform]
    I --> J[Cosine similarity ranking]
    J --> K[Top movie recommendations]
    K --> C
    C --> B
    B --> A
```

The frontend and backend are separated:

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | Next.js 15, React 19, TypeScript, Tailwind CSS | Search form, loading state, recommendation cards, API proxy |
| API | Flask, Flask-CORS, Gunicorn | Request validation, engine lifecycle, JSON endpoints |
| ML | Sentence Transformers, NumPy, scikit-learn | Query encoding, PCA projection, cosine similarity |
| Embedding service | Hugging Face Space | Converts text to MiniLM embeddings |
| Data | GroupLens MovieLens `ml-latest` | Movie metadata, ratings, tags, and tag genome |
| Frontend hosting | Vercel | Public Next.js application |
| Backend hosting | Render | Gunicorn-hosted Flask API |

## Recommendation Pipeline

```mermaid
flowchart TD
    A[User enters title or description] --> B[React validates and submits search]
    B --> C[Next.js POST /api/recommendations/query]
    C --> D[Next.js API route forwards request to Flask]
    D --> E[Flask validates query and top_k]
    E --> F[Lazy recommendation engine initializes]
    F --> G[Load movie_embeddings.pkl metadata]
    G --> H[Send query to Hugging Face Space /embed]
    H --> I[Receive MiniLM embedding]
    I --> J[Transform 384D embedding with saved PCA]
    J --> K[Cosine similarity against stored movie vectors]
    K --> L[Sort catalog movies by descending similarity]
    L --> M[Exclude exact or partial matches to the input title]
    M --> N[Return up to eight movie records as JSON]
    N --> O[Render cards and preserve the loading-state minimum]
```

### Runtime behavior

1. The Next.js page sends a JSON body containing `query` and `top_k`.
2. The Next.js route forwards it to `FLASK_BASE_URL` (from `API_URL` or `NEXT_PUBLIC_API_URL`) and defaults to `http://localhost:5000`.
3. Flask validates the query and verifies that `top_k` is a positive integer.
4. The recommendation engine is created lazily on the first search.
5. The embedding processor loads the catalog metadata and saved PCA transformer.
6. The Hugging Face embedding endpoint converts the query text to a vector.
7. The saved PCA transformer reduces the query vector to 32 dimensions.
8. Scikit-learn computes cosine similarity between the query vector and every catalog vector.
9. The engine removes the input movie and returns the highest-ranked remaining movies.
10. The frontend renders titles, genres, release years, and average ratings.

The main search path does not perform a runtime IMDb poster or ratings request. Optional IMDb integration code remains in the repository, but the current Flask engine is created with `use_imdb=False`.

## Offline Data and Embedding Pipeline

```mermaid
flowchart TD
    A[MovieLens ml-latest CSV files] --> B[movies.csv]
    A --> C[ratings.csv]
    A --> D[tags.csv]
    A --> E[genome-scores.csv]
    A --> F[genome-tags.csv]

    B --> G[Clean title and extract year]
    B --> H[Split pipe-separated genres]
    C --> I[Calculate average rating and rating count]
    D --> J[Collect user tags]
    E --> K[Select genome tags with relevance above 0.5]
    F --> K

    G --> L[Merge movie metadata and rating statistics]
    H --> L
    I --> L
    J --> M[Keep up to 15 combined tags]
    K --> M
    L --> N[Build movie description text]
    M --> N
    N --> O[Encode titles, genres, years, ratings, and tags]
    O --> P[MiniLM embedding vectors]
    P --> Q[Fit PCA transformer with 32 components]
    Q --> R[Save 32D movie vectors and PCA]
    R --> S[movie_embeddings.pkl]
```

The movie description sent to the embedding model contains:

- Cleaned movie title
- Release year
- Genres
- Average rating and rating count
- Relevant user and genome tags

PCA reduces the original 384-dimensional Sentence Transformer vectors to 32 dimensions, reducing memory usage while preserving enough semantic structure for ranking.

## Dataset

KnowMovies uses the GroupLens **MovieLens `ml-latest`** dataset.

| Dataset detail | Value |
|---|---:|
| Movies | 86,537 |
| Ratings | 33,832,162 |
| Rating scale | 0.5 to 5.0 in half-star increments |
| Tag applications | 2,328,315 |
| Users | 330,975 |
| Data range | January 9, 1995 to July 20, 2023 |
| Export date | July 20, 2023 |

### Included files

| File | Purpose |
|---|---|
| `movies.csv` | Movie IDs, titles, and pipe-separated genres |
| `ratings.csv` | Anonymous user ratings and timestamps |
| `tags.csv` | Anonymous user-generated title tags |
| `genome-scores.csv` | Relevance values for movie/tag pairs |
| `genome-tags.csv` | Human-readable descriptions for tag IDs |
| `links.csv` | MovieLens, IMDb, and TMDB identifiers |

The project normalizes titles such as `Dark Knight, The (2008)` to `The Dark Knight (2008)`, extracts the release year, splits genres, and merges average rating statistics.

The deployment script can reduce the catalog to the top 2,000 movies with at least 50 ratings. It scores candidates using `rating_count * avg_rating`, which favors popular, well-rated titles and keeps memory requirements lower for the Render free tier.

> Dataset license and usage restrictions apply. MovieLens data is for non-commercial use unless permission is obtained. Citation and redistribution details are available in `movies_dataset/README.txt`.

### Dataset citation

F. Maxwell Harper and Joseph A. Konstan. 2015. *The MovieLens Datasets: History and Context*. ACM Transactions on Interactive Intelligent Systems, 5(4), 19:1–19:19.

https://doi.org/10.1145/2827872

## Technology Stack

### Frontend

- Next.js 15
- React 19
- TypeScript
- Tailwind CSS
- React Icons

### Backend and ML

- Python
- Flask
- Flask-CORS
- Gunicorn
- Sentence Transformers
- PyTorch
- NumPy
- pandas
- scikit-learn
- SciPy
- Hugging Face Hub

## Project Structure

```text
cinematch/
├── src/
│   ├── app/
│   │   ├── page.tsx                     # Main search interface
│   │   ├── layout.tsx                   # Application layout
│   │   ├── SkeletonCard.jsx             # Loading card component
│   │   └── api/recommendations/query/
│   │       └── route.ts                 # Next.js-to-Flask proxy
│   └── components/
│       └── MovieCard.tsx                # Recommendation card
├── docs/images/
│   ├── knowmovies-home.png              # Search-state screenshot
│   └── knowmovies-loading.png           # Loading-state screenshot
├── movies_dataset/
│   ├── README.txt                       # MovieLens documentation
│   ├── movies.csv
│   ├── ratings.csv
│   ├── tags.csv
│   ├── genome-scores.csv
│   ├── genome-tags.csv
│   └── links.csv
├── flask_api.py                         # Production Flask API
├── local_flask_api.py                   # Lightweight local/mock API
├── rec_engine.py                        # Similarity and ranking logic
├── bert_processor.py                    # Encoding, PCA, and embedding loading
├── data_prep.py                         # MovieLens preprocessing
├── main.py                              # Embedding-generation entry point
├── reduce_dataset.py                    # Popularity/quality catalog reduction
├── regenerate_embeddings.py             # Reduced-catalog embedding filtering
├── render.yaml                          # Render deployment configuration
├── requirements.txt                     # Python dependencies
├── package.json                         # Next.js dependencies and scripts
└── movie_embeddings.pkl                 # Saved vectors, catalog, and PCA
```

## Local Setup

### Prerequisites

- Python 3.10 or newer
- Node.js 18 or newer
- npm
- A Hugging Face Space endpoint that provides a `/embed` route

### 1. Clone the repository

```bash
git clone https://github.com/ZackWarn/Movie-Recommender-web-app.git
cd Movie-Recommender-web-app
```

### 2. Create a Python environment

**Windows PowerShell**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

**macOS/Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Install frontend dependencies

```bash
npm install
```

### 4. Configure the backend

Set `HF_SPACE_ENDPOINT` to the base URL of a Hugging Face embedding Space:

**Windows PowerShell**

```powershell
$env:HF_SPACE_ENDPOINT="https://your-username-your-space.hf.space"
$env:USE_EXTERNAL_EMBEDDINGS="true"
```

**macOS/Linux**

```bash
export HF_SPACE_ENDPOINT="https://your-username-your-space.hf.space"
export USE_EXTERNAL_EMBEDDINGS="true"
```

If a Hugging Face access token is required:

```bash
export HF_API_TOKEN="your_hugging_face_token"
```

To keep embeddings out of the repository or provide a private artifact, set:

```bash
export HF_EMBEDDINGS_REPO="username/cinematch-embeddings"
```

### 5. Start the Flask API

```bash
python flask_api.py
```

The API listens on `http://localhost:5000` by default.

For a lightweight local API:

```bash
python local_flask_api.py
```

### 6. Configure and start Next.js

Create `.env.local` in the project root:

```env
API_URL=http://localhost:5000
NEXT_PUBLIC_API_URL=http://localhost:5000
```

Then start the frontend:

```bash
npm run dev
```

Open `http://localhost:3000`.

If Next.js is started on another port:

**Windows PowerShell**

```powershell
$env:PORT=3001
npm run dev
```

**macOS/Linux**

```bash
PORT=3001 npm run dev
```

## Generate or Refresh Embeddings

Generate the MovieLens-derived catalog data and persisted vectors with:

```bash
python main.py
```

For the reduced deployment catalog:

```bash
python reduce_dataset.py
python regenerate_embeddings.py
```

The render build process runs the reduction and embedding-filtering scripts automatically:

```bash
python reduce_dataset.py
python regenerate_embeddings.py
```

The generated artifact should contain:

```text
movie_embeddings.pkl
├── embeddings        # 32-dimensional movie vectors
├── movies_data       # preprocessed catalog metadata
└── pca               # fitted PCA transformer
```

If `movie_embeddings.pkl` is not available locally, Flask attempts to download `movie_embeddings.pkl` from the Hugging Face dataset repository configured through `HF_EMBEDDINGS_REPO`, defaulting to `VibinJethro/cinematch-embeddings`.

## Environment Variables

| Variable | Used by | Purpose |
|---|---|---|
| `HF_SPACE_ENDPOINT` | Flask | Hugging Face Space base URL |
| `HF_API_TOKEN` | Flask | Optional Hugging Face authorization token |
| `HF_EMBEDDINGS_REPO` | Flask | Hugging Face dataset repository for embeddings |
| `USE_EXTERNAL_EMBEDDINGS` | Flask | Enables external embedding processing |
| `API_URL` | Next.js | Server-side Flask backend URL |
| `NEXT_PUBLIC_API_URL` | Next.js | Flask backend URL fallback |
| `PORT` | Render/Next.js | Listening port |
| `RAPIDAPI_IMDB_KEY` | Optional IMDb code | Optional IMDb API key |

Do not commit `.env`, `.env.local`, or Hugging Face tokens.

## API Reference

### Health check

```http
GET /api/health
```

Response:

```json
{
  "status": "healthy"
}
```

### Recommend movies by query

```http
POST /api/recommendations/query
Content-Type: application/json

{
  "query": "The Dark Knight",
  "top_k": 8
}
```

Example with PowerShell:

```powershell
$body = '{"query":"The Dark Knight","top_k":8}'
Invoke-RestMethod `
  -Uri "http://localhost:5000/api/recommendations/query" `
  -Method POST `
  -ContentType "application/json" `
  -Body $body
```

Response:

```json
{
  "success": true,
  "count": 8,
  "recommendations": [
    {
      "movieId": 58559,
      "title": "Dark Knight, The",
      "year": "2008",
      "genres": ["Action", "Crime", "Drama", "IMAX"],
      "avg_rating": 4.23
    }
  ]
}
```

The endpoint also accepts GET parameters:

```text
/api/recommendations/query?query=dark%20psychological%20thriller&top_k=8
```

### Find similar movies

```http
POST /api/recommendations/similar
Content-Type: application/json

{
  "movie_id": 2571,
  "top_k": 8
}
```

### Search movie titles

```http
POST /api/search
Content-Type: application/json

{
  "query": "Matrix",
  "top_k": 20
}
```

## Deployment

### Frontend: Vercel

1. Import the GitHub repository into Vercel.
2. Keep the root directory as the repository root.
3. Set `API_URL` to the public Render Flask URL.
4. Optionally set `NEXT_PUBLIC_API_URL` as a fallback.
5. Deploy the Next.js application.

The Next.js proxy uses `API_URL` first, `NEXT_PUBLIC_API_URL` second, and `http://localhost:5000` as the final local fallback.

### Backend: Render

The `render.yaml` configuration defines:

- Python 3.12.8
- Gunicorn with one worker
- A 600-second request timeout
- `/api/health` as the health-check path
- External Hugging Face embedding usage
- The Hugging Face endpoint
- Dataset reduction and embedding filtering during build

Set `HF_API_TOKEN` in the Render dashboard as a secret if the endpoint requires authorization.

After deployment, verify:

```text
https://your-service.onrender.com/api/health
```

Render's free instance may sleep after inactivity. The first request after sleep can take longer while the service starts and loads the embedding metadata.

## Testing

Run the available Python tests:

```bash
python test_flask_startup.py
python test_hybrid_approach.py
python test_scores.py
python test_memory_threshold.py
```

Run the frontend lint check:

```bash
npm run lint
```

Create a production frontend build:

```bash
npm run build
```

Before submitting a recommendation change, test at least:

- An empty query
- A valid movie title
- A natural-language description
- `top_k` values below and above the supported range
- The health endpoint
- Local and deployed API URLs
- Backend cold-start behavior

## Troubleshooting

### Flask cannot find embeddings

- Verify that `movie_embeddings.pkl` exists locally.
- Set `HF_EMBEDDINGS_REPO` to a valid Hugging Face dataset repository.
- Ensure `HF_API_TOKEN` is set for a private repository.
- Run `python main.py` locally to generate a new artifact.

### External embedding calls fail

- Verify `HF_SPACE_ENDPOINT` is the base Space URL.
- Confirm that `/embed` accepts `{"texts": [...]}`.
- Set `HF_API_TOKEN` if the Space requires authentication.
- Review the Flask logs for HTTP status codes or retry failures.

### PCA dimensionality errors

The query vector and stored movie vectors must use the same dimensionality. If the repository contains PCA-reduced vectors, configure `HF_SPACE_ENDPOINT` and ensure that the saved PCA transformer is loaded.

### Next.js cannot reach Flask

- Start Flask on port 5000.
- Set `API_URL=http://localhost:5000` in `.env.local`.
- Restart Next.js after changing environment variables.
- Test `http://localhost:5000/api/health` directly.
- Verify that `flask_api.py` has not been blocked by a firewall.

### Render build runs out of memory

- Confirm the Render plan has enough memory for Python and PyTorch dependencies.
- Use the reduced 2,000-movie catalog workflow.
- Prefer the Hugging Face external embedding service instead of loading the local model.
- Review the Render build logs for dependency or PCA-generation failures.

## Development Notes

- The production engine uses lazy loading to reduce startup memory.
- Movie embeddings are float32 arrays.
- The frontend skeleton is deliberately shown for at least two seconds.
- Recommendation query output does not include a `similarity_score`; only ranked movie metadata is returned by `recommend_by_query`.
- `movies_dataset/`, environment files, caches, and build artifacts should not contain secrets.
- Optional IMDb code is separate from the main recommendation path and should not be assumed active unless explicitly initialized and configured.

## Contributing

1. Fork the repository.
2. Create a focused feature branch.
3. Keep frontend and Flask API changes synchronized.
4. Add or update tests for ranking, API validation, and data changes.
5. Run the frontend build and relevant Python tests.
6. Open a pull request with screenshots or API examples when behavior changes.

## License

The project source is distributed under the license configured by its GitHub repository. MovieLens data usage is governed by the GroupLens terms included in `movies_dataset/README.txt`. Third-party model, hosting, and API terms may apply separately.
