# Post-Deploy Manual Steps

These steps must be done by YOU after bringing up the stack.

## Before First Start

### 1. Install Loki Docker Driver Plugin
```bash
docker plugin install grafana/loki-docker-driver:latest --alias loki --grant-all-permissions
```
Without this, services using `driver: loki` will fail to start.

### 2. Set Docker Desktop Memory
Go to Docker Desktop > Settings > Resources > Advanced
- Memory: 4.5 GB (minimum 4GB)
- CPUs: 4 (recommended)
- Swap: 1 GB

### 3. Change Grafana Admin Password
Edit `configs/.env` and replace `CHANGE_ME_TO_A_STRONG_PASSWORD` with a real password:
```
GRAFANA_ADMIN_PASSWORD=your-actual-strong-password-here
```

## After First Start

### 4. Change SonarQube Admin Password
1. Open http://localhost:9000
2. Login with admin / admin
3. It will force you to change the password on first login
4. Set a strong password

### 5. Rotate Leaked API Keys
- **Anthropic API key** (was visible in .env, now removed): Go to https://console.anthropic.com and rotate it
- **Gemini API key**: If `configs/.env` was ever committed to git, rotate it at https://console.cloud.google.com

## Running the Stack

### Start all services:
```bash
cd D:/rag-production-stack/configs
docker compose up -d
```

### Run HIPAA scan (on demand):
```bash
docker compose --profile scan run --rm checkov
```

### Run container vulnerability scan (on demand):
```bash
docker compose --profile scan run --rm trivy
```

### Run SSL certificate renewal (on demand):
```bash
docker compose --profile certbot up certbot
```

## Regular Maintenance

### 6. Set Up Daily Backup
Create a Windows Task Scheduler task:
- Program: `bash`
- Arguments: `D:/rag-production-stack/scripts/backup.sh`
- Schedule: Daily at 2:00 AM
- Run whether user is logged on or not

### 7. Verify Backups Monthly
```bash
bash D:/rag-production-stack/scripts/verify-backup.sh
```

## Access URLs (After Nginx is Running)

| Service | URL |
|---------|-----|
| LightRAG | https://healthcodeanalysis.com/lightrag/ |
| Grafana | https://healthcodeanalysis.com/grafana/ |
| Jaeger | https://healthcodeanalysis.com/jaeger/ |
| Prometheus | https://healthcodeanalysis.com/prometheus/ |
| Authelia | https://healthcodeanalysis.com/authelia/ |
| SonarQube | http://localhost:9000 (local only) |
| AlertManager | http://localhost:9093 (local only) |

All /lightrag/, /grafana/, /jaeger/, /prometheus/ routes require Authelia 2FA login.

## RAG-Anything (Multimodal Document Processing)

### Build the image (first time only):
```bash
cd D:/rag-production-stack/configs
docker compose --profile rag build raganything
```

### Process documents:
```bash
# Single file
docker compose --profile rag run --rm raganything /app/data/inputs/yourfile.pdf

# All files in inputs directory
docker compose --profile rag run --rm raganything --dir /app/data/inputs/

# Query after processing
docker compose --profile rag run --rm raganything --query "What are the main findings?" --mode hybrid
```

RAG-Anything uses the same Gemini 2.5 Flash API key from `.env`. It processes PDFs, Office docs, images, tables, and equations into a multimodal knowledge graph.
