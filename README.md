# Formbricks Quickstart with MinIO

A complete Docker Compose setup for running Formbricks with PostgreSQL, Redis, and MinIO (S3-compatible storage).

## Services Included

- **Formbricks** - Open-source survey platform (Port 3000)
- **PostgreSQL** - Database with pgvector extension (Internal)
- **Redis/Valkey** - Caching, rate limiting, and audit logging (Port 6379)
- **MinIO** - S3-compatible object storage (Ports 9000, 9001)

## Prerequisites

- Docker Desktop installed
- Docker Compose

## Quick Start

1. **Clone this repository:**
   ```bash
   git clone <your-repo-url>
   cd formbricks-quickstart
   ```

2. **Start all services:**
   ```bash
   docker compose up -d
   ```

3. **Wait for services to be ready** (approximately 30 seconds)

4. **Access the applications:**
   - Formbricks: http://localhost:3000
   - MinIO Console: http://localhost:9001

## Default Credentials

### MinIO
- **Username:** minioadmin
- **Password:** minioadmin

### PostgreSQL
- **Username:** postgres
- **Password:** postgres
- **Database:** formbricks

## Configuration

The setup includes pre-configured environment variables for:

- WEBAPP_URL: `http://localhost:3000`
- NEXTAUTH_URL: `http://localhost:3000`
- Pre-generated secure keys for NEXTAUTH_SECRET, ENCRYPTION_KEY, and CRON_SECRET
- S3 storage configuration pointing to MinIO

### S3/MinIO Configuration

File uploads in Formbricks are configured to use MinIO:
- **Bucket:** formbricks
- **Endpoint:** http://localhost:9000
- **Access Key:** minioadmin
- **Secret Key:** minioadmin

## Managing Services

### View running containers:
```bash
docker compose ps
```

### View logs:
```bash
# All services
docker compose logs -f

# Specific service
docker compose logs -f formbricks
```

### Stop services:
```bash
docker compose down
```

### Stop and remove volumes (data will be lost):
```bash
docker compose down -v
```

### Restart a specific service:
```bash
docker compose restart formbricks
```

## Volumes

The following Docker volumes are created for data persistence:

- `postgres` - PostgreSQL data
- `redis` - Redis data
- `minio` - MinIO object storage

## Customization

### Change MinIO Credentials

1. Edit `docker-compose.yml` and update:
   - `MINIO_ROOT_USER`
   - `MINIO_ROOT_PASSWORD`
   - `S3_ACCESS_KEY`
   - `S3_SECRET_KEY`

2. Recreate the containers:
   ```bash
   docker compose up -d --force-recreate
   ```

### Use External Services

You can configure Formbricks to use external services by:

1. Removing the service from `docker-compose.yml`
2. Updating the corresponding environment variables with external URLs

## Troubleshooting

### Formbricks shows "Internal Server Error"

Check the logs:
```bash
docker compose logs formbricks
```

Common issues:
- Missing environment variables
- Database connection issues
- MinIO not accessible

### MinIO Console not accessible

Ensure the MinIO container is healthy:
```bash
docker compose ps minio
```

### Port conflicts

If ports 3000, 9000, or 9001 are already in use, modify the port mappings in `docker-compose.yml`:
```yaml
ports:
  - "NEW_PORT:3000"  # Change NEW_PORT to an available port
```

## Production Deployment

⚠️ **This setup is for development/testing purposes.** For production:

1. Change all default passwords
2. Generate new secure keys for NEXTAUTH_SECRET, ENCRYPTION_KEY, and CRON_SECRET
3. Configure proper domain names and SSL/TLS
4. Set up proper backup strategies for volumes
5. Configure email settings (SMTP)
6. Review and configure all security settings

## More Information

- [Formbricks Documentation](https://formbricks.com/docs)
- [MinIO Documentation](https://min.io/docs/minio/linux/index.html)
- [Docker Compose Documentation](https://docs.docker.com/compose/)

## License

This configuration is provided as-is. Please refer to individual service licenses:
- Formbricks: [AGPLv3](https://github.com/formbricks/formbricks/blob/main/LICENSE)
- MinIO: [AGPLv3](https://github.com/minio/minio/blob/master/LICENSE)
