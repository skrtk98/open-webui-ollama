# Open WebUI Local LLM Stack

A Docker Compose stack for Open WebUI, Ollama, PostgreSQL + pgvector, SearXNG, Docling, LiteLLM, optional Uptime Kuma, and optional ngrok exposure.

The Japanese documentation is available in [README.ja.md](README.ja.md).

## Directory layout

```text
open-webui-ollama/
├── compose.yml
├── compose.gpu.yml
├── .env.example
├── .gitignore
├── config/
│   ├── litellm/config.yaml
│   ├── ngrok/ngrok-policy.example.yml
│   ├── postgres/init/01-pgvector.sql
│   └── searxng/settings.yml
├── docker/docling/
│   ├── .dockerignore
│   └── Dockerfile
├── README.md
├── README.ja.md
└── LICENSE
```

## Components

- Open WebUI with persistent application data
- Ollama with persistent model storage
- PostgreSQL with pgvector
- SearXNG for web search
- Docling for document extraction
- LiteLLM as the standard OpenAI-compatible gateway
- Uptime Kuma as optional local monitoring
- ngrok as an optional external access layer
- Automated local PostgreSQL and application-data backups

## Requirements

- Docker Engine and Docker Compose v2
- NVIDIA Container Toolkit for the GPU profile
- An `.env` file based on `.env.example`
- `ngrok-policy.yml` based on `config/ngrok/ngrok-policy.example.yml` when using ngrok
- A local Docling image build (the Compose commands below build it automatically)

```bash
cp .env.example .env
cp config/ngrok/ngrok-policy.example.yml ngrok-policy.yml
```

Set PostgreSQL credentials, `DATABASE_URL`, `WEBUI_SECRET_KEY`, and `SEARXNG_SECRET`. Set `NGROK_DOMAIN` and `NGROK_AUTHTOKEN` only when using ngrok. Keep `.env` and the production ngrok policy private.

`WEBUI_SECRET_KEY` must remain stable across container recreation. PostgreSQL passwords containing URL-reserved characters must be URL-encoded in `DATABASE_URL`.

## Start

CPU-only stack:

```bash
docker compose up -d --build
```

The first start builds a small local Docling image that adds the Japanese Tesseract language data. Use `docker compose build docling` after changing `docker/docling/Dockerfile`.

GPU stack:

```bash
docker compose -f compose.yml -f compose.gpu.yml up -d --build
```

The GPU override also switches Docling from its CPU-only image to the CUDA 12.8 image and grants it GPU access.

Docling OCR is configured to use Tesseract with Japanese (`jpn`) and English (`eng`) language data. Tesseract itself runs on the CPU; GPU acceleration still applies to Docling's other supported pipeline models.

Without ngrok, open [http://127.0.0.1:3000](http://127.0.0.1:3000) in a browser. Open WebUI is bound to localhost only; change the host binding in `compose.yml` if access from another machine is required.

GPU stack with LiteLLM, ngrok, and Uptime Kuma:

```bash
docker compose \
  --profile ngrok \
  --profile monitoring \
  -f compose.yml \
  -f compose.gpu.yml \
  up -d --build
```

The `ngrok` and `monitoring` services are profile-gated. LiteLLM and the backup service run in the normal stack.

## Persistent data

Named volumes are used for `open-webui`, `ollama`, `postgres-data`, `docling-data`, `backup-data`, and `uptime-kuma`. Do not use `docker compose down -v` unless all data is intentionally being deleted.

PostgreSQL is the Open WebUI database. The `config/postgres/init/01-pgvector.sql` script enables the `vector` extension when a new PostgreSQL volume is initialized.

If the PostgreSQL volume already exists, run this when needed:

```bash
docker compose exec postgres psql \
  -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
  -c 'CREATE EXTENSION IF NOT EXISTS vector;'
```

## LiteLLM

LiteLLM is the standard OpenAI-compatible gateway. Open WebUI connects to `http://litellm:4000/v1`, and LiteLLM routes requests to Ollama, OpenAI, or Anthropic according to `config/litellm/config.yaml`.

The example configuration exposes a local Ollama model and OpenAI and Anthropic models. Change the model IDs to match the providers and models available in your environment.

## Backups

The `backup` service creates a PostgreSQL custom-format dump and an archive of Open WebUI and Docling data every 24 hours by default. Configure the schedule and retention with `BACKUP_INTERVAL_SECONDS` and `BACKUP_RETENTION_DAYS`.

```bash
docker compose logs -f backup
docker volume inspect open-webui-ollama_backup-data
```

The backup volume is on the same host. Copy it regularly to a separate disk or S3-compatible storage. Ollama models are excluded because they can be re-pulled and are usually much larger than application data.

## Monitoring

Start Uptime Kuma locally with:

```bash
docker compose --profile monitoring up -d
```

Open `http://127.0.0.1:3001` and add monitors for `http://open-webui:8080/health`, `http://ollama:11434/api/tags`, `http://searxng:8080/search?q=healthcheck&format=json`, and `http://docling:5001/health`.

## Web search

Open WebUI uses SearXNG through `http://searxng:8080/search?q=<query>&format=json`. The SearXNG configuration must allow JSON results. Web Search must also be enabled in Open WebUI and toggled for the relevant chat or model.

## Stop and update

```bash
docker compose --profile ngrok --profile monitoring \
  -f compose.yml -f compose.gpu.yml down

docker compose --profile ngrok --profile monitoring \
  -f compose.yml -f compose.gpu.yml pull
docker compose --profile ngrok --profile monitoring \
  -f compose.yml -f compose.gpu.yml up -d --build
```

Images are pinned by release tag and digest. Update them deliberately and test the stack before upgrading production data.

## License

This project is released under the [MIT License](LICENSE).
