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
