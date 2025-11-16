# Docker Setup Guide for Patient Service

## Files Created

1. **Dockerfile** - Multi-stage build configuration
2. **.dockerignore** - Excludes unnecessary files from Docker context
3. **docker-compose.yml** - Orchestration file for easy deployment

## Building the Docker Image

### Option 1: Using Docker directly

Navigate to the patient-service directory and build:
```bash
cd patient-service
docker build -t patient-service:latest .
```

### Option 2: Using Docker Compose (from root directory)

```bash
docker-compose build
```

## Running the Container

### Option 1: Using Docker directly

```bash
docker run -p 4000:4000 patient-service:latest
```

### Option 2: Using Docker Compose

```bash
docker-compose up -d
```

## Verifying the Container

Check if the service is running:
```bash
docker ps
```

Access the application at `http://localhost:4000`

Access H2 Console at `http://localhost:4000/h2-console`

## Stopping the Container

### Using Docker:
```bash
docker stop <container-id>
```

### Using Docker Compose:
```bash
docker-compose down
```

## Docker Image Details

- **Base Image (Build)**: maven:3.9.9-eclipse-temurin-21
- **Base Image (Runtime)**: eclipse-temurin:21-jre-alpine (lightweight)
- **Port**: 4000
- **Database**: H2 (in-memory)
- **Java Version**: 21

## Multi-Stage Build Benefits

The Dockerfile uses a 2-stage build:
1. **Builder Stage**: Compiles your application with Maven
2. **Runtime Stage**: Runs the compiled JAR with minimal JRE

This approach reduces the final image size significantly.

## Common Commands

### View logs
```bash
docker logs <container-id>
```

### View logs with Docker Compose
```bash
docker-compose logs patient-service
```

### Remove image
```bash
docker rmi patient-service:latest
```

### List images
```bash
docker images | grep patient-service
```

## Environment Variables (for docker-compose)

You can modify environment variables in `docker-compose.yml`:
- `SPRING_APPLICATION_NAME` - Application name
- `SPRING_DATASOURCE_URL` - Database URL
- `SERVER_PORT` - Application port
- Other Spring Boot properties as needed

## Next Steps

1. Install Docker Desktop if not already installed
2. Build the image using one of the options above
3. Run the container
4. Test the API using the requests in `api-requests/patient-service/`

## Troubleshooting

- **Port already in use**: Change port mapping in docker-compose.yml or use a different port
- **Build fails**: Ensure Maven and Java dependencies are correct in pom.xml
- **Container exits immediately**: Check logs with `docker logs <container-id>`
