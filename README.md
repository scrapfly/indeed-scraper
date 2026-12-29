<p align="center">
  <a href="https://scrapfly.io/scrapers/indeed"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Indeed Scraper for Python. Job search and listing details." width="100%">
  </picture></a>
</p>

# Indeed Scraper for Python

Start with an Indeed search URL. Use the job keys from your results with `scrape_jobs` to retrieve individual postings.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-indeedcom) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/indeed-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [indeed.py](indeed.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_jobs` | `job_keys` | None |
| `scrape_search` | `url` | `max_results` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_jobs '{"job_keys": ["JOB_KEYS"]}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_jobs`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "jobTitle": {"type": "string"},
      "subtitle": {"type": "string"},
      "jobType": {"type": "string"},
      "companyName": {"type": "string"},
      "description": {"type": "string"},
      "companyImagesModel": {
        "type": "object",
        "properties": {"logoUrl": {"type": ["string", "null"]}}
      },
      "companyReviewModel": {
        "type": ["object", "null"],
        "properties": {
          "desktopCompanyLink": {"type": "string"},
          "companyName": {"type": "string"},
          "ratingsModel": {
            "type": "object",
            "properties": {"count": {"type": "integer"}, "rating": {"type": "number"}}
          }
        }
      }
    }
  }
}
```

<details>
<summary><code>scrape_search</code> · jobkey, jobLocationCity, jobLocationState, company</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "jobkey": {"type": "string"},
      "jobLocationCity": {"type": "string"},
      "jobLocationState": {"type": "string"},
      "company": {"type": "string"},
      "companyRating": {"type": "number"},
      "companyReviewCount": {"type": "integer"},
      "displayTitle": {"type": "string"}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/indeed-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
