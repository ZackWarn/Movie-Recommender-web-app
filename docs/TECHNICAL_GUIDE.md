# KnowMovies Technical Guide

This guide documents the recommendation flow, MovieLens preparation, API, local setup, and deployment. The project overview and screenshots are in the [root README](../README.md).

## Architecture

The web application has a Next.js frontend and a Flask recommendation API. The Next.js route at `/api/recommendations/query` proxies requests to Flask, using `API_URL`, then `NEXT_PUBLIC_API_URL`, then `http://localhost:5000`.

```mermaid
flowchart LR
    A[User] --> B[Next.js search page]
    B --> C[Next.js API proxy]
    C --> D[Flask API]
    D --> E[Hugging Face embedding Space]
    E --> F[Saved PCA transform]
    F --> G[Cosine similarity ranking]
    G --> H[Recommendation JSON]
    H --> B
```

| Component | Technology | Role |
|---|---|---|
| Frontend | Next.js 15, React 19, TypeScript | Search experience and recommendation cards |
| Proxy | Next.js route handler | Forwards recommendation requests to Flask |
| API | Flask, Flask-CORS, Gunicorn | Validation, engine lifecycle, and JSON responses |
| Embeddings | Hugging Face Space | Encodes movie descriptions and search queries |
| Ranking | NumPy and scikit-learn | PCA projection and cosine similarity |
| Catalog | GroupLens MovieLens `ml-latest` | Movie metadata, ratings, tags, and tag genome |

## Online recommendation pipeline

```mermaid
flowchart TD
    A[User submits title or description] --> B[Next.js sends query and top_k]
    B --> C[Proxy forwards JSON to Flask]
    C --> D[Flask validates request]
    D --> E[Initialize engine and load catalog metadata]
    E --> F[Encode query through Hugging Face Space]
    F --> G[Project query with saved PCA]
    G --> H[Compare against stored movie vectors]
    H --> I[Sort by cosine similarity]
    I --> J[Exclude the input movie]
    J --> K[Return up to eight movies]
    K --> L[Render results in Next.js]
```

On the first search, Flask lazily initializes the recommendation engine and loads the embedding metadata. The processor loads the saved PCA transformer; vectors may be loaded from disk on demand. The query is encoded by the configured Hugging Face Space's `/embed` route and projected into the same 32-dimensional space as the stored movie vectors. The recommendation engine ranks the catalog by cosine similarity and skips titles matching the query.

The main search UI does not fetch IMDb posters or ratings. Although optional IMDb integration code exists in the repository, the production Flask engine is initialized with `use_imdb=False`.

## Offline catalog and embedding pipeline

```mermaid
flowchart TD
    A[MovieLens CSV files] --> B[Normalize titles and extract years]
    A --> C[Split genres and calculate rating statistics]
    A --> D[Collect user tags and relevant genome tags]
    B --> E[Build movie metadata]
    C --> E
    D --> E
    E --> F[Create text descriptions per movie]
    F --> G[Encode descriptions as 384D MiniLM vectors]
    G --> H[Fit 32-component PCA]
    H --> I[Save vectors, catalog metadata, and PCA]
    I --> J[movie_embeddings.pkl]
```

For each movie, the description includes its cleaned title, genres, year, average rating, rating count, and available tags. Preprocessing combines user tags with up to ten high-relevance genome tags before building the descriptions. The generated `movie_embeddings.pkl` stores the reduced movie vectors, preprocessed movie metadata, and the fitted PCA transformer.

`reduce_dataset.py` can reduce the catalog to the top 2,000 movies with at least 50 ratings, scoring candidates by `rating_count * avg_rating`. `regenerate_embeddings.py` filters an existing embeddings artifact to match a reduced catalog. Render's configured build command runs these scripts.

## Dataset

The project uses the GroupLens **MovieLens `ml-latest`** dataset, generated July 20, 2023.

| Contents | Count/details |
|---|---:|
| Movies | 86,537 |
| Ratings | 33,832,162 |
| Tag applications | 2,328,315 |
| Users | 330,975 |
| Rating scale | 0.5-5.0 stars, half-star increments |
| Activity dates | January 9, 1995 to July 20, 2023 |

| File | Contents |
|---|---|
| `movies.csv` | Movie ID, title, and pipe-separated genres |
| `ratings.csv` | User ID, movie ID, rating, and timestamp |
| `tags.csv` | User-applied movie tags |
| `genome-scores.csv` | Movie/tag relevance values |
| `genome-tags.csv` | Tag ID descriptions |
| `links.csv` | MovieLens, IMDb, and TMDB identifiers |

The source files and full usage conditions are in [`movies_dataset/README.txt`](../movies_dataset/README.txt). MovieLens terms restrict commercial use without permission and require appropriate acknowledgment.

### Citation

F. Maxwell Harper and Joseph A. Konstan. 2015. *The MovieLens Datasets: History and Context*. ACM Transactions on Interactive Intelligent Systems, 5(4), 19:1-19:19. https://doi.org/10.1145/2827872

## Local development

### Requirements

- Python 3.10 or newer
- Node.js and npm
- A Hugging Face Space endpoint that accepts `POST /embed` with `{"texts": [...]}` and returns embeddings
- A compatible `movie_embeddings.pkl` locally or a Hugging Face dataset repository from which it can be downloaded

### Install

From the repository root:

```bash
python -m venv .venv
```

Activate the virtual environment, then install:

```bash
pip install --upgrade pip
pip install -r requirements.txt
npm install
```

### Configure

Set these variables in the Flask process environment:

| Variable | Purpose |
|---|---|
| `HF_SPACE_ENDPOINT` | Base URL of the embedding Space |
| `HF_API_TOKEN` | Optional Hugging Face token when the Space or dataset is private |
| `HF_EMBEDDINGS_REPO` | Optional dataset repository containing `movie_embeddings.pkl`; defaults to `VibinJethro/cinematch-embeddings` |
| `USE_EXTERNAL_EMBEDDINGS` | Set to `true` to use the external embedding service |

For the Next.js server, create `.env.local` if Flask is not using the default local URL:

```env
API_URL=http://localhost:5000
NEXT_PUBLIC_API_URL=http://localhost:5000
```

Do not commit tokens or local environment files.

### Start services

Run the backend:

```bash
python flask_api.py
```

In another terminal, run the frontend:

```bash
npm run dev
```

Visit `http://localhost:3000`. `python local_flask_api.py` is also available for a lightweight mock API during frontend work.

### Generate embeddings

With the required MovieLens CSV files and embedding service configured:

```bash
python main.py
```

For the reduced catalog workflow:

```bash
python reduce_dataset.py
python regenerate_embeddings.py
```

## API reference

The Flask service provides:

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/health` | Health check |
| `GET` or `POST` | `/api/recommendations/query` | Recommend from a text query |
| `POST` | `/api/recommendations/similar` | Find similar movies by MovieLens movie ID |
| `POST` | `/api/search` | Search movie titles |

### Query recommendations

```http
POST /api/recommendations/query
Content-Type: application/json

{
  "query": "The Dark Knight",
  "top_k": 8
}
```

`query` is required. `top_k` defaults to 8 and must be a positive integer. Successful responses have `success`, `count`, and `recommendations` properties. Each recommendation contains `movieId`, `title`, `year`, `genres`, and `avg_rating`.

The query endpoint also accepts GET parameters, for example:

```text
/api/recommendations/query?query=dark%20thriller&top_k=8
```

### Similar movies

```json
{
  "movie_id": 2571,
  "top_k": 8
}
```

Send this JSON body to `POST /api/recommendations/similar`.

### Title search

Send `{"search_term":"Matrix","top_k":20}` to `POST /api/search`.

## Deployment

### Vercel frontend

Deploy the repository as a Next.js project. Set `API_URL` in the Vercel project environment to the deployed Flask API base URL. `NEXT_PUBLIC_API_URL` is also supported as a fallback by the proxy.

### Render backend

[`render.yaml`](../render.yaml) configures the Flask service with Python 3.12.8, Gunicorn, a 600-second timeout, `/api/health` health checks, and the Hugging Face Space endpoint. The build command installs dependencies, reduces the dataset, and filters embeddings. Add `HF_API_TOKEN` as a Render secret if required.

Test a deployment with:

```text
https://your-service.onrender.com/api/health
```

Free Render instances may sleep when idle, so the first request can take longer while the service starts.

## Validation and tests

```bash
python test_flask_startup.py
python test_hybrid_approach.py
python test_scores.py
python test_memory_threshold.py
npm run lint
npm run build
```

The npm lint script depends on the repository's Next.js/ESLint configuration.

## Troubleshooting

### Embeddings cannot be loaded

Ensure `movie_embeddings.pkl` exists at the repository root or configure `HF_EMBEDDINGS_REPO` and the required Hugging Face token. `python main.py` generates the artifact when the source data and embedding service are available.

### Embedding service errors

Check that `HF_SPACE_ENDPOINT` is the Space base URL, that `/embed` accepts the expected request payload, and that authentication is configured when needed. Review Flask logs for status codes and retry failures.

### PCA dimensions do not match

The query and catalog vectors must be projected with the same saved PCA transformer. Ensure the loaded artifact contains its PCA object and that the external embedding model matches the model used to generate the catalog vectors.

### Frontend cannot reach Flask

Check that Flask is running, verify `API_URL` in `.env.local` or the deployment environment, and test `http://localhost:5000/api/health`. Restart Next.js after changing environment variables.

