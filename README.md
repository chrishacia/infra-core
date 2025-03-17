# Infra-Core: Scalable Self-Hosted Infrastructure

## 📌 Overview

Infra-Core is a **self-hosted, containerized infrastructure** designed to manage multiple sites and services on a single VPS. It allows for easy deployment of **Next.js sites, databases, logging, monitoring, storage, and caching** while maintaining **scalability and security**.

This setup is built using **Docker, Nginx, MySQL, PostgreSQL, Redis, Loki, Promtail, Grafana, and MinIO**, providing a foundation for hosting multiple web applications with **centralized logging and monitoring**.

## 🔥 Features

✅ **Containerized Infrastructure:** Each service runs in its own isolated environment using Docker.
✅ **Multi-Site Support:** Deploy multiple websites with Nginx acting as a reverse proxy.
✅ **Database Management:** Includes **MySQL and PostgreSQL** for structured data storage.
✅ **Logging & Monitoring:** Uses **Loki, Promtail, and Grafana** to capture and visualize logs.
✅ **Redis Caching:** A shared **Redis instance** for sessions, caching, and message queues.
✅ **Persistent Storage:** Uses Docker Volumes for database, logs, and file storage.
✅ **Scalability & Flexibility:** Designed to scale by adding more containers or moving services to dedicated servers.

---

## 🚀 Deployment Instructions

### 1️⃣ **Pre-requisites**

- **A VPS or local machine with Docker & Docker Compose installed.**
- **Domain names configured to point to the server.**

### 2️⃣ **Clone the Repository**

```sh
git clone https://github.com/your-username/infra-core.git
cd infra-core
```

### 3️⃣ **Set Up Environment Variables**

Copy the `.env.example` to `.env` and configure settings:

```sh
cp .env.example .env
nano .env  # Edit settings as needed
```

### 4️⃣ **Start Infra-Core**

For development:

```sh
npm run dev:up
```

For production:

```sh
npm run prod:up
```

### 5️⃣ **Check Running Containers**

```sh
docker ps
```

Everything should be up and running, including:

- **Nginx** (Reverse Proxy)
- **MySQL/PostgreSQL** (Databases)
- **Redis** (Caching)
- **Loki, Promtail, Grafana** (Logging & Monitoring)
- **MinIO** (Object Storage)

To monitor logs:

```sh
npm run logs:dev   # For development logs
npm run logs:prod  # For production logs
```

---

## 🏗️ Adding a New Site

To add a new **Next.js** site from a separate repository:

### 1️⃣ **Clone the Site Repository**

```sh
git clone https://github.com/your-username/your-site.git your-site-name
cd your-site-name
```

### 2️⃣ **Modify the Docker Configuration**

Each site needs its own **Dockerfile, docker-compose, and Nginx configuration.**

1. **Copy the existing site’s Docker files** from another project in `infra-core/sites/`.
2. **Update the port mappings** to avoid conflicts (e.g., `3103:3000`).
3. **Modify the Nginx site configuration** under `infra-core/services/nginx/sites-enabled/`.

Example Nginx config for `your-site-name.conf`:

```nginx
server {
    listen 80;
    server_name your-site.local;

    location / {
        proxy_pass http://your-site-name:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

### 3️⃣ **Deploy the New Site**

Once configured, restart Nginx and bring up the new container:

```sh
docker-compose -f docker-compose.prod.yml up --build -d
docker exec -it nginx nginx -s reload
```

Your new site should now be accessible! 🚀

---

## 🛠️ Maintenance & Scaling

### **Stopping and Restarting Services**

To stop infra-core:

```sh
npm run prod:down
```

To restart:

```sh
npm run prod:up
```

### **Scaling Services**

To scale a particular service (e.g., Next.js app), modify `docker-compose.override.yml` and add:

```yaml
services:
  your-site-name:
    deploy:
      replicas: 2
```

Apply changes:

```sh
docker-compose up -d --scale your-site-name=2
```

---

## 📝 Future Enhancements

- ✅ Implement **CI/CD for automated deployments**
- ✅ Add **auto-scaling support** for high traffic sites
- ✅ Optimize **security and access controls**

---

## 🤝 Contributing

If you’d like to improve this project, feel free to fork it and submit a PR! 🚀

```sh
git clone https://github.com/your-username/infra-core.git
cd infra-core
git checkout -b feature/new-feature
git push origin feature/new-feature
```

---

## 📜 License

MIT License - Use and modify freely.
