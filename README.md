# ShopOps API

Starter Java 8 REST API for an end-to-end DevOps portfolio project.

## Run locally

Requirements: JDK 8, Maven 3.6+, and Docker Desktop.

Start PostgreSQL first:

```bash
docker compose up -d
```

Then start the API:

```bash
mvn spring-boot:run
```

The API listens on `http://localhost:8080`. PostgreSQL stores data in a Docker volume, so products survive API restarts.

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/products` | List products |
| GET | `/api/products/{id}` | Get one product |
| POST | `/api/products` | Create a product |
| PUT | `/api/products/{id}` | Update a product |
| DELETE | `/api/products/{id}` | Delete a product |
| GET | `/actuator/health` | Application health |

Example:

```bash
curl -X POST http://localhost:8080/api/products \
  -H 'Content-Type: application/json' \
  -d '{"name":"Coffee Mug","price":12.50}'
```

## Run the API and PostgreSQL with Docker Compose

Create a local environment file from the example and set a development password:

```bash
cp .env.example .env
```

Then start the stack:

```bash
docker compose up -d --build shopops-api
```

Compose builds the API image, starts the PostgreSQL container, waits for its health check, and then starts the API. Open `http://localhost:8080/actuator/health` to check the service. To stop the stack, run `docker compose down`; the named database volume is retained.

## Next milestones

1. Add request validation and automated tests.
2. Replace H2 with PostgreSQL and add schema migrations.
3. Add CI to build, test, scan, and publish the container image.
4. Deploy to a Kubernetes cluster with configuration and secrets managed separately.
5. Add metrics dashboards, centralized logs, alerts, and deployment health checks.
