# Backend Architecture Wiki - AdScale Portal

## Overview

The AdScale Portal backend is built on a microservices architecture using NestJS with TypeScript. This document outlines the architecture decisions, component structure, and implementation guidelines for the development team.

## Architecture Diagram

```
┌───────────────────┐     ┌───────────────────┐     ┌───────────────────┐
│                   │     │                   │     │                   │
│  Client           │     │  API Gateway      │     │  Authentication   │
│  Applications     │◄────┤  & Load Balancer  │◄────┤  Service          │
│                   │     │                   │     │                   │
└─────────▲─────────┘     └─────────┬─────────┘     └───────────────────┘
          │                         │
          │                         ▼
┌─────────┴─────────┐     ┌───────────────────┐     ┌───────────────────┐
│                   │     │                   │     │                   │
│  CDN &            │     │  Microservices    │     │  Message Queue    │
│  Static Assets    │     │  API Layer        │◄────┤                   │
│                   │     │                   │     │                   │
└───────────────────┘     └─────────┬─────────┘     └─────────┬─────────┘
                                    │                         │
                                    ▼                         ▼
                          ┌───────────────────┐     ┌───────────────────┐
                          │                   │     │                   │
                          │  Database Layer   │     │  Data Processing  │
                          │  (SQL & NoSQL)    │     │  & Analytics      │
                          │                   │     │                   │
                          └───────────────────┘     └───────────────────┘
                                    │                         │
                                    ▼                         ▼
                          ┌───────────────────┐     ┌───────────────────┐
                          │                   │     │                   │
                          │  Ad Platform      │     │  ML/AI            │
                          │  Integration      │     │  Optimization     │
                          │  Services         │     │  Engine           │
                          │                   │     │                   │
                          └───────────────────┘     └───────────────────┘
```

## Technology Stack

### Core Backend Technologies
- **Framework**: NestJS with TypeScript
- **Database**: PostgreSQL (primary), MongoDB (analytics data)
- **ORM**: Prisma with TypeScript
- **API Documentation**: Swagger/OpenAPI
- **Authentication**: Passport.js, JWT, OAuth 2.0
- **Validation**: class-validator and class-transformer
- **Testing**: Jest with TypeScript support

### Infrastructure
- **Hosting**: DigitalOcean $5/month droplet (initial)
- **Server**: Nginx as reverse proxy
- **Process Management**: PM2
- **Caching**: Redis
- **Message Queue**: RabbitMQ (for event-driven architecture)

## Microservices Architecture

### Service Boundaries

Our microservices are organized around business capabilities:

1. **User Service**
   - User authentication and management
   - Role-based access control (RBAC)
   - Organization management

2. **Ad Account Service**
   - Ad platform integrations (Google, Meta, TikTok, etc.)
   - Credential management and OAuth flows
   - Data synchronization with ad platforms

3. **Campaign Service**
   - Campaign CRUD operations
   - Budget management
   - Scheduling and status management

4. **Creative Service**
   - Asset management and storage
   - Creative variations and A/B testing
   - Creative performance tracking

5. **Analytics Service**
   - Performance metrics calculation
   - Custom reporting
   - Data aggregation and normalization

6. **Optimization Service**
   - ML-driven recommendations
   - Budget allocation algorithms
   - Bid management strategies

7. **Notification Service**
   - Email notifications
   - In-app alerts
   - Scheduled reports delivery

### Inter-Service Communication

Services communicate through:
- **Synchronous**: REST APIs for direct requests
- **Asynchronous**: Message queue (RabbitMQ) for events and background processing

## Database Design

### Schema Strategy

We utilize a multi-database approach:

1. **PostgreSQL**
   - Primary database for transactional data
   - Stores user accounts, campaigns, and structured data
   - Strong consistency and relationship guarantees

2. **MongoDB**
   - Analytics data storage
   - Historical performance metrics
   - Flexible schema for platform-specific data

3. **Redis**
   - Caching layer
   - Session storage
   - Rate limiting

### Data Models

Key data models with their relationships:

```
User
 ├── Organizations (many-to-many)
 └── Roles (many-to-many)

Organization
 ├── AdAccounts (one-to-many)
 └── Members (many-to-many with User)

AdAccount
 ├── Platform (enum: GOOGLE, META, TIKTOK, etc.)
 ├── Campaigns (one-to-many)
 └── Authentication (one-to-one)

Campaign
 ├── AdSets/AdGroups (one-to-many)
 ├── Budget (one-to-one)
 └── Schedule (one-to-one)

AdSet/AdGroup
 ├── Ads (one-to-many)
 └── Targeting (one-to-one)

Ad
 └── Creatives (many-to-many)

Creative
 ├── Assets (one-to-many)
 └── Variations (one-to-many)

PerformanceMetric
 ├── Campaign (many-to-one)
 ├── AdSet (many-to-one)
 └── Ad (many-to-one)
```

### TypeScript Type Safety

We maintain end-to-end type safety with:
- Shared interface definitions between services
- Generated types from database schema (via Prisma)
- DTO (Data Transfer Object) validation

## API Design

### REST API Standards

All APIs follow these standards:
1. Use RESTful resource-oriented design
2. Versioned endpoints: `/api/v1/resources`
3. Consistent HTTP methods (GET, POST, PUT, DELETE)
4. Standard status codes and error responses
5. JWT-based authentication

### TypeScript Integration

APIs are defined with TypeScript interfaces:
- Request/response DTOs with validation
- Swagger documentation generated from TypeScript decorators
- Shared type definitions for cross-service communication

### Sample Endpoint Structure

```typescript
// Campaign Controller
@Controller('api/v1/campaigns')
@UseGuards(JwtAuthGuard)
export class CampaignController {
  constructor(private campaignService: CampaignService) {}

  @Get()
  @ApiOperation({ summary: 'Get all campaigns' })
  @ApiResponse({ status: 200, type: CampaignListResponseDto })
  async getCampaigns(
    @Query() queryParams: CampaignQueryParamsDto,
    @User() user: UserEntity
  ): Promise<CampaignListResponseDto> {
    return this.campaignService.getCampaigns(user.organizationId, queryParams);
  }
  
  // Other endpoints...
}
```

## Authentication and Authorization

### Authentication Flow

1. **Registration**: Email/password with verification
2. **Login**: JWT issuance with refresh token
3. **OAuth**: For ad platform integrations (Google, Meta, etc.)
4. **MFA**: Optional multi-factor authentication

### Authorization Strategy

Role-Based Access Control (RBAC) with:
- Pre-defined roles (Admin, Manager, Analyst, etc.)
- Custom role creation
- Resource-based permissions
- Permission inheritance

### Implementation with NestJS Guards

```typescript
// Guard implementation
@Injectable()
export class PermissionGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredPermissions = this.reflector.get<string[]>(
      'permissions',
      context.getHandler()
    );
    
    if (!requiredPermissions) return true;
    
    const { user } = context.switchToHttp().getRequest();
    return this.matchPermissions(requiredPermissions, user.permissions);
  }

  private matchPermissions(required: string[], user: string[]): boolean {
    return required.every(permission => user.includes(permission));
  }
}
```

## Ad Platform Integrations

### Integration Architecture

Each ad platform integration follows a consistent pattern:
1. OAuth authentication flow
2. API client implementation with rate limiting
3. Data normalization to unified model
4. Webhook handlers for real-time updates (where available)

### Platform-Specific Adapters

```typescript
// Example adapter pattern
export interface AdPlatformAdapter {
  authenticate(credentials: OAuthCredentials): Promise<AuthToken>;
  getCampaigns(accountId: string): Promise<Campaign[]>;
  createCampaign(accountId: string, campaign: CampaignDto): Promise<Campaign>;
  // Other methods...
}

// Google Ads implementation
@Injectable()
export class GoogleAdsAdapter implements AdPlatformAdapter {
  // Implementation details...
}

// Meta (Facebook) implementation
@Injectable()
export class MetaAdsAdapter implements AdPlatformAdapter {
  // Implementation details...
}
```

### Data Synchronization

Synchronization follows these steps:
1. Scheduled jobs fetch data from platforms
2. Data normalized to unified model
3. Differences detected compared to stored data
4. Updates applied to database
5. Event published for any significant changes

## Data Processing Pipeline

### Event-Driven Architecture

1. **Event Publishers**: Services that emit domain events
2. **Event Consumers**: Services that react to domain events
3. **Message Queue**: RabbitMQ for reliable message delivery

### Analytics Processing Flow

```
Ad Platform API → Raw Data Storage → Data Transformation → 
  Aggregation → Analytics Storage → API Access
```

### Implementation with NestJS

```typescript
// Event publisher
@Injectable()
export class CampaignService {
  constructor(
    private eventPublisher: EventEmitter2,
    // Other dependencies...
  ) {}

  async updateCampaign(id: string, data: UpdateCampaignDto): Promise<Campaign> {
    const campaign = await this.campaignRepository.update(id, data);
    
    this.eventPublisher.emit(
      'campaign.updated',
      new CampaignUpdatedEvent(campaign)
    );
    
    return campaign;
  }
}

// Event consumer
@Injectable()
export class AnalyticsProcessor {
  @OnEvent('campaign.updated')
  async handleCampaignUpdated(event: CampaignUpdatedEvent) {
    // Process the event
    await this.analyticsService.recalculateMetrics(event.campaignId);
  }
}
```

## Error Handling and Logging

### Global Exception Filter

```typescript
@Catch()
export class GlobalExceptionFilter implements ExceptionFilter {
  private readonly logger = new Logger('GlobalExceptionFilter');

  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const request = ctx.getRequest<Request>();
    
    let status = HttpStatus.INTERNAL_SERVER_ERROR;
    let message = 'Internal server error';
    let code = 'INTERNAL_ERROR';
    
    if (exception instanceof HttpException) {
      status = exception.getStatus();
      const exceptionResponse = exception.getResponse() as any;
      message = exceptionResponse.message || message;
      code = exceptionResponse.code || code;
    }
    
    // Log the error
    this.logger.error({
      message,
      path: request.url,
      method: request.method,
      statusCode: status,
      error: exception instanceof Error ? exception.stack : String(exception)
    });
    
    response.status(status).json({
      statusCode: status,
      code,
      message,
      timestamp: new Date().toISOString(),
      path: request.url,
    });
  }
}
```

### Structured Logging

We use structured logging with correlation IDs:
- Request ID tracking across services
- Log levels (DEBUG, INFO, WARN, ERROR)
- Context-rich log entries
- Centralized log storage

## Testing Strategy

### Unit Testing

Each service and component has unit tests with:
- Jest as the testing framework
- Mock dependencies with jest.mock()
- Type-safe mocking with TypeScript

### Integration Testing

Integration tests for API endpoints:
- Supertest for HTTP testing
- In-memory test database
- Test fixture factories for data setup

### E2E Testing

End-to-end testing for critical flows:
- Isolated test environment
- Seeded database with test data
- Authentication simulation

## Development Workflow

### Local Development

1. **Setup**: Docker Compose for local dependencies
2. **Running**: npm scripts for service startup
3. **Debugging**: VSCode launch configurations
4. **Testing**: Automated tests with watch mode

### CI/CD Pipeline

1. **Build**: Compile TypeScript, run linting
2. **Test**: Run unit and integration tests
3. **Package**: Create Docker images
4. **Deploy**: Push to staging/production environments

## Deployment Strategy

### Initial Deployment

- Single DigitalOcean droplet ($5/month)
- Nginx as reverse proxy
- PM2 for process management

### Scaling Plan

As the application grows:
1. Separate database to managed service
2. Implement container-based deployment
3. Add load balancing for horizontal scaling
4. Implement CDN for static assets

## Performance Optimization

### Database Optimization

1. **Indexing**: Strategic indexes on query fields
2. **Partitioning**: Time-based partitioning for analytics data
3. **Caching**: Redis caching for frequent queries

### API Optimization

1. **Response Compression**: gzip/brotli
2. **Data Pagination**: Limit large result sets
3. **Projection**: Select only needed fields
4. **Batch Processing**: Bulk operations where possible

## Security Considerations

### Data Protection

1. **Encryption**: Data encryption at rest and in transit
2. **PII Handling**: Compliance with GDPR and CCPA
3. **API Keys**: Secure storage for ad platform credentials

### API Security

1. **Rate Limiting**: Prevent abuse
2. **Input Validation**: Validate all input data
3. **CORS**: Proper configuration for frontend access
4. **Content Security**: Appropriate headers

## Documentation

### API Documentation

- Swagger/OpenAPI documentation
- Type-safe client generation
- Example requests and responses

### Implementation Guidelines

- Coding standards for NestJS
- TypeScript best practices
- Error handling patterns
- Testing requirements

## Next Steps

1. Set up the initial NestJS project structure
2. Implement authentication service
3. Create database migration strategy
4. Develop first ad platform integration (Google Ads)
5. Build CI/CD pipeline