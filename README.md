# Daily Life Docker Commands

Here’s a **practical, day-to-day reference list of Docker CLI commands**, grouped by category, with **real-world example use cases**.

> Note: `docker` refers to the CLI of **Docker**.

---

# 🐳 1. Docker Container Commands

### 🔹 Create & Run Containers

| Command          | Example                            | Use Case                             |
| ---------------- | ---------------------------------- | ------------------------------------ |
| `docker run`     | `docker run -d -p 8080:80 nginx`   | Run an Nginx container in background |
| `docker create`  | `docker create --name myapp nginx` | Create container without starting    |
| `docker start`   | `docker start myapp`               | Start stopped container              |
| `docker stop`    | `docker stop myapp`                | Gracefully stop container            |
| `docker restart` | `docker restart myapp`             | Restart container                    |
| `docker kill`    | `docker kill myapp`                | Force stop container                 |

---

### 🔹 Inspect & Monitor Containers

| Command          | Example                | Use Case                           |
| ---------------- | ---------------------- | ---------------------------------- |
| `docker ps`      | `docker ps`            | List running containers            |
| `docker ps -a`   | `docker ps -a`         | List all containers                |
| `docker logs`    | `docker logs myapp`    | View logs                          |
| `docker logs -f` | `docker logs -f myapp` | Follow logs live                   |
| `docker inspect` | `docker inspect myapp` | Detailed container info            |
| `docker top`     | `docker top myapp`     | Running processes inside container |
| `docker stats`   | `docker stats`         | Live resource usage                |

---

### 🔹 Execute & Access Containers

| Command         | Example                      | Use Case                     |
| --------------- | ---------------------------- | ---------------------------- |
| `docker exec`   | `docker exec -it myapp bash` | Run command inside container |
| `docker attach` | `docker attach myapp`        | Attach to running container  |

---

### 🔹 Remove Containers

| Command                  | Example                  | Use Case                       |
| ------------------------ | ------------------------ | ------------------------------ |
| `docker rm`              | `docker rm myapp`        | Remove stopped container       |
| `docker rm -f`           | `docker rm -f myapp`     | Force remove running container |
| `docker container prune` | `docker container prune` | Remove all stopped containers  |

---

# 📦 2. Docker Image Commands

### 🔹 Build & Pull Images

| Command        | Example                       | Use Case                    |
| -------------- | ----------------------------- | --------------------------- |
| `docker build` | `docker build -t myapp:v1 .`  | Build image from Dockerfile |
| `docker pull`  | `docker pull ubuntu`          | Download image              |
| `docker push`  | `docker push myrepo/myapp:v1` | Push to registry            |

---

### 🔹 Manage Images

| Command              | Example                               | Use Case               |
| -------------------- | ------------------------------------- | ---------------------- |
| `docker images`      | `docker images`                       | List images            |
| `docker rmi`         | `docker rmi myapp:v1`                 | Remove image           |
| `docker tag`         | `docker tag myapp:v1 myrepo/myapp:v1` | Tag image              |
| `docker image prune` | `docker image prune`                  | Remove dangling images |

---

# 🌐 3. Docker Network Commands

| Command                  | Example                              | Use Case                     |
| ------------------------ | ------------------------------------ | ---------------------------- |
| `docker network ls`      | `docker network ls`                  | List networks                |
| `docker network create`  | `docker network create mynet`        | Create custom network        |
| `docker network inspect` | `docker network inspect mynet`       | Network details              |
| `docker network connect` | `docker network connect mynet myapp` | Connect container to network |
| `docker network rm`      | `docker network rm mynet`            | Remove network               |
| `docker network prune`   | `docker network prune`               | Remove unused networks       |

---

# 💾 4. Docker Volume Commands

| Command                 | Example                       | Use Case              |
| ----------------------- | ----------------------------- | --------------------- |
| `docker volume ls`      | `docker volume ls`            | List volumes          |
| `docker volume create`  | `docker volume create myvol`  | Create volume         |
| `docker volume inspect` | `docker volume inspect myvol` | Volume details        |
| `docker volume rm`      | `docker volume rm myvol`      | Remove volume         |
| `docker volume prune`   | `docker volume prune`         | Remove unused volumes |

---

# 📄 5. Docker System Commands

| Command                  | Example                  | Use Case                 |
| ------------------------ | ------------------------ | ------------------------ |
| `docker version`         | `docker version`         | Docker version info      |
| `docker info`            | `docker info`            | System-wide info         |
| `docker system df`       | `docker system df`       | Disk usage               |
| `docker system prune`    | `docker system prune`    | Clean unused resources   |
| `docker system prune -a` | `docker system prune -a` | Remove unused images too |

---

# 🧱 6. Docker Compose Commands (Day-to-Day Use)

Used with **Docker Compose**

| Command                | Example                        | Use Case               |
| ---------------------- | ------------------------------ | ---------------------- |
| `docker compose up`    | `docker compose up -d`         | Start services         |
| `docker compose down`  | `docker compose down`          | Stop & remove services |
| `docker compose build` | `docker compose build`         | Build services         |
| `docker compose ps`    | `docker compose ps`            | List running services  |
| `docker compose logs`  | `docker compose logs -f`       | View logs              |
| `docker compose exec`  | `docker compose exec web bash` | Exec inside service    |

---

# 🏗 7. Docker Context & Registry

| Command              | Example                      | Use Case            |
| -------------------- | ---------------------------- | ------------------- |
| `docker login`       | `docker login`               | Login to Docker Hub |
| `docker logout`      | `docker logout`              | Logout              |
| `docker context ls`  | `docker context ls`          | List contexts       |
| `docker context use` | `docker context use default` | Switch context      |

---

# 🔥 8. Most Used Daily Commands (Quick Dev Workflow)

```bash
docker build -t app .
docker run -d -p 3000:3000 app
docker ps
docker logs -f container_id
docker exec -it container_id bash
docker stop container_id
docker rm container_id
docker rmi app
```

---

# 🚀 Real-World Daily Developer Flow

1. Write Dockerfile
2. `docker build`
3. `docker run`
4. Debug with `docker logs`
5. Access container via `docker exec`
6. Push to registry
7. Deploy with `docker compose up`

---

Thanks for coming to the end.
I hope it helped you.

Please drop an [email](amanseth0412@gmail.com) or connect with me on [linkenIn](https://www.linkedin.com/in/aman-seth-926833195) if you find it helpful.
