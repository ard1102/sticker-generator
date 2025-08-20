# Quick Restart Commands

## To Start the Application from Scratch

### 1. Ensure Environment is Configured
```bash
# Make sure .env file exists and is properly configured
# Copy from template if needed:
copy .env.copy .env
# Edit .env with your actual tokens and credentials
```

### 2. Start Docker Containers
```bash
# Build and start all services
docker-compose up --build -d

# Check status
docker ps

# View logs
docker logs stickerbaker-app -f
```

### 3. Access Application
- Open browser to: http://localhost:4000
- Check logs for any startup issues

## Complete Cleanup Commands (if needed)

```bash
# Stop and remove all containers
docker-compose down -v --remove-orphans

# Clean up Docker system
docker system prune -f

# Remove any remaining containers
docker ps -a
docker rm $(docker ps -aq)
```

## Troubleshooting

```bash
# If containers won't start:
docker-compose down
docker-compose up --build -d

# If database issues persist:
docker-compose down -v
docker-compose up --build -d

# Check specific service logs:
docker logs stickerbaker-app
docker logs stickerbaker-db
```

## Environment Variables Checklist

- [ ] `DATABASE_HOST=db`
- [ ] `REPLICATE_API_TOKEN=your_token`
- [ ] `TIGRIS_ACCESS_KEY_ID=your_key`
- [ ] `TIGRIS_SECRET_ACCESS_KEY=your_secret`
- [ ] `TIGRIS_ENDPOINT=your_endpoint`
- [ ] `BUCKET_NAME=your_bucket`
- [ ] `SECRET_KEY_BASE=your_secret`
- [ ] `NGROK_URL=your_ngrok_url` (optional)