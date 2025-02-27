# Epic: Backend Services

## Overview
The Backend Services epic focuses on building scalable, secure API services and data processing capabilities that power the entire AdScale platform. This epic establishes the patterns, standards, and implementations for all server-side functionality, ensuring reliable performance, data integrity, and efficient communication with the frontend application.

## Key Objectives
- Establish standardized API structure with TypeScript type safety
- Create scalable microservice architecture for backend services
- Implement robust error handling and logging systems
- Build efficient data processing pipelines for analytics
- Create secure authentication and authorization mechanisms
- Establish database access patterns with proper optimization
- Implement reliable job processing for background tasks
- Create TypeScript interfaces for all data models
- Build comprehensive testing strategies for backend code
- Establish monitoring and observability solutions

## Timeline
Based on the development timeline document, this epic spans multiple phases:
- Phase 1: Foundation (Weeks 1-6)
  - Initial architecture and standards
- Phase 2: Core Features (Weeks 7-18)
  - Implementation of service-specific APIs
- Phase 3: Advanced Features (Weeks 19-30)
  - Optimization and scaling of backend services

## User Stories

### API-STANDARDS: API Standards Implementation

**Description**: As a developer, I want a standardized API structure so that frontend and backend can communicate efficiently with TypeScript type safety.

**Acceptance Criteria**:
- API standards document with TypeScript-specific guidelines
- Request/response models defined as TypeScript interfaces
- Shared type definitions between frontend and backend
- Type-safe API client generation
- Standardized error handling and status codes with typed responses
- Authentication and authorization mechanisms with typed contexts
- API versioning strategy implemented
- API documentation with Swagger/OpenAPI and TypeScript integration
- Rate limiting and throttling configuration
- Performance benchmarks established and met

**Technical Implementation Details**:
- Use NestJS with TypeScript for API implementation
- Create a shared types package for frontend/backend consistency
- Implement API versioning through URL paths or headers
- Use class-validator and class-transformer for DTO validation
- Create custom decorators for common API patterns
- Implement OpenAPI/Swagger documentation with TypeScript
- Build standardized error response format and handling
- Create middleware for authentication, logging, and rate limiting
- Implement performance monitoring for API endpoints

**Subtasks**:
1. Define API design standards and conventions
2. Create shared type definition infrastructure
3. Implement request/response DTO patterns
4. Build standardized error handling system
5. Create authentication middleware and guards
6. Implement API documentation with OpenAPI/Swagger
7. Build rate limiting and throttling system
8. Create API versioning strategy
9. Implement performance monitoring
10. Create API testing framework

**Dependencies**:
- NestJS backend setup with TypeScript
- Next.js frontend setup with TypeScript
- Authentication system (USER-AUTH)

### ERROR-LOGGING: Error Handling and Logging

**Description**: As a developer, I want robust error handling and logging so that issues can be quickly identified and resolved.

**Acceptance Criteria**:
- Centralized error handling system
- Structured logging with appropriate severity levels
- Context-rich error information capture
- Error reporting and notification system
- Error categorization and prioritization
- Retry mechanisms for transient failures
- User-friendly error messages
- Monitoring dashboard for error trends
- Log search and analysis capabilities
- Log retention policy implementation

**Technical Implementation Details**:
- Implement error handling with NestJS exception filters
- Create structured logging using Winston or Pino
- Build correlation ID system for request tracing
- Implement circuit breaker pattern for external services
- Create error reporting system with notification
- Build custom error classes with TypeScript
- Implement log aggregation with search capabilities
- Create monitoring dashboard for error visualization
- Implement log rotation and retention policies

**Subtasks**:
1. Design error handling architecture
2. Implement structured logging system
3. Create custom error classes and exception filters
4. Build correlation ID system for request tracing
5. Implement circuit breaker pattern for resilience
6. Create error reporting and notification system
7. Build error monitoring dashboard
8. Implement log aggregation and search
9. Create log retention and rotation policies
10. Document error handling patterns and best practices

**Dependencies**:
- API standards implementation (API-STANDARDS)
- Monitoring system (SYSTEM-MONITOR)
- Cloud infrastructure (CLOUD-INFRA)

### DATA-PIPELINE: Data Processing Pipeline

**Description**: As a developer, I want scalable data processing pipelines so that analytics data can be processed efficiently.

**Acceptance Criteria**:
- Event-driven architecture for data processing
- Batch processing systems for large datasets
- Data transformation services with clear pipeline stages
- Data aggregation jobs with scheduling
- Error handling and retry logic
- Monitoring for pipeline health
- Scalability to handle growing data volumes
- Documentation of data flow and transformations
- Performance optimization for data processing
- Real-time and batch processing capabilities

**Technical Implementation Details**:
- Implement message queue with Redis or RabbitMQ
- Create worker processes for background processing
- Build ETL processes for data transformation
- Implement scheduling with cron jobs
- Create monitoring for pipeline health
- Build error handling with dead-letter queues
- Implement data partitioning for performance
- Create data validation at pipeline stages
- Build idempotent operations for reliability

**Subtasks**:
1. Design data pipeline architecture
2. Implement message queue system
3. Create worker processes for background tasks
4. Build data transformation services
5. Implement scheduled data aggregation jobs
6. Create monitoring for pipeline health
7. Build error handling and retry logic
8. Implement data partitioning strategy
9. Create performance optimization techniques
10. Document data flow and transformation processes

**Dependencies**:
- Database schema design (DB-SCHEMA)
- Cloud infrastructure (CLOUD-INFRA)
- API standards implementation (API-STANDARDS)

## Backend Architecture

### Microservice Architecture

```
┌───────────────────────────────────────────┐
│                                           │
│             API Gateway                   │
│                                           │
└───────────────────────────────────────────┘
                     │
    ┌────────────────┼────────────────┐
    │                │                │
┌────▼────┐     ┌────▼────┐      ┌────▼────┐
│         │     │         │      │         │
│  Auth   │     │ Campaign│      │Analytics│
│ Service │     │ Service │      │ Service │
│         │     │         │      │         │
└────┬────┘     └────┬────┘      └────┬────┘
     │               │                │
     └───────────────┼────────────────┘
                     │
┌───────────────────────────────────────────┐
│                                           │
│             Message Queue                 │
│                                           │
└───────────────────────────────────────────┘
                     │
    ┌────────────────┼────────────────┐
    │                │                │
┌────▼────┐     ┌────▼────┐      ┌────▼────┐
│         │     │         │      │         │
│  Data   │     │ Worker  │      │Scheduler│
│Processor│     │ Service │      │ Service │
│         │     │         │      │         │
└────┬────┘     └────┬────┘      └────┬────┘
     │               │                │
     └───────────────┼────────────────┘
                     │
┌───────────────────────────────────────────┐
│                                           │
│             Database Layer                │
│                                           │
└───────────────────────────────────────────┘
```

The backend will use a microservices architecture with:
- **API Gateway**: Single entry point for all client requests
- **Auth Service**: Handles authentication and authorization
- **Campaign Service**: Manages campaign data and operations
- **Analytics Service**: Processes and serves analytics data
- **Message Queue**: Facilitates async communication between services
- **Data Processor**: Transforms and processes raw data
- **Worker Service**: Handles background tasks and jobs
- **Scheduler Service**: Manages scheduled operations
- **Database Layer**: Manages data storage and access

### Service Communication Patterns

1. **Synchronous Communication**:
   - RESTful API calls between services
   - GraphQL for complex data requirements
   - gRPC for performance-critical internal communication

2. **Asynchronous Communication**:
   - Message queue for event-driven architecture
   - Publish/subscribe pattern for event distribution
   - Event sourcing for critical operations

3. **Service Discovery**:
   - API Gateway as the central entry point
   - Service registry for dynamic service discovery
   - Health checks for service availability

## TypeScript Implementation

### API Patterns with TypeScript

```typescript
// Controller with typed request and response
@Controller('campaigns')
export class CampaignController {
  constructor(private campaignService: CampaignService) {}

  @Get()
  @ApiOperation({ summary: 'Get all campaigns' })
  @ApiResponse({ 
    status: 200, 
    description: 'List of campaigns',
    type: [CampaignResponseDto]
  })
  async getCampaigns(
    @Query() queryParams: GetCampaignsQueryDto
  ): Promise<ApiResponse<CampaignResponseDto[]>> {
    const campaigns = await this.campaignService.getCampaigns(queryParams);
    return {
      status: HttpStatus.OK,
      message: 'Campaigns retrieved successfully',
      data: campaigns
    };
  }

  @Post()
  @ApiOperation({ summary: 'Create a campaign' })
  @ApiResponse({ 
    status: 201, 
    description: 'Campaign created successfully',
    type: CampaignResponseDto
  })
  @ApiResponse({ 
    status: 400, 
    description: 'Invalid input',
    type: ErrorResponseDto
  })
  async createCampaign(
    @Body() campaignDto: CreateCampaignDto,
    @User() user: UserDto
  ): Promise<ApiResponse<CampaignResponseDto>> {
    const campaign = await this.campaignService.createCampaign(campaignDto, user.id);
    return {
      status: HttpStatus.CREATED,
      message: 'Campaign created successfully',
      data: campaign
    };
  }
}

// Data Transfer Objects with validation
export class CreateCampaignDto {
  @ApiProperty({ description: 'Campaign name' })
  @IsString()
  @IsNotEmpty()
  @MaxLength(100)
  name: string;

  @ApiProperty({ description: 'Campaign status' })
  @IsEnum(CampaignStatus)
  status: CampaignStatus;

  @ApiProperty({ description: 'Campaign budget', required: false })
  @IsOptional()
  @IsNumber()
  @Min(0)
  budget?: number;

  @ApiProperty({ description: 'Platform-specific settings', required: false })
  @IsOptional()
  @ValidateNested()
  @Type(() => PlatformSettingsDto)
  platformSettings?: PlatformSettingsDto;
}

// Shared interfaces between frontend and backend
export interface ApiResponse<T> {
  status: number;
  message: string;
  data: T;
}

export interface ErrorResponse {
  status: number;
  message: string;
  errors?: Record<string, string[]>;
  code?: string;
  timestamp: string;
  path: string;
}
```

### Error Handling with TypeScript

```typescript
// Custom error classes
export class BaseError extends Error {
  constructor(
    public readonly message: string,
    public readonly statusCode: HttpStatus,
    public readonly code: string,
    public readonly errors?: Record<string, string[]>
  ) {
    super(message);
    this.name = this.constructor.name;
    Error.captureStackTrace(this, this.constructor);
  }
}

export class ValidationError extends BaseError {
  constructor(message: string, errors: Record<string, string[]>) {
    super(
      message,
      HttpStatus.BAD_REQUEST,
      'VALIDATION_ERROR',
      errors
    );
  }
}

export class NotFoundError extends BaseError {
  constructor(resource: string, id: string) {
    super(
      `${resource} with id ${id} not found`,
      HttpStatus.NOT_FOUND,
      'RESOURCE_NOT_FOUND'
    );
  }
}

// Exception filter for handling errors
@Catch()
export class GlobalExceptionFilter implements ExceptionFilter {
  constructor(private readonly logger: LoggerService) {}

  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const request = ctx.getRequest<Request>();
    
    let status = HttpStatus.INTERNAL_SERVER_ERROR;
    let message = 'Internal server error';
    let code = 'INTERNAL_ERROR';
    let errors: Record<string, string[]> | undefined;
    
    if (exception instanceof BaseError) {
      status = exception.statusCode;
      message = exception.message;
      code = exception.code;
      errors = exception.errors;
    } else if (exception instanceof HttpException) {
      status = exception.getStatus();
      const exceptionResponse = exception.getResponse();
      
      if (typeof exceptionResponse === 'object' && exceptionResponse !== null) {
        message = (exceptionResponse as any).message || message;
      } else {
        message = exceptionResponse as string;
      }
    }
    
    const errorResponse: ErrorResponse = {
      status,
      message,
      code,
      errors,
      timestamp: new Date().toISOString(),
      path: request.url,
    };
    
    this.logger.error(
      `[${request.method}] ${request.url} - ${status}: ${message}`,
      errors ? JSON.stringify(errors) : undefined,
      'ExceptionFilter'
    );
    
    response.status(status).json(errorResponse);
  }
}
```

## Database Access Patterns

### Repository Pattern with TypeScript

```typescript
// Entity definition with TypeScript
@Entity('campaigns')
export class Campaign {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column({ length: 100 })
  name: string;

  @Column({
    type: 'enum',
    enum: CampaignStatus,
    default: CampaignStatus.DRAFT
  })
  status: CampaignStatus;

  @Column({ type: 'decimal', precision: 10, scale: 2, nullable: true })
  budget?: number;

  @Column({ type: 'jsonb', nullable: true })
  platformSettings?: Record<string, any>;

  @ManyToOne(() => User)
  @JoinColumn({ name: 'created_by' })
  createdBy: User;

  @Column({ name: 'created_by' })
  createdById: string;

  @CreateDateColumn({ name: 'created_at' })
  createdAt: Date;

  @UpdateDateColumn({ name: 'updated_at' })
  updatedAt: Date;
}

// Repository interface
export interface ICampaignRepository {
  findAll(filters: CampaignFilters): Promise<Campaign[]>;
  findById(id: string): Promise<Campaign | null>;
  create(data: CreateCampaignDto, createdById: string): Promise<Campaign>;
  update(id: string, data: UpdateCampaignDto): Promise<Campaign>;
  delete(id: string): Promise<void>;
  findByStatus(status: CampaignStatus): Promise<Campaign[]>;
}

// Repository implementation with TypeORM
@Injectable()
export class CampaignRepository implements ICampaignRepository {
  constructor(
    @InjectRepository(Campaign)
    private campaignRepository: Repository<Campaign>,
  ) {}

  async findAll(filters: CampaignFilters): Promise<Campaign[]> {
    const query = this.campaignRepository.createQueryBuilder('campaign');
    
    if (filters.status) {
      query.andWhere('campaign.status = :status', { status: filters.status });
    }
    
    if (filters.createdById) {
      query.andWhere('campaign.created_by = :createdById', { 
        createdById: filters.createdById 
      });
    }
    
    if (filters.search) {
      query.andWhere('campaign.name ILIKE :search', { 
        search: `%${filters.search}%` 
      });
    }
    
    return query
      .orderBy('campaign.created_at', filters.orderBy || 'DESC')
      .skip(filters.skip || 0)
      .take(filters.take || 10)
      .getMany();
  }

  async findById(id: string): Promise<Campaign | null> {
    return this.campaignRepository.findOneBy({ id });
  }

  async create(data: CreateCampaignDto, createdById: string): Promise<Campaign> {
    const campaign = this.campaignRepository.create({
      ...data,
      createdById,
    });
    
    return this.campaignRepository.save(campaign);
  }

  async update(id: string, data: UpdateCampaignDto): Promise<Campaign> {
    const campaign = await this.findById(id);
    
    if (!campaign) {
      throw new NotFoundError('Campaign', id);
    }
    
    Object.assign(campaign, data);
    return this.campaignRepository.save(campaign);
  }

  async delete(id: string): Promise<void> {
    const result = await this.campaignRepository.delete(id);
    
    if (result.affected === 0) {
      throw new NotFoundError('Campaign', id);
    }
  }

  async findByStatus(status: CampaignStatus): Promise<Campaign[]> {
    return this.campaignRepository.findBy({ status });
  }
}
```

### Data Access Optimization

1. **Query Optimization**:
   - Use query builders for complex queries
   - Implement efficient filtering and pagination
   - Apply proper indexing strategy
   - Use query caching for frequent reads

2. **Transaction Management**:
   - Implement unit of work pattern
   - Use transactions for data consistency
   - Implement transaction isolation levels
   - Create atomic operations for critical actions

3. **Caching Strategy**:
   - Implement Redis caching for frequent queries
   - Use cache invalidation on data changes
   - Apply TTL for cache entries
   - Implement distributed caching

## Messaging and Event Processing

### Event-Driven Architecture

```typescript
// Event definition with TypeScript
export interface BaseEvent {
  id: string;
  type: string;
  timestamp: Date;
  payload: unknown;
}

export interface CampaignCreatedEvent extends BaseEvent {
  type: 'campaign.created';
  payload: {
    id: string;
    name: string;
    status: CampaignStatus;
    createdById: string;
    createdAt: Date;
  };
}

export interface CampaignUpdatedEvent extends BaseEvent {
  type: 'campaign.updated';
  payload: {
    id: string;
    changes: Partial<Campaign>;
    previousValues: Partial<Campaign>;
    updatedById: string;
    updatedAt: Date;
  };
}

// Event publisher
@Injectable()
export class EventPublisher {
  constructor(
    @InjectQueue('events') private eventsQueue: Queue,
    private readonly logger: LoggerService
  ) {}

  async publish<T extends BaseEvent>(event: T): Promise<void> {
    try {
      await this.eventsQueue.add(event.type, event, {
        attempts: 3,
        backoff: {
          type: 'exponential',
          delay: 1000,
        },
      });
      
      this.logger.log(
        `Event published: ${event.type}`,
        JSON.stringify(event),
        'EventPublisher'
      );
    } catch (error) {
      this.logger.error(
        `Failed to publish event: ${event.type}`,
        error.stack,
        'EventPublisher'
      );
      throw error;
    }
  }
}

// Event consumer
@Processor('events')
export class CampaignEventsConsumer {
  constructor(
    private readonly analyticsService: AnalyticsService,
    private readonly logger: LoggerService
  ) {}

  @Process('campaign.created')
  async handleCampaignCreated(job: Job<CampaignCreatedEvent>): Promise<void> {
    const event = job.data;
    this.logger.log(
      `Processing campaign.created event for campaign ${event.payload.id}`,
      'CampaignEventsConsumer'
    );
    
    try {
      await this.analyticsService.trackCampaignCreation(event.payload);
    } catch (error) {
      this.logger.error(
        `Error processing campaign.created event: ${error.message}`,
        error.stack,
        'CampaignEventsConsumer'
      );
      throw error;
    }
  }

  @Process('campaign.updated')
  async handleCampaignUpdated(job: Job<CampaignUpdatedEvent>): Promise<void> {
    const event = job.data;
    this.logger.log(
      `Processing campaign.updated event for campaign ${event.payload.id}`,
      'CampaignEventsConsumer'
    );
    
    try {
      await this.analyticsService.trackCampaignUpdate(event.payload);
    } catch (error) {
      this.logger.error(
        `Error processing campaign.updated event: ${error.message}`,
        error.stack,
        'CampaignEventsConsumer'
      );
      throw error;
    }
  }
}
```

### Background Job Processing

```typescript
// Job definition with TypeScript
export interface SyncCampaignDataJob {
  campaignId: string;
  platformType: PlatformType;
  fullSync: boolean;
}

export interface GenerateReportJob {
  reportId: string;
  parameters: Record<string, unknown>;
  userId: string;
}

// Job processor
@Processor('jobs')
export class BackgroundJobsProcessor {
  constructor(
    private readonly campaignService: CampaignService,
    private readonly reportService: ReportService,
    private readonly logger: LoggerService
  ) {}

  @Process('sync-campaign-data')
  async processSyncCampaignData(job: Job<SyncCampaignDataJob>): Promise<void> {
    const { campaignId, platformType, fullSync } = job.data;
    this.logger.log(
      `Starting campaign data sync for ${campaignId} on ${platformType}`,
      'BackgroundJobsProcessor'
    );
    
    try {
      await this.campaignService.syncCampaignData(campaignId, platformType, fullSync);
      this.logger.log(
        `Completed campaign data sync for ${campaignId}`,
        'BackgroundJobsProcessor'
      );
    } catch (error) {
      this.logger.error(
        `Failed to sync campaign data: ${error.message}`,
        error.stack,
        'BackgroundJobsProcessor'
      );
      throw error;
    }
  }

  @Process('generate-report')
  async processGenerateReport(job: Job<GenerateReportJob>): Promise<void> {
    const { reportId, parameters, userId } = job.data;
    this.logger.log(
      `Starting report generation for ${reportId}`,
      'BackgroundJobsProcessor'
    );
    
    try {
      await this.reportService.generateReport(reportId, parameters, userId);
      this.logger.log(
        `Completed report generation for ${reportId}`,
        'BackgroundJobsProcessor'
      );
    } catch (error) {
      this.logger.error(
        `Failed to generate report: ${error.message}`,
        error.stack,
        'BackgroundJobsProcessor'
      );
      throw error;
    }
  }
}

// Job scheduler
@Injectable()
export class JobScheduler {
  constructor(
    @InjectQueue('jobs') private jobsQueue: Queue,
    private readonly logger: LoggerService
  ) {}

  async scheduleSyncCampaignData(
    campaignId: string,
    platformType: PlatformType,
    fullSync: boolean = false,
    delay: number = 0
  ): Promise<void> {
    const job: SyncCampaignDataJob = {
      campaignId,
      platformType,
      fullSync
    };
    
    await this.jobsQueue.add('sync-campaign-data', job, {
      delay,
      attempts: 3,
      backoff: {
        type: 'exponential',
        delay: 5000
      },
      removeOnComplete: true,
      removeOnFail: false
    });
    
    this.logger.log(
      `Scheduled campaign data sync for ${campaignId} on ${platformType}`,
      'JobScheduler'
    );
  }

  async scheduleReportGeneration(
    reportId: string,
    parameters: Record<string, unknown>,
    userId: string
  ): Promise<void> {
    const job: GenerateReportJob = {
      reportId,
      parameters,
      userId
    };
    
    await this.jobsQueue.add('generate-report', job, {
      attempts: 2,
      backoff: {
        type: 'fixed',
        delay: 10000
      },
      removeOnComplete: true,
      removeOnFail: false
    });
    
    this.logger.log(
      `Scheduled report generation for ${reportId}`,
      'JobScheduler'
    );
  }
}
```

## Backend Testing Strategy

### Testing Levels

1. **Unit Testing**:
   - Service and helper function tests
   - Repository method tests with mock database
   - Validation and transformation tests
   - Error handling tests
   - Business logic tests

2. **Integration Testing**:
   - API endpoint tests with supertest
   - Database integration tests
   - Queue integration tests
   - Service integration tests
   - Authentication flow tests

3. **E2E Testing**:
   - Critical API flows
   - Background job processing
   - Event handling scenarios
   - Error scenarios and recovery
   - Authentication and authorization

### Testing Tools

- Jest for test framework
- Supertest for API testing
- Testcontainers for integration testing
- Mock Service Worker for API mocking
- TypeORM testing utilities
- Jest coverage for code coverage analysis

```typescript
// Unit test example
describe('CampaignService', () => {
  let campaignService: CampaignService;
  let campaignRepository: MockType<ICampaignRepository>;
  let eventPublisher: MockType<EventPublisher>;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        CampaignService,
        {
          provide: getRepositoryToken(CampaignRepository),
          useFactory: mockRepository,
        },
        {
          provide: EventPublisher,
          useFactory: mockEventPublisher,
        },
      ],
    }).compile();

    campaignService = module.get<CampaignService>(CampaignService);
    campaignRepository = module.get(getRepositoryToken(CampaignRepository));
    eventPublisher = module.get(EventPublisher);
  });

  describe('createCampaign', () => {
    it('should create a campaign and publish an event', async () => {
      // Arrange
      const createCampaignDto: CreateCampaignDto = {
        name: 'Test Campaign',
        status: CampaignStatus.DRAFT,
      };
      
      const userId = 'user-123';
      
      const createdCampaign = {
        id: 'campaign-123',
        ...createCampaignDto,
        createdById: userId,
        createdAt: new Date(),
        updatedAt: new Date(),
      };
      
      campaignRepository.create.mockReturnValue(createdCampaign);
      
      // Act
      const result = await campaignService.createCampaign(createCampaignDto, userId);
      
      // Assert
      expect(campaignRepository.create).toHaveBeenCalledWith(createCampaignDto, userId);
      expect(eventPublisher.publish).toHaveBeenCalledWith(
        expect.objectContaining({
          type: 'campaign.created',
          payload: expect.objectContaining({
            id: createdCampaign.id,
          }),
        })
      );
      expect(result).toEqual(createdCampaign);
    });
  });
});

// Integration test example
describe('CampaignController (Integration)', () => {
  let app: INestApplication;
  let prisma: PrismaService;

  beforeAll(async () => {
    const moduleFixture: TestingModule = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleFixture.createNestApplication();
    app.useGlobalPipes(new ValidationPipe());
    app.useGlobalFilters(new GlobalExceptionFilter(new LoggerService()));
    
    prisma = moduleFixture.get<PrismaService>(PrismaService);
    
    await app.init();
  });

  afterAll(async () => {
    await prisma.$disconnect();
    await app.close();
  });

  describe('POST /campaigns', () => {
    it('should create a new campaign', async () => {
      const createCampaignDto = {
        name: 'Test Campaign',
        status: CampaignStatus.DRAFT,
      };

      const response = await request(app.getHttpServer())
        .post('/campaigns')
        .set('Authorization', `Bearer ${authToken}`)
        .send(createCampaignDto)
        .expect(201);

      expect(response.body).toMatchObject({
        status: 201,
        message: 'Campaign created successfully',
        data: expect.objectContaining({
          id: expect.any(String),
          name: createCampaignDto.name,
          status: createCampaignDto.status,
        }),
      });

      // Verify database state
      const campaign = await prisma.campaign.findUnique({
        where: { id: response.body.data.id },
      });

      expect(campaign).not.toBeNull();
      expect(campaign).toMatchObject({
        name: createCampaignDto.name,
        status: createCampaignDto.status,
      });
    });
  });
});
```

## Monitoring and Observability

### Monitoring Strategy

1. **Application Metrics**:
   - Request count and latency
   - Error rates and types
   - Resource utilization
   - Concurrent users/requests
   - Database query performance

2. **System Metrics**:
   - CPU, memory, disk usage
   - Network throughput and latency
   - Container health
   - Database connection pool
   - Cache hit/miss rates

3. **Business Metrics**:
   - User activity
   - Feature usage
   - Conversion rates
   - API usage by client/endpoint
   - Error impact on business flows

### Observability Tools

- Prometheus for metrics collection
- Grafana for visualization
- Winston/Pino for structured logging
- OpenTelemetry for distributed tracing
- Sentry for error tracking
- Health check endpoints for availability monitoring

## Definition of Done

For the Backend Services epic to be considered complete, the following criteria must be met:

1. All user stories have met their acceptance criteria
2. API standards are documented and implemented
3. Error handling and logging system is operational
4. Data processing pipelines are functional and efficient
5. Testing coverage meets target (minimum 80%)
6. Performance benchmarks are met for all API endpoints
7. Documentation is complete for all backend services
8. Security requirements are implemented and verified
9. Monitoring is in place with appropriate alerting
10. Code quality standards are enforced through automation

## Risks and Mitigations

**Scalability Challenges**:
- **Risk**: Increased load could impact performance as user base grows
- **Mitigation**: Design for horizontal scaling, implement caching, optimize database queries

**Data Consistency**:
- **Risk**: Microservice architecture could lead to data consistency issues
- **Mitigation**: Implement transactional outbox pattern, event sourcing, and strong consistency where needed

**API Evolution**:
- **Risk**: API changes could break client integrations
- **Mitigation**: Implement proper API versioning, backward compatibility, and deprecation policies

**Technical Complexity**:
- **Risk**: Complex backend services could increase maintenance burden
- **Mitigation**: Implement proper documentation, modular design, and automated testing

**External Service Dependencies**:
- **Risk**: Reliance on external APIs (ad platforms) introduces potential points of failure
- **Mitigation**: Implement circuit breakers, fallbacks, and proper error handling for external services

## Related Resources

- [[API Standards Documentation](https://claude.ai/wiki/API-Standards)](/wiki/API-Standards)
- [[System Foundation Epic](https://claude.ai/wiki/System-Foundation)](/wiki/System-Foundation)
- [[Technical Architecture Document](https://claude.ai/wiki/Technical-Architecture)](/wiki/Technical-Architecture)
- [[Database Schema Documentation](https://claude.ai/wiki/Database-Schema)](/wiki/Database-Schema)
- [[Error Handling Guidelines](https://claude.ai/wiki/Error-Handling-Guidelines)](/wiki/Error-Handling-Guidelines)

## JIRA Query

To find all issues related to this epic, use the following JQL query:
```
project = "AdScale" AND "Epic Link" = EPIC-10 ORDER BY priority DESC, created ASC
```

## Contact Information

- **Backend Lead**: [Backend Lead Name]
- **API Standards Specialist**: [API Specialist Name]
- **DevOps Engineer**: [DevOps Engineer Name]

---

This Backend Services epic establishes the foundation for all server-side functionality in the AdScale platform, ensuring reliable, scalable, and maintainable services that power the entire application ecosystem while maintaining type safety and performance.