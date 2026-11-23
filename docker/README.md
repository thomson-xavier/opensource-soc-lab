# Docker Deployment

Example container setup for the case management, enrichment, and threat intelligence layer: **TheHive, Cortex, and MISP**.

> **Attribution:** the original deployment followed the community project [BlackPerl-DFIR/SOC-OpenSource](https://github.com/BlackPerl-DFIR/SOC-OpenSource). For the community-maintained version, refer to that project and keep its license and credit. The files here are independently written templates.
>
> **Status:** sanitized reference templates with no real secrets, hostnames, or company data. They have **not** been tested as shipped, so validate them in a lab and check image tags and settings against the official documentation of each project before relying on them.

## Layout

```
docker/
├── docker-compose.yml      # TheHive, Cortex, MISP and their databases
├── .env.example            # copy to .env and set real values
├── thehive/application.conf
└── cortex/application.conf
```

Wazuh, Shuffle, and Uptime Kuma are deployed separately and are not covered here.

## Services

| Service | Purpose | Access (localhost only) |
|---|---|---|
| `thehive` | Case management | http://127.0.0.1:9000 |
| `cortex` | Analyzers and responders | http://127.0.0.1:9001 |
| `misp-core` | Threat intelligence | https://127.0.0.1:8443 |
| `cassandra`, `elasticsearch` | TheHive / Cortex databases | internal only |
| `misp-db`, `misp-redis`, `misp-modules` | MISP database, cache, enrichment modules | internal only |

Ports are bound to `127.0.0.1` on purpose. Put a reverse proxy with TLS (or a VPN) in front if other machines need access.

## Quick Start (lab)

```bash
cd docker
cp .env.example .env
# edit .env: replace every CHANGE_ME value with a strong, unique secret

docker compose config      # validate syntax and variables
docker compose up -d
docker compose ps
docker compose logs -f
```

Host requirement for Elasticsearch: `sudo sysctl -w vm.max_map_count=262144` (make it persistent in `/etc/sysctl.conf`).

Suggested host size for a lab: 4 CPU cores and 12 to 16 GB RAM, since Elasticsearch, Cassandra, and MISP are all memory-hungry.

## First-Run Notes

**Cortex**
1. Open Cortex and run the database update when prompted
2. Create the administrator and an organization
3. Create an API user for TheHive and copy its API key into `CORTEX_API_KEY` in `.env`
4. Restart TheHive: `docker compose up -d thehive`
5. Enable only the analyzers you need and add their API keys inside Cortex

**TheHive**
- Change the default administrator credentials immediately (see the TheHive documentation for the initial login)

**MISP**
- First start can take several minutes while the database is initialized
- Log in with `MISP_ADMIN_EMAIL` and `MISP_ADMIN_PASSWORD`, then change the password
- Create a **dedicated API user** for Shuffle and Cortex instead of using the admin key
- Enable feeds gradually and review quality and volume first

## Security Checklist

- [ ] Every `CHANGE_ME` value replaced with a strong, unique secret
- [ ] `.env` never committed (it is listed in `.gitignore`)
- [ ] Ports not exposed publicly; access through a TLS reverse proxy or VPN
- [ ] Elasticsearch security enabled for anything beyond a lab (disabled in this template for simplicity)
- [ ] Cortex mounts the Docker socket to run analyzers. This is powerful access, so restrict who can reach Cortex and keep it off untrusted networks
- [ ] Image tags pinned (including `MISP_TAG`) and updated deliberately
- [ ] Separate API keys per integration so they can be rotated independently
- [ ] Backups configured and a restore tested (see `docs/monitoring.md`)

## Data and Backups

All data lives in named volumes. Back them up (or dump the databases) and store copies off the host.

| Volume | Contents |
|---|---|
| `cassandra_data` | TheHive database |
| `elasticsearch_data` | Search indexes for TheHive and Cortex |
| `thehive_files` | Case attachments |
| `cortex_jobs` | Temporary analyzer job data |
| `misp_db` | MISP database |
| `misp_files`, `misp_config`, `misp_logs` | MISP files, configuration, and logs |

For consistent MISP backups, prefer a database dump (for example with `mysqldump`) over copying live database files.

## Updating

1. Read the release notes of each component, including migration notes
2. Back up all volumes
3. Change the versions in `.env`
4. `docker compose pull && docker compose up -d`
5. Check logs and test the pipeline end to end

## Troubleshooting

| Symptom | Things to check |
|---|---|
| Elasticsearch exits immediately | `vm.max_map_count`, memory limits, volume permissions |
| TheHive will not start | Cassandra and Elasticsearch not ready yet; check their logs and wait |
| Analyzers fail in Cortex | Docker socket mounted? Job directory paths identical inside and outside the container? |
| MISP page not loading | `docker compose logs misp-core`; database and Redis passwords must match `.env`; first start is slow |
| Out-of-memory kills | Lower heap sizes in `.env` or add RAM |
