# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Overview

This repository provides a Docker Compose-based local setup for Apache DevLake v1.0.3-beta7. DevLake is a data engineering platform that collects, analyzes, and visualizes data from DevOps tools. This setup includes MySQL (database), Grafana (visualization), DevLake core (data collection engine), and Config UI (web interface).

## Common Commands

### Starting and Managing Services

```bash
# Start all services
docker-compose up -d

# Stop all services
docker-compose down

# View logs from all services
docker-compose logs -f

# View logs from a specific service
docker-compose logs -f devlake
docker-compose logs -f grafana
docker-compose logs -f mysql
docker-compose logs -f config-ui

# Restart a specific service
docker-compose restart devlake

# Check service status
docker-compose ps

# Stop services and remove volumes (clean slate)
docker-compose down -v
```

### Accessing Services

- **Config UI**: http://localhost:4000 (main web interface)
- **Grafana**: http://localhost:3002 or http://localhost:4000/grafana
- **DevLake API**: http://localhost:8080
- **MySQL**: localhost:3306

### Database Access

```bash
# Connect to MySQL
docker-compose exec mysql mysql -u merico -pmerico lake

# Connect as root
docker-compose exec mysql mysql -u root -padmin

# Backup database
docker-compose exec mysql mysqldump -u root -padmin lake > backup.sql

# Restore database
docker-compose exec -T mysql mysql -u root -padmin lake < backup.sql
```

## Architecture

### Service Stack

The application runs as 4 interconnected Docker containers:

1. **mysql** - MySQL 8 database storing all DevLake data
   - Database: `lake` (main) and `lake_test` (for E2E tests)
   - User: `merico` / Password: `merico`
   - Root password: `admin`
   - Character set: utf8mb4 with utf8mb4_bin collation

2. **devlake** - Core data collection and processing engine
   - Connects to MySQL and various data sources (GitHub, Jira, GitLab, etc.)
   - Runs data pipelines to collect and transform data
   - REST API on port 8080
   - Configuration via `.env` file

3. **grafana** - Dashboard and visualization layer
   - Pre-configured with DevLake dashboards
   - Reads from the `lake` database
   - Accessible through Config UI or directly on port 3002

4. **config-ui** - Web-based configuration interface
   - Primary user interface for managing data sources and pipelines
   - Proxies to both DevLake API and Grafana

### Configuration

All configuration is managed through the `.env` file:

- **Database connection**: `DB_URL` points to the MySQL container
- **Plugin directories**: `PLUGIN_DIR` and `REMOTE_PLUGIN_DIR` specify where plugins are loaded
- **API settings**: Rate limiting (`API_REQUESTS_PER_HOUR`), timeout (`API_TIMEOUT`), retry behavior
- **Pipeline behavior**: Parallel execution (`PIPELINE_MAX_PARALLEL`), resume on restart (`RESUME_PIPELINES`)
- **Security**: SSL verification (`IN_SECURE_SKIP_VERIFY`), endpoint blacklisting, encryption keys
- **Data collection**: Git extractor options, commit stats, subtask defaults
- **Logging**: Levels for DB and application logging

### Data Flow

1. User configures data sources via Config UI (port 4000)
2. Config UI sends requests to DevLake API (port 8080)
3. DevLake collects data from external sources (GitHub, Jira, etc.)
4. Raw and transformed data stored in MySQL
5. Grafana reads from MySQL to display dashboards
6. Users view insights via Grafana dashboards through Config UI

## Key Configuration Options

### Important .env Variables

- `DB_URL`: Database connection string (must match MySQL container settings)
- `ENCRYPTION_SECRET`: Encrypt sensitive credentials (leave empty to skip encryption)
- `PIPELINE_MAX_PARALLEL`: Control concurrent pipeline execution (default: 1)
- `API_REQUESTS_PER_HOUR`: Rate limit for API calls to data sources (default: 10000)
- `SKIP_COMMIT_FILES`: Skip collecting commit file changes (default: true, saves space)
- `ENABLE_SUBTASKS_BY_DEFAULT`: Control which plugin subtasks run automatically

### Security Considerations

- The `.env` file contains sensitive configuration and should not be committed with secrets
- `ENCRYPTION_SECRET` should be set in production environments
- MySQL credentials are hardcoded for local development (change for production)
- `IN_SECURE_SKIP_VERIFY` allows untrusted certificates (use cautiously)

## Volumes

Persistent data is stored in Docker volumes:

- `mysql-storage`: MySQL database files
- `grafana-storage`: Grafana settings and dashboards
- `devlake-log`: DevLake application logs

To completely reset the environment, remove volumes with `docker-compose down -v`.
