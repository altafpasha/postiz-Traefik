# Postiz Docker Deployment with Traefik

Self-hosted [Postiz](https://github.com/gitroomhq/postiz-app) social media scheduling platform with **Traefik** reverse proxy and automatic **Let's Encrypt SSL**.

## 🏗️ Architecture

```
Internet
    ↓
Traefik (80/443) - SSL termination
    ↓
Postiz (internal:5000)
    ├── PostgreSQL
    ├── Redis
    └── Temporal (workflow engine)
```

## ⚡ Quick Start

### 1. Clone & Configure Domain

Replace `domain.com` with your actual domain in `docker-compose.yml`:

```bash
# Search and replace all occurrences:
sed -i 's/domain.com/yourdomain.com/g' docker-compose.yml
```

**Lines to update:**
| Line | Setting |
|------|---------|
| 21 | `admin@domain.com` → your email for SSL |
| 37 | `traefik.post.domain.com` → dashboard subdomain |
| 51-53 | `post.domain.com` → your app URL |
| 162, 168 | Traefik router host rules |

### 2. Configure DNS

Add these **A records** pointing to your server IP:

| Type | Name | Value |
|------|------|-------|
| A | `post` | `YOUR_SERVER_IP` |
| A | `traefik.post` | `YOUR_SERVER_IP` *(optional - dashboard)* |

### 3. Create Temporal Config

```bash
mkdir -p dynamicconfig
cat > dynamicconfig/development-sql.yaml << 'EOF'
limit.maxconcurrentactivitytaskpollers:
  - value: 10
limit.maxconcurrentworkflowtaskpollers:
  - value: 10
system.forceSearchAttributesCacheRefreshOnRead:
  - value: false
EOF
```

### 4. Deploy

```bash
docker compose up -d
```

### 5. Verify

```bash
# Check all containers are running
docker ps

# Check Traefik logs for SSL certificate
docker logs traefik 2>&1 | grep -i cert

# Test the URL
curl -L https://post.yourdomain.com
```

## 🔧 Configuration

### Required Environment Variables

Edit in `docker-compose.yml` under `postiz.environment`:

| Variable | Description |
|----------|-------------|
| `MAIN_URL` | Your public URL (e.g., `https://post.yourdomain.com`) |
| `FRONTEND_URL` | Same as MAIN_URL |
| `NEXT_PUBLIC_BACKEND_URL` | API URL (e.g., `https://post.yourdomain.com/api`) |
| `JWT_SECRET` | Random secret string for authentication |

### Optional - Social Media APIs

Add your API credentials for each platform you want to connect:

- **X (Twitter)**: `X_API_KEY`, `X_API_SECRET`
- **LinkedIn**: `LINKEDIN_CLIENT_ID`, `LINKEDIN_CLIENT_SECRET`
- **Facebook**: `FACEBOOK_APP_ID`, `FACEBOOK_APP_SECRET`
- **Discord**: `DISCORD_CLIENT_ID`, `DISCORD_CLIENT_SECRET`
- *...and more*

### Optional - AI Features

```yaml
OPENAI_API_KEY: 'sk-your-openai-key'
```

## 📁 File Structure

```
postiz-new/
├── docker-compose.yml      # Main configuration
├── dynamicconfig/          # Temporal config (required)
│   └── development-sql.yaml
├── .gitignore
└── README.md
```

## 🔒 Security Notes

1. **Change default passwords** in `docker-compose.yml`:
   - `POSTGRES_PASSWORD`
   - `JWT_SECRET`

2. **Traefik Dashboard** is protected - configure basic auth or disable in production

3. **Ports exposed**:
   - `80` - HTTP (redirects to HTTPS)
   - `443` - HTTPS
   - `8080` - Temporal UI (internal)
   - `8969` - Spotlight debugging (internal)

## 🛠️ Useful Commands

```bash
# View logs
docker compose logs -f

# Restart a service
docker compose restart postiz

# Stop everything
docker compose down

# Stop and remove volumes (⚠️ deletes data)
docker compose down -v

# Update images
docker compose pull
docker compose up -d
```

## 🐛 Troubleshooting

### 502 Bad Gateway
- Check if Postiz container is running: `docker ps`
- Check Postiz logs: `docker logs postiz`
- Ensure Temporal is healthy: `docker logs temporal`

### SSL Certificate Issues
- Ensure DNS is properly configured
- Check Traefik logs: `docker logs traefik`
- Let's Encrypt has rate limits - wait if exceeded

### Temporal Crashes
- Ensure `dynamicconfig/development-sql.yaml` exists
- Check permissions: `sudo chown -R $USER:$USER dynamicconfig/`

## 📝 License

Based on [Postiz](https://github.com/gitroomhq/postiz-app) - check their repository for license details.
