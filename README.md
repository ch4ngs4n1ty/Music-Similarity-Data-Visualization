# Music Search API
**Python · FastAPI · HTTPX · iTunes Search**

A small asynchronous API that searches the iTunes catalog and returns track metadata with preview URLs. Despite the repository name, the current snapshot implements search and filtering; it does not include a similarity model or visualization frontend.

## Run locally

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install fastapi httpx uvicorn
python -m uvicorn main:app --reload
```

Open **http://127.0.0.1:8000/docs** for the generated API explorer.

```bash
curl --get http://127.0.0.1:8000/search --data-urlencode "q=jazz" --data "limit=5"
```

## Search parameters

| Parameter | Behavior |
| --- | --- |
| `q` | General search text |
| `track_name`, `artist_name` | More specific search; takes precedence over `q` |
| `limit` | Upstream result limit, 1–200; default 25 |
| `country` | Two-character storefront code; default `us` |

Results contain `trackId`, `trackName`, `artistName`, `primaryGenreName`, and `previewUrl`. Items without previews are removed. When an artist is specified, the service also applies a case-insensitive substring filter, so the returned count may be smaller than the requested limit.

## Implementation and limits

All application code is in [main.py](main.py). HTTPX uses an asynchronous client with a 10-second upstream timeout. The service depends on iTunes availability and does not cache requests.

Missing search terms return an error object; upstream HTTP errors currently propagate rather than being translated into a custom API response. No dependency lockfile or automated tests are included. Preview availability and usage remain subject to the upstream provider.
