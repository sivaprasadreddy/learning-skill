# Docker Learning Guide

> **Version targeted**: Docker Engine 26.x / Docker Desktop 4.x (2024–2025)
> **Assumes**: Basic comfort with a terminal and some familiarity with how web apps work. No prior Docker knowledge required.

---

## Section 1 — Overview & Concept Map

Docker is a platform for packaging applications and their dependencies into self-contained units called **containers**. 
It solves the age-old "works on my machine" problem by ensuring that whatever you ship runs identically in development, staging, and production. In 2025 it remains the lingua franca of deployment — every cloud provider, CI system, and orchestrator speaks Docker.

### Concept Map

#### 🟢 Basics

| Concept                 | Summary                                                                               |
|-------------------------|---------------------------------------------------------------------------------------|
| Containers vs. VMs      | The core mental model — what a container is and how it differs from a virtual machine |
| Images                  | Read-only blueprints that containers are instantiated from                            |
| Docker CLI              | The `docker` command: `run`, `pull`, `ps`, `stop`, `rm`, `exec`, `logs`               |
| Dockerfile              | The recipe file that defines how an image is built                                    |
| Docker Hub & Registries | Where images live; how to pull official images and push your own                      |
| Port Mapping & Env Vars | Exposing container ports to the host; injecting runtime configuration                 |

#### 🔵 Foundational

| Concept                              | Summary                                                                   |
|--------------------------------------|---------------------------------------------------------------------------|
| Docker Compose                       | Defining and running multi-container applications with a single YAML file |
| Volumes & Data Persistence           | How to keep data alive across container restarts                          |
| Docker Networking                    | Bridge, host, and overlay networks; how containers talk to each other     |
| Image Layers & Build Cache           | How Docker layers work and how to write Dockerfiles that build fast       |
| Multi-stage Builds                   | Producing lean production images by separating build-time from run-time   |
| `.dockerignore` & Image Optimization | Keeping images small and builds fast                                      |
| Health Checks                        | Letting Docker know when a container is actually ready                    |

#### 🔴 Advanced

| Concept                          | Summary                                                                        |
|----------------------------------|--------------------------------------------------------------------------------|
| Docker Security                  | Non-root users, read-only filesystems, capability dropping, secrets management |
| Resource Limits                  | CPU and memory constraints; avoiding runaway containers in production          |
| Multi-platform Builds (`buildx`) | Building `linux/amd64` and `linux/arm64` images from one machine               |
| Docker in CI/CD                  | Layer caching strategies, registry auth, build-time args in pipelines          |
| Registry Management              | Private registries, image signing (cosign), vulnerability scanning             |
| Logging & Observability          | Log drivers, structured logging, integrating with Prometheus/Grafana           |
| Introduction to Orchestration    | When you outgrow Compose — Swarm basics and the bridge to Kubernetes           |

---

## Section 2 — Weekly Learning Schedule

> Assumes 1–2 hours/day, 5 days/week.

### Week 1: The Container Mental Model

This week is about rewiring how you think about running software. You'll go from "I install things on my machine" to "I run things in isolated containers."

- **Day 1**: Read "What is Docker?" and watch a 20-min intro video. Understand containers vs. VMs. Install Docker Desktop.
- **Day 2**: Pull your first images (`hello-world`, `nginx`, `postgres`). Run them, inspect them with `docker ps` and `docker logs`.
- **Day 3**: Explore `docker run` flags: `-d`, `-p`, `-e`, `--name`, `--rm`. Run nginx on port 8080 and visit it in a browser.
- **Day 4**: Learn `docker exec` to open a shell inside a running container. Poke around the filesystem.
- **Day 5**: Review. Clean up containers and images with `docker stop`, `docker rm`, `docker rmi`. Practice until the CLI feels natural.

---

### Week 2: Building Your Own Images

This week you'll write your first Dockerfiles and build custom images.

- **Day 1**: Read the Dockerfile reference. Learn `FROM`, `RUN`, `COPY`, `CMD`, and `EXPOSE`. Write a Dockerfile for a simple Python or Node app.
- **Day 2**: Build and tag your image with `docker build -t myapp:v1 .`. Run it. Break it intentionally to learn error messages.
- **Day 3**: Learn the difference between `CMD` and `ENTRYPOINT`. Experiment with both.
- **Day 4**: Push your image to Docker Hub. Tag it properly (`username/myapp:v1`). Pull it from a different directory to prove it works.
- **Day 5**: Review `.dockerignore`. Add one to your project. Observe the build context size shrink.

---

### Week 3: Compose & Multi-Container Apps

This week you'll compose real-world application stacks — a web app, a database, maybe a cache.

- **Day 1**: Read the Docker Compose docs. Understand `services`, `ports`, `environment`, `depends_on`. Write a `compose.yaml` for your app + a Postgres database.
- **Day 2**: Master `docker compose up -d`, `docker compose logs -f`, `docker compose exec`, `docker compose down`. Practice until it's muscle memory.
- **Day 3**: Add a Redis cache service to your Compose stack. Wire the app to use it. Confirm containers can reach each other by service name.
- **Day 4**: Use environment variable files (`.env`) with Compose. Understand how to override values for different environments.
- **Day 5**: Review. Tear down and rebuild your stack from scratch using only `compose.yaml`. That's the power of Compose.

---

### Week 4: Volumes, Networking & Image Optimization

This week fills in two critical gaps: data that survives restarts, and images that aren't bloated.

- **Day 1**: Learn named volumes vs. bind mounts. Mount a Postgres data directory to a named volume. Stop and restart — confirm your data persists.
- **Day 2**: Explore Docker networking: `docker network ls`, `docker network create`, bridge vs. host mode. Understand why containers on the same Compose stack can reach each other by name.
- **Day 3**: Study image layers. Use `docker history <image>` to see layer sizes. Rewrite a Dockerfile to put frequently-changing instructions last.
- **Day 4**: Learn multi-stage builds. Write a Dockerfile that compiles a Go or Java app in one stage and copies only the binary into a minimal `alpine` or `distroless` image.
- **Day 5**: Measure before and after. Use `docker image ls` to compare sizes. Good multi-stage builds often cut image size by 10–20x.

---

### Week 5: Health Checks, Compose in Production & Security Basics

> **This week is dense — budget a bit of extra time.**

- **Day 1**: Add `HEALTHCHECK` to a Dockerfile. Watch `docker ps` report healthy/unhealthy. Wire `depends_on: condition: service_healthy` in Compose.
- **Day 2**: Learn Docker secrets (`docker secret` / Compose `secrets:`). Never pass passwords as plain env vars in production configs again.
- **Day 3**: Run containers as non-root. Add `USER appuser` to your Dockerfiles. Understand `--read-only` and what it breaks (and how to fix it with tmpfs mounts).
- **Day 4**: Set resource limits in Compose (`mem_limit`, `cpus`). Run a memory-hungry container and observe the OOM kill.
- **Day 5**: Audit one of your images with `docker scout cves` or `trivy`. Fix at least one high-severity CVE by updating the base image.

---

### Week 6: CI/CD & Multi-platform Builds

This week takes your Docker skills into real pipelines.

- **Day 1**: Set up a GitHub Actions (or GitLab CI) pipeline that builds and pushes your image on every push to `main`.
- **Day 2**: Add build cache to your CI pipeline using `cache-from` and `cache-to` with registry-based caching. Watch build times drop.
- **Day 3**: Learn `docker buildx`. Create a builder that targets `linux/amd64` and `linux/arm64`. Push a multi-platform manifest.
- **Day 4**: Use `--build-arg` to inject version metadata (git SHA, build date) at build time. Verify with `docker inspect`.
- **Day 5**: Review. Walk through a full pipeline from commit → build → push → deploy. Identify the bottlenecks.

---

### Week 7: Observability, Registries & The Road to Orchestration

This final week zooms out — what does Docker look like at scale?

- **Day 1**: Explore Docker log drivers (`json-file`, `syslog`, `fluentd`). Configure structured JSON logging in your app. Tail logs with `docker logs --since` and `--follow`.
- **Day 2**: Set up a private registry (Docker Hub private repo, or run `registry:2` locally). Push and pull from it. Add registry auth to your CI pipeline.
- **Day 3**: Learn image signing with `cosign`. Sign an image, verify the signature in a pull policy.
- **Day 4**: Read about Docker Swarm basics. Deploy your Compose stack to a single-node Swarm with `docker stack deploy`. Understand what changes vs. Compose.
- **Day 5**: Reflect. What can't Swarm do that you'd need Kubernetes for? Read a short comparison. You now know enough to make an informed choice.

---

## Section 3 — Local Development Setup

### Prerequisites

- macOS (12+), Windows 10/11 (with WSL2), or Linux
- 8 GB RAM recommended (4 GB minimum)
- ~5 GB free disk space

### Installation

**macOS / Windows — Docker Desktop (recommended for learners):**

```bash
# macOS with Homebrew
brew install --cask docker

# Or download the installer from docker.com/products/docker-desktop
```

After install, launch Docker Desktop and wait for the whale icon to appear in the menu bar.

**Linux — Docker Engine:**

```bash
# Ubuntu/Debian
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
# Log out and back in for group membership to take effect
```

### Verify It Works

```bash
docker run --rm hello-world
```

You should see "Hello from Docker!" — you're good to go.

```bash
docker compose version   # Should print 2.x.x
```

### Recommended IDE

**VS Code** with these extensions:
- **Docker** (Microsoft) — syntax highlighting, image/container management in sidebar, Compose file IntelliSense
- **Dev Containers** (Microsoft) — develop inside a container (powerful once you know Docker basics)

**JetBrains IDEs** (IntelliJ, GoLand, etc.) have built-in Docker support via the Docker plugin — no extra install needed.

### Useful Dev Tools

| Tool           | What it does                                                                   |
|----------------|--------------------------------------------------------------------------------|
| `docker scout` | Vulnerability scanning built into Docker CLI                                   |
| `trivy`        | Best-in-class standalone CVE scanner (`brew install aquasecurity/trivy/trivy`) |
| `lazydocker`   | Terminal UI for Docker — great for monitoring (`brew install lazydocker`)      |
| `dive`         | Inspects image layers interactively (`brew install dive`)                      |
| `hadolint`     | Dockerfile linter (`brew install hadolint`)                                    |
| `ctop`         | `top`-like interface for container metrics (`brew install ctop`)               |

---

## Section 4 — Concept Deep-Dives

---

## 🟢 Basics

---

### 🟢 Containers vs. VMs

**What it is**: A container is a process (or group of processes) running in an isolated namespace on the host OS kernel, sharing the kernel but isolated from other processes via Linux namespaces and cgroups. A VM, by contrast, runs a full guest OS on top of a hypervisor — much heavier. Containers start in milliseconds; VMs take seconds to minutes.

**Why it matters**: Understanding this mental model stops you from thinking of containers as "mini-VMs." A container is a process with walls around it — not a computer.

**How it works**:

```bash
# Run a container — this is just a process
docker run --rm ubuntu ps aux
# You'll see only the ps command itself — the container's PID 1

# On the host, you can find it too
docker run -d --name demo ubuntu sleep 300
ps aux | grep sleep   # It's right there in the host process list
docker stop demo
```

**Common pitfalls**:
- Trying to SSH into a container like a VM — use `docker exec` instead
- Expecting containers to persist data by default — they don't; the filesystem is ephemeral
- Running multiple unrelated services in one container — each container should do one thing

---
#### ✏️ Exercises

1. Run `docker run --rm ubuntu cat /etc/os-release` and compare with your host's OS. Notice you're running Ubuntu even if your host is macOS.
2. Open two terminals. In terminal 1, run `docker run -it ubuntu bash`. In terminal 2, run `docker exec <container-id> ps aux`. Observe the processes.
3. Run `docker run --rm alpine top -b -n 1` and compare the process count to your host's `ps aux | wc -l`. Reflect on what "isolation" means here.

---

### 🟢 Images

**What it is**: An image is a read-only, layered filesystem snapshot — the blueprint for a container. It contains the app code, runtime, libraries, and configuration baked in at build time. Images are identified by a name and tag (e.g., `nginx:1.27`, `python:3.12-slim`).

**Why it matters**: Images are the unit of distribution. You build once, ship everywhere. The tag is your version — treat it like a release artifact.

**How it works**:

```bash
# Pull an official image
docker pull python:3.12-slim

# List local images
docker image ls

# Inspect metadata (OS, architecture, layers, env vars)
docker inspect python:3.12-slim

# See the layer history
docker history python:3.12-slim
```

**Common pitfalls**:
- Using `latest` tag in production — it's mutable and will bite you. Pin to a specific version.
- Not understanding that `docker pull` only downloads if the digest changed — it's content-addressed
- Confusing image and container: image = blueprint, container = running instance of that blueprint

---
#### ✏️ Exercises

1. Pull `nginx:1.27-alpine` and `nginx:latest`. Compare their sizes with `docker image ls`. Notice how `alpine` variants are dramatically smaller.
2. Run `docker inspect nginx:1.27-alpine | jq '.[0].Config.Env'` to see what environment variables are baked in.
3. Use `dive nginx:1.27-alpine` (after installing it) to explore layers interactively. Identify which layer adds the most size.

---

### 🟢 Docker CLI

**What it is**: The `docker` command-line tool — your primary interface for managing images, containers, networks, and volumes. The most important commands are `run`, `ps`, `exec`, `logs`, `stop`, `rm`, `build`, `pull`, and `push`.

**Why it matters**: You'll type these hundreds of times. Getting fluent in the CLI is the single highest-leverage skill in this guide.

**How it works**:

```bash
# Run a container in the background, name it, map port 8080 -> 80
docker run -d --name mywebserver -p 8080:80 nginx

# List running containers
docker ps

# List all containers including stopped ones
docker ps -a

# Tail logs
docker logs -f mywebserver

# Open a shell in the running container
docker exec -it mywebserver /bin/sh

# Stop and remove
docker stop mywebserver && docker rm mywebserver

# One-liner cleanup: remove all stopped containers
docker container prune
```

**Common pitfalls**:
- Forgetting `-d` (detach) and getting stuck in a foreground container
- Using `docker kill` instead of `docker stop` — kill sends SIGKILL immediately; stop sends SIGTERM first, giving the app time to shut down gracefully
- Not naming containers with `--name` and then struggling to find them in `docker ps`

---
#### ✏️ Exercises

1. Run a Postgres container: `docker run -d --name db -e POSTGRES_PASSWORD=secret -p 5432:5432 postgres:16`. Connect to it with `docker exec -it db psql -U postgres`.
2. Run two nginx containers on different ports (8081 and 8082). Verify both respond. Stop only one of them.
3. Run `docker stats` to see live CPU/memory usage across all running containers.

---

### 🟢 Dockerfile

**What it is**: A `Dockerfile` is a plain-text recipe that defines how to build a Docker image, layer by layer. Each instruction (`FROM`, `RUN`, `COPY`, `CMD`, etc.) creates a new layer in the image.

**Why it matters**: Every image you'll ever build starts here. Writing good Dockerfiles is the difference between 2 GB bloated images and clean 50 MB ones.

**How it works**:

```dockerfile
# Start from an official base image
FROM python:3.12-slim

# Set working directory inside the container
WORKDIR /app

# Copy dependency list first (better cache utilization)
COPY requirements.txt .

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy the rest of the app
COPY . .

# Expose the port (documentation only — doesn't actually publish)
EXPOSE 8000

# Default command to run when the container starts
CMD ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```bash
docker build -t myapp:v1 .
docker run -p 8000:8000 myapp:v1
```

**Common pitfalls**:
- Copying everything before installing dependencies — busts the cache on every code change
- Using `RUN apt-get update` without `apt-get install` in the same layer — causes stale cache bugs
- Using `COPY . .` without a `.dockerignore` — accidentally baking in `node_modules`, `.git`, `.env`

---
#### ✏️ Exercises

1. Write a Dockerfile for a Node.js "Hello World" Express app. Build it, run it, and curl it.
2. Deliberately break the cache: change the `COPY . .` order and measure the rebuild time with `time docker build`. Then fix it and compare.
3. Add a `hadolint` linter check: `hadolint Dockerfile`. Fix any warnings it reports.

---

### 🟢 Docker Hub & Registries

**What it is**: A registry is a server that stores and distributes Docker images. Docker Hub is the default public registry. Official images (like `nginx`, `postgres`, `python`) live there. You can also use private registries: GitHub Container Registry (ghcr.io), Google Artifact Registry, AWS ECR, or self-hosted.

**Why it matters**: Registries are how you ship images between machines — from your laptop to CI to production.

**How it works**:

```bash
# Log in to Docker Hub
docker login

# Tag your image for Docker Hub (format: username/repo:tag)
docker tag myapp:v1 yourusername/myapp:v1

# Push to Docker Hub
docker push yourusername/myapp:v1

# Pull it from anywhere
docker pull yourusername/myapp:v1
```

**Common pitfalls**:
- Pushing images with secrets baked in — always scan before pushing to a public registry
- Not tagging with a specific version — `latest` is not a deployment strategy
- Forgetting that free Docker Hub accounts have pull rate limits for unauthenticated pulls in CI

---
#### ✏️ Exercises

1. Create a Docker Hub account if you don't have one. Push your myapp image. Then `docker rmi` it locally and re-pull it to verify.
2. Pull a specific digest instead of a tag: `docker pull nginx@sha256:<digest>`. Why is this more reproducible than pulling by tag?
3. Set up GitHub Container Registry (ghcr.io) for one of your images. Compare the workflow to Docker Hub.

---

### 🟢 Port Mapping & Environment Variables

**What it is**: Port mapping (`-p host:container`) forwards traffic from a port on your host machine to a port inside the container. Environment variables (`-e KEY=VALUE`) inject runtime configuration without baking it into the image.

**Why it matters**: These two flags are how you make containers useful in practice. The image stays immutable; behavior changes via environment.

**How it works**:

```bash
# Map host port 9000 to container port 8000
docker run -p 9000:8000 myapp:v1

# Multiple port mappings
docker run -p 8080:80 -p 8443:443 nginx

# Inject environment variables
docker run -e DATABASE_URL=postgres://user:pass@db:5432/mydb myapp:v1

# Load env vars from a file
docker run --env-file .env myapp:v1
```

**Common pitfalls**:
- Hardcoding `localhost` in app config — inside a container, `localhost` means the container, not the host. Use the service name (in Compose) or the host gateway IP.
- Confusing `EXPOSE` in Dockerfile with port mapping — `EXPOSE` is documentation; `-p` actually publishes the port
- Storing secrets in env vars in `docker run` commands — they show up in `docker inspect` and shell history

---
#### ✏️ Exercises

1. Run Postgres with `POSTGRES_DB`, `POSTGRES_USER`, and `POSTGRES_PASSWORD` env vars. Connect with a client and verify the database exists.
2. Run the same nginx container on ports 8081, 8082, and 8083 simultaneously. Verify all three respond.
3. Write an app that reads a config value from an env var and prints it. Build it into an image. Run it with different env var values without rebuilding.

---

## 🔵 Foundational

---

### 🔵 Docker Compose

**What it is**: Docker Compose is a tool for defining and running multi-container applications from a `compose.yaml` file. Instead of typing long `docker run` commands for every service, you declare the entire stack declaratively.

**Why it matters**: Real applications have multiple services — app, database, cache, queue. Compose is how you manage them as a unit locally (and in many production setups).

**How it works**:

```yaml
# compose.yaml
services:
  app:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgres://postgres:secret@db:5432/mydb
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: mydb
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "postgres"]
      interval: 5s
      retries: 5

volumes:
  pgdata:
```

```bash
docker compose up -d          # Start all services in background
docker compose logs -f app    # Tail a specific service's logs
docker compose exec db psql -U postgres  # Shell into a service
docker compose down           # Stop and remove containers (keeps volumes)
docker compose down -v        # Also remove volumes (wipes data!)
```

**Common pitfalls**:
- Using `depends_on` without a health check — it only waits for the container to start, not for the app inside to be ready
- Running `docker compose down -v` in production and wondering where the data went
- Naming services with underscores — Compose uses them as DNS names; stick to hyphens or lowercase single words

---
#### ✏️ Exercises

1. Write a Compose file for a web app + Postgres + Redis. Start it, verify all three are up with `docker compose ps`.
2. Kill the database container mid-request: `docker compose stop db`. Watch how your app handles it. Restart it with `docker compose start db`.
3. Override values for a "test" environment using a `compose.override.yaml` file. Run both with `docker compose -f compose.yaml -f compose.override.yaml up`.

---

### 🔵 Volumes & Data Persistence

**What it is**: By default, a container's filesystem is ephemeral — when the container is removed, data is gone. Volumes provide persistent storage managed by Docker. Bind mounts map a host directory directly into the container.

**Why it matters**: Databases, file uploads, logs — any stateful data must live outside the container lifecycle or you'll lose it.

**How it works**:

```bash
# Named volume (Docker manages the location on disk)
docker run -v pgdata:/var/lib/postgresql/data postgres:16

# Bind mount (your local directory inside the container — great for development)
docker run -v $(pwd)/src:/app/src myapp:v1

# Anonymous volume (no name — use sparingly; hard to manage)
docker run -v /app/node_modules myapp:v1

# List, inspect, remove volumes
docker volume ls
docker volume inspect pgdata
docker volume rm pgdata
```

```yaml
# In compose.yaml
services:
  db:
    image: postgres:16
    volumes:
      - pgdata:/var/lib/postgresql/data        # named volume
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql  # bind mount for init script

volumes:
  pgdata:
```

**Common pitfalls**:
- Using bind mounts in production — they create host-path dependencies and break portability
- Forgetting to declare a top-level `volumes:` key in Compose when using named volumes
- Deleting volumes with `docker volume prune` without checking if any contain important data

---
#### ✏️ Exercises

1. Start Postgres with a named volume. Create a table and insert data. Run `docker compose down` (without `-v`) and `docker compose up` again. Confirm data is still there.
2. Use a bind mount to live-reload a Node.js app: mount the `src/` directory and run with `nodemon`. Edit a file on your host — the app should reload without rebuilding the image.
3. Run `docker volume inspect pgdata` and find the actual path on your host. Navigate there (or try to on Docker Desktop) and verify the files exist.

---

### 🔵 Docker Networking

**What it is**: Docker creates isolated virtual networks for containers. Services on the same network can reach each other by service name (in Compose) or container name. Docker supports several network drivers: bridge (default), host, overlay (for Swarm), and none.

**Why it matters**: Without understanding Docker networking, you'll spend hours debugging "why can't my app connect to the database?" The answer is almost always a network configuration issue.

**How it works**:

```bash
# List networks
docker network ls

# Create a custom network
docker network create mynet

# Run two containers on the same network — they can reach each other by name
docker run -d --name db --network mynet postgres:16
docker run -d --name app --network mynet myapp:v1
# Inside 'app', postgres is reachable at: postgres://db:5432/...

# Compose automatically creates a network for your stack
# Services are reachable by their service name
```

```yaml
# compose.yaml — explicit network config
services:
  app:
    networks: [backend, frontend]
  db:
    networks: [backend]    # db is NOT reachable from frontend network
  nginx:
    networks: [frontend]

networks:
  backend:
  frontend:
```

**Common pitfalls**:
- Using `localhost` to connect to a sibling container — use the container/service name instead
- Not isolating networks — by default Compose puts everything on one network, which is fine for dev but not for production
- Confusing `--network host` (Linux only) with bridge networking — host mode shares the host's network stack, which can cause port conflicts

---
#### ✏️ Exercises

1. Start two containers on the same custom network. `exec` into one and `ping` the other by name. Then disconnect one from the network and observe the connection fail.
2. In a Compose file, create two networks (`frontend` and `backend`). Put the app on both, the DB only on backend, and nginx only on frontend. Verify the DB is not reachable from nginx.
3. Run `docker network inspect bridge` and read the output. Identify the gateway IP — this is how a container reaches the host.

---

### 🔵 Image Layers & Build Cache

**What it is**: Every instruction in a Dockerfile creates a new read-only layer. Docker caches these layers — if an instruction and its inputs haven't changed, Docker reuses the cached layer instead of rebuilding it. This makes rebuilds fast. But cache is invalidated from the point of the first changed layer downward.

**Why it matters**: A poorly ordered Dockerfile can make every build take 5 minutes. A well-ordered one takes 10 seconds. This compounds enormously in CI.

**How it works**:

```dockerfile
# BAD: copy everything first, then install dependencies
# Any code change invalidates the pip install layer
FROM python:3.12-slim
COPY . .
RUN pip install -r requirements.txt

# GOOD: install dependencies first (they change rarely)
# Only code changes invalidate the last COPY layer
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["python", "main.py"]
```

```bash
# Build with verbose output to see cache hits
docker build --progress=plain -t myapp .
# Lines showing "CACHED" = cache hit = fast
```

**Common pitfalls**:
- Combining too many `RUN` commands (slow cache granularity) or too few (layer bloat from uncleaned temp files)
- Forgetting that `COPY . .` invalidates on any file change — always copy dependency files first
- Running `apt-get update` in a separate `RUN` from `apt-get install` — can install stale packages

---
#### ✏️ Exercises

1. Write a Dockerfile in "bad order" (copy all, then install). Time a build, change a source file, and time again. Rewrite in "good order" and compare.
2. Use `docker history myapp:v1` to inspect layer sizes. Identify the largest layer and think about how to shrink it.
3. Run `docker build --no-cache` and compare the time to a normal build. Calculate your cache savings.

---

### 🔵 Multi-stage Builds

**What it is**: Multi-stage builds use multiple `FROM` statements in one Dockerfile. Each stage can use a different base image. You copy only the artifacts you need from one stage into the next, leaving behind build tools, compilers, and temp files.

**Why it matters**: A Go binary compiled in the `golang` image is about 10 MB. The `golang` image itself is 800 MB. Multi-stage builds let you ship the 10 MB binary in a 5 MB `scratch` image.

**How it works**:

```dockerfile
# Stage 1: build
FROM golang:1.22-alpine AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o /app ./cmd/server

# Stage 2: runtime (no Go toolchain, no source code)
FROM gcr.io/distroless/static-debian12
COPY --from=builder /app /app
ENTRYPOINT ["/app"]
```

```bash
docker build -t mygoapp:v1 .
docker image ls mygoapp   # ~10 MB instead of ~800 MB
```

**Common pitfalls**:
- Not naming stages (use `AS buildername`) — then you can't reference them with `--from`
- Forgetting that each stage starts fresh — environment variables and working directories don't carry over
- Using `distroless` images and then wondering why `docker exec` with a shell doesn't work — there is no shell. Use `--target builder` to debug.

---
#### ✏️ Exercises

1. Build a Java app with a multi-stage Dockerfile: `eclipse-temurin:21-jdk` to build, `eclipse-temurin:21-jre` to run. Compare image sizes.
2. Add a test stage between build and runtime that runs unit tests. Build only to the test stage with `docker build --target test`.
3. Use `scratch` as the final stage for a statically compiled Go binary. Verify the resulting image has zero layers from a base OS.

---

### 🔵 `.dockerignore` & Image Optimization

**What it is**: `.dockerignore` works like `.gitignore` — it prevents files from being sent to the Docker daemon as part of the build context. Image optimization means deliberately choosing base images and writing Dockerfiles to minimize final image size.

**Why it matters**: Without `.dockerignore`, a `COPY . .` can send gigabytes of `node_modules`, `.git`, and test artifacts into the image. Bloated images are slow to push, pull, and scan.

**How it works**:

```
# .dockerignore
.git
.gitignore
node_modules
*.log
.env
.env.*
coverage/
dist/
__pycache__
*.pyc
```

Image optimization tactics:

```dockerfile
# Use slim/alpine base images
FROM node:20-alpine   # ~60 MB vs node:20 at ~1 GB

# Combine RUN commands to reduce layers; clean up in the same layer
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Don't install dev dependencies in production
RUN npm ci --only=production
```

**Common pitfalls**:
- Forgetting that `--no-install-recommends` is essential when using `apt-get` in images
- Using `apt-get clean` in a separate `RUN` layer — it must be in the same `RUN` to actually reduce layer size
- Not pinning base image versions — `FROM node:alpine` today might mean Node 20; next month, Node 22

---
#### ✏️ Exercises

1. Build an image without `.dockerignore`, observe the build context size in the output (`Sending build context to Docker daemon  X.XXkB`). Add `.dockerignore` and compare.
2. Switch a Dockerfile from `python:3.12` to `python:3.12-slim`. Measure the image size difference.
3. Run `dive myapp:v1` and find any wasted space — files added in one layer and deleted in another (they still count!). Fix it.

---

### 🔵 Health Checks

**What it is**: A `HEALTHCHECK` instruction tells Docker how to test whether a container is actually working — not just running. Docker runs the check periodically and reports `healthy`, `unhealthy`, or `starting`.

**Why it matters**: A container can be "running" but serving 500 errors. Health checks let Compose (and orchestrators) know when a service is truly ready to receive traffic.

**How it works**:

```dockerfile
# In Dockerfile
HEALTHCHECK --interval=10s --timeout=3s --start-period=30s --retries=3 \
  CMD curl -f http://localhost:8000/health || exit 1
```

```yaml
# In compose.yaml — use health check to gate startup order
services:
  app:
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "postgres"]
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 10s
```

```bash
# Watch health status
docker ps   # Shows Up X seconds (healthy) or (unhealthy)
docker inspect --format='{{.State.Health.Status}}' mycontainer
```

**Common pitfalls**:
- Setting `--start-period` too short — apps like JVM services take 20–30 seconds to start. If health checks run before the app is up, the container is immediately marked unhealthy.
- Using `HEALTHCHECK CMD curl` without `curl` being installed in the image — use `wget` on alpine, or install curl explicitly
- Not having a `/health` endpoint in your app — add one; it's a five-line endpoint and pays dividends forever

---
#### ✏️ Exercises

1. Add a `/health` endpoint to a simple app. Add a `HEALTHCHECK` to its Dockerfile. Watch `docker ps` transition from `(health: starting)` to `(healthy)`.
2. Deliberately break the health check (wrong port). Observe the container become `(unhealthy)`. Fix it.
3. Use `depends_on: condition: service_healthy` to make your app wait for the database to be healthy before starting. Verify the ordering by watching logs.

---

## 🔴 Advanced

---

### 🔴 Docker Security

**What it is**: Docker containers share the host kernel — a misconfigured container can escalate to host-level access. Security hardening means running as a non-root user, dropping Linux capabilities, using read-only filesystems, and managing secrets properly.

**Why it matters**: Most container breaches come from running as root inside the container or from secrets exposed as env vars. These are preventable with a few Dockerfile lines.

**How it works**:

```dockerfile
# Create a non-root user and switch to it
FROM python:3.12-slim
WORKDIR /app
COPY --chown=appuser:appuser . .

RUN addgroup --system appuser && adduser --system --ingroup appuser appuser
USER appuser

CMD ["python", "main.py"]
```

```bash
# Run with read-only filesystem + tmpfs for writable dirs the app needs
docker run --read-only --tmpfs /tmp --tmpfs /app/cache myapp:v1

# Drop all capabilities, add only what's needed
docker run --cap-drop ALL --cap-add NET_BIND_SERVICE myapp:v1

# Prevent privilege escalation
docker run --security-opt=no-new-privileges myapp:v1
```

```yaml
# compose.yaml security settings
services:
  app:
    security_opt:
      - no-new-privileges:true
    cap_drop: [ALL]
    read_only: true
    tmpfs:
      - /tmp
```

**Common pitfalls**:
- Using `USER root` in a Dockerfile to fix a permission problem — fix the permission problem instead
- Passing secrets as `-e SECRET_KEY=abc123` — they're visible in `docker inspect` and shell history. Use Docker secrets or a secrets manager.
- Assuming that "running in a container" is isolation enough — without hardening, container breakout is a known attack class

---
#### ✏️ Exercises

1. Audit one of your running containers: `docker inspect --format='{{.Config.User}}' <name>`. Is it running as root? Fix it.
2. Add `--read-only` to a running container and observe what breaks. Add the minimum tmpfs mounts to make it work again.
3. Use `docker secret create` and `docker secret ls`. Write a Compose file that uses a Docker secret for a database password instead of a plain env var.

---

### 🔴 Resource Limits

**What it is**: By default, a container can consume all available CPU and memory on the host. Resource limits (via cgroups) constrain how much a container can use — preventing a runaway process from starving other containers or crashing the host.

**Why it matters**: In production, a memory leak or traffic spike in one container should not take down your entire host. Limits also help you right-size containers for scheduling.

**How it works**:

```bash
# Limit to 512 MB RAM and 0.5 CPU cores
docker run --memory 512m --cpus 0.5 myapp:v1

# Observe live stats
docker stats
```

```yaml
# compose.yaml
services:
  app:
    deploy:
      resources:
        limits:
          cpus: "0.5"
          memory: 512M
        reservations:
          cpus: "0.25"
          memory: 256M
```

```bash
# When a container exceeds its memory limit, it gets OOM-killed
# Check the exit code: 137 = SIGKILL (usually OOM)
docker inspect <container> --format='{{.State.OOMKilled}}'
```

**Common pitfalls**:
- Setting memory limits without testing — you might OOM-kill your own app under normal load
- Confusing `limits` with `reservations` — limits are the ceiling, reservations are guaranteed minimums for scheduling
- Not monitoring `docker stats` — if your container is regularly hitting its limits, that's a signal to investigate

---
#### ✏️ Exercises

1. Run a container with `--memory 64m`. Inside it, run a memory hog script (Python: `x = ' ' * 100_000_000`). Watch it get OOM-killed.
2. Use `docker stats` to profile memory and CPU usage of your app under light load. Set limits at 150% of the observed peak.
3. Use a stress-testing tool (like `stress-ng` in a container) to simulate CPU saturation under a `--cpus 0.5` limit. Observe it in `docker stats`.

---

### 🔴 Multi-platform Builds (`buildx`)

**What it is**: `docker buildx` is Docker's extended build subsystem built on BuildKit. It can build images for multiple CPU architectures (e.g., `linux/amd64` for Intel/AMD servers and `linux/arm64` for Apple Silicon, AWS Graviton, Raspberry Pi) from a single command.

**Why it matters**: If you develop on Apple Silicon (M-series Mac) and deploy to x86 servers, you need multi-platform builds. Publishing multi-platform manifests lets anyone pull the right image for their architecture automatically.

**How it works**:

```bash
# Create a multi-platform builder (one-time setup)
docker buildx create --name multibuilder --use
docker buildx inspect --bootstrap

# Build and push a multi-platform image
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --tag yourusername/myapp:v1 \
  --push \
  .

# Inspect the manifest to verify both platforms are present
docker buildx imagetools inspect yourusername/myapp:v1
```

**Common pitfalls**:
- Building for `arm64` when your base image doesn't have an `arm64` variant — check Docker Hub first
- Forgetting `--push` — multi-platform images can't be loaded into the local Docker daemon, only pushed to a registry
- Using QEMU emulation for compute-heavy builds — it's slow. For serious cross-compilation, use native builders or `RUN --platform=$BUILDPLATFORM` to run build tools natively

---
#### ✏️ Exercises

1. Build a multi-platform image for `linux/amd64` and `linux/arm64`. Push it to Docker Hub and use `docker buildx imagetools inspect` to verify both manifests are present.
2. Add `ARG TARGETPLATFORM` to your Dockerfile and `RUN echo "Building for $TARGETPLATFORM"`. Observe the output differ per platform in a multi-platform build.
3. Write a GitHub Actions workflow that builds and pushes a multi-platform image on every push to `main`.

---

### 🔴 Docker in CI/CD

**What it is**: Docker in CI/CD means building images in a pipeline (GitHub Actions, GitLab CI, Jenkins, etc.), tagging them with meaningful identifiers (git SHA, branch, semver), and pushing them to a registry for deployment.

**Why it matters**: Manual `docker build && docker push` doesn't scale. CI/CD automation ensures every commit produces a verifiable, reproducible artifact.

**How it works**:

```yaml
# .github/workflows/docker.yml
name: Docker Build & Push

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ghcr.io/${{ github.repository }}:latest
            ghcr.io/${{ github.repository }}:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

**Common pitfalls**:
- Not caching layers in CI — every build starts from scratch, taking 5+ minutes for what could be 30 seconds
- Tagging only with `latest` in CI — you lose the ability to roll back to a previous version
- Storing registry credentials as plain text in CI config — always use encrypted secrets

---
#### ✏️ Exercises

1. Set up a GitHub Actions workflow that builds your image and runs your tests inside a container (using `docker run` or `docker compose -f compose.test.yaml run`).
2. Add layer caching to your CI workflow. Compare build times with and without cache.
3. Implement a tagging strategy: `latest` for main branch, branch name for feature branches, git SHA for all builds. Verify the tags appear in your registry.

---

### 🔴 Registry Management

**What it is**: Registry management covers operating a private image registry, implementing image lifecycle policies (cleanup of old tags), signing images for supply chain security, and scanning for vulnerabilities.

**Why it matters**: Unchecked registries accumulate thousands of stale images. Unsigned images can be tampered with in transit. In a serious production environment, you need both.

**How it works**:

```bash
# Run a private registry locally (for testing)
docker run -d -p 5000:5000 --name registry registry:2
docker tag myapp:v1 localhost:5000/myapp:v1
docker push localhost:5000/myapp:v1

# Sign an image with cosign (install: brew install cosign)
cosign generate-key-pair
cosign sign --key cosign.key ghcr.io/yourname/myapp:v1

# Verify the signature
cosign verify --key cosign.pub ghcr.io/yourname/myapp:v1

# Scan for vulnerabilities
trivy image myapp:v1
docker scout cves myapp:v1
```

**Common pitfalls**:
- Keeping every image tag forever — set up lifecycle policies to delete images older than 90 days or keep only the last N tags
- Signing images but not enforcing signature verification at deploy time — the signature means nothing if nothing checks it
- Running a private registry without TLS in production — Docker clients reject insecure registries by default (and for good reason)

---
#### ✏️ Exercises

1. Set up a local registry. Push and pull three tagged versions of an image. Write a script to delete old tags using the registry API.
2. Sign an image with `cosign`. Modify a layer locally (or simulate with a different image on the same tag). Attempt to verify — it should fail.
3. Run `trivy image python:3.12-slim` vs `trivy image python:3.12-alpine`. Compare CVE counts. Discuss the security vs. compatibility trade-off.

---

### 🔴 Logging & Observability

**What it is**: Docker captures container stdout/stderr via log drivers. The default `json-file` driver stores logs locally; production systems route logs to centralized collectors (Fluentd, Loki, Elasticsearch). Metrics come from `docker stats` or exporting to Prometheus via `cadvisor`.

**Why it matters**: You can't debug what you can't see. Structured logs and metrics are the difference between "something is wrong" and "service X is returning 503s at 40 req/s since 14:32."

**How it works**:

```bash
# Default log driver
docker logs myapp --since 1h --follow

# Use syslog driver
docker run --log-driver syslog --log-opt syslog-address=udp://logserver:514 myapp:v1

# Set log driver globally in Docker daemon config (/etc/docker/daemon.json)
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "50m", "max-file": "3" }
}
```

```yaml
# Compose with Loki log driver
services:
  app:
    logging:
      driver: loki
      options:
        loki-url: "http://localhost:3100/loki/api/v1/push"
        loki-external-labels: "service=myapp"
```

**Common pitfalls**:
- Using the default `json-file` log driver without setting `max-size` — logs will fill your disk in production
- Logging to files inside the container — if the container dies, so do the logs. Log to stdout/stderr always.
- Not including a correlation ID or request ID in logs — makes tracing a single request through multiple services nearly impossible

---
#### ✏️ Exercises

1. Deliberately cause an app crash inside a container. Retrieve the last 100 log lines from the stopped container with `docker logs --tail 100 <container>`.
2. Set up a local Loki + Grafana stack with `docker compose`. Route your app's logs to Loki. Build a simple dashboard in Grafana to show error rates.
3. Run `cadvisor` in a container on the same network as your app. Access its metrics endpoint and graph container CPU/memory over time.

---

### 🔴 Introduction to Orchestration

**What it is**: Docker Compose is great for a single machine. When you need to run across multiple hosts, do rolling deployments, or scale automatically, you need an orchestrator. Docker Swarm is Docker's built-in orchestration mode. Kubernetes (K8s) is the industry standard for larger deployments.

**Why it matters**: This is the natural graduation point from Docker fundamentals. You don't need Kubernetes on day one, but knowing where Compose ends and orchestration begins is essential for production planning.

**How it works**:

```bash
# Initialize a single-node Swarm
docker swarm init

# Deploy a Compose file as a Swarm stack
docker stack deploy -c compose.yaml mystack

# Scale a service
docker service scale mystack_app=3

# List services and tasks (containers)
docker service ls
docker service ps mystack_app

# Roll back to previous image
docker service update --rollback mystack_app
```

```yaml
# compose.yaml for Swarm — uses 'deploy' key
services:
  app:
    image: ghcr.io/yourname/myapp:v1
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 10s
      restart_policy:
        condition: on-failure
```

**Common pitfalls**:
- Using `build:` in a Compose file for Swarm — Swarm requires pre-built images from a registry; it won't build locally
- Not setting `replicas` in the deploy config — single replica means no redundancy
- Jumping straight to Kubernetes without understanding the orchestration concepts — Swarm is a gentler on-ramp and covers 80% of use cases

---
#### ✏️ Exercises

1. Deploy your app stack to a single-node Swarm. Scale the app to 3 replicas. Hit the app's endpoint 10 times and watch `docker service ps` show requests spread across replicas.
2. Trigger a rolling update: change the image tag in the service and run `docker service update`. Watch the rolling deploy with `watch docker service ps mystack_app`.
3. Compare the Swarm Compose file format with the equivalent Kubernetes `Deployment` YAML. Identify the parallels.

---

## Section 5 — Popular Libraries & Ecosystem

### Container Runtimes & Build Tools

| Tool | What it does | When to use it |
|---|---|---|
| **BuildKit** | Next-gen Docker build backend — parallel stages, better caching, secrets in builds | Enabled by default in recent Docker; use `DOCKER_BUILDKIT=1` on older installs |
| **Podman** | Docker-compatible, daemonless container engine | When you need rootless containers or work in an environment that restricts Docker daemon |
| **Buildah** | OCI image builder without a daemon | CI environments where you want to build images without privileged access |

### Orchestration

| Tool | What it does | When to use it |
|---|---|---|
| **Kubernetes** | The industry-standard container orchestration platform | When you need multi-host scheduling, advanced networking, auto-scaling, or your team already runs K8s |
| **Docker Swarm** | Docker's built-in orchestration — simpler than K8s | Smaller teams, simpler stacks, or when you want orchestration without the K8s learning curve |
| **Nomad** | HashiCorp's lightweight orchestrator | When you need to schedule non-container workloads alongside containers |

### Security & Scanning

| Tool | What it does | When to use it |
|---|---|---|
| **Trivy** (`aquasec/trivy`) | Open-source CVE scanner for images, filesystems, and IaC | Every image before it goes to production; easy to add to CI |
| **cosign** | Signs and verifies container images | When you need supply chain security / image provenance |
| **Falco** | Runtime security monitoring — alerts on suspicious container behavior | Production environments where you need detection, not just prevention |

### Local Development

| Tool | What it does | When to use it |
|---|---|---|
| **Dev Containers** | VS Code / JetBrains feature that puts your entire dev environment in a container | Onboarding new team members; ensuring everyone has identical toolchains |
| **Tilt** | Live-updating local Kubernetes/Compose dev environment | When local Compose isn't enough and you're developing against K8s |

---

## Section 6 — Project Ideas

### 1. [Small] Containerized Personal Blog

**Timeline**: 1–2 weeks

Build and containerize a static site (Hugo or Jekyll) with a multi-stage Dockerfile. Deploy it via Compose with an nginx reverse proxy.

**Features**:
- Dockerfile with a build stage (Node/Ruby) and a runtime stage (nginx)
- nginx Compose service serving the static output
- `docker compose watch` for live reload during development
- Image published to Docker Hub or ghcr.io
- `.dockerignore` keeping the image lean

**Concepts practiced**: Dockerfile, multi-stage builds, Compose, image publishing, port mapping
**Stack**: Hugo or Jekyll + nginx

---

### 2. [Medium] Containerized REST API with Database & Cache

**Timeline**: 3–5 weeks

Build a CRUD REST API (Python/FastAPI or Node/Express) with Postgres and Redis, orchestrated with Compose. Add health checks, a proper secrets strategy, and a CI pipeline.

**Features**:
- Three-service Compose stack (app, Postgres, Redis)
- Named volumes for database persistence
- Health check dependencies (app waits for Postgres to be healthy)
- Non-root user in the Dockerfile
- Docker secrets for database password
- GitHub Actions pipeline: test → build → push
- Image tagged with git SHA

**Concepts practiced**: Compose, volumes, networking, health checks, security basics, CI/CD
**Stack**: FastAPI + Postgres + Redis

---

### 3. [Stretch] Production-grade Microservices Platform

**Timeline**: Open-ended (6–12 weeks)

Design and operate a small microservices system: API gateway, auth service, one domain service, and a message queue. Deploy to a single-node Swarm with observability baked in.

**Features**:
- 4+ services, each with their own Dockerfile and multi-stage build
- Traefik as a reverse proxy / API gateway
- RabbitMQ or NATS for async messaging between services
- Prometheus + Grafana for metrics; Loki for logs
- Secrets managed with Docker secrets
- Rolling deployments via Swarm
- Multi-platform images (`amd64` + `arm64`)
- Trivy scan in CI; cosign signing on publish
- Automated image cleanup policy in registry

**Concepts practiced**: Everything. This is the capstone.
**Stack**: FastAPI or Spring Boot + Traefik + RabbitMQ + Prometheus + Grafana + Docker Swarm

---

## Section 7 — What's Next

You've containerized apps, composed multi-service stacks, hardened images for production, built CI/CD pipelines, and gotten a taste of orchestration. Here's the horizon:

### Adjacent Technologies to Explore

- **Kubernetes** — The logical next step. Docker Compose skills translate well; K8s adds multi-host scheduling, self-healing, and a massive ecosystem. Start with `minikube` or `kind` locally.
- **Terraform / Pulumi** — Provision the cloud infrastructure (VMs, managed Kubernetes, registries, networking) that your Docker workloads run on. Infrastructure-as-code pairs naturally with container-as-code.
- **GitHub Actions / GitLab CI (deeper)** — You've touched CI pipelines in this guide. Go deeper: matrix builds, environments, deployment gates, rollback automation.

### Advanced Docker Topics (Not Covered Here)

- **OCI Spec & Containerd internals** — Understand what's underneath Docker. `containerd` is the runtime Docker uses; knowing it helps when debugging low-level issues.
- **BuildKit advanced features** — Mounts for SSH keys and secrets in builds, Dockerfile frontend syntax, custom build frontends.
- **eBPF-based container security** — Tools like Tetragon use eBPF for runtime policy enforcement at the kernel level. The frontier of container security.

### Community Resources

- **KubeCon + CloudNativeCon** — The main conference for the container/cloud-native ecosystem. Talk recordings are free on YouTube after each event.
- **Docker Community Slack** (dockercommunity.slack.com) — Active community for questions. The `#docker-compose` and `#docker-security` channels are particularly useful.

---

## Section 8 — Resources

### Official Docs

- **[Docker Documentation](https://docs.docker.com)** — The canonical reference. The "Guides" section (especially Get Started and Compose) is genuinely well-written. Read it, not just StackOverflow.
- **[Docker Hub](https://hub.docker.com)** — Browse official images. Read the README for any image you plan to use — they document env vars, volume mounts, and quirks.

### Books

- **"Docker Deep Dive" — Nigel Poulton** — The best beginner book. Short, focused, updated regularly. I'd start here before anything else.
- **"Docker in Practice" — Ian Miell & Aidan Hobson Sayers (Manning)** — Broader coverage including production patterns and advanced use cases. Good for the foundational-to-advanced transition.
- **"Container Security" — Liz Rice (O'Reilly)** — Essential once you care about production security. Covers the Linux kernel primitives that make containers work.

### Online Courses

- **"Docker & Kubernetes: The Practical Guide" (Udemy, Maximilian Schwarzmüller)** — Excellent video course covering Docker fundamentals through Kubernetes. Good for visual learners at beginner to intermediate level.
- **"Play with Docker Classroom" (training.play-with-docker.com)** — Free, browser-based Docker labs. No local install needed. Great for early exercises.

### Blogs / Sites

- **Ivan Velichko's blog (iximiuz.com/en/posts)** — The best technical deep-dives on containers, networking, and the OCI ecosystem. Bookmark it.
- **The Docker Blog (docker.com/blog)** — Official announcements and tutorials. Follow for new features.

### YouTube / Video

- **TechWorld with Nana** — Clear, well-paced Docker and Kubernetes tutorials. Her "Docker Tutorial for Beginners" is a solid first-week companion.
- **KubeCon talks (YouTube: CNCF channel)** — For advanced topics, search for talks on container security, BuildKit internals, and multi-cluster patterns.

### Community

- **r/docker (Reddit)** — Active community, good for "is this a normal pattern?" questions and war stories.
- **Docker Community Slack** (dockercommunity.slack.com) — Best for real-time help and ecosystem discussions.
- **CNCF Slack** (cloud-native.slack.com) — Broader cloud-native ecosystem; `#containerd`, `#security`, and `#helm` channels are useful as you graduate toward K8s.
