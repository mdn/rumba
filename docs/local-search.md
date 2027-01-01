# Local search

Index MDN content into a local Elasticsearch and query it through a local Rumba, to test changes to search indexing or Rumba's search API.

## Prerequisites

- [Node.js](https://nodejs.org/) 24 or later, and Docker.
- Checkouts of [mdn/content](https://github.com/mdn/content) and [mdn/dex](https://github.com/mdn/dex).
- Services from `docker-compose.yml`:

  ```sh
  docker compose up -d --wait
  ```

## Build content

Build the en-US docs with [`rari`](https://github.com/mdn/rari), MDN's content build tool, from the content checkout:

```sh
cd /path/to/mdn/content
npm ci
npm run build -- --no-basic --content --locale en-US
```

This writes the docs to `build/` in the content checkout. `--no-basic --content` builds only the docs, and `--locale en-US` skips translated docs even if your `.env` sets `CONTENT_TRANSLATED_ROOT`. The output takes about 800 MB.

The first run downloads `rari`'s data packages; set `GH_TOKEN` to avoid GitHub API rate limits. After that, a build takes seconds.

## Index

Index the build with the indexing script in Dex's `deployer-js` package:

```sh
cd /path/to/mdn/dex/deployer-js
npm ci
node main.js search-index /path/to/mdn/content/build --url http://localhost:9200
```

This creates a new `mdn_docs_<timestamp>` index, points the `mdn_docs` alias (which Rumba queries) at it, and deletes older indexes. Re-run it after rebuilding content or changing the Dex indexing code.

## Query

Start Rumba as in the [Quickstart](../README.md#quickstart) (`cargo run`). `.settings.dev.toml` points search at `http://localhost:9200`.

Then search through the API:

```sh
curl 'http://localhost:8000/api/v1/search?q=flexbox'
```

## Stop

```sh
docker compose stop  # keep containers and their data
docker compose down -v  # remove containers and their data
```
