# Developer Onboarding

Welcome to the AdScale Portal project! This guide will help you get set up and productive as quickly as possible.

## Project Overview

The AdScale Portal is a comprehensive advertising management platform that integrates with multiple ad platforms (Google Ads, Meta, TikTok, LinkedIn, Twitter) to provide unified campaign management, optimization, and analytics.

For a detailed project overview, see the [Project Overview](Project-Overview) page.

## Getting Started

### 1. Access & Setup

#### Account Setup
- Request access to the GitHub repository from your project manager
- Get added to the JIRA project
- Join the project Slack channel
- Set up your development environment

#### Required Tools
- Node.js (v16+)
- npm (v7+) or Yarn (v1.22+)
- Git
- VS Code (recommended)
- PostgreSQL (v13+)

#### Recommended VS Code Extensions
- ESLint
- Prettier
- TypeScript and JavaScript Language Features
- Jest Runner
- GitLens
- REST Client

### 2. Repository Setup

```bash
# Clone the repository
git clone https://github.com/your-organization/adscale-portal.git

# Navigate to the project directory
cd adscale-portal

# Install dependencies
npm install

# Copy example environment file
cp .env.example .env

# Edit .env file to add your local configuration
# (You may need to request API keys from your team lead)

# Start the development server
npm run dev
```

### 3. Environment Configuration

The project uses environment variables for configuration. Here are the key variables you'll need to set up:

```
# Database Configuration
DATABASE_URL=postgresql://username:password@localhost:5432/adscale

# Frontend Configuration
NEXT_PUBLIC_API_URL=http://localhost:3000/api

# Authentication
JWT_SECRET=your-secret-key
JWT_EXPIRES_IN=1d

# API Keys (request from team lead)
GOOGLE_ADS_CLIENT_ID=your-google-client-id
GOOGLE_ADS_CLIENT_SECRET=your-google-client-secret
META_APP_ID=your-meta-app-id
META_APP_SECRET=your-meta-app-secret
```

### 4. Database Setup

```bash
# Create the local database
createdb adscale

# Run database migrations
npm run db:migrate

# Seed the database with test data
npm run db:seed
```

## Project Structure

### Frontend Structure (Next.js)
```
frontend/
├── components/        # Shared UI components
│   ├── atoms/        # Basic UI elements
│   ├── molecules/    # Composite components
│   ├── organisms/    # Complex components
│   └── templates/    # Page layouts
├── pages/            # Next.js pages
├── hooks/            # Custom React hooks
├── services/         # API and external services
├── store/            # Redux state management
│   ├── slices/       # Redux slices
│   └── selectors/    # State selectors
├── types/            # TypeScript definitions
├── utils/            # Utility functions
└── styles/           # Global styles
```

### Backend Structure (NestJS)
```
backend/
├── config/           # Configuration files
├── controllers/      # Request handlers
├── services/         # Business logic
├── repositories/     # Data access layer
├── models/           # Data models
├── middleware/       # Express middleware
├── utils/            # Utility functions
├── types/            # TypeScript definitions
├── routes/           # API route definitions
└── tests/            # Test files
```

## Development Workflow

### Git Workflow

We follow a Git workflow based on GitFlow. For detailed information, see the [Git Workflow](Git-Workflow) page, but here's a quick overview:

1. Create a feature branch from `develop`
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/123-campaign-creation
   ```

2. Make your changes, commit with meaningful messages
   ```bash
   git add .
   git commit -m "feat: implement campaign creation wizard"
   ```

3. Push your changes and create a pull request
   ```bash
   git push origin feature/123-campaign-creation
   ```

4. After review and approval, your PR will be merged into `develop`

### Coding Standards

We follow strict coding standards to ensure code quality and consistency. For detailed information, see the [Coding Standards](Coding-Standards) page, but here are the key points:

- Use TypeScript with strict mode enabled
- Follow the project's file and folder structure
- Write unit tests for all components and services
- Document your code with JSDoc comments
- Use ESLint and Prettier for code formatting

### Testing

We use a comprehensive testing approach:

- **Unit Tests**: Jest for both frontend and backend
  ```bash
  # Run unit tests
  npm run test
  
  # Run tests in watch mode
  npm run test:watch
  ```

- **End-to-End Tests**: Cypress for frontend
  ```bash
  # Run e2e tests
  npm run test:e2e
  ```

- **API Tests**: Supertest for backend endpoints
  ```bash
  # Run API tests
  npm run test:api
  ```

### Running the Application

```bash
# Start the frontend development server
npm run dev:frontend

# Start the backend development server
npm run dev:backend

# Start both frontend and backend
npm run dev
```

## Key Documentation

Here are important pieces of documentation to review:

- [Technical Stack](Technical-Stack) - Overview of all technologies used
- [System Architecture](System-Architecture) - Detailed architecture diagrams and explanations
- [Database Schema](Database-Schema) - Database design and relationships
- [API Documentation](API-Documentation) - API endpoints and usage
- [Development Guidelines](Development-Guidelines) - Detailed development practices

## Common Tasks

### Creating a New Component

1. Identify the appropriate level (atom, molecule, organism, template)
2. Create the component file in the appropriate directory
3. Implement the component with TypeScript interfaces for props
4. Write unit tests for the component
5. Add the component to the component library documentation

Example:
```tsx
// components/atoms/Button/Button.tsx
import React from 'react';

export interface ButtonProps {
  label: string;
  variant?: 'primary' | 'secondary' | 'tertiary';
  onClick?: () => void;
  disabled?: boolean;
}

export const Button: React.FC<ButtonProps> = ({
  label,
  variant = 'primary',
  onClick,
  disabled = false
}) => {
  return (
    <button
      className={`button button--${variant}`}
      onClick={onClick}
      disabled={disabled}
    >
      {label}
    </button>
  );
};
```

### Creating a New API Endpoint

1. Identify the appropriate controller and service
2. Define the request and response DTOs with validation
3. Implement the controller method with proper decorators
4. Implement the service method with business logic
5. Write unit tests for both controller and service
6. Update API documentation

Example:
```typescript
// controllers/campaign.controller.ts
@Controller('campaigns')
export class CampaignController {
  constructor(private readonly campaignService: CampaignService) {}
  
  @Post()
  @UseGuards(JwtAuthGuard)
  async createCampaign(
    @Body() createCampaignDto: CreateCampaignDto,
    @User() user: UserEntity
  ): Promise<Campaign> {
    return this.campaignService.create(createCampaignDto, user.id);
  }
}
```

## Getting Help

- **Technical Issues**: Reach out in the #dev-help Slack channel
- **Project Questions**: Ask in the #adscale-portal Slack channel
- **JIRA Access**: Contact the project manager
- **API Access**: Request from the backend lead
- **Regular Meetings**: 
  - Daily standup: 10:00 AM
  - Weekly team meeting: Wednesday 2:00 PM
  - Sprint planning: Every other Monday 10:00 AM
  - Sprint review: Every other Friday 3:00 PM

## First Tasks for New Developers

To help you become familiar with the project, here are some suggested first tasks:

### Frontend Developers
1. Set up the development environment and run the application
2. Review the component library and UI design guidelines
3. Fix a simple UI bug (ask your team lead for suggestions)
4. Implement a small component enhancement
5. Add unit tests for an existing component

### Backend Developers
1. Set up the development environment and run the application
2. Review the API documentation and database schema
3. Fix a simple API bug (ask your team lead for suggestions)
4. Implement a minor endpoint enhancement
5. Add unit tests for an existing service or controller

### Full-Stack Developers
1. Complete both frontend and backend setup
2. Implement a small feature that spans both layers
3. Add appropriate tests for your implementation
4. Document the feature in the wiki

## Learning Resources

### TypeScript Resources
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [TypeScript Deep Dive](https://basarat.gitbook.io/typescript/)
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)

### React & Next.js Resources
- [Next.js Documentation](https://nextjs.org/docs)
- [React Documentation](https://reactjs.org/docs/getting-started.html)
- [Redux Toolkit Documentation](https://redux-toolkit.js.org/)
- [React Query Documentation](https://react-query.tanstack.com/overview)

### NestJS Resources
- [NestJS Documentation](https://docs.nestjs.com/)
- [NestJS TypeORM Documentation](https://docs.nestjs.com/techniques/database)
- [TypeORM Documentation](https://typeorm.io/)

### Ad Platform API Resources
- [Google Ads API Documentation](https://developers.google.com/google-ads/api/docs/start)
- [Meta Marketing API Documentation](https://developers.facebook.com/docs/marketing-apis/)
- [TikTok Ads API Documentation](https://ads.tiktok.com/marketing_api/docs)
- [LinkedIn Marketing API Documentation](https://docs.microsoft.com/en-us/linkedin/marketing/)
- [Twitter Ads API Documentation](https://developer.twitter.com/en/docs/twitter-ads-api)

## Glossary of Terms

| Term | Definition |
|------|------------|
| **Campaign** | A marketing initiative across one or more ad platforms with a shared goal |
| **Ad Group** | A container for ads with similar targeting settings |
| **Ad Creative** | The visual or textual content of an advertisement |
| **Impression** | Each time an ad is shown to a user |
| **Click** | When a user clicks on an ad |
| **Conversion** | A desired action taken by a user after clicking an ad |
| **CPC** | Cost Per Click - the average cost for each click |
| **CTR** | Click Through Rate - the percentage of impressions that result in clicks |
| **ROAS** | Return On Ad Spend - the revenue generated per dollar spent on ads |
| **Attribution** | The process of determining which marketing efforts led to conversions |

## Related Documentation
- [Team Norms](Team-Norms)
- [Meeting Schedule](Meeting-Schedule)
- [Environment Setup](Environment-Setup)
- [Troubleshooting Guide](Troubleshooting-Guide)