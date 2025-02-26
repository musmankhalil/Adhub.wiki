# Environment Setup

This document provides detailed instructions for setting up development, staging, and production environments for the AdScale Portal project.

## Development Environment Setup

### Prerequisites

Before starting, ensure you have the following installed on your local machine:

- **Node.js**: v16.x or later
- **npm**: v7.x or later (or Yarn v1.22+)
- **Git**: Latest version
- **PostgreSQL**: v13.x or later
- **Docker**: Latest version (optional, for containerized development)
- **Visual Studio Code**: Recommended editor

### Local Setup Instructions

#### 1. Clone the Repository

```bash
# Clone the repository
git clone https://github.com/your-organization/adscale-portal.git

# Navigate to the project directory
cd adscale-portal
```

#### 2. Frontend Setup (Next.js)

```bash
# Navigate to the frontend directory
cd frontend

# Install dependencies
npm install

# Copy environment template
cp .env.example .env.local

# Edit .env.local with appropriate values
# NEXT_PUBLIC_API_URL=http://localhost:3000/api
# NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=your_key_here
# NEXT_PUBLIC_ENVIRONMENT=development

# Start the development server
npm run dev
```

The frontend will be available at `http://localhost:3000`.

#### 3. Backend Setup (NestJS)

```bash
# Navigate to the backend directory
cd backend

# Install dependencies
npm install

# Copy environment template
cp .env.example .env

# Edit .env with appropriate values
# DATABASE_URL=postgresql://postgres:password@localhost:5432/adscale
# JWT_SECRET=your_jwt_secret_here
# JWT_EXPIRES_IN=1d
# GOOGLE_ADS_CLIENT_ID=your_client_id_here
# GOOGLE_ADS_CLIENT_SECRET=your_client_secret_here
# META_APP_ID=your_app_id_here
# META_APP_SECRET=your_app_secret_here

# Start the development server
npm run start:dev
```

The backend API will be available at `http://localhost:3001`.

#### 4. Database Setup

```bash
# Create PostgreSQL database
createdb adscale

# Run database migrations
cd backend
npm run migration:run

# Seed the database with test data (if available)
npm run seed
```

#### 5. Redis Setup (Optional)

If you're using Redis for caching or session management:

```bash
# Start Redis server using Docker
docker run --name adscale-redis -p 6379:6379 -d redis

# Verify Redis connection
redis-cli ping
```

#### 6. VS Code Configuration

Install recommended extensions for the project:

- ESLint
- Prettier
- TypeScript and JavaScript Language Features
- Jest Runner
- GitLens
- REST Client

Configure VS Code settings:

```json
// .vscode/settings.json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "typescript.tsdk": "node_modules/typescript/lib",
  "typescript.enablePromptUseWorkspaceTsdk": true,
  "jest.autoRun": "off"
}
```

### Docker Development Environment (Alternative)

For a containerized development environment:

```bash
# Start the entire stack with Docker Compose
docker-compose -f docker-compose.dev.yml up -d

# View logs
docker-compose -f docker-compose.dev.yml logs -f

# Stop the environment
docker-compose -f docker-compose.dev.yml down
```

The Docker Compose file includes:
- Frontend container
- Backend container
- PostgreSQL database
- Redis cache
- Adminer (database management UI)

## API Keys and External Services

### Required API Keys

To fully utilize the development environment, you'll need to set up the following API keys:

#### Google Ads API

1. Create a Google Cloud project at https://console.cloud.google.com/
2. Enable the Google Ads API
3. Create OAuth 2.0 credentials (Client ID and Client Secret)
4. Configure the OAuth consent screen with redirect URIs
5. Add the credentials to your backend `.env` file

#### Meta (Facebook) Marketing API

1. Create a Meta for Developers account at https://developers.facebook.com/
2. Create a new app with the Marketing API
3. Configure app settings and permissions
4. Add the App ID and App Secret to your backend `.env` file

#### Other Ad Platforms

Similar steps apply for TikTok Ads, LinkedIn Marketing, and Twitter Ads APIs.

## Testing Environment

### Running Tests

#### Frontend Tests

```bash
# Navigate to frontend directory
cd frontend

# Run unit tests
npm test

# Run tests in watch mode
npm test -- --watch

# Run tests with coverage
npm test -- --coverage
```

#### Backend Tests

```bash
# Navigate to backend directory
cd backend

# Run unit tests
npm run test

# Run e2e tests
npm run test:e2e

# Run tests with coverage
npm run test:cov
```

### Test Database Setup

For running e2e tests, a separate test database is recommended:

```bash
# Create test database
createdb adscale_test

# Update test environment variables
# In backend/.env.test:
# DATABASE_URL=postgresql://postgres:password@localhost:5432/adscale_test
```

## Staging Environment

The staging environment mirrors production but with additional debugging and monitoring tools.

### Vercel Staging Setup (Frontend)

1. Connect your GitHub repository to Vercel
2. Create a staging environment with the following settings:
   - Branch: `develop`
   - Environment Variables: Configure for staging
   - Framework Preset: Next.js

### DigitalOcean Staging Setup (Backend)

1. Create a new $5/month Droplet
2. Follow the server setup instructions in the next section
3. Configure environment variables for staging
4. Set up a subdomain like `staging-api.adscale-example.com`

## Production Environment Setup

### Server Requirements

- **DigitalOcean Droplet**: Basic ($5/month)
  - 1 vCPU
  - 1GB RAM
  - 25GB SSD
- **Operating System**: Ubuntu 20.04 LTS

### Server Setup Steps

#### 1. Initial Server Setup

```bash
# Update system packages
sudo apt update
sudo apt upgrade -y

# Install essential tools
sudo apt install -y curl git nginx certbot python3-certbot-nginx ufw

# Configure firewall
sudo ufw allow 'Nginx Full'
sudo ufw allow OpenSSH
sudo ufw enable
```

#### 2. Install Node.js

```bash
# Install Node.js 16.x
curl -fsSL https://deb.nodesource.com/setup_16.x | sudo -E bash -
sudo apt install -y nodejs

# Verify installation
node -v
npm -v

# Install PM2 globally
sudo npm install -g pm2
```

#### 3. Install PostgreSQL

```bash
# Install PostgreSQL
sudo apt install -y postgresql postgresql-contrib

# Start and enable PostgreSQL service
sudo systemctl start postgresql
sudo systemctl enable postgresql

# Access PostgreSQL
sudo -u postgres psql

# Create database and user
CREATE DATABASE adscale;
CREATE USER adscale_user WITH ENCRYPTED PASSWORD 'secure_password';
GRANT ALL PRIVILEGES ON DATABASE adscale TO adscale_user;
\q
```

#### 4. Install Redis (Optional)

```bash
# Install Redis
sudo apt install -y redis-server

# Configure Redis for production
sudo sed -i 's/supervised no/supervised systemd/' /etc/redis/redis.conf

# Restart Redis service
sudo systemctl restart redis
```

#### 5. Configure Nginx as Reverse Proxy

```bash
# Create Nginx configuration file
sudo nano /etc/nginx/sites-available/adscale-api

# Add configuration
server {
    listen 80;
    server_name api.adscale-example.com;

    location / {
        proxy_pass http://localhost:3001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}

# Enable site configuration
sudo ln -s /etc/nginx/sites-available/adscale-api /etc/nginx/sites-enabled/

# Test Nginx configuration
sudo nginx -t

# Restart Nginx
sudo systemctl restart nginx
```

#### 6. Set Up SSL with Let's Encrypt

```bash
# Obtain SSL certificate
sudo certbot --nginx -d api.adscale-example.com

# Verify auto-renewal
sudo certbot renew --dry-run
```

#### 7. Deploy Application

```bash
# Create application directory
sudo mkdir -p /var/www/adscale-api
sudo chown -R $USER:$USER /var/www/adscale-api

# Clone repository
git clone https://github.com/your-organization/adscale-portal.git /var/www/adscale-api

# Navigate to backend directory
cd /var/www/adscale-api/backend

# Install dependencies
npm ci --production

# Set up environment variables
nano .env
# Add production environment variables

# Build application
npm run build

# Configure PM2
pm2 ecosystem
```

Edit the ecosystem.config.js file:

```javascript
module.exports = {
  apps: [{
    name: 'adscale-api',
    script: 'dist/main.js',
    instances: 'max',
    exec_mode: 'cluster',
    autorestart: true,
    watch: false,
    max_memory_restart: '500M',
    env_production: {
      NODE_ENV: 'production',
      PORT: 3001
    }
  }]
};
```

Start the application:

```bash
# Start application with PM2
pm2 start ecosystem.config.js --env production

# Save PM2 configuration to start on boot
pm2 save
pm2 startup
```

#### 8. Set Up Database Backups

```bash
# Create backup script
nano /var/www/scripts/backup-database.sh
```

Add the following content:

```bash
#!/bin/bash
TIMESTAMP=$(date +"%Y%m%d_%H%M%S")
BACKUP_DIR="/var/www/backups"
FILENAME="adscale_backup_$TIMESTAMP.sql"

# Create backup directory if it doesn't exist
mkdir -p $BACKUP_DIR

# Create PostgreSQL dump
pg_dump -U adscale_user -d adscale > $BACKUP_DIR/$FILENAME

# Compress the backup
gzip $BACKUP_DIR/$FILENAME

# Delete backups older than 30 days
find $BACKUP_DIR -type f -name "adscale_backup_*.sql.gz" -mtime +30 -delete
```

Make the script executable and set up a cron job:

```bash
# Make executable
chmod +x /var/www/scripts/backup-database.sh

# Edit crontab
crontab -e

# Add daily backup at 3 AM
0 3 * * * /var/www/scripts/backup-database.sh
```

### Vercel Production Setup (Frontend)

1. Connect your GitHub repository to Vercel
2. Create a production environment with the following settings:
   - Branch: `master`
   - Environment Variables: Configure for production
   - Framework Preset: Next.js
   - Custom Domain: Configure your domain (e.g., app.adscale-example.com)

### Environment Variables

#### Production Frontend (.env)

```
NEXT_PUBLIC_API_URL=https://api.adscale-example.com
NEXT_PUBLIC_ENVIRONMENT=production
NEXT_PUBLIC_SENTRY_DSN=your_sentry_dsn
```

#### Production Backend (.env)

```
NODE_ENV=production
PORT=3001
DATABASE_URL=postgresql://adscale_user:secure_password@localhost:5432/adscale
REDIS_URL=redis://localhost:6379
JWT_SECRET=your_secure_jwt_secret
JWT_EXPIRES_IN=1d
GOOGLE_ADS_CLIENT_ID=your_client_id
GOOGLE_ADS_CLIENT_SECRET=your_client_secret
META_APP_ID=your_app_id
META_APP_SECRET=your_app_secret
SENTRY_DSN=your_sentry_dsn
```

## Environment Promotion Process

### Promoting from Development to Staging

1. Merge feature branch to `develop` branch
2. CI/CD pipeline automatically deploys to staging
3. Run integration tests in staging environment
4. Conduct QA testing in staging environment

### Promoting from Staging to Production

1. Create a release branch from `develop`
2. Conduct final QA on the release branch
3. Merge release branch to `master`
4. CI/CD pipeline automatically deploys to production after approval
5. Conduct post-deployment smoke tests

## Monitoring Setup

### Server Monitoring

```bash
# Install node-exporter for Prometheus metrics
sudo apt install -y prometheus-node-exporter

# Start and enable the service
sudo systemctl enable prometheus-node-exporter
sudo systemctl start prometheus-node-exporter
```

### Application Monitoring

Configure PM2 monitoring:

```bash
# Enable PM2 monitoring
pm2 install pm2-server-monit

# View dashboard
pm2 monit
```

### Log Management

```bash
# Configure log rotation
sudo nano /etc/logrotate.d/adscale-api
```

Add the following configuration:

```
/var/www/adscale-api/logs/*.log {
    daily
    missingok
    rotate 14
    compress
    delaycompress
    notifempty
    create 0640 www-data adm
    sharedscripts
    postrotate
        pm2 flush
    endscript
}
```

## Troubleshooting Common Issues

### Database Connection Issues

```bash
# Check PostgreSQL service status
sudo systemctl status postgresql

# Check database connection
sudo -u postgres psql -c "SELECT 1;"

# Verify database user permissions
sudo -u postgres psql -c "\du"
```

### Node.js Application Issues

```bash
# Check PM2 status
pm2 status

# View application logs
pm2 logs adscale-api

# Restart application
pm2 restart adscale-api
```

### Nginx Issues

```bash
# Check Nginx status
sudo systemctl status nginx

# Test Nginx configuration
sudo nginx -t

# Check Nginx error logs
sudo tail -f /var/log/nginx/error.log
```

## Related Documentation
- [Developer Onboarding](Developer-Onboarding)
- [Deployment Process](Deployment-Process)
- [Technical Stack](Technical-Stack)
- [System Architecture](System-Architecture)