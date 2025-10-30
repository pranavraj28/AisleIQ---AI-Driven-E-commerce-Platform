## AisleIQ - One-command Cloud Deployment (Docker Compose)

Follow these steps on a fresh Ubuntu 22.04/24.04 VM with at least 4 vCPU, 8 GB RAM, and 30 GB disk.

### 1) Prepare environment variables

Set a strong JWT secret and optional admin seed for user-service.

```bash
export SECURITY_JWT_SECRET="change-me-secret-change-me-secret"
export ADMIN_EMAIL="admin@example.com"
export ADMIN_PASSWORD="Passw0rd!"
export ADMIN_FULL_NAME="Admin User"
```

You can add these to ~/.bashrc to persist across sessions.

### 2) Install Docker and Docker Compose

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker "$USER"
# log out and back in or run: newgrp docker
```

### 3) Clone and deploy

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/AisleIQ.git
cd AisleIQ
./scripts/deploy.sh
```

The script will:
- Install prerequisites (jq, make, curl)
- Build all services and the frontend
- Start everything with docker compose

### 4) Access services

- Frontend: http://YOUR_VM_PUBLIC_IP:3000
- user-service: http://YOUR_VM_PUBLIC_IP:8080
- product-service: http://YOUR_VM_PUBLIC_IP:8081
- cart-service: http://YOUR_VM_PUBLIC_IP:8082
- order-service: http://YOUR_VM_PUBLIC_IP:8083

### 5) Basic smoke tests

```bash
# Register user
curl -s -X POST http://YOUR_VM_PUBLIC_IP:8080/api/auth/register \
  -H 'Content-Type: application/json' \
  -d '{"email":"test@example.com","password":"Passw0rd!","fullName":"Test User"}'

# Login and get token
USER_TOKEN=$(curl -s -X POST http://YOUR_VM_PUBLIC_IP:8080/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"test@example.com","password":"Passw0rd!"}' | jq -r .token)

# List products (public)
curl -s http://YOUR_VM_PUBLIC_IP:8081/api/products | jq .

# Place order (requires existing product id=1)
curl -s -X POST http://YOUR_VM_PUBLIC_IP:8083/api/orders \
  -H "Authorization: Bearer $USER_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"items":[{"productId":1,"quantity":1,"price":100}]}' | jq .
```

### Notes

- Ensure ports 3000, 8080-8083, 5432, 9092-9093 are open in your VM firewall/security group.
- For production hardenings (TLS/HTTPS, reverse proxy, externalized Postgres/Redis/Kafka, backups), set up Nginx or Traefik and managed services.


