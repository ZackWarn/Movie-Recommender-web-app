# KnowMovies

KnowMovies recommends movies from a title or natural-language description. A Next.js frontend sends searches to a Flask API, which encodes the query and ranks movies using semantic embeddings and cosine similarity.

**Live app:** [movie-recommender-using-bert.vercel.app](https://movie-recommender-using-bert.vercel.app)

## Preview

| Search | Loading |
|---|---|
| ![KnowMovies search screen](docs/images/knowmovies-home.png) | ![KnowMovies loading recommendations](docs/images/knowmovies-loading.png) |

## Features

- Search by movie title or describe the kind of film you want.
- Get up to eight recommendations ranked by semantic similarity.
- Browse movie years, genres, and average ratings.
- Next.js and Flask can run independently; the frontend proxies API requests.

## How it works

```mermaid
flowchart LR
    A[Search] --> B[Next.js]
    B --> C[Flask API]
    C --> D[Hugging Face embedding service]
    D --> E[PCA and cosine similarity]
    E --> F[Ranked movie results]
    F --> B
```

The catalog is prepared from the GroupLens MovieLens `ml-latest` dataset. Movie descriptions are embedded, reduced to 32 dimensions with PCA, and saved with the catalog metadata. For each search, the query is embedded and projected with the saved PCA transform before ranking.

## Run locally

See the [technical guide](docs/TECHNICAL_GUIDE.md#local-development) for complete setup, environment variables, and embedding requirements.

```bash
git clone https://github.com/ZackWarn/Movie-Recommender-web-app.git
cd Movie-Recommender-web-app
npm install
pip install -r requirements.txt
```

Configure `HF_SPACE_ENDPOINT`, start `python flask_api.py`, then in another terminal run `npm run dev`. Open `http://localhost:3000`.

## Dataset

MovieLens `ml-latest` includes 86,537 movies, 33,832,162 ratings, and 2,328,315 tag applications. See the [technical guide](docs/TECHNICAL_GUIDE.md#dataset) for file descriptions, preprocessing, citation, and usage terms.

## Documentation

- [Technical guide](docs/TECHNICAL_GUIDE.md) - architecture, data and embedding pipelines, local configuration, API, deployment, and troubleshooting.
- [MovieLens dataset notes](movies_dataset/README.txt) - dataset file formats, license, and citation.

## Tech stack

Next.js 15 | React 19 | TypeScript | Flask | Sentence Transformers | scikit-learn | MovieLens
