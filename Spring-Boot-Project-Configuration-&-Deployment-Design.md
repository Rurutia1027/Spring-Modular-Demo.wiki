## Overview 
This document describes the configuration, deployment, and environment management strategy for a Spring Boot project using: 
- ShardingSphere for database sharding 
- Flyway for database migrations 
- Redis for caching 
- Consul for service discovery 
- Docker & Docker Compose for containerized deployment 

The goal is to clearly separate **development**, **production**, and **container internal** configurations, ensuring reliable builds, deploys, and environment portability. 

---

## Environment Profiles 
Spring Boot supports **profiles** to separate configuration: 

#### Profile: `dev` 
- Usage: Local development
- Database / Service Access: Connects to external, developer-accessible services
- Notes: Used during CI/unit testing and normal local runs

#### Profile: `prod` 
- Usage: Production / Docker 
- Database / Service Access: Connects to internal services within Docker network
- Notes: Used when running inside Docker containers

#### Profile: `build-docker-image`
- Usage: Docker image build process 
- Notes: Prepares the application for packaging into a Docker image; can use dev-like configuration internally if needed for tests

#### Profile: `push-docker-image`
- Usage: Docker image push process
- Notes: Handles tagging, versioning, and pushing the built image to a container registry; does not require full runtime configuration. 


### Implementation
- `application.yml` -> Common configuration 
- `application-dev.yml` -> Local development overrides 
- `application-prod.yml` -> Docker / production overrides 
- `application-build-docker-image.yml` → Overrides used during image build
- `application-push-docker-image.yml` → Overrides used during image push
---

## Docker Compose Example
```yaml 
version: '3.9'

services:
  spring-project:
    image: nanachi1027/project:1.0-SNAPSHOT
    container_name: spring-project
    ports:
      - "8101:8101"
    environment:
      SPRING_PROFILES_ACTIVE: prod
      SPRING_CONFIG_LOCATION: classpath:application.yml
      SPRING_DATASOURCE_URL: jdbc:shardingsphere:classpath:shardingsphere-config.yaml
      SPRING_DATASOURCE_USERNAME: admin
      SPRING_DATASOURCE_PASSWORD: admin

  mysql:
    image: mysql:8.0
    container_name: mysql
    environment:
      MYSQL_ROOT_PASSWORD: admin
      MYSQL_DATABASE: demo
      MYSQL_USER: admin
      MYSQL_PASSWORD: admin
    ports:
      - "3306:3306"

  redis:
    image: redis:7.0
    container_name: redis
    ports:
      - "6379:6379"

  consul:
    image: consul:1.16
    container_name: consul
    ports:
      - "8500:8500"
```

### Key Points
- Internal access: Use container names (mysql, redis, consul) instead of localhost for inter-service communication. 
- ShardingSphere YAML: Can reside in the container image, or mounted as a volume for easier updates without rebuilding. 
- Environment Variables: Overrides all service-specific addresses and credentials via `docker-compose.yml`.

---

## Database Sharding Configuration 
- Use `shardingsphere-config.yaml` for all sharding logic.
- Spring Boot datasource points to: 
```yaml 
SPRING_DATASOURCE_URL: jdbc:shardingsphere:classpath:shardingsphere-config.yaml
SPRING_DATASOURCE_USERNAME: admin
SPRING_DATASOURCE_PASSWORD: admin
```

- ShardingSphere delays actual database connection, which prevents Maven package or build-time failures even if some database configs are temporarily incorret.


--- 

## Flyway, Redis, and Consul Configuration 
- Flyway: Should connect to the **internal MySQL instance in Docker** (mysql:3306) during container runtime. 
- Redis: Connect via container name (redis:6379) inside Docker. 
- Consul: Connect via container name (consul:8500) inside Docker. 

#### Profile Example for Production (`application-prod.yml`)
```yaml 
spring:
  flyway:
    url: jdbc:mysql://mysql:3306/demo
    user: admin
    password: admin

  redis:
    host: redis
    port: 6379

  cloud:
    consul:
      host: consul
      port: 8500
``` 

---

## Development Environment Strategy 
- Local development connects to external hosts (`127.0.0.1 or developer network accessible DB`).
- Use `application-dev.yml` for local overrides: 

```yaml 
spring:
  datasource:
    url: jdbc:mysql://127.0.0.1:3316/demo
    username: dev
    password: dev
```

---

## Build and Deployment Recommendations 
### Avoid build-time DB dependency 
- Use ShardingSphere or in-memory DB for tests to prevent Maven package failures. 

### Externalize environment-specific config
- Use profiles and environment variables
- Avoid hardcoding database or service credentials in the image

### Volume mount YAML for ShardingSphere 
- Makes updating sharding rules easier without rebuilding images

### Separate dev vs prod profiles clearly 
- Prevent accidental production connection during local development


--- 

## Summary 
- Profile (dev/prod) handle environment-specific differences.
- Docker internal network requires container name references for DB, Redis, Consul
- ShardingSphere helps decouple build-time and runtime DB dependencies. 
- All configuration that varies per environment should be injected via environment variables or profile-specific YAML files. 
- Use volume mount for ShardingSphere YAML to enable updates without image rebuild. 