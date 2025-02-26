# Deployment Process

This document outlines the deployment process for the AdScale Portal, including environments, CI/CD pipeline, and deployment procedures.

## Deployment Environments

The AdScale Portal uses multiple environments to ensure a smooth and controlled deployment process:

### Local Development
- **Purpose**: Individual developer environments
- **Access**: Accessible only to the developer on their local machine
- **Database**: Local PostgreSQL instance
- **URL**: http://localhost:3000

### Development (Dev)
- **Purpose**: Integration environment for ongoing development
- **Access**: Available to all team members
- **Deployment**: Automatic deployment from the `develop` branch
- **Database**: Shared development database
- **URL**: https://dev.adscale-example.com

### Staging (UAT)
- **Purpose**: Pre-production environment for testing and validation
- **Access**: Available to team members and selected stakeholders
- **Deployment**: Manual deployment from `release/*` branches
- **Database**: Mirrored production schema with sanitized data
- **URL**: https://staging.adscale-example.com

### Production
- **Purpose**: Live environment for end users
- **Access**: Public access for frontend, restricted access for backend
- **Deployment**: Manual deployment from the `master` branch after approval
- **Database**: Production database with backup procedures
- **URL**: https://app.adscale-example.com

## Infrastructure Setup

### Frontend (Vercel)
- **Service**: Vercel
- **Plan**: Pro
- **Features**:
  - Automatic HTTPS
  - Edge CDN for static assets
  - Preview deployments for PRs
  - Environment variable management
  - Deployment rollbacks

### Backend (DigitalOcean)
- **Service**: DigitalOcean Droplet
- **Size**: Basic Droplet ($5/month)
  - 1 vCPU
  - 1GB RAM
  - 25GB SSD
- **Features**:
  - Nginx as reverse proxy
  - PM2 for process management
  - Automated backups
  - Monitoring and alerts

### Database
- **Service**: PostgreSQL on DigitalOcean Droplet (initially)
- **Features**:
  - Daily backups
  - Point-in-time recovery
  - Connection pooling
  - Performance monitoring

## CI/CD Pipeline

The AdScale Portal uses GitHub Actions for CI/CD, with different workflows for each environment:

```
┌─────────────┐      ┌──────────────┐      ┌────────────────┐      ┌────────────┐
│             │      │              │      │                │      │            │
│  Feature    ├─────►│   Develop    ├─────►│   Release      ├─────►│   Master   │
│  Branches   │      │   Branch     │      │   Branches     │      │   Branch   │
│             │      │              │      │                │      │            │
└──────┬──────┘      └──────┬───────┘      └────────┬───────┘      └──────┬─────┘
       │                    │                       │                      │
       ▼                    ▼                       ▼                      ▼
┌──────────────┐     ┌─────────────┐       ┌───────────────┐      ┌──────────────┐
│              │     │             │       │               │      │              │
│   PR Tests   │     │ Dev Deploy  │       │ Staging       │      │ Production   │
│              │     │             │       │ Deploy        │      │ Deploy       │
│              │     │             │       │               │      │              │
└──────────────┘     └─────────────┘       └───────────────┘      └──────────────┘
```

### PR Validation Workflow
- **Trigger**: Pull request to `develop` branch
- **Steps**:
  1. Install dependencies
  2. Run linting
  3. Run unit tests
  4. Run integration tests
  5. Build application
  6. Generate Vercel preview deployment

### Development Deployment Workflow
- **Trigger**: Push to `develop` branch
- **Steps**:
  1. Install dependencies
  2. Run tests
  3. Build application
  4. Deploy frontend to Vercel development environment
  5. Deploy backend to DigitalOcean development server
  6. Run smoke tests
  7. Send notification to team

### Staging Deployment Workflow
- **Trigger**: Manual trigger or push to `release/*` branch
- **Steps**:
  1. Install dependencies
  2. Run all tests (unit, integration, e2e)
  3. Build application with production configuration
  4. Deploy frontend to Vercel staging environment
  5. Deploy backend to DigitalOcean staging server
  6. Run database migrations
  7. Run automated test suite
  8. Send notification to team

### Production Deployment Workflow
- **Trigger**: Manual approval after merge to `master`
- **Steps**:
  1. Require approval from team lead
  2. Install dependencies
  3. Run all tests (unit, integration, e2e)
  4. Build application with production configuration
  5. Create database backup
  6. Deploy frontend to Vercel production environment
  7. Deploy backend to DigitalOcean production server
  8. Run database migrations
  9. Run smoke tests
  10. Run performance tests
  11. Send notification to team

## Deployment Strategy

### Frontend Deployment (Vercel)

The frontend application is deployed to Vercel using the following strategy:

1. **Continuous Deployment**: Automatically deploy changes to the development environment when pushed to the `develop` branch
2. **Preview Deployments**: Create preview deployments for each pull request
3. **Manual Promotion**: Manually promote to staging and production environments
4. **Rollback Capability**: Quick rollback to previous versions if issues are found

#### Vercel Deployment Configuration

```yaml
# vercel.json
{
  "version": 2,
  "builds": [
    {
      "src": "package.json",
      "use": "@vercel/next"
    }
  ],
  "routes": [
    {
      "src": "/api/(.*)",
      "dest": "/api/$1"
    },
    {
      "src": "/(.*)",
      "dest": "/$1"
    }
  ],
  "env": {
    "NEXT_PUBLIC_API_URL": "@next_public_api_url"
  }
}
```

### Backend Deployment (DigitalOcean)

The backend application is deployed to DigitalOcean using the following strategy:

1. **Zero-Downtime Deployment**: Use PM2 to ensure zero-downtime deployments
2. **Blue-Green Deployment**: For major changes, use blue-green deployment approach
3. **Database Migrations**: Run migrations before deploying new application version
4. **Rollback Plan**: Maintain the ability to quickly rollback to previous versions

#### Backend Deployment Script

```bash
#!/bin/bash
# deploy.sh

# Variables
DEPLOY_DIR="/var/www/adscale-api"
BACKUP_DIR="/var/www/backup"
TIMESTAMP=$(date +%Y%m%d%H%M%S)

# Create backup of current version
echo "Creating backup of current version..."
mkdir -p $BACKUP_DIR
cp -r $DEPLOY_DIR $BACKUP_DIR/adscale-api-$TIMESTAMP

# Pull latest changes
echo "Pulling latest changes..."
cd $DEPLOY_DIR
git pull origin master

# Install dependencies
echo "Installing dependencies..."
npm ci

# Run database migrations
echo "Running database migrations..."
npm run db:migrate

# Build application
echo "Building application..."
npm run build

# Restart application with zero downtime
echo "Restarting application..."
pm2 reload ecosystem.config.js --env production

echo "Deployment completed successfully!"
```

## Database Migrations

Database migrations are managed using TypeORM's migration system:

1. **Migration Creation**: Developers create migration files for schema changes
   ```bash
   npm run migration:create --name=add-new-table
   ```

2. **Migration Testing**: Migrations are tested in the development environment
   ```bash
   npm run migration:run
   ```

3. **Deployment Process**: Migrations are run as part of the deployment process
   ```bash
   # In deployment script
   npm run migration:run
   ```

4. **Rollback Plan**: Every migration includes a `down` method for rollbacks
   ```bash
   # If needed
   npm run migration:revert
   ```

## Monitoring and Alerts

### Frontend Monitoring (Vercel)
- **Performance Monitoring**: Vercel Analytics for core web vitals
- **Error Tracking**: Integrated error tracking with alerts
- **Deployment Notifications**: Slack notifications for deployments

### Backend Monitoring (DigitalOcean)
- **Server Monitoring**: CPU, memory, disk, and network usage
- **Application Monitoring**: PM2 monitoring with auto-restart
- **Log Management**: Centralized logging with log rotation
- **Alerts**: Slack and email alerts for critical issues

## Backup Strategy

### Database Backups
- **Automated Daily Backups**: Full database backup every day
- **Pre-Deployment Backups**: Backup before each production deployment
- **Retention Policy**: 
  - Daily backups: 7 days
  - Weekly backups: 4 weeks
  - Monthly backups: 12 months
- **Backup Testing**: Regular restoration tests

### Code and Configuration Backups
- **Source Code**: Maintained in GitHub with branch protection
- **Environment Configurations**: Backed up separately from code
- **Infrastructure Configuration**: Documented and version controlled

## Incident Response

In case of deployment failures or production incidents:

1. **Immediate Rollback**: Revert to the last known good state
   ```bash
   # For frontend (Vercel)
   vercel rollback --prod
   
   # For backend (manual)
   cd $DEPLOY_DIR
   git reset --hard <previous-commit>
   npm ci && npm run build
   pm2 reload ecosystem.config.js --env production
   ```

2. **Incident Communication**: Notify stakeholders via established channels
3. **Root Cause Analysis**: Identify the cause of the incident
4. **Remediation**: Implement fixes and preventive measures
5. **Post-Mortem**: Document the incident, response, and lessons learned

## Deployment Checklist

### Pre-Deployment
- [ ] All tests passing in CI
- [ ] Code reviews completed
- [ ] Documentation updated
- [ ] Release notes prepared
- [ ] Database migration scripts tested
- [ ] Security review completed
- [ ] Performance testing completed
- [ ] Rollback plan confirmed

### Post-Deployment
- [ ] Smoke tests passed
- [ ] Monitoring systems checked
- [ ] Database migrations verified
- [ ] Performance metrics verified
- [ ] User acceptance testing completed
- [ ] Deployment documented

## Scaling Strategy

As the application grows, the following scaling strategy will be implemented:

### Frontend Scaling
- Vercel automatically scales the frontend application
- CDN caching for static assets
- Dynamic imports and code splitting for performance

### Backend Scaling
- Initial: Vertical scaling by upgrading the DigitalOcean droplet
- Future: Horizontal scaling with multiple instances behind a load balancer
- Database: Read replicas for scaling read operations

### Future Infrastructure Plans
- Move to containerized deployment with Docker and Kubernetes
- Implement comprehensive infrastructure as code with Terraform
- Set up multi-region deployment for improved reliability and performance

## Related Documentation
- [System Architecture](System-Architecture)
- [Environment Setup](Environment-Setup)
- [Git Workflow](Git-Workflow)
- [Monitoring and Operations](Monitoring-Operations)