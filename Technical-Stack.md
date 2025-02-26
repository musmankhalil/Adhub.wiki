# Technical Stack

This page details the technology stack for the AdScale Portal project, with rationale for key technology choices.

## Technology Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                            │
│                                                                 │
│ ┌─────────────────┐ ┌───────────────────┐ ┌──────────────────┐ │
│ │    React.js     │ │     Next.js       │ │   TypeScript     │ │
│ └─────────────────┘ └───────────────────┘ └──────────────────┘ │
│                                                                 │
│ ┌─────────────────┐ ┌───────────────────┐ ┌──────────────────┐ │
│ │  Redux Toolkit  │ │   Material UI     │ │   React Query    │ │
│ └─────────────────┘ └───────────────────┘ └──────────────────┘ │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                         SERVER LAYER                            │
│                                                                 │
│ ┌─────────────────┐ ┌───────────────────┐ ┌──────────────────┐ │
│ │     Node.js     │ │      NestJS       │ │   TypeScript     │ │
│ └─────────────────┘ └───────────────────┘ └──────────────────┘ │
│                                                                 │
│ ┌─────────────────┐ ┌───────────────────┐ ┌──────────────────┐ │
│ │   Passport.js   │ │     Swagger       │ │ class-validator  │ │
│ └─────────────────┘ └───────────────────┘ └──────────────────┘ │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                         DATA LAYER                              │
│                                                                 │
│ ┌─────────────────┐ ┌───────────────────┐ ┌──────────────────┐ │
│ │   PostgreSQL    │ │     MongoDB       │ │      Redis       │ │
│ └─────────────────┘ └───────────────────┘ └──────────────────┘ │
│                                                                 │
│ ┌─────────────────┐ ┌───────────────────┐                      │
│ │     Prisma      │ │  Elasticsearch    │                      │
│ └─────────────────┘ └───────────────────┘                      │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                      INFRASTRUCTURE LAYER                       │
│                                                                 │
│ ┌─────────────────┐ ┌───────────────────┐ ┌──────────────────┐ │
│ │     Vercel      │ │   DigitalOcean    │ │ GitHub Actions   │ │
│ └─────────────────┘ └───────────────────┘ └──────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

## Frontend Technology

### Framework: React with Next.js (TypeScript)
- **Framework Choice Justification**: Next.js provides server-side rendering capabilities, improved SEO, built-in routing, and API routes that will benefit the AdScale portal
- **TypeScript Advantages**: 
  - Type safety across the entire application
  - Better developer experience with autocomplete and type checking
  - Reduced runtime errors through compile-time checking
  - Improved documentation through explicit interfaces
  - Better refactoring capabilities

### State Management
- **Redux Toolkit**
  - Provides standardized Redux patterns
  - Integrates well with TypeScript
  - Reduces boilerplate code
  - Built-in immutability with Immer
  - Simplified async logic with createAsyncThunk

### UI Components
- **Material UI**
  - Comprehensive component library
  - Strong TypeScript support
  - Customizable theming
  - Responsive design capabilities
  - Accessibility compliance

### Data Fetching
- **React Query**
  - Efficient data fetching and caching
  - TypeScript friendly with generics
  - Automatic refetching and background updates
  - Server state synchronization
  - Loading and error states management

### Form Handling
- **React Hook Form with Zod validation**
  - Performance-optimized form handling
  - TypeScript integration with Zod schemas
  - Reduced re-renders
  - Built-in validation
  - Uncontrolled components for better performance

### Data Visualization
- **Recharts**
  - TypeScript-compatible
  - Responsive chart components
  - Customizable styling
  - Built on D3 for powerful visualizations
  - React component-based approach

## Backend Technology

### API Framework: Node.js with NestJS (TypeScript)
- **Framework Choice Justification**: NestJS provides a structured, modular architecture with strong TypeScript support and built-in dependency injection
- **TypeScript Advantages**:
  - Type-safe API contracts
  - Interface-driven development
  - Shared types between frontend and backend
  - Enhanced code quality and maintainability
  - Better collaboration between frontend and backend teams

### Authentication
- **Passport.js**
  - Flexible authentication middleware
  - Support for multiple strategies (JWT, OAuth, etc.)
  - Integration with NestJS guards
  - Extensible for custom authentication logic

### API Documentation
- **Swagger/OpenAPI with TypeScript decorators**
  - Automatic API documentation
  - Interactive API explorer
  - TypeScript integration for type-aware documentation
  - Request/response model validation

### Validation
- **class-validator and class-transformer**
  - Decorator-based validation
  - TypeScript integration
  - Automatic request payload validation
  - Type transformation and sanitization

### Testing
- **Jest with TypeScript support**
  - Full TypeScript integration
  - Mocking capabilities
  - Snapshot testing
  - Code coverage reporting

## Database

### Primary Database
- **PostgreSQL**
  - Relational database for structured data
  - Strong data integrity
  - Advanced querying capabilities
  - JSONB support for flexible data structures
  - Transaction support

### Analytics Data
- **MongoDB**
  - Document database for analytics data
  - Flexible schema for varying metric structures
  - Efficient for high-volume writes
  - Aggregation pipeline for data processing
  - Scaling capabilities for large datasets

### Caching
- **Redis**
  - In-memory data store for caching
  - Session storage
  - Pub/sub capabilities
  - Rate limiting
  - Job queues

### Search
- **Elasticsearch**
  - Full-text search capabilities
  - Advanced filtering and faceting
  - Analytics for campaign data
  - Performance monitoring data

### ORM/Database Access
- **Prisma with TypeScript**
  - Type-safe database access
  - Auto-generated TypeScript types from schema
  - Migration management
  - Query optimization
  - Multi-database support

## Hosting Infrastructure

### Frontend Hosting (Vercel)
- **Next.js Application**: Hosted on Vercel's platform
- **CI/CD**: Automatic deployments from Git repository
- **Environments**: Development, staging, and production
- **CDN**: Global content delivery through Vercel's Edge Network
- **Serverless Functions**: API routes for minor backend functionality

### Backend Hosting (DigitalOcean)
- **NestJS Application**: Hosted on DigitalOcean $5/month basic droplet
- **Server Specs**: 1 vCPU, 1GB RAM, 25GB SSD storage
- **Web Server**: Nginx as reverse proxy
- **Process Management**: PM2 for application monitoring and auto-restart
- **Scaling**: Vertical scaling through droplet upgrades initially
- **Database**: PostgreSQL running on the same droplet initially

## Development Tools

### Version Control
- **GitHub**
  - Repository management
  - Pull request workflow
  - Code reviews
  - Issue tracking
  - Project management

### CI/CD
- **GitHub Actions**
  - Automated testing
  - Build processes
  - Deployment automation
  - Environment configuration
  - Quality checks

### Code Quality
- **ESLint with TypeScript plugins**
  - Static code analysis
  - TypeScript-specific rules
  - Style enforcement
  - Best practice enforcement

- **Prettier**
  - Consistent code formatting
  - Integration with ESLint
  - Pre-commit hooks for automatic formatting

### Testing
- **Jest**
  - Unit testing for both frontend and backend
  - Snapshot testing
  - Mocking capabilities
  - Coverage reporting

- **React Testing Library**
  - Component testing
  - User-centric testing approach
  - Accessibility testing

- **Cypress**
  - End-to-end testing
  - Visual regression testing
  - API testing capabilities

## TypeScript Implementation Details

### Type Safety Approach
- Strict TypeScript configuration enabled
- Interface-first design
- Type guards for runtime type checking
- Generic types for reusable components
- Minimal use of "any" type

### Shared Type Definitions
- Common types shared between frontend and backend
- API contract interfaces
- Consistent naming conventions
- Automatic type generation from API schema

### Component Structure
- Strong typing for component props
- Function components with explicit return types
- Custom hook types
- Event handler type safety

## Related Documentation
- [Development Guidelines](Development-Guidelines)
- [Coding Standards](Coding-Standards)
- [System Architecture](System-Architecture)