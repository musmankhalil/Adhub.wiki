# Frontend Architecture

This document outlines the frontend architecture for the AdScale Portal, including component organization, state management, data fetching strategies, and performance optimizations.

## Architecture Overview

The AdScale Portal frontend is built with React and Next.js using TypeScript, following a component-based architecture with strong typing throughout the application.

```
┌────────────────────────────────────────────────────────────────┐
│                         UI Layer                               │
│                                                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │              │  │              │  │                      │  │
│  │    Pages     │  │  Components  │  │    Layout            │  │
│  │              │  │              │  │                      │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
└────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────┐
│                       State Management                         │
│                                                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │ Redux Toolkit │  │ React Query  │  │ Context API          │  │
│  │ (Global)     │  │ (Server)     │  │ (Component)          │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
└────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────┐
│                        Data Services                           │
│                                                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │              │  │              │  │                      │  │
│  │  API Client  │  │  Data Hooks  │  │     Validation       │  │
│  │              │  │              │  │                      │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
└────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────┐
│                    Infrastructure Layer                        │
│                                                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │              │  │              │  │                      │  │
│  │   Routing    │  │   Auth       │  │ Internationaliza-    │  │
│  │              │  │              │  │ tion                 │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
```

## Project Structure

The frontend project follows a feature-based organization with shared components and utilities:

```
src/
├── components/        # Shared UI components
│   ├── atoms/        # Basic UI elements
│   ├── molecules/    # Composite components
│   ├── organisms/    # Complex components
│   └── templates/    # Page layouts
├── pages/            # Next.js pages
│   ├── api/          # API routes (if needed)
│   ├── auth/         # Authentication pages
│   ├── campaigns/    # Campaign management pages
│   ├── analytics/    # Analytics and reporting pages
│   ├── creatives/    # Creative management pages
│   └── settings/     # User and organization settings pages
├── features/         # Feature-specific components and logic
│   ├── campaigns/    # Campaign management feature
│   ├── analytics/    # Analytics feature
│   ├── creatives/    # Creative management feature
│   └── settings/     # Settings feature
├── hooks/            # Custom React hooks
├── services/         # API and external services
│   ├── api/          # API client and endpoints
│   ├── auth/         # Authentication service
│   └── analytics/    # Analytics service
├── store/            # Redux state management
│   ├── slices/       # Redux slices
│   └── selectors/    # State selectors
├── styles/           # Global styles and theming
├── types/            # TypeScript type definitions
├── utils/            # Utility functions
└── context/          # React context providers
```

## Component Architecture

The AdScale Portal implements the Atomic Design methodology to organize UI components:

### Atoms
Atoms are the smallest building blocks of the interface, such as buttons, inputs, and typography:

```tsx
// components/atoms/Button/Button.tsx
import React from 'react';
import clsx from 'clsx';

export type ButtonVariant = 'primary' | 'secondary' | 'tertiary' | 'danger';
export type ButtonSize = 'small' | 'medium' | 'large';

export interface ButtonProps {
  variant?: ButtonVariant;
  size?: ButtonSize;
  label: string;
  disabled?: boolean;
  fullWidth?: boolean;
  onClick?: () => void;
  type?: 'button' | 'submit' | 'reset';
  className?: string;
}

export const Button: React.FC<ButtonProps> = ({
  variant = 'primary',
  size = 'medium',
  label,
  disabled = false,
  fullWidth = false,
  onClick,
  type = 'button',
  className,
}) => {
  return (
    <button
      type={type}
      className={clsx(
        'button',
        `button--${variant}`,
        `button--${size}`,
        fullWidth && 'button--full-width',
        className
      )}
      disabled={disabled}
      onClick={onClick}
    >
      {label}
    </button>
  );
};
```

### Molecules
Molecules combine atoms to form more complex components, like form fields or search bars:

```tsx
// components/molecules/FormField/FormField.tsx
import React from 'react';
import { Input, InputProps } from '../../atoms/Input/Input';
import { Label } from '../../atoms/Label/Label';
import { HelperText } from '../../atoms/HelperText/HelperText';

export interface FormFieldProps extends Omit<InputProps, 'id'> {
  id: string;
  label: string;
  helperText?: string;
  error?: string;
}

export const FormField: React.FC<FormFieldProps> = ({
  id,
  label,
  helperText,
  error,
  ...inputProps
}) => {
  return (
    <div className="form-field">
      <Label htmlFor={id}>{label}</Label>
      <Input 
        id={id} 
        {...inputProps} 
        error={!!error}
      />
      {error ? (
        <HelperText variant="error">{error}</HelperText>
      ) : helperText ? (
        <HelperText variant="info">{helperText}</HelperText>
      ) : null}
    </div>
  );
};
```

### Organisms
Organisms are complex components that combine molecules and atoms, like navigation bars or forms:

```tsx
// components/organisms/CampaignForm/CampaignForm.tsx
import React from 'react';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { FormField } from '../../molecules/FormField/FormField';
import { Button } from '../../atoms/Button/Button';
import { Card } from '../../atoms/Card/Card';

const campaignSchema = z.object({
  name: z.string().min(1, 'Name is required'),
  budget: z.number().min(1, 'Budget must be at least 1'),
  startDate: z.string(),
  endDate: z.string(),
  objective: z.string(),
});

type CampaignFormData = z.infer<typeof campaignSchema>;

interface CampaignFormProps {
  initialData?: Partial<CampaignFormData>;
  onSubmit: (data: CampaignFormData) => void;
  isLoading?: boolean;
}

export const CampaignForm: React.FC<CampaignFormProps> = ({
  initialData,
  onSubmit,
  isLoading = false,
}) => {
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm<CampaignFormData>({
    resolver: zodResolver(campaignSchema),
    defaultValues: initialData,
  });

  return (
    <Card className="campaign-form">
      <form onSubmit={handleSubmit(onSubmit)}>
        <FormField
          id="name"
          label="Campaign Name"
          error={errors.name?.message}
          {...register('name')}
        />
        <FormField
          id="budget"
          label="Budget"
          type="number"
          error={errors.budget?.message}
          {...register('budget', { valueAsNumber: true })}
        />
        <FormField
          id="startDate"
          label="Start Date"
          type="date"
          error={errors.startDate?.message}
          {...register('startDate')}
        />
        <FormField
          id="endDate"
          label="End Date"
          type="date"
          error={errors.endDate?.message}
          {...register('endDate')}
        />
        <FormField
          id="objective"
          label="Campaign Objective"
          error={errors.objective?.message}
          {...register('objective')}
        />
        <Button 
          type="submit" 
          label={isLoading ? "Saving..." : "Save Campaign"} 
          disabled={isLoading}
        />
      </form>
    </Card>
  );
};
```

### Templates
Templates define the overall layout structure of a page:

```tsx
// components/templates/DashboardTemplate/DashboardTemplate.tsx
import React from 'react';
import { Header } from '../../organisms/Header/Header';
import { Sidebar } from '../../organisms/Sidebar/Sidebar';
import { Footer } from '../../organisms/Footer/Footer';

interface DashboardTemplateProps {
  title: string;
  children: React.ReactNode;
}

export const DashboardTemplate: React.FC<DashboardTemplateProps> = ({
  title,
  children,
}) => {
  return (
    <div className="dashboard-layout">
      <Header title={title} />
      <div className="dashboard-content">
        <Sidebar />
        <main className="dashboard-main">
          {children}
        </main>
      </div>
      <Footer />
    </div>
  );
};
```

### Pages
Pages use templates and organisms to create complete views:

```tsx
// pages/campaigns/index.tsx
import React from 'react';
import { NextPage } from 'next';
import { DashboardTemplate } from '../../components/templates/DashboardTemplate/DashboardTemplate';
import { CampaignList } from '../../features/campaigns/components/CampaignList/CampaignList';
import { useCampaigns } from '../../features/campaigns/hooks/useCampaigns';
import { withAuth } from '../../hocs/withAuth';

const CampaignsPage: NextPage = () => {
  const { campaigns, isLoading, error } = useCampaigns();

  return (
    <DashboardTemplate title="Campaigns">
      <h1>Campaigns</h1>
      {isLoading ? (
        <p>Loading campaigns...</p>
      ) : error ? (
        <p>Error loading campaigns: {error.message}</p>
      ) : (
        <CampaignList campaigns={campaigns} />
      )}
    </DashboardTemplate>
  );
};

export default withAuth(CampaignsPage);
```

## State Management

The AdScale Portal uses a combination of state management approaches:

### Redux Toolkit for Global State

Redux Toolkit is used for global application state, with a focus on type safety:

```tsx
// store/slices/campaignSlice.ts
import { createSlice, createAsyncThunk, PayloadAction } from '@reduxjs/toolkit';
import { Campaign } from '../../types/campaign';
import { campaignApi } from '../../services/api/campaignApi';

interface CampaignState {
  campaigns: Campaign[];
  selectedCampaignId: string | null;
  loading: boolean;
  error: string | null;
}

const initialState: CampaignState = {
  campaigns: [],
  selectedCampaignId: null,
  loading: false,
  error: null,
};

export const fetchCampaigns = createAsyncThunk(
  'campaigns/fetchCampaigns',
  async (_, { rejectWithValue }) => {
    try {
      const response = await campaignApi.getCampaigns();
      return response.data;
    } catch (error) {
      return rejectWithValue('Failed to fetch campaigns');
    }
  }
);

const campaignSlice = createSlice({
  name: 'campaigns',
  initialState,
  reducers: {
    selectCampaign: (state, action: PayloadAction<string>) => {
      state.selectedCampaignId = action.payload;
    },
    clearSelectedCampaign: (state) => {
      state.selectedCampaignId = null;
    },
  },
  extraReducers: (builder) => {
    builder
      .addCase(fetchCampaigns.pending, (state) => {
        state.loading = true;
        state.error = null;
      })
      .addCase(fetchCampaigns.fulfilled, (state, action) => {
        state.loading = false;
        state.campaigns = action.payload;
      })
      .addCase(fetchCampaigns.rejected, (state, action) => {
        state.loading = false;
        state.error = action.payload as string;
      });
  },
});

export const { selectCampaign, clearSelectedCampaign } = campaignSlice.actions;
export default campaignSlice.reducer;
```

### React Query for Server State

React Query is used for handling server state with built-in caching, refetching, and error handling:

```tsx
// features/campaigns/hooks/useCampaigns.ts
import { useQuery, useMutation, useQueryClient } from 'react-query';
import { campaignApi } from '../../../services/api/campaignApi';
import { Campaign, CreateCampaignDto } from '../../../types/campaign';

export function useCampaigns() {
  return useQuery<Campaign[], Error>(
    'campaigns',
    async () => {
      const response = await campaignApi.getCampaigns();
      return response.data;
    },
    {
      staleTime: 5 * 60 * 1000, // 5 minutes
      cacheTime: 30 * 60 * 1000, // 30 minutes
    }
  );
}

export function useCampaign(id: string) {
  return useQuery<Campaign, Error>(
    ['campaign', id],
    async () => {
      const response = await campaignApi.getCampaign(id);
      return response.data;
    },
    {
      enabled: !!id,
    }
  );
}

export function useCreateCampaign() {
  const queryClient = useQueryClient();
  
  return useMutation<Campaign, Error, CreateCampaignDto>(
    async (newCampaign) => {
      const response = await campaignApi.createCampaign(newCampaign);
      return response.data;
    },
    {
      onSuccess: () => {
        queryClient.invalidateQueries('campaigns');
      },
    }
  );
}
```

### Context API for Feature-Specific State

React Context is used for component-specific state that doesn't need to be global:

```tsx
// context/ThemeContext.tsx
import React, { createContext, useContext, useState } from 'react';

type Theme = 'light' | 'dark';

interface ThemeContextType {
  theme: Theme;
  toggleTheme: () => void;
}

const ThemeContext = createContext<ThemeContextType | undefined>(undefined);

export const ThemeProvider: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const [theme, setTheme] = useState<Theme>('light');

  const toggleTheme = () => {
    setTheme((prevTheme) => (prevTheme === 'light' ? 'dark' : 'light'));
  };

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
};

export const useTheme = (): ThemeContextType => {
  const context = useContext(ThemeContext);
  if (context === undefined) {
    throw new Error('useTheme must be used within a ThemeProvider');
  }
  return context;
};
```

## Data Fetching

### API Client

A type-safe API client is implemented using Axios:

```tsx
// services/api/apiClient.ts
import axios, { AxiosInstance, AxiosRequestConfig, AxiosResponse } from 'axios';
import { getAuthToken, refreshToken } from '../auth/authService';

class ApiClient {
  private client: AxiosInstance;
  private baseURL: string;

  constructor(baseURL: string) {
    this.baseURL = baseURL;
    this.client = axios.create({
      baseURL,
      headers: {
        'Content-Type': 'application/json',
      },
    });

    this.setupInterceptors();
  }

  private setupInterceptors(): void {
    this.client.interceptors.request.use(
      async (config) => {
        const token = getAuthToken();
        if (token) {
          config.headers.Authorization = `Bearer ${token}`;
        }
        return config;
      },
      (error) => Promise.reject(error)
    );

    this.client.interceptors.response.use(
      (response) => response,
      async (error) => {
        const originalRequest = error.config;
        if (error.response?.status === 401 && !originalRequest._retry) {
          originalRequest._retry = true;
          try {
            await refreshToken();
            const token = getAuthToken();
            this.client.defaults.headers.common.Authorization = `Bearer ${token}`;
            return this.client(originalRequest);
          } catch (refreshError) {
            return Promise.reject(refreshError);
          }
        }
        return Promise.reject(error);
      }
    );
  }

  public async get<T>(url: string, config?: AxiosRequestConfig): Promise<AxiosResponse<T>> {
    return this.client.get<T>(url, config);
  }

  public async post<T>(url: string, data?: any, config?: AxiosRequestConfig): Promise<AxiosResponse<T>> {
    return this.client.post<T>(url, data, config);
  }

  public async put<T>(url: string, data?: any, config?: AxiosRequestConfig): Promise<AxiosResponse<T>> {
    return this.client.put<T>(url, data, config);
  }

  public async patch<T>(url: string, data?: any, config?: AxiosRequestConfig): Promise<AxiosResponse<T>> {
    return this.client.patch<T>(url, data, config);
  }

  public async delete<T>(url: string, config?: AxiosRequestConfig): Promise<AxiosResponse<T>> {
    return this.client.delete<T>(url, config);
  }
}

export const apiClient = new ApiClient(process.env.NEXT_PUBLIC_API_URL || 'http://localhost:3001/api');
```

### API Service

API services for each domain area provide type-safe methods for data fetching:

```tsx
// services/api/campaignApi.ts
import { apiClient } from './apiClient';
import { Campaign, CreateCampaignDto, UpdateCampaignDto } from '../../types/campaign';
import { PaginatedResponse } from '../../types/api';

export const campaignApi = {
  getCampaigns: () => {
    return apiClient.get<Campaign[]>('/campaigns');
  },

  getCampaignsPaginated: (page: number, limit: number) => {
    return apiClient.get<PaginatedResponse<Campaign>>(`/campaigns?page=${page}&limit=${limit}`);
  },

  getCampaign: (id: string) => {
    return apiClient.get<Campaign>(`/campaigns/${id}`);
  },

  createCampaign: (campaign: CreateCampaignDto) => {
    return apiClient.post<Campaign>('/campaigns', campaign);
  },

  updateCampaign: (id: string, campaign: UpdateCampaignDto) => {
    return apiClient.patch<Campaign>(`/campaigns/${id}`, campaign);
  },

  deleteCampaign: (id: string) => {
    return apiClient.delete<void>(`/campaigns/${id}`);
  },
};
```

## Routing and Navigation

Next.js's built-in routing system is used for page navigation:

```tsx
// components/molecules/NavLink/NavLink.tsx
import React from 'react';
import Link from 'next/link';
import { useRouter } from 'next/router';
import clsx from 'clsx';

interface NavLinkProps {
  href: string;
  label: string;
  icon?: React.ReactNode;
  exact?: boolean;
}

export const NavLink: React.FC<NavLinkProps> = ({
  href,
  label,
  icon,
  exact = false,
}) => {
  const router = useRouter();
  const isActive = exact 
    ? router.pathname === href
    : router.pathname.startsWith(href);

  return (
    <Link href={href}>
      <a
        className={clsx(
          'nav-link',
          isActive && 'nav-link--active'
        )}
      >
        {icon && <span className="nav-link__icon">{icon}</span>}
        <span className="nav-link__label">{label}</span>
      </a>
    </Link>
  );
};
```

## Authentication and Authorization

A custom authentication system is implemented with JWT:

```tsx
// services/auth/authService.ts
import { apiClient } from '../api/apiClient';
import { User } from '../../types/user';

interface LoginCredentials {
  email: string;
  password: string;
}

interface AuthResponse {
  accessToken: string;
  refreshToken: string;
  user: User;
}

let authToken: string | null = null;
let refreshTokenValue: string | null = null;
let currentUser: User | null = null;

export const login = async (credentials: LoginCredentials): Promise<User> => {
  const response = await apiClient.post<AuthResponse>('/auth/login', credentials);
  authToken = response.data.accessToken;
  refreshTokenValue = response.data.refreshToken;
  currentUser = response.data.user;
  
  localStorage.setItem('refreshToken', refreshTokenValue);
  
  return currentUser;
};

export const logout = async (): Promise<void> => {
  if (refreshTokenValue) {
    try {
      await apiClient.post('/auth/logout', { refreshToken: refreshTokenValue });
    } catch (error) {
      console.error('Error during logout', error);
    }
  }
  
  authToken = null;
  refreshTokenValue = null;
  currentUser = null;
  
  localStorage.removeItem('refreshToken');
};

export const refreshToken = async (): Promise<string> => {
  const storedRefreshToken = localStorage.getItem('refreshToken') || refreshTokenValue;
  
  if (!storedRefreshToken) {
    throw new Error('No refresh token available');
  }
  
  const response = await apiClient.post<{ accessToken: string }>('/auth/refresh', {
    refreshToken: storedRefreshToken,
  });
  
  authToken = response.data.accessToken;
  return authToken;
};

export const getAuthToken = (): string | null => {
  return authToken;
};

export const getCurrentUser = (): User | null => {
  return currentUser;
};

export const isAuthenticated = (): boolean => {
  return !!authToken;
};
```

### Authentication HOC

A Higher-Order Component (HOC) is used to protect routes that require authentication:

```tsx
// hocs/withAuth.tsx
import React, { useEffect } from 'react';
import { useRouter } from 'next/router';
import { isAuthenticated } from '../services/auth/authService';

export function withAuth<P>(Component: React.ComponentType<P>): React.FC<P> {
  const WithAuthComponent: React.FC<P> = (props) => {
    const router = useRouter();
    
    useEffect(() => {
      if (!isAuthenticated()) {
        router.replace({
          pathname: '/auth/login',
          query: { returnUrl: router.asPath },
        });
      }
    }, [router]);
    
    if (!isAuthenticated()) {
      return <div>Loading...</div>;
    }
    
    return <Component {...props} />;
  };
  
  WithAuthComponent.displayName = `withAuth(${Component.displayName || Component.name || 'Component'})`;
  
  return WithAuthComponent;
}
```

## Form Handling

React Hook Form with Zod validation provides type-safe form handling:

```tsx
// features/auth/components/LoginForm/LoginForm.tsx
import React from 'react';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { FormField } from '../../../../components/molecules/FormField/FormField';
import { Button } from '../../../../components/atoms/Button/Button';
import { useAuth } from '../../hooks/useAuth';

const loginSchema = z.object({
  email: z.string().email('Please enter a valid email address'),
  password: z.string().min(8, 'Password must be at least 8 characters'),
  rememberMe: z.boolean().optional(),
});

type LoginFormData = z.infer<typeof loginSchema>;

export const LoginForm: React.FC = () => {
  const { login, isLoading, error } = useAuth();
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm<LoginFormData>({
    resolver: zodResolver(loginSchema),
    defaultValues: {
      email: '',
      password: '',
      rememberMe: false,
    },
  });

  const onSubmit = (data: LoginFormData) => {
    login(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="login-form">
      {error && (
        <div className="login-form__error">{error}</div>
      )}
      
      <FormField
        id="email"
        label="Email"
        type="email"
        error={errors.email?.message}
        {...register('email')}
      />
      
      <FormField
        id="password"
        label="Password"
        type="password"
        error={errors.password?.message}
        {...register('password')}
      />
      
      <div className="login-form__options">
        <label className="checkbox-label">
          <input type="checkbox" {...register('rememberMe')} />
          <span>Remember me</span>
        </label>
        
        <a href="/auth/forgot-password" className="login-form__forgot-link">
          Forgot password?
        </a>
      </div>
      
      <Button
        type="submit"
        label={isLoading ? "Signing in..." : "Sign In"}
        variant="primary"
        fullWidth
        disabled={isLoading}
      />
    </form>
  );
};
```

## Error Handling

A centralized error handling system is implemented:

```tsx
// utils/errorHandler.ts
import { AxiosError } from 'axios';

export interface ApiError {
  code: string;
  message: string;
  details?: Record<string, string[]>;
}

export function handleApiError(error: unknown): ApiError {
  if (isAxiosError(error)) {
    const axiosError = error as AxiosError<ApiError>;
    
    if (axiosError.response?.data) {
      return axiosError.response.data;
    }
    
    if (axiosError.response) {
      return {
        code: `HTTP_${axiosError.response.status}`,
        message: axiosError.response.statusText || 'An error occurred',
      };
    }
    
    if (axiosError.request) {
      return {
        code: 'NETWORK_ERROR',
        message: 'Unable to connect to the server. Please check your internet connection.',
      };
    }
  }
  
  return {
    code: 'UNKNOWN_ERROR',
    message: error instanceof Error ? error.message : 'An unknown error occurred',
  };
}

function isAxiosError(error: unknown): boolean {
  return (error as AxiosError).isAxiosError === true;
}

export function getFormErrors(apiError: ApiError): Record<string, string> {
  if (!apiError.details) {
    return {};
  }
  
  const formErrors: Record<string, string> = {};
  
  Object.entries(apiError.details).forEach(([field, errors]) => {
    if (errors.length > 0) {
      formErrors[field] = errors[0];
    }
  });
  
  return formErrors;
}
```

## Performance Optimization

### Code Splitting

Next.js's automatic code splitting is enhanced with dynamic imports:

```tsx
// pages/campaigns/[id].tsx
import React from 'react';
import { NextPage } from 'next';
import dynamic from 'next/dynamic';
import { useRouter } from 'next/router';
import { DashboardTemplate } from '../../components/templates/DashboardTemplate/DashboardTemplate';
import { useCampaign } from '../../features/campaigns/hooks/useCampaigns';
import { withAuth } from '../../hocs/withAuth';
import { LoadingSpinner } from '../../components/atoms/LoadingSpinner/LoadingSpinner';

// Dynamically import the campaign detail components
const CampaignDetail = dynamic(
  () => import('../../features/campaigns/components/CampaignDetail/CampaignDetail'),
  {
    loading: () => <LoadingSpinner />,
  }
);

const CampaignPerformance = dynamic(
  () => import('../../features/campaigns/components/CampaignPerformance/CampaignPerformance'),
  {
    loading: () => <LoadingSpinner />,
  }
);

const CampaignDetailPage: NextPage = () => {
  const router = useRouter();
  const { id } = router.query;
  const campaignId = id as string;
  const { campaign, isLoading, error } = useCampaign(campaignId);

  return (
    <DashboardTemplate title={campaign?.name || 'Campaign Details'}>
      {isLoading ? (
        <LoadingSpinner />
      ) : error ? (
        <p>Error loading campaign: {error.message}</p>
      ) : campaign ? (
        <div className="campaign-detail-page">
          <CampaignDetail campaign={campaign} />
          <CampaignPerformance campaignId={campaignId} />
        </div>
      ) : (
        <p>Campaign not found</p>
      )}
    </DashboardTemplate>
  );
};

export default withAuth(CampaignDetailPage);
```

### Component Memoization

React.memo is used for expensive components to prevent unnecessary re-renders:

```tsx
// features/campaigns/components/CampaignList/CampaignListItem.tsx
import React from 'react';
import { Campaign } from '../../../../types/campaign';
import { formatCurrency } from '../../../../utils/formatters';
import { StatusBadge } from '../../../../components/atoms/StatusBadge/StatusBadge';

interface CampaignListItemProps {
  campaign: Campaign;
  onClick: (id: string) => void;
}

export const CampaignListItem: React.FC<CampaignListItemProps> = React.memo(
  ({ campaign, onClick }) => {
    const handleClick = () => {
      onClick(campaign.id);
    };

    return (
      <div className="campaign-list-item" onClick={handleClick}>
        <div className="campaign-list-item__name">{campaign.name}</div>
        <div className="campaign-list-item__status">
          <StatusBadge status={campaign.status} />
        </div>
        <div className="campaign-list-item__budget">
          {formatCurrency(campaign.budgetAmount)}
        </div>
        <div className="campaign-list-item__dates">
          {campaign.startDate} - {campaign.endDate}
        </div>
      </div>
    );
  },
  (prevProps, nextProps) => prevProps.campaign.id === nextProps.campaign.id
);
```

### Virtualized Lists

React Window is used for rendering large lists efficiently:

```tsx
// features/campaigns/components/CampaignList/CampaignList.tsx
import React from 'react';
import { useRouter } from 'next/router';
import { FixedSizeList } from 'react-window';
import { Campaign } from '../../../../types/campaign';
import { CampaignListItem } from './CampaignListItem';

interface CampaignListProps {
  campaigns: Campaign[];
}

export const CampaignList: React.FC<CampaignListProps> = ({ campaigns }) => {
  const router = useRouter();
  
  const handleCampaignClick = (id: string) => {
    router.push(`/campaigns/${id}`);
  };
  
  if (campaigns.length === 0) {
    return <p>No campaigns found.</p>;
  }
  
  // For small lists, render normally
  if (campaigns.length < 20) {
    return (
      <div className="campaign-list">
        {campaigns.map((campaign) => (
          <CampaignListItem 
            key={campaign.id} 
            campaign={campaign} 
            onClick={handleCampaignClick} 
          />
        ))}
      </div>
    );
  }
  
  // For large lists, use virtualization
  return (
    <FixedSizeList
      className="campaign-list campaign-list--virtualized"
      height={500}
      width="100%"
      itemSize={80}
      itemCount={campaigns.length}
      itemData={{ campaigns, onCampaignClick: handleCampaignClick }}
    >
      {({ index, style, data }) => (
        <div style={style}>
          <CampaignListItem 
            campaign={data.campaigns[index]} 
            onClick={data.onCampaignClick} 
          />
        </div>
      )}
    </FixedSizeList>
  );
};
```

## Styling Approach

The AdScale Portal uses a combination of CSS-in-JS and SCSS modules:

### Styling with Material UI

Material UI is used as the base component library with custom theme:

```tsx
// styles/theme.ts
import { createTheme } from '@mui/material/styles';

// Define custom color palette
export const palette = {
  primary: {
    main: '#1976d2',
    light: '#4791db',
    dark: '#115293',
    contrastText: '#fff',
  },
  secondary: {
    main: '#dc004e',
    light: '#e33371',
    dark: '#9a0036',
    contrastText: '#fff',
  },
  error: {
    main: '#f44336',
  },
  warning: {
    main: '#ff9800',
  },
  info: {
    main: '#2196f3',
  },
  success: {
    main: '#4caf50',
  },
  grey: {
    50: '#fafafa',
    100: '#f5f5f5',
    200: '#eeeeee',
    300: '#e0e0e0',
    400: '#bdbdbd',
    500: '#9e9e9e',
    600: '#757575',
    700: '#616161',
    800: '#424242',
    900: '#212121',
  },
};

// Create a theme instance
export const theme = createTheme({
  palette,
  typography: {
    fontFamily: '"Roboto", "Helvetica", "Arial", sans-serif',
    h1: {
      fontSize: '2.5rem',
      fontWeight: 500,
    },
    h2: {
      fontSize: '2rem',
      fontWeight: 500,
    },
    h3: {
      fontSize: '1.75rem',
      fontWeight: 500,
    },
    h4: {
      fontSize: '1.5rem',
      fontWeight: 500,
    },
    h5: {
      fontSize: '1.25rem',
      fontWeight: 500,
    },
    h6: {
      fontSize: '1rem',
      fontWeight: 500,
    },
    subtitle1: {
      fontSize: '1rem',
      fontWeight: 400,
    },
    subtitle2: {
      fontSize: '0.875rem',
      fontWeight: 500,
    },
    body1: {
      fontSize: '1rem',
    },
    body2: {
      fontSize: '0.875rem',
    },
    button: {
      fontSize: '0.875rem',
      textTransform: 'none',
      fontWeight: 500,
    },
  },
  components: {
    MuiButton: {
      styleOverrides: {
        root: {
          borderRadius: 8,
          padding: '8px 16px',
        },
      },
    },
    MuiTextField: {
      styleOverrides: {
        root: {
          marginBottom: 16,
        },
      },
    },
  },
});
```

### SCSS Modules for Custom Components

SCSS modules are used for custom component styles:

```scss
// components/atoms/Button/button.module.scss
@import '../../../styles/variables';
@import '../../../styles/mixins';

.button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border-radius: $border-radius;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
  
  &:disabled {
    opacity: 0.6;
    cursor: not-allowed;
  }
  
  &--primary {
    background-color: $color-primary;
    color: $color-white;
    border: none;
    
    &:hover:not(:disabled) {
      background-color: darken($color-primary, 10%);
    }
  }
  
  &--secondary {
    background-color: transparent;
    color: $color-primary;
    border: 1px solid $color-primary;
    
    &:hover:not(:disabled) {
      background-color: rgba($color-primary, 0.1);
    }
  }
  
  &--tertiary {
    background-color: transparent;
    color: $color-primary;
    border: none;
    
    &:hover:not(:disabled) {
      background-color: rgba($color-primary, 0.1);
    }
  }
  
  &--danger {
    background-color: $color-error;
    color: $color-white;
    border: none;
    
    &:hover:not(:disabled) {
      background-color: darken($color-error, 10%);
    }
  }
  
  &--small {
    padding: 6px 12px;
    font-size: 0.75rem;
  }
  
  &--medium {
    padding: 8px 16px;
    font-size: 0.875rem;
  }
  
  &--large {
    padding: 10px 20px;
    font-size: 1rem;
  }
  
  &--full-width {
    width: 100%;
  }
}
```

## Internationalization

React-Intl is used for internationalization:

```tsx
// pages/_app.tsx
import React from 'react';
import { AppProps } from 'next/app';
import { IntlProvider } from 'react-intl';
import { ThemeProvider } from '@mui/material/styles';
import { CssBaseline } from '@mui/material';
import { Provider as ReduxProvider } from 'react-redux';
import { QueryClient, QueryClientProvider } from 'react-query';
import { ReactQueryDevtools } from 'react-query/devtools';
import { store } from '../store';
import { theme } from '../styles/theme';
import { AuthProvider } from '../context/AuthContext';
import { useRouter } from 'next/router';

// Import translations
import enMessages from '../locales/en.json';
import esMessages from '../locales/es.json';
import frMessages from '../locales/fr.json';

const messages: Record<string, Record<string, string>> = {
  en: enMessages,
  es: esMessages,
  fr: frMessages,
};

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      refetchOnWindowFocus: false,
      retry: 1,
    },
  },
});

function MyApp({ Component, pageProps }: AppProps) {
  const router = useRouter();
  const { locale = 'en' } = router;
  
  return (
    <IntlProvider locale={locale} messages={messages[locale]}>
      <ReduxProvider store={store}>
        <QueryClientProvider client={queryClient}>
          <ThemeProvider theme={theme}>
            <CssBaseline />
            <AuthProvider>
              <Component {...pageProps} />
            </AuthProvider>
          </ThemeProvider>
          {process.env.NODE_ENV !== 'production' && <ReactQueryDevtools />}
        </QueryClientProvider>
      </ReduxProvider>
    </IntlProvider>
  );
}

export default MyApp;
```

Using translations in components:

```tsx
// components/atoms/EmptyState/EmptyState.tsx
import React from 'react';
import { FormattedMessage } from 'react-intl';
import { Button } from '../Button/Button';

interface EmptyStateProps {
  title: string;
  description: string;
  actionLabel?: string;
  onAction?: () => void;
  image?: string;
}

export const EmptyState: React.FC<EmptyStateProps> = ({
  title,
  description,
  actionLabel,
  onAction,
  image,
}) => {
  return (
    <div className="empty-state">
      {image && (
        <img src={image} alt="" className="empty-state__image" />
      )}
      <h3 className="empty-state__title">
        <FormattedMessage id={title} defaultMessage={title} />
      </h3>
      <p className="empty-state__description">
        <FormattedMessage id={description} defaultMessage={description} />
      </p>
      {actionLabel && onAction && (
        <Button
          variant="primary"
          label={<FormattedMessage id={actionLabel} defaultMessage={actionLabel} />}
          onClick={onAction}
        />
      )}
    </div>
  );
};
```

## SEO Optimization

Next.js's Head component is used for SEO optimization:

```tsx
// components/molecules/SEO/SEO.tsx
import React from 'react';
import Head from 'next/head';

interface SEOProps {
  title: string;
  description?: string;
  canonical?: string;
  ogImage?: string;
}

export const SEO: React.FC<SEOProps> = ({
  title,
  description = 'Manage your advertising campaigns across multiple platforms with AdScale Portal',
  canonical,
  ogImage = '/images/og-image.jpg',
}) => {
  const siteTitle = `${title} | AdScale Portal`;
  
  return (
    <Head>
      <title>{siteTitle}</title>
      <meta name="description" content={description} />
      {canonical && <link rel="canonical" href={canonical} />}
      
      <meta property="og:title" content={siteTitle} />
      <meta property="og:description" content={description} />
      <meta property="og:image" content={ogImage} />
      <meta property="og:type" content="website" />
      
      <meta name="twitter:card" content="summary_large_image" />
      <meta name="twitter:title" content={siteTitle} />
      <meta name="twitter:description" content={description} />
      <meta name="twitter:image" content={ogImage} />
    </Head>
  );
};
```

## Analytics Integration

A custom analytics service is implemented:

```tsx
// services/analytics/analyticsService.ts
type EventType = 'page_view' | 'button_click' | 'form_submit' | 'campaign_create' | 'campaign_update';

interface EventData {
  [key: string]: any;
}

class AnalyticsService {
  private isInitialized = false;
  
  public init(): void {
    // Initialize analytics tracking (e.g., Google Analytics)
    if (typeof window !== 'undefined' && !this.isInitialized) {
      // Example: Initialize Google Analytics
      this.isInitialized = true;
      console.log('Analytics initialized');
    }
  }
  
  public trackPageView(path: string): void {
    if (!this.isInitialized) {
      return;
    }
    
    // Track page view
    console.log('Page view:', path);
  }
  
  public trackEvent(eventType: EventType, eventData: EventData = {}): void {
    if (!this.isInitialized) {
      return;
    }
    
    // Track custom event
    console.log('Event:', eventType, eventData);
  }
  
  public identifyUser(userId: string, userProperties: Record<string, any> = {}): void {
    if (!this.isInitialized) {
      return;
    }
    
    // Identify user
    console.log('User identified:', userId, userProperties);
  }
}

export const analyticsService = new AnalyticsService();
```

## Accessibility

The application follows WCAG 2.1 AA guidelines:

```tsx
// components/molecules/Tabs/Tabs.tsx
import React, { useState } from 'react';
import clsx from 'clsx';

interface Tab {
  id: string;
  label: string;
}

interface TabsProps {
  tabs: Tab[];
  defaultTabId?: string;
  onChange?: (tabId: string) => void;
  className?: string;
}

export const Tabs: React.FC<TabsProps> = ({
  tabs,
  defaultTabId,
  onChange,
  className,
}) => {
  const [activeTabId, setActiveTabId] = useState(defaultTabId || tabs[0]?.id);
  
  const handleTabClick = (tabId: string) => {
    setActiveTabId(tabId);
    if (onChange) {
      onChange(tabId);
    }
  };
  
  return (
    <div className={clsx('tabs', className)} role="tablist">
      {tabs.map((tab) => (
        <button
          key={tab.id}
          id={`tab-${tab.id}`}
          className={clsx('tabs__tab', activeTabId === tab.id && 'tabs__tab--active')}
          role="tab"
          aria-selected={activeTabId === tab.id}
          aria-controls={`tabpanel-${tab.id}`}
          tabIndex={activeTabId === tab.id ? 0 : -1}
          onClick={() => handleTabClick(tab.id)}
        >
          {tab.label}
        </button>
      ))}
    </div>
  );
};

interface TabPanelProps {
  id: string;
  active: boolean;
  children: React.ReactNode;
  className?: string;
}

export const TabPanel: React.FC<TabPanelProps> = ({
  id,
  active,
  children,
  className,
}) => {
  return (
    <div
      id={`tabpanel-${id}`}
      role="tabpanel"
      aria-labelledby={`tab-${id}`}
      hidden={!active}
      tabIndex={0}
      className={clsx('tab-panel', active && 'tab-panel--active', className)}
    >
      {children}
    </div>
  );
};
```

## Testing Strategy

### Unit Testing with Jest and React Testing Library

```tsx
// components/atoms/Button/Button.test.tsx
import React from 'react';
import { render, screen, fireEvent } from '@testing-library/react';
import { Button } from './Button';

describe('Button component', () => {
  it('renders with the correct label', () => {
    render(<Button label="Click me" />);
    expect(screen.getByText('Click me')).toBeInTheDocument();
  });
  
  it('calls onClick handler when clicked', () => {
    const handleClick = jest.fn();
    render(<Button label="Click me" onClick={handleClick} />);
    fireEvent.click(screen.getByText('Click me'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
  
  it('applies the disabled state correctly', () => {
    const handleClick = jest.fn();
    render(<Button label="Click me" onClick={handleClick} disabled />);
    const button = screen.getByText('Click me');
    expect(button).toBeDisabled();
    fireEvent.click(button);
    expect(handleClick).not.toHaveBeenCalled();
  });
  
  it('applies the correct variant class', () => {
    const { rerender } = render(<Button label="Primary" variant="primary" />);
    expect(screen.getByText('Primary')).toHaveClass('button--primary');
    
    rerender(<Button label="Secondary" variant="secondary" />);
    expect(screen.getByText('Secondary')).toHaveClass('button--secondary');
  });
});
```

### Integration Testing for Pages

```tsx
// pages/campaigns/index.test.tsx
import React from 'react';
import { render, screen, waitFor } from '@testing-library/react';
import { QueryClient, QueryClientProvider } from 'react-query';
import { Provider } from 'react-redux';
import { mockStore } from '../../../test/mockStore';
import { mockCampaigns } from '../../../test/mockData';
import CampaignsPage from './index';
import * as campaignHooks from '../../features/campaigns/hooks/useCampaigns';

// Mock the hooks
jest.mock('../../features/campaigns/hooks/useCampaigns');
jest.mock('next/router', () => ({
  useRouter: () => ({
    push: jest.fn(),
  }),
}));

describe('CampaignsPage', () => {
  const queryClient = new QueryClient({
    defaultOptions: {
      queries: {
        retry: false,
      },
    },
  });
  
  it('renders loading state initially', () => {
    // Mock the hook to return loading state
    jest.spyOn(campaignHooks, 'useCampaigns').mockReturnValue({
      campaigns: [],
      isLoading: true,
      error: null,
    });
    
    render(
      <Provider store={mockStore()}>
        <QueryClientProvider client={queryClient}>
          <CampaignsPage />
        </QueryClientProvider>
      </Provider>
    );
    
    expect(screen.getByText('Loading campaigns...')).toBeInTheDocument();
  });
  
  it('renders campaigns when loaded', async () => {
    // Mock the hook to return campaigns
    jest.spyOn(campaignHooks, 'useCampaigns').mockReturnValue({
      campaigns: mockCampaigns,
      isLoading: false,
      error: null,
    });
    
    render(
      <Provider store={mockStore()}>
        <QueryClientProvider client={queryClient}>
          <CampaignsPage />
        </QueryClientProvider>
      </Provider>
    );
    
    await waitFor(() => {
      expect(screen.getByText('Campaigns')).toBeInTheDocument();
      expect(screen.getByText(mockCampaigns[0].name)).toBeInTheDocument();
    });
  });
  
  it('renders error state when there is an error', async () => {
    // Mock the hook to return error
    jest.spyOn(campaignHooks, 'useCampaigns').mockReturnValue({
      campaigns: [],
      isLoading: false,
      error: new Error('Failed to fetch campaigns'),
    });
    
    render(
      <Provider store={mockStore()}>
        <QueryClientProvider client={queryClient}>
          <CampaignsPage />
        </QueryClientProvider>
      </Provider>
    );
    
    await waitFor(() => {
      expect(screen.getByText('Error loading campaigns: Failed to fetch campaigns')).toBeInTheDocument();
    });
  });
});
```

## Conclusion

The frontend architecture for the AdScale Portal is designed with the following principles in mind:

1. **Type Safety**: TypeScript is used throughout the application with strict typing for improved developer experience and reduced runtime errors.

2. **Component-Based Design**: The UI is organized using the Atomic Design methodology, creating a scalable and maintainable component hierarchy.

3. **State Management Strategy**: A combination of Redux Toolkit, React Query, and Context API provides a comprehensive state management solution for different types of state.

4. **Performance Optimization**: Code splitting, component memoization, and virtualized lists ensure optimal performance even with large datasets.

5. **Accessibility**: WCAG 2.1 AA compliance is maintained throughout the application for an inclusive user experience.

6. **Testing**: A comprehensive testing strategy with unit and integration tests ensures code quality and reliability.

This architecture provides a solid foundation for building a complex application like the AdScale Portal, allowing for maintainability, scalability, and a great user experience.

## Related Documentation
- [Technical Stack](Technical-Stack)
- [Development Guidelines](Development-Guidelines)
- [Coding Standards](Coding-Standards)
- [Environment Setup](Environment-Setup)