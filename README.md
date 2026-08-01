## 1 Install Docker on EC2

Update packages:

```bash
sudo yum update -y
```

Install Docker:

```bash
sudo yum install docker -y
```

Start Docker service:

```bash
sudo service docker start
```

(Optional) Add user to Docker group:

```bash
sudo usermod -a -G docker ec2-user
```

⚠️ Log out and log back in after this step.

Verify Docker:

```bash
docker --version
docker info
```

## 2 Dockerfile

```Dockerfile
FROM node:18
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "index.js"]
```

---

## 3 Build Docker Image (custom image)

```bash
docker build -t node-app .
```

---

## 4 Run Docker Container

```bash
docker run -d -p 3000:3000 --name node-app node-app
```

Check running containers:

```bash
docker ps
```

---

## 5 Test the Application

### From EC2 Terminal:

```bash
curl http://localhost:3000
```

Expected output:

```
Hello from Node.js inside a Docker container! 🚀
```

### From Browser:

```
http://<EC2-PUBLIC-IP>:3000
```

📌 Make sure **port 3000** is allowed in the EC2 Security Group.

---

## 6 Logs & Debugging

View logs:

```bash
docker logs -f node-app
```

Access container shell:

```bash
docker exec -it node-app /bin/bash
```

---

## 7 Stop & Remove Container

```bash
docker stop node-app
docker rm node-app
```

---

## 📝 Notes

* Always rebuild the image after code changes:

```bash
docker build -t node-app .
docker restart node-app
```

* Use `docker ps -a` to check stopped containers
* Ensure EC2 Security Group allows inbound traffic on port **3000**

---



# 🐳 Docker Essential Commands

This repository contains the most commonly used Docker commands for beginners, DevOps engineers, and interview preparation.

---

# 1. Check Docker Version

```bash
docker --version
```

**Purpose:** Check the installed Docker version.

---

# 2. List Docker Images

```bash
docker images
```

**Purpose:** Display all available Docker images.

---

# 3. Build Docker Image

```bash
docker build -t app .
```

**Purpose:** Build a Docker image from the Dockerfile.

- `-t` → Tag (Image Name)
- `.` → Current Directory

---

# 4. Run Docker Container

```bash
docker run -d -p 5000:5000 app
```

**Purpose:** Create and run a container.

- `-d` → Detached Mode
- `-p` → Port Mapping

---

# 5. Show Running Containers

```bash
docker ps
```

**Purpose:** Display all running containers.

---

# 6. Show All Containers

```bash
docker ps -a
```

**Purpose:** Display both running and stopped containers.

---

# 7. Stop a Container

```bash
docker stop container_name
```

**Purpose:** Stop a running container.

---

# 8. Start a Container

```bash
docker start container_name
```

**Purpose:** Start a stopped container.

---

# 9. Restart a Container

```bash
docker restart container_name
```

**Purpose:** Restart a container.

---

# 10. Remove a Container

```bash
docker rm -f container_name
```

**Purpose:** Remove a container forcefully.

---

# 11. Remove an Image

```bash
docker rmi image_name
```

**Purpose:** Delete a Docker image.

---

# 12. View Container Logs

```bash
docker logs -f container_name
```

**Purpose:** Display live container logs.

---

# 13. Enter a Running Container

```bash
docker exec -it container_name bash
```

**Purpose:** Open an interactive shell inside the container.

If `bash` is unavailable:

```bash
docker exec -it container_name sh
```

---

# 14. Pull an Image

```bash
docker pull nginx
```

**Purpose:** Download an image from Docker Hub.

---

# 15. Push an Image

```bash
docker push username/image
```

**Purpose:** Upload a Docker image to Docker Hub.

---

# 16. Clean Docker Resources

```bash
docker system prune -a
```

**Purpose:** Remove unused containers, images, networks, and build cache.

---

# Docker Command Summary

| Command | Purpose |
|---------|---------|
| `docker --version` | Check Docker version |
| `docker images` | List Docker images |
| `docker build -t app .` | Build Docker image |
| `docker run -d -p 5000:5000 app` | Run Docker container |
| `docker ps` | Show running containers |
| `docker ps -a` | Show all containers |
| `docker stop container_name` | Stop container |
| `docker start container_name` | Start container |
| `docker restart container_name` | Restart container |
| `docker rm -f container_name` | Remove container |
| `docker rmi image_name` | Remove image |
| `docker logs -f container_name` | View logs |
| `docker exec -it container_name bash` | Enter container |
| `docker pull nginx` | Download image |
| `docker push username/image` | Upload image |
| `docker system prune -a` | Clean Docker resources |

---

## 📚 Recommended Practice Order

1. docker build
2. docker images
3. docker run
4. docker ps
5. docker logs
6. docker exec
7. docker stop
8. docker start
9. docker restart
10. docker rm
11. docker rmi
12. docker compose up

---

