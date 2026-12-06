# Social Media Sentiment Analysis

This is a source-only extraction of sentiment-analysis service files from the
collaborative MarketMind project. It is limited to the Python API, analysis
helpers, and social-media scrapers in this extraction. It is not the complete
MarketMind product and does not claim ownership of the wider project.

## Attribution and permissions

MarketMind was developed as a team project. This checkout has no Git metadata
or file-level author history, so individual authorship and the original team
attribution cannot be verified here. Before publishing, restore the appropriate
attribution from the canonical repository and confirm permission from the
relevant contributors or institution. This extraction does not establish
ownership, licensing, or permission to redistribute third-party code or assets.

## Contents

- `app/`: FastAPI application and request schema.
- `analyzers/`: sentiment, emotion, toxicity, plotting, and summary code.
- `data_scraper/`: Reddit, X, and YouTube collection code.
- `requirements.txt`: runtime Python packages inferred from these source imports.

## Setup

Use a Python environment appropriate for the dependencies. Python version
compatibility has not been verified, and dependency versions are not pinned.

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The API source expects to be launched from this directory:

```powershell
uvicorn app.main:app --reload
```

The API creates its `static/` directory at startup and defers NLP/model
initialization until analysis is requested. With dependencies installed,
`GET /` can start without the excluded local model artifacts. A request using
`genz` or `tunisian` still requires the corresponding authorized model files
under `model/gen_z/` or `model/tunisian_sentiment/`; missing artifacts cause
those analysis requests to fail rather than use substitute predictions. The
default `vader` path also initializes external toxicity/emotion model pipelines
on first use and may need network access to download them.

No Docker recipe is included: the existing Dockerfile refers to missing
`static/` content and was not a working deployment setup.

## Environment variables

Set credentials in the process environment or a secret manager; do not commit
them in source, notebooks, or `.env` files.

| Variable | Required for | Notes |
|---|---|---|
| `REDDIT_CLIENT_ID` | Reddit collection | Reddit application credential |
| `REDDIT_CLIENT_SECRET` | Reddit collection | Reddit application credential |
| `REDDIT_USER_AGENT` | Reddit collection | Optional; defaults to `marketmind-sentiment-analysis/1.0` |
| `TWITTER_BEARER_TOKEN` | X collection | Required for authenticated X API access |
| `YOUTUBE_API_KEY` | YouTube collection | Required for YouTube Data API requests |

Scraping may also be subject to platform terms, rate limits, privacy
requirements, and data-use restrictions. These have not been independently
reviewed.

## Dependencies and limitations

The dependency list is not a lockfile; it contains unpinned packages and has
not been tested as a reproducible installation. The code references external
pretrained model identifiers, but model licenses and terms have not been
verified. Training data, model provenance, performance claims, and
redistribution rights are not included or established by this extraction.

This extraction has not undergone a full integration test. Treat it as source
for review, not as a verified release or deployable service.
