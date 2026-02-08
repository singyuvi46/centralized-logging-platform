# Centralized logging infrastructure

This repository contains **only** centralized logging and log-shipping infrastructure. No application or business logic is included by design.

## Stack

- **Filebeat** — ships log files from a shared volume (`/apps/logs`) to Logstash
- **Logstash** — receives logs over Beats, enriches and forwards to Elasticsearch
- **Elasticsearch** — stores and indexes logs
- **Kibana** — UI for searching and visualizing logs (behind nginx)
- **nginx** — TLS termination for Kibana

Applications integrate by writing logs (e.g. NDJSON) to the same volume that Filebeat reads, or by running Filebeat as a sidecar to their container.

---

## Run locally

**Prerequisites:** Docker and Docker Compose.

1. **Clone and enter the repo.**

   ```bash
   git clone https://github.com/singyuvi46/centralized-logging-platform.git
   cd centralized-logging-platform
   ```

2. **Create environment file from template.**

   ```bash
   cp env.example .env
   ```

   Set strong passwords in `.env` for any shared or production use. Do not commit `.env`.

3. **Generate TLS certificates.**

   ```bash
   chmod +x tls/gen-certs.sh && ./tls/gen-certs.sh
   ```

   Generated certs under `tls/` are gitignored. The script creates the CA and server certs required by Filebeat, Logstash, Elasticsearch, Kibana, and nginx.

4. **Start the stack.**

   ```bash
   docker compose up -d
   ```

   You should see `suljhaoo-elasticsearch`, `suljhaoo-logstash`, `suljhaoo-filebeat`, `suljhaoo-kibana`, `suljhaoo-nginx` (and `suljhaoo-es-setup` once). Open **https://localhost** and accept the self-signed certificate to reach the Kibana login page. Use the `kibana_user` credentials from `.env` (`KIBANA_USER_PASSWORD`).

5. **Tear down.**

   ```bash
   docker compose down -v
   ```

---

## Documentation

- **Logging design and operations:** `docs/logging/`
- **Handoff for reviewers:** `HANDOFF-README.md`

## CI/CD

CI/CD is intentionally disabled for now. This repository is focused on local infra setup and manual testing. CI will be added later when requirements are finalized.
