# Harbor Notes — Containerized Development Environment

This project containerizes [**Harbor Notes**](https://hub.docker.com/r/ukpaka/harbor-notes), a Node.js/Express note-taking application, using [**Docker**](https://www.docker.com/) and [**Docker Compose**](https://docs.docker.com/compose/).

The application runs as a reproducible, multi-container environment consisting of the backend, PostgreSQL database, database administration interface, and Nginx reverse proxy. Rather than managing each service independently, Docker Compose orchestrates the entire stack within a shared Docker network.

## What Was Done

### 1. Migrated Storage from Local JSON to PostgreSQL

- Updated the Express backend (`server.js`) to support PostgreSQL using the [**node-postgres (`pg`)**](https:hub.docker.com/_/postgres) driver.
- Replaced JSON-based note persistence with database-backed operations when PostgreSQL is configured.
- Configured PostgreSQL connection variables (`PGHOST`, `PGUSER`, `PGPASSWORD`, `PGDATABASE`) to allow the backend to communicate with the database container over Docker's internal network.

### 2. Multi-Service Architecture (`compose.yaml`)

Orchestrated four interconnected services:

- **`harbor-notes` (`ukpaka/harbor-notes`):** The Node.js/Express backend responsible for application logic and API requests. Kept internal to the Docker network, with no host ports exposed directly.
- **`db` (`postgres:18`):** The PostgreSQL database responsible for persistent application data, using the `notes` database.
- **`adminer` (`adminer`):** A lightweight, web-based database management interface used to inspect tables, execute SQL queries, and verify database operations.
- **`nginx` (`nginx`):** Acts as a reverse proxy and single entry point, routing incoming HTTP requests to the Harbor Notes backend and Adminer through a custom `nginx.conf`.

### 3. Startup Ordering with Healthchecks

- Added a PostgreSQL healthcheck using `pg_isready` to verify database readiness.
- Configured `harbor-notes` with `depends_on` and `condition: service_healthy`.
- Ensured the backend starts only after PostgreSQL reports that it is ready to accept connections, avoiding database initialization race conditions.

### 4. Data Persistence with Bind Mounts

Used Docker bind mounts to persist data and maintain access to local configuration files:

- **`./database:/var/lib/postgresql`** — Persists PostgreSQL database files on the host machine.
- **`./data:/app/data`** — Mounts the application's local data directory.
- **`./nginx.conf:/etc/nginx/nginx.conf`** — Mounts the custom Nginx configuration into the reverse proxy container.

These mounts allow persistent data and configuration to remain accessible outside the lifecycle of individual containers.

## How to Run

### 1. Start the Entire Stack

From the project directory, run:

```bash
docker compose up -d
```

### 2. Access the Services

| Service | URL | Purpose |
|---|---|---|
| Harbor Notes | http://localhost:8080 | Note-taking application |
| Adminer | http://localhost:8080/adminer/ | Database administration (through the configured Nginx route) |

**Adminer connection details:**

| Field | Value |
|---|---|
| System | PostgreSQL |
| Server | `db` |
| Username | `postgres` |
| Password | `postgres` |
| Database | `notes` |

### 3. View Logs and Stop the Environment

Follow logs from all services:

```bash
docker compose logs -f
```

Stop and remove the containers and default Compose network:

```bash
docker compose down
```

**Note:** `docker compose down` does not remove the bind-mounted database files, so PostgreSQL data remains available when the stack is started again.
