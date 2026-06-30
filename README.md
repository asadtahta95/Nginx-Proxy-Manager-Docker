# Nginx Proxy Manager with Docker Compose

This repository provides a **ready‑to‑run** Docker Compose setup for **Nginx Proxy Manager (NPM)**. NPM gives you a clean web UI to manage Nginx reverse proxies, SSL certificates (via Let’s Encrypt), and access control without touching configuration files.

## ✨ Features

- **All‑in‑one** Docker Compose file – just `docker compose up -d`.
- Persistent data stored in `./data` (SQLite DB, NPM config, logs).
- Let’s Encrypt certificates stored in `./letsencrypt` and automatically renewed.
- Admin UI available at **http://<your-host>:81** (default credentials `admin@example.com` / `changeme`).
- Exposes the standard HTTP/HTTPS ports (80/443) for your proxied apps.

## 📂 Repository Structure

```
.
├─ docker-compose.yml        # Docker Compose definition
├─ data/                    # Persistent NPM data (auto‑created)
│   └─ database.sqlite       # SQLite DB (created on first start)
└─ letsencrypt/             # Let’s Encrypt certificates (auto‑created)
```

> **Tip:** Keep the `data` and `letsencrypt` directories under version control *only if you want to share a pre‑seeded DB*. Usually you add them to `.gitignore` (see below).

## 🚀 Quick Start

1. **Clone the repo** (or copy the files into a new directory):
   ```bash
   git clone https://github.com/your-username/nginx-proxy-manager-docker.git
   cd nginx-proxy-manager-docker
   ```

2. **(Optional) Adjust environment variables** – the file uses SQLite by default. If you prefer MySQL/MariaDB, replace the `environment:` section with the appropriate `DB_MYSQL_*` variables (see the official NPM docs).

3. **Start the stack**:
   ```bash
   docker compose up -d
   ```
   Docker will pull the `jc21/nginx-proxy-manager` image and launch the container.

4. **Access the admin UI**:
   Open a browser and go to `http://<your-host-ip>:81`. Log in with the default credentials:
   - **Email:** `admin@example.com`
   - **Password:** `changeme`
   
   > **⚠️ Security note:** Change the email/password immediately via *Settings → Users*.

5. **Add a proxy host**:
   - Click **Proxy Hosts → Add Proxy Host**.
   - Fill in your domain, target IP/port, enable *Block Common Exploits*, and request an SSL certificate (Let’s Encrypt).
   - Save – NPM will obtain and install the certificate automatically.

## 🔧 Configuration Details

### Docker Compose breakdown

```yaml
services:
  nginx-proxy-manager:
    image: jc21/nginx-proxy-manager:latest
    container_name: npm
    restart: unless-stopped
    ports:
      - "80:80"   # HTTP traffic for proxied services
      - "81:81"   # NPM admin UI
      - "443:443" # HTTPS traffic for proxied services
    environment:
      DB_SQLITE_FILE: "/data/database.sqlite"   # Use SQLite (default)
    volumes:
      - ./data:/data                         # Persistent NPM data
      - ./letsencrypt:/etc/letsencrypt       # SSL certificates
```

- **Ports** – `81` is only for the admin UI; you can change it if you have another service on that port.
- **Volumes** – `./data` stores the SQLite DB and NPM config. `./letsencrypt` stores the certificates Live and Renewal data.
- **Environment** – By default NPM uses SQLite (`DB_SQLITE_FILE`). To switch to MySQL/MariaDB, replace with:
  ```yaml
  environment:
    DB_MYSQL_HOST: mysql
    DB_MYSQL_PORT: 3306
    DB_MYSQL_USER: npm
    DB_MYSQL_PASSWORD: strongpassword
    DB_MYSQL_NAME: npm
  ```
  (and add a corresponding MySQL service to the compose file).

## 📄 .gitignore (recommended)

Add a `.gitignore` to avoid committing private data:
```
/data/*
/letsencrypt/*
```
If you *do* want to keep a pre‑seeded DB (for demo purposes), remove the corresponding line.

## 🛠️ Customizing NPM

- **Custom Nginx templates** – edit files under `./data/nginx/custom/` after the first run; NPM will pick them up.
- **Additional network** – if you need the container on a different Docker network, add `networks:` under the service and define the network at the bottom of the file.

## ✅ Verification

After starting, run:
```bash
docker ps | grep npm
```
You should see the container `npm` listening on ports `80`, `81`, and `443`.

## 🤝 Contributing

Feel free to open issues or PRs if you find bugs, want to add MySQL support, or improve the documentation.

---

*Happy proxying!*# Nginx-Proxy-Manager-Docker
# Nginx-Proxy-Manager-Docker
