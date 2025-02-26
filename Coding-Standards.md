# Coding Standards

This document outlines the coding standards and best practices for the AdScale Portal project. These standards ensure code consistency, maintainability, and quality across the codebase.

## TypeScript Standards

### General TypeScript Guidelines

1. **Use Strict Mode**
   ```typescript
   // tsconfig.json
   {
     "compilerOptions": {
       "strict": true,
       "noImplicitAny": true,
       "strictNullChecks": true,
       // Additional strict flags
     }
   }
   ```

2. **Prefer Interfaces for Object Shapes**
   ```typescript
   // Good
   interface User {
     id: string;
     name: string;
     email: string;
     role: UserRole;
   }
   
   // Avoid using type for object shapes unless you need specific features
   type UserType = {
     id: string;
     name: string;
     email: string;
     role: UserRole;
   };
   ```

3. **Use Enums for Constants**
   ```typescript
   enum UserRole {
     Admin = 'ADMIN',
     Manager = 'MANAGER',
     User = 'USER',
   }
   ```

4. **Never Use Any**
   ```typescript
   // Bad
   function processData(data: any): any {
     return data.map((item: any) => item.value);
   }
   
   // Good
   interface DataItem {
     value: string;
     id: number;
   }
   
   function processData(data: DataItem[]): string[] {
     return data.map((item) => item.value);
   }
   ```

5. **Use Type Guards for Runtime Checks**
   ```typescript
   function isUser(obj: unknown): obj is User {
     return (
       typeof obj === 'object' && 
       obj !== null && 
       'id' in obj && 
       'name' in obj && 
       'email' in obj && 
       'role' in obj
     );
   }
   ```

6. **Use Generics for Reusable Components**
   ```typescript
   interface ApiResponse<T> {
     data: T;
     status: number;
     message: string;
   }
   
   async function fetchData<T>(url: string): Promise<ApiResponse<T>> {
     const response = await fetch(url);
     return await response.json();
   }
   
   // Usage
   const users = await fetchData<User[]>('/api/users');
   ```

### Naming Conventions

1. **Interface Names**
   - Use PascalCase
   - Do not prefix with "I" (e.g., use `User` not `IUser`)

2. **Type Names**
   - Use PascalCase
   - Use suffixes that describe the type purpose:
     - `UserProps` for React component props
     - `UserState` for state objects
     - `UserResponse` for API responses

3. **Enum Names**
   - Use PascalCase for enum name
   - Use PascalCase for enum values

4. **Function Names**
   - Use camelCase
   - Use verbs to describe actions (e.g., `getUserById`, `createCampaign`)

5. **Variable Names**
   - Use camelCase
   - Use meaningful and descriptive names
   - Boolean variables should start with "is", "has", or "should"

6. **Constant Names**
   - Use UPPER_SNAKE_CASE for true constants
   - Use camelCase for variables declared with `const` that may change references

### File Organization

1. **File Names**
   - Use kebab-case for file names (e.g., `user-service.ts`, `campaign-list.tsx`)
   - Use `.tsx` extension for files containing JSX
   - Use `.ts` extension for pure TypeScript files

2. **Exports**
   - Prefer named exports over default exports
   - When using default exports, the exported entity name should match the file name

3. **Import Order**
   - Group imports in the following order, separated by blank lines:
     1. External libraries
     2. Internal modules (absolute paths)
     3. Relative imports
     4. Type imports

   ```typescript
   // External libraries
   import React, { useState, useEffect } from 'react';
   import { useDispatch, useSelector } from 'react-redux';
   
   // Internal modules (absolute paths)
   import { ApiClient } from '@/services/api-client';
   import { Button } from '@/components/atoms/button';
   
   // Relative imports
   import { useCampaignData } from '../hooks/use-campaign-data';
   import { campaignActions } from '../store/campaign-slice';
   
   // Type imports
   import type { Campaign, CampaignStatus } from '../types/campaign';
   ```

## React & Next.js Standards

### Component Structure

1. **Function Components with TypeScript**
   ```typescript
   import React from 'react';
   
   interface UserProfileProps {
     userId: string;
     userName: string;
     onProfileUpdate: (userId: string, data: UserUpdateData) => void;
   }
   
   export const UserProfile: React.FC<UserProfileProps> = ({ 
     userId, 
     userName, 
     onProfileUpdate 
   }) => {
     return (
       <div>
         <h2>{userName}</h2>
         {/* Component content */}
       </div>
     );
   };
   ```

2. **Component File Structure**
   ```typescript
   // Import statements
   
   // Types and interfaces
   interface Props {}
   
   // Component
   export const ComponentName: React.FC<Props> = () => {
     // Hooks
     
     // Helper functions
     
     // Event handlers
     
     // Render
     return (
       // JSX
     );
   };
   ```

3. **Custom Hooks**
   ```typescript
   import { useState, useEffect } from 'react';
   
   interface UseCampaignResult {
     campaign: Campaign | null;
     loading: boolean;
     error: Error | null;
     refetch: () => void;
   }
   
   export function useCampaign(campaignId: string): UseCampaignResult {
     // Implementation
   }
   ```

### State Management

1. **Redux Toolkit Slices**
   ```typescript
   import { createSlice, PayloadAction } from '@reduxjs/toolkit';
   
   interface CampaignState {
     campaigns: Campaign[];
     loading: boolean;
     error: string | null;
   }
   
   const initialState: CampaignState = {
     campaigns: [],
     loading: false,
     error: null,
   };
   
   const campaignSlice = createSlice({
     name: 'campaign',
     initialState,
     reducers: {
       // Reducers
     },
     extraReducers: (builder) => {
       // Async actions
     },
   });
   ```

2. **React Query**
   ```typescript
   import { useQuery, useMutation, QueryClient } from 'react-query';
   
   function useFetchCampaigns(filters?: CampaignFilters) {
     return useQuery<Campaign[], Error>(
       ['campaigns', filters],
       () => fetchCampaigns(filters),
       {
         staleTime: 5 * 60 * 1000, // 5 minutes
         cacheTime: 30 * 60 * 1000, // 30 minutes
       }
     );
   }
   ```

### Component Props

1. **Props Destructuring**
   ```typescript
   // Good
   function CampaignHeader({ title, status, date }: CampaignHeaderProps) {
     // Implementation
   }
   
   // Avoid
   function CampaignHeader(props: CampaignHeaderProps) {
     const { title, status, date } = props;
     // Implementation
   }
   ```

2. **Default Props**
   ```typescript
   interface ButtonProps {
     label: string;
     variant?: 'primary' | 'secondary' | 'tertiary';
     disabled?: boolean;
   }
   
   function Button({ 
     label, 
     variant = 'primary', 
     disabled = false 
   }: ButtonProps) {
     // Implementation
   }
   ```

3. **Required vs Optional Props**
   - Mark props as optional with `?` only if they are truly optional
   - Required props should not have default values

## NestJS Backend Standards

### Module Organization

1. **Module Structure**
   ```typescript
   @Module({
     imports: [TypeOrmModule.forFeature([Campaign])],
     controllers: [CampaignController],
     providers: [CampaignService, CampaignRepository],
     exports: [CampaignService],
   })
   export class CampaignModule {}
   ```

2. **Service Layer**
   ```typescript
   @Injectable()
   export class CampaignService {
     constructor(
       @InjectRepository(Campaign)
       private campaignRepository: Repository<Campaign>,
       private readonly userService: UserService,
     ) {}
     
     async findAll(userId: string): Promise<Campaign[]> {
       // Implementation
     }
   }
   ```

3. **Controller Layer**
   ```typescript
   @Controller('campaigns')
   export class CampaignController {
     constructor(private readonly campaignService: CampaignService) {}
     
     @Get()
     @UseGuards(JwtAuthGuard)
     async findAll(@User() user: UserEntity): Promise<Campaign[]> {
       return this.campaignService.findAll(user.id);
     }
   }
   ```

### API Endpoint Standards

1. **Use DTOs for Request/Response**
   ```typescript
   export class CreateCampaignDto {
     @IsString()
     @IsNotEmpty()
     @MaxLength(100)
     name: string;
     
     @IsEnum(CampaignType)
     type: CampaignType;
     
     @IsOptional()
     @IsNumber()
     @Min(0)
     budget?: number;
   }
   ```

2. **API Versioning**
   ```typescript
   @Controller('v1/campaigns')
   export class CampaignControllerV1 {
     // Implementation
   }
   ```

3. **Consistent Response Format**
   ```typescript
   interface ApiResponse<T> {
     data: T;
     meta?: {
       page: number;
       limit: number;
       total: number;
     };
     error?: {
       code: string;
       message: string;
     };
   }
   ```

## Testing Standards

### Frontend Testing

1. **Component Tests**
   ```typescript
   import { render, screen, fireEvent } from '@testing-library/react';
   import { Button } from './Button';
   
   describe('Button', () => {
     it('renders with the correct label', () => {
       render(<Button label="Click me" />);
       expect(screen.getByText('Click me')).toBeInTheDocument();
     });
     
     it('calls onClick when clicked', () => {
       const handleClick = jest.fn();
       render(<Button label="Click me" onClick={handleClick} />);
       fireEvent.click(screen.getByText('Click me'));
       expect(handleClick).toHaveBeenCalledTimes(1);
     });
   });
   ```

2. **Hook Tests**
   ```typescript
   import { renderHook, act } from '@testing-library/react-hooks';
   import { useCounter } from './useCounter';
   
   describe('useCounter', () => {
     it('increments counter', () => {
       const { result } = renderHook(() => useCounter());
       act(() => {
         result.current.increment();
       });
       expect(result.current.count).toBe(1);
     });
   });
   ```

### Backend Testing

1. **Unit Tests**
   ```typescript
   describe('CampaignService', () => {
     let service: CampaignService;
     let repository: MockType<Repository<Campaign>>;
     
     beforeEach(async () => {
       const module = await Test.createTestingModule({
         providers: [
           CampaignService,
           {
             provide: getRepositoryToken(Campaign),
             useFactory: repositoryMockFactory,
           },
         ],
       }).compile();
       
       service = module.get<CampaignService>(CampaignService);
       repository = module.get(getRepositoryToken(Campaign));
     });
     
     it('should find all campaigns', async () => {
       const campaigns = [new Campaign()];
       repository.find.mockReturnValue(campaigns);
       
       expect(await service.findAll()).toBe(campaigns);
       expect(repository.find).toHaveBeenCalledTimes(1);
     });
   });
   ```

2. **E2E Tests**
   ```typescript
   describe('Campaigns', () => {
     let app: INestApplication;
     
     beforeAll(async () => {
       const moduleFixture = await Test.createTestingModule({
         imports: [AppModule],
       }).compile();
       
       app = moduleFixture.createNestApplication();
       await app.init();
     });
     
     it('/GET campaigns', () => {
       return request(app.getHttpServer())
         .get('/campaigns')
         .set('Authorization', `Bearer ${authToken}`)
         .expect(200)
         .expect((res) => {
           expect(Array.isArray(res.body.data)).toBe(true);
         });
     });
     
     afterAll(async () => {
       await app.close();
     });
   });
   ```

## Documentation Standards

### Code Comments

1. **Use JSDoc for Public APIs**
   ```typescript
   /**
    * Fetches campaign data for a specific user
    * 
    * @param userId - The ID of the user
    * @param options - Optional filtering and pagination options
    * @returns A promise that resolves to an array of campaigns
    * @throws {ApiError} If the user is not found or not authorized
    */
   async function fetchUserCampaigns(
     userId: string, 
     options?: CampaignOptions
   ): Promise<Campaign[]> {
     // Implementation
   }
   ```

2. **Comment Complex Logic**
   ```typescript
   // Calculate the weighted average of performance metrics
   // using the following formula: (metric1 * weight1 + metric2 * weight2) / sum(weights)
   const weightedScore = metrics.reduce(
     (score, metric, index) => score + metric.value * weights[index],
     0
   ) / weights.reduce((sum, weight) => sum + weight, 0);
   ```

3. **TODO Comments**
   ```typescript
   // TODO: Implement caching for this API call
   // Issue #123: https://github.com/organization/repo/issues/123
   ```

### README Files

1. **Component READMEs**
   - Include a brief description of the component's purpose
   - Document props, including types and descriptions
   - Provide usage examples
   - Include any important notes or caveats

2. **Module READMEs**
   - Explain the module's responsibility
   - List key classes and functions
   - Provide integration examples
   - Document configuration options

## Performance Standards

### Frontend Performance

1. **Component Memoization**
   ```typescript
   // Memoize components that re-render frequently with expensive calculations
   const MemoizedComponent = React.memo(({ data }: Props) => {
     // Component implementation
   });
   
   // Use useCallback for event handlers
   const handleClick = useCallback(() => {
     // Handler implementation
   }, [dependency1, dependency2]);
   
   // Use useMemo for expensive computations
   const processedData = useMemo(() => {
     return expensiveComputation(data);
   }, [data]);
   ```

2. **Virtualization for Long Lists**
   ```typescript
   import { FixedSizeList } from 'react-window';
   
   const CampaignList = ({ campaigns }: CampaignListProps) => {
     const Row = ({ index, style }: { index: number; style: React.CSSProperties }) => (
       <div style={style}>
         <CampaignItem campaign={campaigns[index]} />
       </div>
     );
     
     return (
       <FixedSizeList
         height={500}
         width="100%"
         itemCount={campaigns.length}
         itemSize={80}
       >
         {Row}
       </FixedSizeList>
     );
   };
   ```

### Backend Performance

1. **Database Query Optimization**
   ```typescript
   // Use specific columns selection
   const users = await this.userRepository
     .createQueryBuilder('user')
     .select(['user.id', 'user.name', 'user.email'])
     .where('user.isActive = :isActive', { isActive: true })
     .getMany();
   
   // Use pagination
   const campaigns = await this.campaignRepository.find({
     skip: (page - 1) * limit,
     take: limit,
     order: { createdAt: 'DESC' },
   });
   ```

2. **Caching Strategy**
   ```typescript
   // Use caching for expensive operations
   @Injectable()
   export class CampaignService {
     constructor(
       private readonly cacheManager: Cache,
       private readonly campaignRepository: CampaignRepository,
     ) {}
     
     async findAll(userId: string): Promise<Campaign[]> {
       const cacheKey = `campaigns_${userId}`;
       const cachedCampaigns = await this.cacheManager.get<Campaign[]>(cacheKey);
       
       if (cachedCampaigns) {
         return cachedCampaigns;
       }
       
       const campaigns = await this.campaignRepository.findByUserId(userId);
       await this.cacheManager.set(cacheKey, campaigns, { ttl: 300 }); // 5 minutes
       
       return campaigns;
     }
   }
   ```

## Accessibility Standards

1. **Semantic HTML**
   ```tsx
   // Good
   <article>
     <h2>Campaign Title</h2>
     <p>Campaign description...</p>
     <button onClick={handleAction}>Edit Campaign</button>
   </article>
   
   // Avoid
   <div className="campaign">
     <div className="campaign-title">Campaign Title</div>
     <div className="campaign-description">Campaign description...</div>
     <div className="campaign-button" onClick={handleAction}>Edit Campaign</div>
   </div>
   ```

2. **ARIA Attributes**
   ```tsx
   <button
     aria-label="Close dialog"
     aria-pressed={isPressed}
     onClick={closeDialog}
   >
     <CloseIcon />
   </button>
   
   <div
     role="tabpanel"
     aria-labelledby="campaign-tab"
     id="campaign-panel"
   >
     {/* Tab content */}
   </div>
   ```

3. **Keyboard Navigation**
   ```tsx
   const handleKeyDown = (event: React.KeyboardEvent) => {
     if (event.key === 'Enter' || event.key === ' ') {
       handleAction();
     }
   };
   
   <div
     role="button"
     tabIndex={0}
     onClick={handleAction}
     onKeyDown={handleKeyDown}
   >
     Click or press Enter
   </div>
   ```

## Related Documentation
- [Development Guidelines](Development-Guidelines)
- [Git Workflow](Git-Workflow)
- [Environment Setup](Environment-Setup)