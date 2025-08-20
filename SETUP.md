# Sticker Generator Application Setup Guide

## Overview
This is a Phoenix LiveView application for generating AI-powered stickers using Replicate's API and Tigris for file storage.

## Prerequisites
- Docker and Docker Compose
- Elixir 1.14+ and Erlang/OTP 25+
- PostgreSQL (if running locally)
- ngrok (for webhook testing)

## Environment Variables

Create a `.env` file from `.env.copy` and configure the following variables:

### Required Environment Variables
```bash
# Database Configuration
DATABASE_URL=ecto://postgres:postgres@localhost/sticker_dev
DATABASE_HOST=db  # Use 'db' for Docker, 'localhost' for local development

# Replicate API (for AI image generation)
REPLICATE_API_TOKEN=your_replicate_token_here
# Get token at: https://replicate.com/account/api-tokens

# Tigris Storage (for file uploads)
TIGRIS_ACCESS_KEY_ID=your_tigris_access_key
TIGRIS_SECRET_ACCESS_KEY=your_tigris_secret_key
TIGRIS_ENDPOINT=your_tigris_endpoint
BUCKET_NAME=your_bucket_name
# Get credentials at: https://www.tigrisdata.com/

# Phoenix Configuration
SECRET_KEY_BASE=your_secret_key_base_here
PHX_HOST=localhost
PORT=4000

# ngrok (for webhook testing)
NGROK_URL=https://your-ngrok-url.ngrok.io
```

## Setup Instructions

### Option 1: Docker Setup (Recommended)

1. **Clone and Navigate to Project**
   ```bash
   cd "C:\Users\arake\Downloads\Rough\Sticker gen"
   ```

2. **Create Environment File**
   ```bash
   copy .env.copy .env
   # Edit .env file with your actual tokens and credentials
   ```

3. **Build and Start Containers**
   ```bash
   docker-compose up --build -d
   ```

4. **Check Container Status**
   ```bash
   docker ps
   ```

5. **View Application Logs**
   ```bash
   docker logs stickerbaker-app -f
   ```

6. **Access Application**
   - Open browser to: http://localhost:4000
   - Or check logs for the exact URL

### Option 2: Local Development Setup

1. **Install Dependencies**
   ```bash
   mix deps.get
   mix setup
   ```

2. **Setup Database**
   ```bash
   mix ecto.create
   mix ecto.migrate
   ```

3. **Install Node Dependencies**
   ```bash
   cd assets
   npm install
   cd ..
   ```

4. **Start Phoenix Server**
   ```bash
   mix phx.server
   ```

## Configuration Details

### Database Configuration
- **Development**: PostgreSQL database
- **Docker**: Uses `stickerbaker-db` container
- **Local**: Requires local PostgreSQL installation

### File Storage (Tigris)
- Used for storing generated sticker images
- Requires Tigris account and bucket setup
- Configure endpoint and credentials in `.env`

### AI Image Generation (Replicate)
- Powers the sticker generation functionality
- Requires Replicate API token
- Optional for local development

### Webhook Testing (ngrok)
- Required for testing webhook functionality
- Start ngrok: `ngrok http 4000`
- Add the generated URL to `.env` as `NGROK_URL`

## Troubleshooting

### Common Issues

1. **Database Connection Errors**
   ```
   Error: connection refused - :econnrefused
   ```
   - **Solution**: Ensure `DATABASE_HOST=db` in `.env` for Docker
   - **Solution**: Start PostgreSQL service for local development

2. **Environment Variables Not Loading**
   ```
   Error: BUCKET_NAME not found
   ```
   - **Solution**: Rebuild containers: `docker-compose down && docker-compose up --build -d`
   - **Solution**: Verify `.env` file exists and has correct values

3. **Container Exits Immediately**
   - **Check logs**: `docker logs stickerbaker-app`
   - **Common cause**: Database connection issues
   - **Solution**: Wait for database to fully initialize

4. **Port Already in Use**
   ```
   Error: Port 4000 already in use
   ```
   - **Solution**: Stop existing processes: `docker-compose down`
   - **Solution**: Change port in `.env`: `PORT=4001`

5. **Compilation Warnings**
   - LiveView template warnings are non-critical
   - Application will still function normally

### Docker Commands

```bash
# Start containers
docker-compose up -d

# Stop containers
docker-compose down

# Rebuild containers
docker-compose up --build -d

# View logs
docker logs stickerbaker-app -f
docker logs stickerbaker-db -f

# Check container status
docker ps -a

# Restart specific service
docker-compose restart stickerbaker

# Execute commands in container
docker exec -it stickerbaker-app /bin/bash
```

### Complete Cleanup and Restart

```bash
# Stop all containers
docker-compose down

# Remove containers, networks, and volumes
docker-compose down -v --remove-orphans

# Remove images (optional)
docker rmi $(docker images -q)

# Clean up Docker system
docker system prune -a

# Restart from scratch
docker-compose up --build -d
```

## Development Workflow

1. **Make Code Changes**
2. **Rebuild Containers** (if needed)
   ```bash
   docker-compose down
   docker-compose up --build -d
   ```
3. **Check Logs**
   ```bash
   docker logs stickerbaker-app -f
   ```
4. **Test Application**
   - Visit: http://localhost:4000

## API Endpoints

- **Main Application**: http://localhost:4000
- **Health Check**: http://localhost:4000/health (if implemented)
- **API Routes**: Check `lib/sticker_web/router.ex` for available routes

## File Structure

```
sticker-gen/
├── .env                 # Environment variables
├── .env.copy           # Environment template
├── docker-compose.yml  # Docker configuration
├── Dockerfile         # Container build instructions
├── mix.exs           # Elixir dependencies
├── config/           # Application configuration
├── lib/              # Application code
├── assets/           # Frontend assets
├── priv/             # Static files and migrations
└── test/             # Test files
```

## Support

For issues:
1. Check this setup guide
2. Review application logs
3. Verify environment variables
4. Ensure all services are running

## Quick Start Checklist

- [ ] Clone repository
- [ ] Create `.env` from `.env.copy`
- [ ] Add Replicate API token
- [ ] Add Tigris credentials
- [ ] Start Docker containers
- [ ] Check application logs
- [ ] Access application at http://localhost:4000
- [ ] Test sticker generation functionality